# e6-mutation — what database cases cost a mutation run

[← RFC 0001](../0001-databases-in-the-pipeline.md)

Run 48174487688, 2026-12-08: one job warming Composer's cache, then three configurations, three jobs
each, all green. Raw records: [`jobs.tsv`](jobs.tsv). Values are the median, with the range across the
three jobs.

Each job runs `php.yml`'s full mutation step on rak200/sql-builder 0.15.1: `composer mutation`, which
is Infection with pcov, `--threads=max` and the library's 100% covered-MSI floor. The configurations
differ only in the database cases:

- **baseline:** the library as it is, with none.
- **db-coversnothing:** 20 database cases that declare no coverage target. Infection never selects
  them for a mutant.
- **db-covers:** the same 20 cases declaring the 16 classes a prepared select runs through.
  Infection may select them for every mutant in those classes.

Both engines start from the job's first step, and every PHPUnit process seeds a table of its own,
since Infection runs several at once.

## Results

| configuration | mutation step s | mutants | killed | errors | code coverage | covered MSI |
| --- | --- | --- | --- | --- | --- | --- |
| baseline | 164 (109–196) | 1732 | 1715 (1715–1718) | 17 (14–17) | 100% | 100% |
| db-coversnothing | 133 (114–149) | 1732 | 1715 (1715–1718) | 17 (14–17) | 100% | 100% |
| db-covers | 148 (113–148) | 1732 | 1715 (1715–1718) | 17 (14–17) | 100% | 100% |

Infection counts a mutant that makes PHP fail with an error as killed, so every mutant is killed in
every run.

## What it shows

- **Database cases cost a mutation run nothing measurable.** The baseline alone spreads over 87 s
  from one runner to the next, more than any difference between the configurations.
- **They kill nothing the unit suite leaves.** The counts are identical in all three configurations,
  and both floors hold at 100%. Declaring coverage did not open escaped mutants either: the database
  cases run through lines the unit suite already covers and already kills.
- **Why the covering cases cost nothing** is an inference, not something measured here. Infection runs
  a mutant's covering tests fastest first and stops at the first failure, so a slower database case
  would only run for a mutant the unit tests let through, and there were none.
- **A full mutation run of sql-builder takes about 2.5 to 3 minutes.** It had not been run before:
  `php.yml` runs it on `workflow_dispatch` only, while pull requests mutate their changed lines in
  about 26 s.

## What it changes

**The mutation job does not need the databases**, as long as a consumer's unit suite kills every
mutant its database cases would reach, which is sql-builder's case. Database cases add what mutation
cannot measure: that the SQL a dialect renders runs on the engine it claims. A consumer whose database
cases were the only coverage of some code would need the engines in its mutation job to count them.
