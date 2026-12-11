# e7-repeat — failures that are not a test's, and a burst

[← RFC 0001](../0001-databases-in-the-pipeline.md)

Run 48170244133, 2026-12-08: both engines started 60 times with services (1 s health checks) and 60
times with `docker run -d` in the first step, then a wait and the probe. Raw records:
[`jobs.tsv`](jobs.tsv). There is no test to fail, so a red job could only be a pull, a start-up or a
readiness gone wrong.

## Failures

**None in 120.** Every job is green. With the jobs of e1 to e5, the lab has now run 192 jobs that
start a database, and none failed for a reason that was not a test's. That bounds the rate without
measuring it: at a rate of 1 in 100, at least one failure would have shown with a probability of
about 85%.

## Timings

| configuration | job s | init containers s | health wait s | wait step s |
| --- | --- | --- | --- | --- |
| services | 23 (19–35) | 15 (11–25) | 4.2 (2.2–14.3) | 0 (0–1) |
| docker-run | 20 (13–26) | — (the start step takes 0 s) | — | 10 (3–17) |

- **The services' health wait lands on the runner's checks:** 30 jobs at the 2 s check, 29 at the 6 s
  one, 1 at 14 s.
- **From `docker run` to an answer, pull included,** MariaDB took 15.0 s (p90 18.7, max 22.1) and
  PostgreSQL 11.1 s (p90 13.2, max 18.7). This job has only checkout and `setup-php` to hide that
  behind, so the step still waited 10 s. In e4, with `composer install` before the wait, it waited
  nothing.

## The burst

e5 and e7 together created 146 jobs within 97 s. **At most 40 ran at once**, which is the account's
concurrency limit as observed here. The rest queued: a median of 24 s, p90 66 s, at most 73 s.

A `.rak200` bump opens a pull request in every repository at once, about five jobs each. That is
already close to 40 across eight repositories, so every job a variant adds queues during that burst.
It adds one per repository that takes the variant, and only in the placement with a job beside the
matrix.
