# RFC 0001 — Databases in the shared pipeline

- **Scope**: tooling
- **Created**: 2026-12-02

## Motivation

No repository on the baseline can run a statement against MariaDB or PostgreSQL in CI. The shared PHP
pipeline, `rak200/.github`'s `php.yml`, starts no database, so SQLite in memory is the only engine a
test can reach. Two of the four defects rak200/sql-builder#22 measured against real MariaDB and
PostgreSQL servers cannot show there at all:

- **`$N` binds NULL.** sql-builder's Postgres binder emits `$1`, `$2`, …, which PDO does not recognise.
  Under native prepares every value binds as NULL, with no error (rak200/sql-builder#28). It takes
  PostgreSQL to show it.
- **Named reuse fails** on MariaDB with native prepares (`HY093`). It takes MariaDB to show it.

The binder was still there in 0.14.1, and it was found by hand, while a private application
measured its RFC 0001 (prepared statements). That RFC's Decision now waits on a sql-builder release
that carries "statements executed against MariaDB and PostgreSQL rather than SQLite alone", and
rak200/sql-builder#30 lays out where those could run.

**A repository cannot add a database itself**, and the rule that says so is this repository's, which
is why the question is decided here. A consumer's `ci.yml` is a seed graded on its version pin alone,
so editing its `with:` block fails `Seeded files match the pinned scaffold`. An input on `php.yml`
exists only when some variant passes it. And the extensions are a literal, `mbstring, bcmath`, with no
per-repository route, because `setup-php` runs before any repository file is read (`REPOSITORY.md`
§1.3).

This proposal is a **daughter of a private application's RFC 0001 — Prepared statements**, whose
Decision requires these tests. The mother is not public, so it is cited by number alone, as
`CONVENTIONS.md` §Repository hygiene requires.

## Study

### The pipeline today

Read at `php.yml@2.20.1`, the tag sql-builder pins:

- **Jobs:** `base`; `matrix`, which runs `composer lint`, `composer analyse`, `composer test` with
  coverage and `composer coverage` for each PHP version; `mutation`; and `gate`, which needs all three
  and checks each result against `success`. `ci / gate` is the one check the account's branch ruleset
  requires (`rak200/.github`, `rulesets/branch.json`).
- **Inputs:** `variant`, `symbol-pattern` and `php-versions`. There are no service containers, no
  environment for tests, and the extensions are fixed to `mbstring, bcmath`.

### Who needs it

- **rak200/sql-builder, now.** The cases rak200/sql-builder#30 lists: positional and named values on
  PostgreSQL in both prepare modes, named reuse on MariaDB in both, and rak200/sql-builder#29's once it
  settles what a statement should do. The quoting case runs on SQLite, and rak200/sql-builder#26
  already adds its integration test there.
- **A private application, once it has tests.** The version guard it plans for its database
  connection checks `PDO::ATTR_SERVER_VERSION`, which only a real server reports, and its prepared
  statements and migrations render per dialect. It has no suite and no CI yet, so this consumer is in
  prospect, not in hand.

### How a database reaches a job

These are GitHub Actions mechanics as documented, set against `php.yml` as it stands. ~~None has been
exercised in this estate, so each is a hypothesis for the lab below.~~ The lab has exercised three of
them since, on 2026-12-02, and each of those says what it found.

- **Service containers belong to the job that declares them.** `jobs.<id>.services` lives in the
  workflow that defines the job, so a caller of `php.yml` cannot add one. For a repository on the
  baseline they have to be declared in `php.yml` itself. A health check holds the job until the server
  answers.
  *Measured (lab e1, e2):* the runner pulls and starts the services one after the other, all before
  the first step: about 12 s for two, with or without a health check. It then waits on the health
  checks with a fixed backoff, looking about 0, 2, 6 and 14 s after the start, so a server that is
  ready in 5 s costs 6 or 14.
- **A job can be switched by an input** (`if:` on the job). The gate, though, checks each result
  against `success`, and a job switched off reports `skipped`. A database job therefore needs its own
  rule in `gate`: required where the variant turns it on, ignored elsewhere.
  *Measured (lab e1b):* a service can be switched the same way. When its image expression evaluates
  to an empty string, the job runs without it: no `Initialize containers` step and no container. So a
  job that already exists can carry the databases, switched on by an input, with no job of its own
  and no new rule in `gate`.
- **A test that needs a database skips without its DSN**, which rak200/sql-builder#30 already asks
  for. That is right on a developer's machine and wrong in a job that started the database. There, a
  skip means the service or the DSN went missing, and the job would pass without having run the cases:
  the same failure as a skipped required check counting as satisfied, which `gate` guards against with
  `always()`. In that job, a skip has to fail.
  *Measured (lab e5):* how depends on where the databases go. A job beside the matrix runs nothing
  but the database group, so PHPUnit's `--fail-on-skipped` catches a missing DSN and nothing else.
  Inside an existing job, the suite holds cases that may skip for other reasons, so the database cases
  themselves fail when a variable says the engines are required and their DSN is missing. Both turned
  the canary with no DSN red, and both stayed green where nothing broke.
- **Extensions.** ~~Nobody has checked whether the PHP that `setup-php` installs with `mbstring, bcmath`
  already has `pdo_mysql` and `pdo_pgsql`. If it has not, the variant extends the literal, which is the
  one case §1.3 leaves without an answer.~~ *Measured (lab e1):* it has. PHP 8.4.28, as `setup-php`
  installs it with `mbstring, bcmath`, carries the PDO drivers `mysql` and `pgsql`, among `dblib`,
  `firebird`, `odbc`, `sqlite` and `sqlsrv`. A database job needs no change to the literal.

### What it costs

**Measured: the pipeline a database job would join.** These are sql-builder's last twelve green `ci`
runs, read from the jobs API on 2026-12-02. They mix `push` and `pull_request` runs, and span the bump
to `php.yml@2.20.1`:

| Job | Median duration |
| --- | --- |
| `PHP 8.4` | 88 s |
| `PHP 8.5` | 31 s |
| `mutation floor` | 26 s |
| `base / conformance` | 15 s |
| `gate` | 4 s |

A run takes 95 to 204 s from the first job queued to the last one done, and the recent ones take
close to 100 s. The `PHP 8.4` job is the longest in all twelve, so it is the path `gate` waits on. A
job waits a median of 2 s for a runner, and a run uses 131 to 352 s of runner time.

**Measured: the images.** Compressed sizes for `linux/amd64`, read from the registry without pulling:

| Image | Size | Layers |
| --- | --- | --- |
| `mariadb:11.8` | 106.6 MB | 8 |
| `postgres:17-alpine` | 117.4 MB | 9 |
| `postgres:17` | 167.3 MB | 13 |

Alpine saves about 30% on PostgreSQL. MariaDB publishes no Alpine image.

**Measured in the lab: what a database adds.** These come from the lab's first four experiments, on
2026-12-02, with five jobs per configuration, all green. Each job copies the steps of
`php.yml@2.20.1`'s matrix job, with the same action pins and the same `setup-php` inputs. Medians,
with the range:

| Configuration | Job | Before the first step |
| --- | --- | --- |
| No database (e1) | 9 s (7–13) | — |
| PostgreSQL 17, Alpine (e1) | 15 s (14–18) | 7 s (6–9) |
| MariaDB 11.8, 1 s health check (e2) | 24 s (17–28) | 13 s (10–13) |
| MariaDB 11.8, the wait in a step (e2) | 15 s (12–18) | 5 s (4–6) |
| Both, 1 s health checks (e2) | 24 s (17–25) | 13 s (10–15) |
| Both, the wait in a step (e2) | 21 s (20–24) | 12 s (7–14) |
| Both, the compose stack's 5 s health checks (e1) | 34 s (33–43) | 23 s (17–29) |
| A whole database job (e3) | 37 s (31–44) | 12–14 s |
| The same job without databases (e4) | 20 s (19–25) | — |
| The same job, engines started by its first step (e4) | 28 s (25–32) | 0 s |
| The same job, services (e4) | 35 s (29–46) | 11 s (7–13) |

- **The runner's backoff sets the wait, not the engine.** MariaDB is ready about 5 s after its
  container starts, because its entrypoint initialises behind a temporary server and then starts
  again. PostgreSQL is ready at the runner's 2 s check. With checks at about 0, 2, 6 and 14 s, MariaDB
  costs 6 s or 14 s: e1 found it at 14 s in most jobs, for 29 s a job.
- **Waiting in a step instead saves 9 s with one service, and 3 s with two.** With two services, the
  runner's one-by-one pull and start is what dominates. The health settings a developer would copy
  from a compose file cost 11 s a job more than a 1 s interval.
- **A whole database job fits inside the gate's path.** Checking out sql-builder 0.14.1, setting up
  PHP, restoring Composer's cache, installing and running 40 database cases takes 37 s, against 88 s
  for sql-builder's `PHP 8.4` job. A job beside the matrix therefore adds nothing to the gate's
  latency (e3). Its price is runner time: about 37 s a run.
- **That job must share the matrix's Composer cache.** `composer install` took 66 s cold and 10 s
  warm.
- **Inside a job that already exists, the databases add 15 s as services, and 8 s when the job's
  first step starts them** (e4). Services start before the first step, and nothing overlaps them. A
  step running `docker run -d` in the background returns at once, and the engines come up during
  checkout, setup and install. What it still costs is contention: each later step runs about a
  second slower. Carried over to sql-builder's `PHP 8.4` job, that would be about 15 s or 8 s on the
  gate's path. That job was not run with them, so these are estimates, not measurements of it.
- **The rest is small:** pulls take 3 to 4 s, the queue was 2 s with thirty jobs at once, the suite
  runs in under a second, and an autocommit insert costs about 0.25 ms, which leaves data on `tmpfs`
  little to win.
- ~~**No failure in 79 jobs so far was anything but a test's.** That is a first count, not a rate.~~
  **None of 192 jobs that started a database failed for a reason other than a test's** (e7 ran 120 of
  them for that alone, 60 with services and 60 with `docker run`). That bounds the rate without
  measuring it: at 1 in 100, a failure would have shown with a probability of about 85%.
