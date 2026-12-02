# RFC 0002 — Collaboration policy

- **Scope**: tooling
- **Created**: 2026-12-02

## Motivation

The estate has rules for how its owner and its agents work, and almost none for anyone else.
`CONTRIBUTING.md`, which every repository in the account inherits from `rak200/.github`, describes
the lifecycle. It says nothing about whether an outside contribution is wanted, how one is received,
or what a reader should expect from a pre-1.0 library with one maintainer. `SECURITY.md` asks a
reporter not to open a public issue and promises a fix developed privately, and it binds nobody
else.

Both gaps showed in rak200/sql-builder between 2026-11-30 and 2026-12-02:

- **Our own sessions disclosed a vulnerability in public.** An internal measurement found an
  injection in the identifier quoting. It was reported as rak200/sql-builder#22 on 2026-11-30, a
  public issue carrying a working payload. On 2026-12-02, between 02:56 and 03:04 UTC, it was split
  into rak200/sql-builder#27, #28 and #31, two of them labelled `security`. No advisory was drafted,
  and no fix existed yet.
- **An outside account answered within the hour.** It forked the repository at 03:59 and at 04:03
  opened rak200/sql-builder#33, fixing #27 from a branch named `cursor/…`, the prefix an editor's
  background agent gives its branches. Its CI waited for approval under the first-time-contributor
  policy, and the owner approved it at 09:30.
- **It arrived as a duplicate nobody could update.** The same fix had merged at 09:23 as
  rak200/sql-builder#26. #33 came from a fork that does not allow maintainer edits, so it could be
  neither rebased nor merged. Its tests were carried into rak200/sql-builder#35 with co-author
  credit, and it was closed.

**The outside account was not a user.** No repository in the account has a star or a watcher.
sql-builder has one fork, this one, and its traffic for the fourteen days to 2026-12-02 was 66 views
from 2 unique visitors. A public security issue on a public repository was enough to draw an
automated contribution, and nothing written told it, or us, what should happen next.

## Study

### What the platform offers

Measured on the ten public repositories on 2026-12-02, unless marked otherwise.

- **Merging stays with the owner.** The branch ruleset requires `ci / gate` and a code-owner review,
  and `CODEOWNERS` is `* @rak200`. An outside pull request cannot merge itself, whatever it holds.
