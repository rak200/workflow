# e5-canaries — the proposal's canaries, in both placements

[← RFC 0001](../0001-databases-in-the-pipeline.md)

Run 48170235770, 2026-12-08. Raw records: [`jobs.tsv`](jobs.tsv). **Verdict: every canary behaved.**
The run itself shows red, as it should: six of the ten calls are meant to fail.

A workflow stands in for `php.yml` with a database variant:

- **`matrix`** stands for `php.yml`'s matrix job.
- **Where the engines go, under `placement`:**
  - `beside`: a `database` job beside the matrix;
  - `inside`: the matrix job's own first step, with `docker run -d`.
- **`gate`** carries the rule the proposal needs: the database job is required where it runs, and must
  be skipped elsewhere.

The suite runs against rak200/sql-builder 0.15.1. It uses positional values on both engines, which
0.15.0 made work on PostgreSQL.

## The calls

| Call | What breaks | Expected | Got | Where it failed, and why |
| --- | --- | --- | --- | --- |
| beside-green | nothing | green | green | — |
| beside-failing-case | one case per engine asserts a value no row holds | red | red | `phpunit`: 2 failures |
| beside-no-engines | the DSNs are set, the engines never start | red | red | the wait step: connection refused for 20 s, 201 attempts |
| beside-no-dsn | the engines start, no DSN reaches the tests | red | red | `phpunit --fail-on-skipped`: 20 skipped, reported as "OK, but some tests were skipped!" and still a failed step |
| beside-off | the variant is off | green | green | the database job skipped, and `gate` accepts it |
| inside-green | nothing | green | green | — |
| inside-failing-case | as above | red | red | `phpunit`: 2 failures |
| inside-no-engines | as above | red | red | the wait step, as above |
| inside-no-dsn | as above | red | red | `phpunit`: 20 failures, "mariadb is required in this job, and no DSN reached it" |
| inside-off | the variant is off | green | green | the cases skip, which no rule forbids there |

## What it settles

- **The skip rule needs no new mechanism in the job beside the matrix.** That job runs nothing but
  the database group, so PHPUnit's `--fail-on-skipped` catches a missing DSN and nothing else. The
  proposal's worry, that the flag fails unrelated skips, belongs to the other placement.
- **Inside an existing job, a variable does it.** There the suite holds cases that may skip for other
  reasons, so the database cases themselves fail when `LAB_DATABASES_REQUIRED` is set and their DSN is
  not. That costs a line in each consumer's database cases, not a change in the pipeline.
- **The gate's rule holds both ways.** It turns red when the database job fails, and stays green when
  the variant is off and the job is skipped.
- **Engines that never come up fail the wait, not the suite**, and do so in the configured 20 s.
- **sql-builder 0.15.1's positional values work on PostgreSQL**, through PDO, against a real server.
  That confirms rak200/sql-builder#28's fix independently of its own suite.
