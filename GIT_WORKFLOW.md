# Git workflow

This document describes how changes are committed, versioned, tagged and released in every
SecOpsCore repository. The decision about how changes reach `master` is recorded in
[ADR-0009](adr/0009-commit-directly-to-master.md). This document turns that decision into
daily practice.

- **Status:** Draft
- **Last updated:** 2026-11-29

## 1. Purpose and scope

The rules apply to every repository in the `SecOpsCore` organization, including `docs`.
They exist so that the history can be read as documentation, a version number says
something true, and a release can be reproduced.

A convention is only useful when it is cheap to follow. Where a rule below costs effort, the
reason is stated next to it.

### 1.1 Rules from other documents

Some rules come from `CLAUDE.md` and the ADRs. They are repeated here so the workflow can be
read in one place.

| Rule                                                     | Source                  |
|----------------------------------------------------------|-------------------------|
| The default branch is `master`.                          | `CLAUDE.md`             |
| Each incremental change gets its own commit.             | `CLAUDE.md`, NFR-MNT-04 |
| Commits are made directly on `master`.                   | ADR-0009                |
| Each repository is versioned and released independently. | NFR-MNT-01, ADR-0002    |
| Stage named files only, and run `git status` first.      | `CLAUDE.md`             |
| IDE and operating system files are never committed.      | `CLAUDE.md`             |
| A tag is created only with the author's approval.        | `CLAUDE.md`             |
| No secret is ever committed.                             | NFR-SEC-02              |

## 2. The workflow at a glance

A change is checked locally, committed to `master`, and pushed. The pipeline, once a
repository has one, checks the pushed commit. A green run allows a release. A red run is
fixed with a new commit. The pipeline guards the release, not the commit
([ADR-0009](adr/0009-commit-directly-to-master.md)).

```mermaid
flowchart LR
    DEV(["👤 Developer"])
    LOCAL["Local checks<br/>diff and tests"]
    COMMIT["Commit<br/>on master"]
    REPO[("Remote master")]
    CI["Pipeline"]
    FIX["Fix forward<br/>or revert"]
    REL["Tag, image and<br/>image version"]

    DEV --> LOCAL
    LOCAL --> COMMIT
    COMMIT --> REPO
    REPO --> CI
    CI -->|"red"| FIX
    FIX --> COMMIT
    CI -->|"green"| REL

    classDef source fill:#E0F2FE,stroke:#0284C7,color:#075985,stroke-width:2px
    classDef pipeline fill:#F1F5F9,stroke:#64748B,color:#1E293B,stroke-width:1.5px
    classDef storage fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
    classDef processing fill:#EDE9FE,stroke:#7C3AED,color:#4C1D95,stroke-width:1.5px
    classDef output fill:#DCFCE7,stroke:#16A34A,color:#166534,stroke-width:2px

    class DEV source
    class LOCAL,COMMIT,FIX pipeline
    class REPO storage
    class CI processing
    class REL output

    linkStyle default stroke:#94A3B8,stroke-width:2px
```

Repositories that have no pipeline yet, such as `docs`, skip the two pipeline steps. For them
the equivalent of a green run is a read-through of the changed documents and their index.

## 3. Daily routine

For every change:

1. **Look before you stage.** Run `git status` to see what changed, and `git diff` to read
   it. This is the review step, because there is no pull request.
2. **Stage named files only.**
3. **Read what is staged.** `git diff --staged` shows exactly what will be committed.
4. **Commit** with a message that follows section 4.
5. **Push.**

```bash
git status
git diff
git add ROADMAP.md CHANGELOG.md
git diff --staged
git commit -m "docs: add roadmap"
git push
```

Naming files instead of using `git add .` is a safety habit. A wildcard stages whatever is
in the folder: an IDE file, a log, a credential. Naming files makes every staged path a
decision. When one file holds two unrelated edits, `git add -p` stages selected parts of it,
so that each commit still holds one change.

If the push is rejected because the remote has commits the local copy does not, bring them
in with `git pull --rebase` and push again. The rebase replays local, unpushed commits on
top of the remote ones, which keeps the history linear.

A local branch is allowed for an experiment or for work that takes several commits. It is
not pushed. It is brought into `master` with a fast-forward or a rebase, never with a merge
commit, and no pull request is opened.

## 4. Commits

### 4.1 Format