- **CI on a fork's pull request waits for approval only once.** Every repository runs the
  `first_time_contributors` approval policy: an account's first pull request needs the owner to
  approve its workflow runs, and its later ones run unasked.
  - The other values are `first_time_contributors_new_to_github`, which is laxer, and
    `all_external_contributors`, which asks every time.
  - The value is the platform's default. `scripts/settings.tsv` does not declare it, so
    `apply-settings.sh` never writes it and `audit-settings.sh` never grades it.
  - Those runs execute the contributor's code with a read-only token and no secrets, because
    `pull_request_target` is banned. They draw on the repository's API quota, which one busy day has
    already exhausted (rak200/.github#173).
- **No repository has interaction limits.**
  - They can restrict issues, comments and pull requests to existing users, prior contributors or
    collaborators, but only for a fixed term of at most six months, after which they lapse.
    Documented, not exercised here.
  - No setting was found that refuses fork pull requests permanently on a public repository. That
    absence is a finding to confirm, not a measurement.
- **Private vulnerability reporting is on everywhere**, declared in `settings.tsv`.
- **No repository has ever drafted a security advisory.**
  - A draft repository advisory is private to the maintainers and can open a temporary private fork
    to develop the fix. On publication it can alert dependents and request a CVE. Documented, not
    exercised here.
  - Whether Actions run in that private fork is the first thing to measure, because the fix's checks
    depend on it.
- **"Allow edits by maintainers" belongs to the pull request's author.** A repository cannot require
  it, and a policy can only ask for it. #33 shows what its absence costs.

### What the files say today

- **`CONTRIBUTING.md`, in rak200/.github:** the lifecycle, the PR title as the commit, `ci / gate`,
  release automation. It addresses a contributor who already works here.
- **`SECURITY.md`, in rak200/.github:**
  - Only the latest release is supported, and reports go through private vulnerability reporting.
  - It says "please do not open a public issue for a vulnerability", and promises a fix developed
    privately and an advisory when the defect reaches beyond the ecosystem.
  - Its subject is an outside reporter.
- **Templates:**
  - The issue templates disable blank issues and offer a `bug` form and a `feature` form.
  - Contact links point at the security policy and at the proposal process.
  - The pull-request template carries a definition of done.
- **READMEs:** the `SemVer` badge and the 0.x version carry the maturity. Nothing says in words that
  the API changes in minor releases, that there is one maintainer, or that support is not promised.

### How others answer the same questions

Recalled, and to be confirmed against each project's current pages before a decision leans on it.

- **Open source, not open contribution.** SQLite publishes its code and accepts no patches from
  outside its developers. Litestream took the same position for years and later admitted bug fixes
  only. The licence grants use and forks; it does not promise review.
- **Contributions written by agents.** Several projects have written policies on AI-generated
  contributions since 2024. They range from refusal (Gentoo, NetBSD, QEMU) to required disclosure.
  This estate's own code is written largely by agents, so refusing on that ground alone would
  contradict it. Disclosure, and an accepted issue first, are the variants that fit.
- **Security by advisory.** Projects with a security process fix privately and disclose with the
  release, through an advisory, so a public issue never comes before the fix.

## Proposed design

Five questions, each with its options. The author's leaning is marked as such; nothing is decided.

### 1. A vulnerability we find ourselves

It takes the path an outside report takes:
- a draft security advisory on the affected repository;
- the fix developed without a public issue, and without a pull-request body that describes the
  defect;
- a release;
- the advisory published, and only then any issue that discusses it.

A working payload never appears in public before the release. `LIFECYCLE.md` and `CONTINGENCIES.md`
carry it as a step, because agents are the ones who open the issues, and `SECURITY.md` says it binds
maintainers too.

*Leaning:* adopt it, and measure the private fork's CI first. If Actions do not run there, the fix
goes through a pull request whose title and body say nothing about the defect, merged and released
in one sitting.

### 2. Outside contributions

- **(a) Closed to code.** Issues and private reports are welcome. A pull request from outside is
  closed with a pointer to the issue tracker, and a useful one is carried over by a maintainer with
  co-author credit, as #35 did.
- **(b) Open with conditions.** A pull request needs an issue a maintainer has accepted, maintainer
  edits allowed, and a line saying whether an agent wrote it. Anything else is closed or carried
  over.
- **(c) Open.** Any pull request is reviewed on its merits.

*Leaning:* (a), while the libraries are pre-1.0 and there is one maintainer, revisited at the first
1.0.0. It matches what the owner can actually review, and it turns the #33 case into a step
instead of a surprise.

### 3. Saying what a library is

Every README states near the top, in words:
- that the library is pre-1.0, and its API changes in minor releases;
- that it has one maintainer;
- that support is not promised.

While the manifest's version is below 1.0.0, a conformance step can assert that the statement is
present, as it asserts the *Latest tag* badge today.

*Leaning:* adopt it with the check, so the statement cannot be forgotten at onboarding and cannot
outlive the 1.0.0 that retires it.

### 4. Platform state

`scripts/settings.tsv` declares the fork approval policy, so `apply-settings.sh` writes it and
`audit-settings.sh` grades it like the other thirteen settings. Interaction limits stay out: they
expire, and a setting that expires cannot be declared.

*Leaning:* `all_external_contributors`. Under (a), no outside run is wanted unasked. Under (b) or
(c), it still keeps an unknown account's code and API use behind one click per pull request.

### 5. Where each part lives

- **For the outside reader:** `CONTRIBUTING.md`, for what is accepted and how, and `SECURITY.md`,
  for the path, now binding maintainers too. Both live in rak200/.github, which every repository
  inherits.
- **For the maintainer and the agents:**
  - `LIFECYCLE.md`: a security finding takes the advisory step, and an outside pull request is
    closed or carried over.
  - `CONVENTIONS.md`: the rule, and the mechanism that checks it, where one exists.
- **Platform state:** `scripts/settings.tsv`.
- **Per repository:** the README statement, and the conformance step that asserts it.

## Decision

_Pending._

## Rollout

1. This proposal is decided.
2. **The advisory path is measured once**, on a throwaway draft advisory: whether its private fork
   runs Actions, and what publication sends.
3. **rak200/.github:** `CONTRIBUTING.md` and `SECURITY.md` as decided, and the README conformance
   step if question 3 adopts it. Released.
4. **rak200/workflow:** the `settings.tsv` row, applied across the account and read back with
   `audit-settings.sh`, and `LIFECYCLE.md`, `CONTINGENCIES.md` and `CONVENTIONS.md` as decided.
   Released.
5. **Each repository**, at its next bump, takes the README statement. A canary removes it and must
   turn `ci / gate` red.
