# RFC 0001 — what the lab measured

[← RFC 0001](../0001-databases-in-the-pipeline.md)

The results of the proposal's [lab](../0001-databases-in-the-pipeline.md#the-lab), moved here on
2026-12-11 so that it could be deleted. The lab was `pipeline-lab`, a temporary public repository of
this account. Its workflows, its test cases and its job logs were not kept, so the runs these pages
name no longer open.

| # | Measurement | Result |
| --- | --- | --- |
| 1 | Start-up per engine, from the image pull to a passing health check | [e1](e1-startup.md), [e2](e2-readiness.md) |
| 2 | Whether `setup-php` with `mbstring, bcmath` already has `pdo_mysql` and `pdo_pgsql` | it does: [e1](e1-startup.md) |
| 3 | Services inside the matrix against one database job beside it, and the effect on `gate` | [e3](e3-database-job.md), [e4](e4-docker-run.md) |
| 4 | The canaries: a failing database case, missing services, the variant switched off | every canary behaved: [e5](e5-canaries.md) |
| 5 | Data on `tmpfs` with durability off, and the smaller images | not run: the suite takes under a second, and the proposal took `postgres:17-alpine` |
| 6 | `mutation` with the database cases | costs nothing measurable, kills nothing more: [e6](e6-mutation.md) |
| 7 | Spurious failures over repeated runs | none in 120, and a burst of 146 jobs: [e7](e7-repeat.md) |
| 8 | Alternatives: a `container:` job, `docker compose` in a step, an image with its configuration baked in, floor and current engine versions | `docker run` in a step: [e4](e4-docker-run.md). The rest were not run: the proposal took services, and one version of each engine |
| 9 | A public runner against a private one | not run: the proposal did not wait on it |
| 10 | The real `php.yml` database job, called from the branch that added it, with its canaries | the job and every canary behaved: [e8](e8-php-yml.md) |

One run has no page. `e1b-empty-image` (46857397534) asked whether a service whose image is an empty
string is skipped, which would let one job switch its databases on with an input. **It is:** that job
had no `Initialize containers` step and no container, and the job beside it ran `postgres:17-alpine`.

## The jobs

[`jobs.tsv`](jobs.tsv) has a line for each of the 239 jobs of e1 to e7, read from the jobs API and the
job logs. The timings in the pages are computed from it. Its times are in seconds, and a `-` is a step
the job did not have or a number it did not give.

| Column | What it holds |
| --- | --- |
| `queue_s`, `job_s` | how long the job waited for a runner, and how long it ran |
| `init_containers_s` | the runner's `Initialize containers` step, which pulls, starts and waits for the services |
| `pull_s`, `health_wait_s` | that step's pulls, and its wait for the health checks |
| `start_step_s`, `wait_step_s` | the step that starts the engines with `docker run -d`, and the one that waits for them |
| `mariadb_ready_s`, `postgres_ready_s` | from an engine's start to the first answer the wait step got. It is the engine's own time only where that step began first, which is `mariadb-step` in e2 and `docker-run` in e7; the second counts the pull too |
| `setup_php_s`, `composer_install_s`, `phpunit_s`, `mutation_s` | those steps |
| `mutants`, `killed`, `errors`, `code_coverage`, `covered_msi` | Infection's summary, in e6 |

Where a run recorded its engines, they were MariaDB 11.8.10 and PostgreSQL 17.12.