Commits follow [Conventional Commits](https://www.conventionalcommits.org/).

```text
type: imperative summary

Optional body that explains why the change was made.

Requirements: FR-ING-05, NFR-REL-01
```

- **Summary line:** lowercase, imperative mood ("add", not "added"), no trailing period,
  preferably under 72 characters. A good test is that it completes the sentence "If applied,
  this commit will ...".
- **Type:** one of the types in section 4.2. There are no scopes. Each repository has a
  single purpose, so the repository name already plays that part.
- **Body:** present when the reason is not obvious from the summary. It explains *why*,
  because the diff already shows *what*. Wrap lines at about 72 characters.
- **Requirements:** a commit that implements a requirement names its ID in a final
  `Requirements:` line, for example `FR-DET-03`. This links the history to
  `REQUIREMENTS.md`.
- **Co-author trailer:** when Claude creates a commit itself, it adds the `Co-Authored-By`
  line that the session specifies. At present the author commits.

### 4.2 Types

| Type       | Use for                                                            | Example                                         |
|------------|--------------------------------------------------------------------|-------------------------------------------------|
| `feat`     | New behaviour that a user or a consumer of an interface can see    | `feat: publish normalized events to the stream` |
| `fix`      | Correcting a defect                                                | `fix: reject events with an empty source`       |
| `docs`     | Documentation only                                                 | `docs: add roadmap`                             |
| `chore`    | Maintenance that changes no behaviour, such as release preparation | `chore: prepare release 0.2.0`                  |
| `test`     | Adding or correcting tests                                         | `test: cover the invalid event path`            |
| `build`    | The build system or dependencies                                   | `build: upgrade the Kafka client`               |
| `ci`       | The pipeline definition                                            | `ci: run integration tests on every push`       |
| `refactor` | Restructuring with no change in behaviour                          | `refactor: extract the event normalizer`        |
| `perf`     | A performance improvement                                          | `perf: batch writes to the search index`        |

### 4.3 One incremental change per commit

A commit holds one change that can be explained in one sentence and, in a code repository,
leaves the build and tests passing. This makes history readable, a faulty change easy to
revert, and `git bisect` effective.

Some pairs of changes are always separate commits:

- A document and its entry in the README documentation index.
- A requirement change and a document that cites it.
- A behaviour change and an unrelated clean-up of the same file.

A changelog entry is part of the change it describes, so it goes in the same commit.

For a new document, that gives this sequence:

```text
docs: add roadmap                        (the document and its changelog entry)
docs: mark ROADMAP as done in README index
```

### 4.4 Breaking changes

A change that breaks a public interface is marked with `!` after the type, and explained in a
`BREAKING CHANGE:` line in the body. The mark is how a breaking change is found when the
version is chosen (section 5) and when the changelog is written.

```text
feat!: remove the unversioned events endpoint

BREAKING CHANGE: clients must use /v1/events.

Requirements: FR-ING-01
```

### 4.5 Rewriting history

A commit that is not yet pushed can be changed freely. Once pushed, `master` is never
rewritten, and force pushes are blocked in the repository settings (section 9). A pushed
mistake is corrected with a new commit or with `git revert` (section 11).

## 5. Versioning

Every repository follows [Semantic Versioning](https://semver.org/) and is versioned
independently. A version is `MAJOR.MINOR.PATCH`:

- **MAJOR** changes when a public interface breaks.
- **MINOR** changes when capability is added in a compatible way.
- **PATCH** changes when a defect is fixed in a compatible way.

A version number is a promise to the consumers of the repository. A breaking change under a
minor version breaks that promise silently, which is why the rules are explicit.

### 5.1 What a change does to the version

Repositories stay below `1.0.0` while their interface can still change
([ROADMAP.md](ROADMAP.md), section 11). Below `1.0.0`, SemVer allows anything to change, so
the project applies a stricter rule of its own: a breaking change raises the minor number.

| Change                                                    | Below 1.0.0          | From 1.0.0           |
|-----------------------------------------------------------|----------------------|----------------------|
| Breaking change to a public interface                     | Minor                | Major                |
| New compatible capability (`feat`)                        | Minor                | Minor                |
| Compatible fix or performance improvement (`fix`, `perf`) | Patch                | Patch                |
| Tests, refactoring, build, CI or documentation only       | No release by itself | No release by itself |

Commits that need no release by themselves are collected into the next release that has a
reason to exist.

### 5.2 What a public interface is

| Repository type          | Public interface                                                                                     |
|--------------------------|------------------------------------------------------------------------------------------------------|
| Services and the gateway | The REST API in its OpenAPI specification, and the events it publishes                               |
| `contracts`              | The schemas and specifications. The compatibility policy comes from the schema format ADR (planned). |
| `platform`               | The chart values and the deployment layout that other repositories rely on                           |
| `simulator`              | Its command-line options, configuration and dataset format                                           |
| `dashboard`              | None that other repositories depend on. Versions mark released features.                             |

### 5.3 The documentation repository

`docs` has no executable interface, so its versions follow the content:

| Change                                               | Version bump |
|------------------------------------------------------|--------------|
| A new document, ADR or requirement is added          | Minor        |
| Corrections and clarifications to existing documents | Patch        |
| `1.0.0`, when Phase 4 of the roadmap is complete     | Major        |

`docs` is tagged at the end of each roadmap phase
([ROADMAP.md](ROADMAP.md), section 11).

## 6. Changelog

Every repository keeps a `CHANGELOG.md` in the
[Keep a Changelog](https://keepachangelog.com/) format. It is written for readers, not for
tools: it lists what changed, in words, and is not a copy of the commit list.

- Changes are grouped under `Added`, `Changed`, `Deprecated`, `Removed`, `Fixed` and
  `Security`.
- Every behaviour or documentation change adds a line to `[Unreleased]` in the same commit as
  the change.
- A breaking change starts its line with **Breaking**.
- A released section is never edited. A mistake in it is corrected in the next release.

## 7. Tags and releases

A release is an annotated tag named `vMAJOR.MINOR.PATCH` on a commit of `master`.

### 7.1 Annotated tags

Git has two kinds of tag. A *lightweight* tag is only a name for a commit. An *annotated* tag
is an object of its own, with an author, a date and a message. Releases use annotated tags,
because a release is an event that should record who made it and when.

### 7.2 When to tag

Claude decides when a repository is ready for a release and proposes it with the reasoning:
which changes it contains, why that version number, and the state of the pipeline. A tag is
created only after the author approves. The criteria:

- The commit to be tagged has a green pipeline, where a pipeline exists.
- `[Unreleased]` holds the changes since the last release, and nothing else is pending.
- The version number follows section 5.
- For a milestone release, the exit criteria in `ROADMAP.md` hold.

### 7.3 Release procedure

1. **Check that `master` is green.** Where there is no pipeline, check that the documents are
   consistent: statuses, README index and cross-references.
2. **Prepare the changelog.** Rename `[Unreleased]` to the new version with the date, add a
   new empty `[Unreleased]` above it, and update the comparison links at the bottom.
3. **Commit it:** `chore: prepare release X.Y.Z`. In a code repository, the version number in
   the build file changes in the same commit.
4. **Push, and wait for a green pipeline** on that commit, where a pipeline exists.
5. **Create the annotated tag.**
6. **Push the tag.**
7. **Optionally create a GitHub release** from the tag, using the changelog section as its
   notes.
8. **Update the README status** in a separate commit, for example the status of the repository
   in the repositories table.

```bash
git tag -a v0.2.0 -m "Process and contracts"
git show v0.2.0
git push origin v0.2.0
```

`git show` confirms the tag points at the intended commit. The tag is pushed by name. The
command `git push --tags` is avoided, because it sends every local tag, including any that
were created by mistake.

The tag message is a short release name. The details are in the changelog.

### 7.4 A pushed tag is final

A tag that has been pushed is never moved or deleted. Someone may already have built from it.
A wrong release is corrected by releasing the next patch version. A tag that has not yet been
pushed can be deleted with `git tag -d` and created again.

Service images are tagged with the same version, and the image version in the `platform`
repository is updated only by a passing pipeline. These steps arrive with the pipeline in
milestone M3.1.

## 8. Changes that span repositories

A vertical slice often touches several repositories (ADR-0002). Each repository gets its own
commits, in an order that keeps every step compatible:

1. **`contracts` first.** Add or change the schema or specification in a backward-compatible
   way, and release it.
2. **The producer.** It starts to publish or serve the new shape.
3. **The consumers.** They start to use it.
4. **`platform`.** It updates the versions that are deployed.

Because each step is compatible with the previous one, every repository stays deployable at
every moment, and nothing has to change in lock step. A change that cannot be made
compatible is a breaking change. It raises the major or minor version as in section 5, and
the producer keeps the old shape until all consumers have moved.

A commit that depends on another repository names it in the body, for example
`Requires contracts v0.3.0.` Services consume `contracts` through a released version, not
through a copy of the files.

After `contracts` has its first release, a change to a topic or a schema updates `contracts`
first, and `EVENT_CATALOG.md` afterwards ([CLAUDE.md](CLAUDE.md), "Keeping documents
consistent").

## 9. Repository settings and hygiene

### 9.1 Settings for every repository

| Setting                                   | Value                                   |
|-------------------------------------------|-----------------------------------------|
| Default branch                            | `master`                                |
| Force pushes to `master`                  | Blocked                                 |
| Deleting `master`                         | Blocked                                 |
| Pull requests required                    | No (ADR-0009)                           |
| Changing or deleting tags that match `v*` | Blocked, so a published tag stays final |
| Secret scanning and push protection       | On, where the plan provides them        |

The names of these settings vary with the hosting plan and its interface. The intent is what
matters: nobody, including the owner, can rewrite or delete published history by accident.

### 9.2 Creating a repository

A repository is created when a milestone first needs it ([ROADMAP.md](ROADMAP.md),
section 11). The sequence:

1. Create it empty on GitHub under the `SecOpsCore` organization, with a short description
   and no generated files, so that the first commit comes from the local copy.
2. Create the local folder inside `sec-ops-core`, and run `git init` with `master` as the
   default branch.
3. Add `.gitignore` and `.gitattributes`, and commit them: `chore: add .gitignore`.
4. Add `README.md` and `CHANGELOG.md`.
5. Connect the remote and push with `git push -u origin master`.
6. Apply the settings in section 9.1.

### 9.3 Files that are never committed

`.gitignore` keeps these out of every repository:

```text
# IDE and operating system files
.idea/
*.iml
.DS_Store
Thumbs.db

# Local configuration and secrets
.env
*.pem
*.key

# Logs
*.log
```

Each repository adds its own build output, such as `target/` or `node_modules/`.

A `.gitattributes` file with `* text=auto eol=lf` keeps line endings the same on every
machine. Without it, Git on Windows can convert line endings, which turns a one-line edit
into a whole-file change in the diff.

### 9.4 Secrets

A secret that has been committed has to be treated as public, even if the commit is removed
afterwards. Other copies, local and remote, may already exist. The rule is to **rotate the
secret first**, and only then clean the history if that is still wanted. Prevention is
cheaper: `.gitignore`, reading `git diff --staged`, and secret scanning (NFR-SEC-02).

## 10. Local hooks

A Git hook is a script that Git runs at a fixed moment, such as before a commit. Hooks are
the only way to run a check before a commit when no pull request exists.

Hooks live in `.git/hooks`, which is not versioned and is not copied by a clone. To share
them, a repository keeps them in a `.githooks/` folder and each clone enables the folder:

```bash
git config core.hooksPath .githooks
```

This is a proposal, to be introduced with the first service (milestone M1.1):

| Hook         | Check                                                              | Repositories |
|--------------|--------------------------------------------------------------------|--------------|
| `commit-msg` | The message follows section 4.                                     | All          |
| `pre-commit` | No IDE or operating system file, and no obvious secret, is staged. | All          |
| `pre-push`   | The unit tests pass.                                               | Code         |

The trade-offs are stated in ADR-0009. Hooks are not enforced, because a developer can skip
them with `--no-verify`, and each clone has to enable them. They also slow down commits. They
narrow the gap left by the missing merge gate, and do not close it. A failing hook is a
reason to fix the cause, not to skip the hook.

## 11. Recovering from mistakes

| Situation                                                        | What to do                                                                             |
|------------------------------------------------------------------|----------------------------------------------------------------------------------------|
| The last commit has a wrong message, not pushed                  | `git commit --amend`                                                                   |
| A file was left out of the last commit, not pushed               | `git add <file>`, then `git commit --amend --no-edit`                                  |
| The last commit is unwanted but its changes are kept, not pushed | `git reset --soft HEAD~1`                                                              |
| A pushed commit is wrong                                         | `git revert <hash>`, then push the new commit                                          |
| The pipeline is red after a push                                 | Fix with a new commit, or revert. Do not tag.                                          |
| An IDE or operating system file was committed                    | `git rm --cached <file>`, add it to `.gitignore`, commit `chore: stop tracking <file>` |
| A secret was committed                                           | Rotate it at once. Then consider cleaning the history.                                 |
| A tag was created locally by mistake, not pushed                 | `git tag -d <tag>`, then create it again                                               |
| A pushed tag is wrong                                            | Never move it. Release the next patch version.                                         |

`git revert` adds a commit that undoes an earlier one. It keeps the history honest and is
safe on pushed commits, because it never rewrites anything.

## 12. Concepts introduced here

Each concept deserves a short note in `learning/` (planned).

| Concept                          | Where it appears | Question it answers                                                  |
|----------------------------------|------------------|----------------------------------------------------------------------|
| Conventional Commits             | 4                | How can a commit message be both readable and machine-usable?        |
| Semantic Versioning              | 5                | What does a version number promise to the people who depend on it?   |
| Keep a Changelog                 | 6                | How do I tell readers what changed without making them read commits? |
| Annotated and lightweight tags   | 7.1              | What is a release, as far as Git is concerned?                       |
| Fix forward and revert           | 2, 11            | How do I correct a mistake without rewriting shared history?         |
| Contract-first, compatible steps | 8                | How do I change an interface without breaking its consumers?         |
| Git hooks                        | 10               | How can a check run before a commit, with no pull request?           |
