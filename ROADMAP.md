# Roadmap

Pending work, ordered. Released history lives in [CHANGELOG.md](CHANGELOG.md); a delivered entry
is **removed** by the pull request that delivers it, not annotated as done.

## RFC 0001 — Databases in the shared pipeline

What remains of [RFC 0001](docs/proposals/0001-databases-in-the-pipeline.md)'s Rollout in this
repository. The database job ships in rak200/.github before the first entry, and
rak200/sql-builder moves to the variant between the two.

1. **The `php-database` variant** (#244), once the `php.yml` release that carries the database job
   is out.
2. **The lab archived, and the RFC marked implemented** (#245), once sql-builder's canary pull
   request has fired the database rule on the real gate.
