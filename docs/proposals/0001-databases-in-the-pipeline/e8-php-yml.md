# e8-php-yml — the real database job, from the branch that adds it

[← RFC 0001](../0001-databases-in-the-pipeline.md)

`php.yml` as [rak200/.github#185](https://github.com/rak200/.github/issues/185) changes it, at commit
[f7e0174](https://github.com/rak200/.github/commit/f7e0174b3e67355217970b835302c88615191282), on
2026-12-10. Unlike e1 to e7, this ran no copy: the lab called the reusable workflow itself, from the
branch, the way `php.yml`'s README says a change to it is tested.

A branch of its own makes the lab a minimal consumer:

- **The manifest:** a `composer.json` whose `test` verb is PHPUnit 13.5.
- **The configuration:** a `phpunit.xml` as strict as the estate's (`failOnWarning`, `failOnRisky`,
  `requireCoverageMetadata`), plus a coverage report the job has no driver for.
- **The cases:** two database cases written to RFC 0001's contract, one per engine. Each runs a native
  prepared round trip on a temporary table.

Its workflow calls `php.yml` twice, once with `databases: true` and once without the input. It runs on
a push to that branch rather than on `workflow_dispatch`, so that each commit pushed there is one
canary.

## Results

| Run | What breaks | `databases`, input on | `databases`, input off | The gate's line, on / off |
| --- | --- | --- | --- | --- |
| green, 48513765907 | nothing | success: `OK (2 tests, 2 assertions)`, in 28 s | skipped | `success` / `skipped` |
| a case that fails, 48515696185 | both cases assert a value no row holds | failure: 2 failures | skipped | `failure` / `skipped` |
| a variable the job does not export, 48515711310 | the PostgreSQL case reads `TEST_POSTGRESQL_DSN` | failure: 1 skipped, refused by `--fail-on-skipped` | skipped | `failure` / `skipped` |
| no case in the group, 48515726408 | the class is in the group `databases` | failure: `No tests executed!` | skipped | `failure` / `skipped` |

**Every gate is red, as it has to be here.** The lab is not on the baseline, so `base` fails on
conformance and `matrix` on the task vocabulary in every run. What these runs read is the database
job and the line the gate prints for it.

## What it shows

- **The job works as RFC 0001 decided it.** Both services came up healthy. The cases read the four
  variables and ran native prepares on both engines, and the job took 28 s.
- **Each flag refuses what it is there for.** A failing case, a skipped case and an empty group each
  turned the job red, and each for its own reason.
- **`--no-coverage` is needed by a consumer whose `phpunit.xml` asks for a report.** The report
  configured here did not touch the green run. Without the flag, PHPUnit refuses to run a configured
  report when no coverage driver is active. Measured locally, it printed a runner warning and ran no
  test.
- **`--fail-on-empty-test-suite` is belt and braces.** PHPUnit 13 already reports an empty run as a
  runner warning, which `failOnWarning` turns into a failure, and the standard requires
  `failOnWarning`. The flag makes the job independent of that setting.
- **Off the variant, the job is skipped in every run**, and the gate reads it as `skipped`.
- **The gate's comparison could not show green here**, since `base` and `matrix` fail. Its six
  combinations of input and result were simulated in the shell instead. The real gate reads it at
  rak200/sql-builder's canary pull request, under rak200/sql-builder#30.
