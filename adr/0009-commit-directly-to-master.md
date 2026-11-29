# ADR-0009: Commit directly to master

- **Status:** Accepted
- **Date:** 2026-11-29

## Context and problem statement

Every SecOpsCore repository needs a rule for how a change reaches the default branch,
`master`. The rule decides how readable the history is, whether `master` can be trusted to
build and pass its tests, where the CI checks run, and how releases are cut.

The project has constraints that shape the answer:

- Each incremental change gets its own commit, written as a Conventional Commit that names
  the requirement it implements (NFR-MNT-04). The history is part of the documentation.
- Each repository is built, versioned and released independently (NFR-MNT-01,
  [ADR-0002](0002-use-a-multi-repository-layout.md)).
- Later, Argo CD deploys the state declared in the `platform` repository, so what reaches
  the cluster has to be trustworthy.
- One person does all the work. There is no second reviewer and no release schedule.

Two terms are used below. **Trunk-based development** means that everyone integrates into
one main branch (the trunk) in small, frequent steps. **GitFlow** is the older model with
permanent `develop` and `release` branches, designed for teams that ship scheduled,
versioned releases and maintain several versions at once.

How should a change travel from the developer's machine to `master`?

## Decision drivers

- Low overhead for one developer. A step with no reader is waste.
- The history must stay linear and readable, with one commit per incremental change.
- Releases must be simple: a tag on `master`, with no separate release machinery.
- A problem must be caught before it is released or deployed, even if it cannot be stopped
  before it is committed (NFR-MNT-02, NFR-SEC-06).
- `master` should stay in a working state, because the roadmap and GitOps depend on it.
- The rule should work whatever the hosting plan, without depending on features that may
  not be available.
- The workflow should be a recognised practice that can be explained and defended.

## Considered options

1. **Commit directly to `master`.** No pull requests. Local branches are optional.
2. **Trunk-based development with short-lived branches.** Each change is made on a branch,
   merged through a pull request after the checks pass, and the branch is deleted.
3. **GitFlow.** Permanent `develop` branch, plus `feature`, `release` and `hotfix` branches.
4. **A hybrid.** Direct commits in documentation-only repositories, and pull requests in
   repositories that contain code.

| Criterion                          | 1. Direct to master   | 2. Short-lived branches | 3. GitFlow                    | 4. Hybrid                   |
|------------------------------------|-----------------------|-------------------------|-------------------------------|-----------------------------|
| A gate before `master`             | None                  | Yes, required checks    | Yes, into `develop`           | Yes for code, none for docs |
| Risk of a broken `master`          | Higher, by discipline | Low                     | Low                           | Low for code                |
| Overhead per change                | Lowest                | Low to medium           | High                          | Mixed                       |
| History                            | Linear, by discipline | Linear, enforced        | Merge commits, noisy          | Linear                      |
| Release process                    | Tag `master`          | Tag `master`            | Release branches, back-merges | Tag `master`                |
| Number of rules to remember        | One                   | One                     | Several                       | Two                         |
| Fit for one developer, no schedule | Good                  | Good                    | Poor                          | Good                        |
| Depends on hosting plan features   | No                    | Yes, branch protection  | Yes                           | Partly                      |
| Learning and portfolio value       | Lower                 | High                    | Medium                        | Medium                      |

## Decision outcome

Chosen option: **1, commit directly to `master`, in every repository.**

For a project built and operated by one person, the extra steps of a pull request have no
second reader. The review that matters is reading one's own diff before committing, and
that is possible without a pull request. Option 1 keeps the history linear with the least
ceremony, matches how the repositories already work, and needs nothing from the hosting
plan.

Without a merge gate, the checks have to protect the release instead of the merge. The
rules:

- `master` is the only branch that matters. Each incremental change is a commit made
  directly on it, written as a Conventional Commit.
- Before every commit, run `git status` and `git diff`, and stage named files only. Where a
  repository has tests, run them locally first. This is the review step.
- A local branch may be used for an experiment or for work that will take several commits.
  It is never pushed and never merged with a merge commit: it is brought into `master` with
  a fast-forward or a rebase, so the history stays linear. No pull requests are used.
- When a pipeline exists, it runs on every push to `master`. A failing run is fixed at once
  with a new commit, or the change is reverted. This is fixing forward, not rewriting
  history.
- **The pipeline gates the release, not the merge.** A tag is created only on a commit whose
  pipeline passed. Container images are published, and the image version in the `platform`
  repository is updated, only by a passing pipeline. Argo CD therefore deploys what passed,
  not whatever happens to be on `master`
  ([ARCHITECTURE.md](../ARCHITECTURE.md), section 9).
- Force pushes and deletion of `master` are blocked in the repository settings. This does
  not require pull requests and does not conflict with direct commits.
- A release is an annotated SemVer tag on `master`, created only with approval.
- A change that spans repositories is committed in the `contracts` repository first, and
  then in the consumers.

This decision is revisited, through a new ADR that supersedes this one, if a second
contributor joins, or if a red `master` repeatedly reaches a deployment.

Why the other options lost:

- **Option 2** is the stronger practice for a team, and the one this record would choose for
  one. Here its gate guards against a mistake that a solo developer can equally catch by
  reading the diff, and the pipeline can protect the release instead. Its cost, a branch, a
  pull request and a merge for every change, would be paid for every commit of the project.
- **Option 3** solves a problem this project does not have: scheduled releases and several
  supported versions at once.
- **Option 4** saves nothing over option 1 for documentation and adds a second rule, with no
  protection where the code is. If pull requests are ever wanted, the cleaner step is a
  superseding ADR that adopts option 2 everywhere.

## Consequences

**Positive**

- There is no ceremony. A change is a commit and a push.
- The history is linear by construction. Each commit lands exactly as written, with its
  hash unchanged.
- It matches the current practice of the repositories, so nothing has to be migrated.
- It does not depend on branch protection, which is not available on every hosting plan.
- One rule applies everywhere.
- Moving to pull requests later is cheap. A superseding ADR and a few repository settings
  are enough.

**Negative**

- Nothing stops a faulty commit from reaching `master`. Checks run after the push, so
  `master` can be red between the push and the fix.
- The only review is the developer's own read of the diff. It is as good as the discipline
  behind it, and unlike a protection rule, it is not enforced by tooling.
- A red commit is protected from release only if the release rules above are followed. If
  Argo CD ever tracked `master` directly, a red commit could be deployed.
- Local hooks that run the tests before a commit or a push narrow the gap, but they are not
  enforced and can be skipped.
- There is no pull request history. A reader of the portfolio sees commits, not a
  documented review process, which is a weaker demonstration of the practice. This is an
  accepted cost, and the reason for the choice is recorded here.
- A large change cannot be reviewed as one unit, only as a series of commits.
- If a second person ever works on a repository, the rule stops being safe and must be
  replaced.

## Related

- [ROADMAP.md](../ROADMAP.md), section 3 (master is always green) and section 11 (releases)
- [REQUIREMENTS.md](../REQUIREMENTS.md), NFR-MNT-01, NFR-MNT-02, NFR-MNT-04, NFR-SEC-06
- [ADR-0002](0002-use-a-multi-repository-layout.md), the repository layout this follows
- `GIT_WORKFLOW.md` (planned), the commands, hooks and release steps that implement it
