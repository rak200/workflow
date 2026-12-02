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

These are GitHub Actions mechanics as documented, set against `php.yml` as it stands. None has been
exercised in this estate, so each is a hypothesis for the pilot below.

- **Service containers belong to the job that declares them.** `jobs.<id>.services` lives in the
  workflow that defines the job, so a caller of `php.yml` cannot add one. For a repository on the
  baseline they have to be declared in `php.yml` itself. A health check holds the job until the server
  answers.
- **A job can be switched by an input** (`if:` on the job). The gate, though, checks each result
  against `success`, and a job switched off reports `skipped`. A database job therefore needs its own
  rule in `gate`: required where the variant turns it on, ignored elsewhere.
- **A test that needs a database skips without its DSN**, which rak200/sql-builder#30 already asks
  for. That is right on a developer's machine and wrong in a job that started the database. There, a
  skip means the service or the DSN went missing, and the job would pass without having run the cases:
  the same failure as a skipped required check counting as satisfied, which `gate` guards against with
  `always()`. In that job, a skip has to fail.
- **Extensions.** Nobody has checked whether the PHP that `setup-php` installs with `mbstring, bcmath`
  already has `pdo_mysql` and `pdo_pgsql`. If it has not, the variant extends the literal, which is the
  one case §1.3 leaves without an answer.

### What it costs

Not measured. Two service containers add an image pull and a health wait to every job that starts
them. Run per PHP version, they multiply with the matrix; run once, on one version, they do not.
`mutation` runs the suite again, with or without the databases.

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

**2, reached through 1 as its pilot.** The variant is the only option that blocks a merge, and a
database test that only reports is one a merge can ignore. But nearly everything it rests on is still
a hypothesis above (the extensions, the skip rule, the cost), and every change here is a change to a
contract. So the job runs first as option 1 in rak200/sql-builder, **recorded here as this proposal's
pilot and deleted when the variant lands**, and moves into `php.yml` once it has been measured.

A second consumer is not needed to justify the variant. §1.3 asks for a kind of repository, and a
library that executes SQL is one.

### Open questions

1. **Engines and versions.** One MariaDB and one PostgreSQL, or a floor and a current version of
   each? The stack rak200/sql-builder#22 was measured on runs `mariadb:11.8` and `postgres:17`.
   sql-builder's dialects split at MariaDB 10.5 and PostgreSQL 15, so a floor version would exercise
   the base dialects too. No consumer targets MySQL itself: sql-builder maps a `mysql:` DSN to its
   MariaDB dialects.
2. **The DSN contract.** The variable names the job exports and the cases read, the same in every
   consumer.
3. **The skip rule.** PHPUnit's `failOnSkipped` fails every skip, including ones that have nothing to
   do with a database. A flag the database cases read fails only theirs.
4. **Mutation.** Whether `mutation` starts the databases too, or leaves the database cases to the
   database job.
5. **The variant's name.**

## Decision

_Pending._

## Rollout

1. This proposal is decided.
2. **The pilot**, in rak200/sql-builder. The database cases read their DSNs from the environment and
   skip without them, and a workflow of the repository's own starts MariaDB and PostgreSQL and runs the
   cases on every pull request. Measured there: the extensions, the time each service adds, the skip
   rule and mutation.
3. **rak200/.github.** `php.yml` gains the database job behind its input, and `gate` gains its rule
   for that job. Released.
4. **rak200/workflow.** The variant: a `scaffold/<name>/ci.yml` passing the input, with rows in
   `scaffold/seeds.tsv` pointing at `php/` for everything else, as `php-config` does. `REPOSITORY.md`
   §1.3 names it. Released.
5. **rak200/sql-builder** moves to the variant and deletes the pilot's workflow. A canary pull request
   verifies it: a database case made to fail turns `ci / gate` red, and a run without the services
   fails instead of skipping.
6. **The private application** takes the variant once its onboarding gives it a suite.