- **A burst queues.** e5 and e7 created 146 jobs within 97 s, and at most 40 ran at once, which is the
  account's concurrency limit as observed. The rest waited a median of 24 s and at most 73 s. A
  `.rak200` bump already opens about five jobs in each of eight repositories, close to that limit, so a
  job beside the matrix queues during such a burst. That is one more job per repository that takes the
  variant, and none in the other placements.
- **From `docker run` to an answer, pull included,** MariaDB takes 15 s (p90 19) and PostgreSQL 11 s
  (p90 13), under the burst. A step that starts them hides that only behind enough work: `composer
  install` and the steps before it did in e4, while checkout and setup alone left 10 s to wait in e7.
- **Database cases cost a mutation run nothing measurable, and kill nothing more** (e6). sql-builder
  0.15.1's full mutation run took 164 s as it is, 133 s with 20 database cases that declare no
  coverage target, and 148 s with the same cases covering the 16 classes a prepared select runs
  through. The baseline alone spread over 87 s between runners. All three killed the same 1732
  mutants and held both floors at 100%. Infection runs a mutant's covering tests fastest first and
  stops at the first failure, so a slower database case would only run for a mutant the unit suite let
  through. That is an inference, and here there were none.

Each experiment's method and numbers, and a line for every job it ran, are in
[this proposal's folder](0001-databases-in-the-pipeline/README.md):
[e1](0001-databases-in-the-pipeline/e1-startup.md),
[e2](0001-databases-in-the-pipeline/e2-readiness.md),
[e3](0001-databases-in-the-pipeline/e3-database-job.md),
[e4](0001-databases-in-the-pipeline/e4-docker-run.md),
[e5](0001-databases-in-the-pipeline/e5-canaries.md),
[e6](0001-databases-in-the-pipeline/e6-mutation.md) and
[e7](0001-databases-in-the-pipeline/e7-repeat.md).

**Still to measure.** _Updated 2026-12-08: what e1 to e7 measured moved to the block above._
Each of these can be read off the jobs API, which reports the start and end of every step.

_Updated 2026-12-09: the Decision took option 2, beside the matrix, so the items for options 1, 3 and
4 and for the databases inside the matrix job are no longer needed. Of the optimisations, the job
takes one PHP version by design, and `tmpfs` is left out: the suite runs in under a second. Option
2's minutes and its spurious failures are read from the variant's own runs once it lands._

- **For every option that runs in CI (1, 2 and 4):** runner minutes over a month. They are free for a
  public repository. On a private one, such as the private application's, they count against the
  account's quota and each job is rounded up to a whole minute, so a separate job costs at least a
  minute per run there.
- **Option 1:** whether its signal arrives before the merge. A signal that blocks nothing and arrives
  after the merge is wasted. Outside the required check it may carry a `paths:` filter, so the saving
  is the share of pull requests that do not touch `src/`; many of the recent ones are Dependabot's and
  release-please's.
- **Option 2:** the databases inside a copy of the matrix job itself, to confirm e4's 15 s and 8 s
  there. And since the variant blocks, a spurious failure is a stuck pull request, so the rate of
  those keeps being worth counting, beyond e7's bound.
- **Option 3:** nothing in CI. On a developer's machine: the time to healthy, cold and warm, the
  containers' memory and the suite's time. Its real cost is not in minutes but in the time to
  detection, and the `$N` binding reached 0.14.1.
- **Option 4:** in CI, the same as option 2. Locally, every `composer test` pays the start, unless the
  containers are reused between runs.
- **Optimisations worth measuring:** data on `tmpfs` with durability off; one PHP version for the
  database job. A service accepts `options`, the flags of
  `docker create`, so `--tmpfs` is available. As far as known it cannot change the server's command,
  which is for the lab to confirm.

## Proposed design

### The options

1. **A repository's own workflow**, `integration.yml`, starting MariaDB and PostgreSQL as services on
   every pull request. It needs no change here and is available now. But it reports and never blocks:
   it sits outside `ci / gate`, and the required check is set by the account's ruleset, not by the
   repository. And every repository that needs it carries its own ungraded copy, which is the
   divergence this baseline exists to remove.
2. **A variant.** `php.yml` gains a database job, switched on by an input that only this variant's
   `ci.yml` passes. The job starts the services, exports one DSN per engine, runs the suite with skips
   failing, and joins `gate`, so it blocks like everything else. It costs a change and a release here
   and in rak200/.github, and it makes the engines and their versions a baseline decision.
3. **Locally only.** The cases skip without a DSN, and a compose file serves developers. Nothing runs
   them in CI, which is how the `$N` binding reached 0.14.1 unseen.
4. **The repository's `composer test` starts its own containers** with `docker run`. The runner has
   Docker, and `composer.json` is per-repository state, so no variant would be needed. Set aside: it
   hides infrastructure inside a verb, starts containers on every developer's `composer test`, and
   says in a manifest what §1.3 reserves for a variant.

### The one that fits

~~**2, reached through 1 as its pilot.**~~ **2, measured first in a temporary repository.** The variant
is the only option that blocks a merge, and a database test that only reports is one a merge can
ignore. But nearly everything it rests on is still a hypothesis above (the extensions, the skip rule,
the cost), and every change here is a change to a contract. ~~So the job runs first as option 1 in
rak200/sql-builder, **recorded here as this proposal's pilot and deleted when the variant lands**, and
moves into `php.yml` once it has been measured.~~

_Revised 2026-12-02._ The measuring moves out of sql-builder, into the lab below. A pilot there would
measure one configuration per change, could not break anything on purpose, and would add a workflow
to a working repository only to remove it later. sql-builder now takes the variant directly.

A second consumer is not needed to justify the variant. §1.3 asks for a kind of repository, and a
library that executes SQL is one.

### The lab

The measuring happens in a **temporary repository created for this study**, `pipeline-lab`, public for
now (open question 6):

- **It is outside the baseline.** It can carry any workflow without failing `Seeded files match the
  pinned scaffold`, including a copy of `php.yml` changed in place.
- **It repeats.** Each configuration runs enough times to give a median and a spread. sql-builder's
  history above gives one run per change.
- **It breaks things on purpose.** These are the canaries: a database case made to fail turns `gate`
  red; a run whose services are missing fails instead of skipping; a repository whose variant leaves
  the job off keeps a green `gate`. *Run (e5):* each of them, plus a missing DSN, in both
  placements, against a stand-in for `php.yml` with the gate's rule. Every canary behaved.
- **It tries what the options above do not list.** For example: a job running in a `container:` with
  the services beside it; `docker compose` in a step, reading a compose file the repository already
  has; an engine image with its configuration baked in; the floor and current versions of each engine
  side by side.
- **It mirrors a consumer:** PHP 8.4 and 8.5, MariaDB 11.8 and PostgreSQL 17, and sql-builder's
  database cases, or a small suite that makes the same round trips.

GitHub documents different hardware for the standard runners of public and private repositories, so
a number measured in one does not transfer to the other (open question 6). ~~When the study ends the
lab is archived, not deleted (`REPOSITORY.md` §2).~~

_Revised 2026-12-11._ The lab is deleted, and what it measured stays in
[this proposal's folder](0001-databases-in-the-pipeline/README.md). `REPOSITORY.md` §2 archives a
repository because deleting it breaks its consumers, its tags and the submodules that point at it,
and the lab had none of them.

### Open questions

_All seven are answered in the Decision below._

1. **Engines and versions.** One MariaDB and one PostgreSQL, or a floor and a current version of
   each? The stack rak200/sql-builder#22 was measured on runs `mariadb:11.8` and `postgres:17`.
   sql-builder's dialects split at MariaDB 10.5 and PostgreSQL 15, so a floor version would exercise
   the base dialects too. No consumer targets MySQL itself: sql-builder maps a `mysql:` DSN to its
   MariaDB dialects.
2. **The DSN contract.** The variable names the job exports and the cases read, the same in every
   consumer.
3. **The skip rule.** PHPUnit's `failOnSkipped` fails every skip, including ones that have nothing to
   do with a database. A flag the database cases read fails only theirs. *Measured (lab e5):* the
   answer follows question 7. Beside the matrix, `--fail-on-skipped` is enough. Inside an existing
   job, the flag is needed, at the price of a line in each consumer's database cases.
4. **Mutation.** Whether `mutation` starts the databases too, or leaves the database cases to the
   database job. *Measured (lab e6):* for sql-builder it can leave them. Its unit suite already kills
   every mutant the database cases reach, and they cost the run nothing measurable either way. A
   consumer whose database cases were the only coverage of some code would need the engines in its
   mutation job to count them.
5. **The variant's name.**
6. **The lab's visibility.** A public repository measures the runner sql-builder gets, at no cost. A
   private one measures what the private application would get, and spends the account's minutes.
   The deciding numbers may need both.
7. **Where the databases go.** Each placement now has a number (e3, e4):

   | Placement | Added to the gate's path | Added runner time per run |
   | --- | --- | --- |
   | A job beside the matrix | nothing (37 s against 88 s) | about 37 s, a whole minute on a private repository |
   | Inside an existing job, started by a step | about 8 s | about 8 s, often no extra billed minute |
   | Inside an existing job, as services | about 15 s | about 15 s |

   The job beside the matrix wins on latency, which is the cost that counts on a public repository,
   whose minutes are free. Starting the engines from a step inside an existing job wins on minutes,
   which is what a private repository pays. Services lose to the step on both counts. What they keep
   is a declaration the runner manages, where the step is a script; either can be switched by an
   input.

## Decision

_Decided on 2026-12-09._ **Option 2, a variant, with the databases in a job of their own beside the
matrix** (open question 7).

_Implemented on 2026-12-11._ rak200/.github#187 added the job, rak200/workflow#248 the variant, and
rak200/sql-builder#103 moved the first consumer to it. rak200/sql-builder#110 then made the job fail
on purpose on the real gate. In its first nine green runs there the job took a median of 41 s
(31–48), against 66 s (61–77) for `PHP 8.4`, and it was never the longest job, so it adds nothing to
the gate's path. Nothing has failed it but what that canary planted.

**The design.**

- **`php.yml` gains a `database` job**, switched on by a boolean input, `databases`, that only the new
  variant passes. It needs no other job, so it runs alongside the matrix rather than after it.
- **It runs on the floor PHP version**, the first of `php-versions`, as every single-run step does. It
  restores the Composer cache under the key the matrix's floor leg and `mutation` already share:
  `composer install` took 66 s cold and 10 s warm (e3).
- **It starts `mariadb:12.3` and `postgres:18-alpine` as services**, with 1 s health checks, and
  exports the variables of the contract below. Then it runs `composer test -- --group database
  --fail-on-skipped`: the suite's own verb, given arguments the way the matrix gives it
  `--coverage-clover`.
- **`gate` compares its result for equality**, the way non-negotiable 3 compares the others: with
  `success` where `databases` is on, and with `skipped` where it is off, so every other result fails
  either way. A skip satisfies nothing where the job is required, which is what non-negotiable 2
  guards against. In e5 the rule turned the gate red when the database job failed, and kept it green
  when the variant was off and the job skipped.
- **Coverage and mutation stay with the unit suite.** The database job measures neither, `mutation`
  starts no database, and in the matrix the database cases skip, as on a machine without the engines.

**Why beside the matrix.**

- **It adds nothing to the gate's path.** The whole job took 37 s, against 88 s for sql-builder's
  `PHP 8.4` job (e3). Inside the matrix job the engines would add about 8 s started by a step, or 15 s
  as services (e4).
- **Its skip rule needs nothing from the consumers.** The job runs only the database group, so
  `--fail-on-skipped` catches a missing DSN and nothing else (e5). Inside the matrix job, every
  consumer's database cases would carry a line turning a missing DSN into a failure, and a case that
  forgot it would bring the silent skip back.
- **A database failure is a check of its own**, apart from lint, analysis and the unit suite.
- **Versions can grow into a matrix of this job** without multiplying the PHP matrix (question 1).

**What it costs, accepted with it.**

- **About 37 s of runner time a run.** It is free on a public repository. On a private one each job is
  rounded up to a whole minute, so the private application will pay a minute a run once it takes the
  variant.
- **One more job per repository on the variant**, which queues during a `.rak200` bump: in the burst
  e5 and e7 made, at most 40 jobs ran at once, and the rest waited up to 73 s. Today that is one
  repository.
- **A skipped job in every other repository's runs.** It takes no runner.

**Services, not a step, inside that job.** Off the gate's path, starting the engines from a step saves
only runner time: about 7 s a run, 28 s against 35 s for the same job (e4). Services are a declaration
the runner manages: it pulls, starts, health-checks and removes them. A step is a start, a wait with a
timeout of its own and a cleanup, which `php.yml` would carry as a script. Neither failed in 60 jobs
each (e7).

**The open questions.**

1. **Engines and versions: one of each**, `mariadb:12.3` and `postgres:18-alpine`. The two defects in
   *Motivation* are PDO's, not a server version's. A floor version would exercise sql-builder's base
   dialects, but every version below its split, at MariaDB 10.5 and PostgreSQL 15, is past its
   upstream end of life: MariaDB 10.4 since June 2024, PostgreSQL 14 since November 2026. Each version
   added would also be one more job in every burst. If a consumer comes to need one, it becomes a
   matrix on the database job.

   _Revised 2026-12-25._ The job started on `mariadb:11.8` and `postgres:17-alpine`, the stack
   rak200/sql-builder#22 and the lab ran, so everything this proposal measured ran on those two. Since
   rak200/.github#198 it runs MariaDB 12.3, the current long-term release, for rak200/migrations#23,
   which takes MariaDB from 12.3 only. Since rak200/.github#200 it runs PostgreSQL 18, for
   rak200/sql-builder#202, which takes PostgreSQL from 18 only.
2. **The DSN contract**, the same in every consumer:
   - `TEST_MARIADB_DSN` and `TEST_POSTGRES_DSN`, each a PDO DSN, such as
     `mysql:host=127.0.0.1;port=3306;dbname=test` and its `pgsql:` counterpart;
   - `TEST_DATABASE_USER` and `TEST_DATABASE_PASSWORD`, the one account both engines carry;
   - the `database` group, on every case that reads them.

   A case skips when its DSN is unset or empty, as rak200/sql-builder#30 asks, and the job turns that
   skip into a failure. The prefix is there because the cases create and drop tables: a variable named
   for tests is unlikely to point at a real database by accident. The credentials are throwaway values
   written in `php.yml`, as the lab's were, for containers that live as long as the job.
3. **The skip rule:** `--fail-on-skipped`, in a job that runs nothing but the database group (e5). The
   cases need no flag of their own.
4. **Mutation:** `mutation` starts no database. In e6, sql-builder's unit suite already killed every
   mutant its database cases reached, and they cost the run nothing measurable. A consumer whose
   database cases are the only coverage of some code covers it with a unit test, since neither the
   coverage floor nor mutation counts the database job.
5. **The variant's name: `php-database`**, the language and then the kind of repository, as
   `php-config` and `ts-config` read. Its `ci.yml` is `php`'s plus `variant: php-database` and
   `databases: true`, and every other row points at `php/`.
6. **The lab's visibility:** it stayed public, and nothing above waits on a private runner. The
   private application has no CI yet, and once it takes the variant its own runs will show what a
   private runner costs.
7. **Where the databases go:** beside the matrix, as above.

## Rollout

_Revised 2026-12-02: the measuring moved from a pilot in sql-builder to the lab._

1. **The lab** measures what *What it costs* lists, runs the canaries and tries the alternatives. Its
   numbers come back to this proposal before it is decided. _Done: e1 to e4 were measured on
   2026-12-02, and e5 to e7 on 2026-12-08. Their numbers are in *What it costs*, and every canary
   behaved._
2. This proposal is decided on them. _Done on 2026-12-09._
3. **rak200/.github.** `php.yml` gains the `database` job behind the `databases` input, and `gate`
   gains its rule for that job, as the Decision describes. The job's steps get their rows in
   `scripts/gates.tsv`, where the database step's canary stays owed until step 5 fires it. Released.
   Every other repository's next bump then runs the off path on the real gate: the job skipped, and
   `ci / gate` green.
   _Built in rak200/.github#187 and released in 2.21.0. The lab's
   [e8](0001-databases-in-the-pipeline/e8-php-yml.md) called it from that branch, and the job and its
   canaries behaved. The command gained two flags. With `--fail-on-empty-test-suite`, a repository on
   the variant with no database case fails. With `--no-coverage`, a `phpunit.xml` that asks for a
   coverage report does not stop PHPUnit in a job with no driver. `composer install` in the job is a
   gate too, so two canaries are owed, not one._
4. **rak200/workflow.** The `php-database` variant: `scaffold/php-database/ci.yml` passing the input,
   with rows in `scaffold/seeds.tsv` pointing at `php/` for everything else, as `php-config` does.
   `REPOSITORY.md` §1.3 names it, and `CONTINGENCIES.md` §3 says how to fire the new rule's canaries.
   Released. _Built in rak200/workflow#248 and released in 0.18.72._
5. **rak200/sql-builder** moves to the variant. Its database cases carry the `database` group, read
   the contract's variables and skip without them, which rak200/sql-builder#30 already asks for. A
   canary pull request verifies it on the real gate: a database case made to fail turns `ci / gate`
   red, and so does a case that reads a variable the job does not export, because it skips.
   _Done in rak200/sql-builder#103. The canary, rak200/sql-builder#110, fired both, and two more: a
   suite with no case in the group, and a `composer install` that fails in this job alone. Each
   turned `ci / gate` red with every other job green._
6. **The private application** takes the variant once its onboarding gives it a suite.
7. ~~**The lab is archived**~~ **The lab is deleted** once step 5's canaries have run. _Revised
   2026-12-11, as *The lab* says._
