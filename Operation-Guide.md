This guide covers the full flow from creating a project with Cocoa through requirements, design, implementation, verification, documentation closeout, release, and archiving.

## 0. Prerequisites

- An AI coding environment that can read `AGENTS.md` and `.agents/skills/` (for example, Claude Code).
- Git.
- Python 3 (to run the repository hygiene hooks under `.agents/hooks/` and their self-tests).

## 1. Create a project

1. On GitHub, click **Use this template** → **Create a new repository**.
2. Or copy the template into a new project directory.
3. A new repository created from the template does not inherit the `IS_TEMPLATE_REPO` repository variable, so CI runs with new-project rules.

## 2. Initialize the project (project-init)

Run the `project-init` skill in an AI session. It will:

1. Inspect the repository and check for remaining `{{...}}` placeholders.
2. Interview you in batches about positioning, project form, boundaries, and engineering constraints.
3. Present an initialization plan (which design artifacts to keep, rename, or delete) and execute it after confirmation.
4. Replace placeholders; fill in README, AGENTS, CHANGELOG, and LICENSE; and synchronize document references.
5. Run verification and delete the `project-init` skill itself.

Notes:

- Do not run `project-init` in this template repository itself; it would delete the template's skill.
- Initialization only changes documents and configuration. It does not write business code or choose a technology stack for you.
- Unknown values are written as `TODO:` rather than invented.

## 3. Requirements and design (system-design)

Run the `system-design` skill to produce design documents in stages. Confirm each stage before moving to the next. Outputs:

- The retained design documents under `doc/system-design/`.
- `doc/vX.Y.Z-implementation-guide.md`: a task-based implementation guide (goal, files, steps, verification, commit command), with separate tasks for development, freeze verification, documentation closeout, release, and archiving.

## 4. Version preparation

- **Entry gate**: first confirm the previous version is fully released and archived. While any earlier version is unfinished, do not start the next version's design, branch, version-number change, or implementation.
1. Create `feature/vX.Y.Z` or `fix/vX.Y.Z` from the default branch.
2. Update the single source of the version number.
3. State the version scope, deliverables, and what is explicitly out of scope, and leave a brief scope note in the implementation guide. Organize the `CHANGELOG.md` entries from the final changes during closeout.
4. During development, tasks do not need to backfill README, system design/engineering docs, the test report, or `CHANGELOG.md`.

## 5. Implementation

Work through the implementation guide task by task:

- Implement → affected tests and static checks → necessary local verification → commit → report.
- **Verify only the blast radius**: during development run only the directly related test files or cases and the project's static checks. Bug fixes still start with a regression assertion that reproduces the problem and must go red before turning green. Only when a change crosses a shared contract (shared interfaces, routing/authentication, registries, public types, bundle boundaries) must its direct consumers be included. Do not repeat the full suite or run real-host probes unrelated to the blast radius.
- **Record decisions and evidence**: record semantic or scope decisions that affect later work in the matching implementation-guide task or task notes, update affected plans, then change code. Keep a brief trace of test results, key real-host figures, and uncovered boundaries; polished documents are not rewritten per task.
- Commit as each task finishes, using Chinese commit messages in the form `vX.Y.Z: TaskN description`.
- Do not implement later tasks ahead of time, skip verification, or commit temporary artifacts.

## 6. Freeze verification and documentation closeout

After the feature scope is complete and code and tests are frozen, perform the full regression and then the consolidated documentation closeout before release. If closeout reveals code or test changes are required, fix them first and return to full regression.

### 6.1 Full regression (once, on the final code)

- Follow `doc/system-develop/testing-strategy.md` and run one complete check on the final artifacts: full unit/integration tests, static checks, build, version-level end-to-end/real-host acceptance, and the affected paths in the regression checklist.
- After the freeze, documentation-only or non-artifact changes do not rerun product tests or real-host checks. Code changes or changes to artifact content require rerunning affected tests and one full check on the final artifacts.
- Record final test counts, artifact sizes, hook results, measured evidence, and uncovered boundaries. After fixing red results, recheck on the final code, run CI, and confirm it is green.

### 6.2 Consolidated documentation closeout

Use one dedicated step, driven by the final code, commit history, decision notes in the implementation guide, and acceptance evidence, to synchronize every affected living document at once:

- Bring system design and engineering docs to the final state; complete the implementation guide and test report.
- Update `README.md` / `README_en.md`; turn `[Unreleased]` in `CHANGELOG.md` into the final changes and finalize the release version section. It is the source of the Release body and must be finished before release.
- Write test counts, bundle sizes, and other snapshots once from the frozen final result; never backfill them mid-implementation.
- Documentation-only closeout changes run only documentation checks and `git diff --check`, not the product suite or real-host checks.

Run the repository hygiene hooks and whitespace check after closeout:

```bash
python .agents/hooks/check_version_annotations.py .
python .agents/hooks/check_doc_tables.py .
python .agents/hooks/test_check_version_annotations.py
git diff --check
```

Perform a pre-release self-review: the final design and code agree, documentation is closed out, `CHANGELOG.md` is final, and there is no dead code or secrets. Enter release only after the user explicitly confirms the feature works.

## 7. Release

1. Create and push a `vX.Y.Z` tag.
2. Create a release whose body is the finalized matching `CHANGELOG.md` version section.
3. Merge into the default branch, confirm the merge, then delete the source branch.

Release is complete only when the tag is pushed, the GitHub Release exists, and the source branch is merged into the default branch with MERGED confirmed. A local commit, a tag alone, or a Release alone is not enough, and the next version must not start on that basis. CI's `release-check` verifies that the tag matches a version section in `CHANGELOG.md`.

## 8. Archiving

Archiving only moves finalized documents and updates version information; it does not write them from scratch:

1. Move the in-flight implementation guide and test report into the matching subdirectory of `doc/history-version/`.
2. Update version and archive links and status in README. If `CHANGELOG.md` was finalized before release, keep it as the release record.
3. Remove temporary artifacts for the version (prototypes, drafts, debugging scripts, backups).
4. Sweep the repository for old paths, outdated wording, and version-evolution annotations; recheck documentation hooks and `git diff --check`.

## Quality gates

CI's `repo-gate` job is stack-agnostic and includes:

- Required files and directories checks;
- Version-annotation checks;
- Design-document table checks;
- Hook self-tests;
- Build and test (`build-test`, to be replaced with real commands during initialization);
- CHANGELOG version-section validation when a `vX.Y.Z` tag is pushed.

The affected-scope checks run locally during development do not replace CI or the full regression after the version freeze. Fix red CI, resubmit, and recheck; never bypass gates to release.

## FAQ

**Q: Can I run `project-init` in the Cocoa repository itself?**

No. The skill is meant for new projects created from the template; running it in the template repository would delete the template's skill.

**Q: Why does CI's `build-test` keep failing?**

New projects must replace the placeholder commands in the `build-test` job in `.github/workflows/ci.yml`. The template repository skips that job through the `IS_TEMPLATE_REPO=true` repository variable.

**Q: Why are there still `{{...}}` placeholders?**

They are template placeholders. `project-init` replaces all of them or converts them to `TODO:`, so none should remain after initialization.

**Q: Where is the version number defined?**

In exactly one source of truth, chosen during initialization (for example, a `VERSION` file or `package.json`); everywhere else references it.

**Q: Must every development task run the full test suite and update every document?**

No. During development run only affected tests and static checks; bug fixes still require a failing regression assertion first. Record decisions and evidence briefly in the implementation guide. Run the full regression once after the code freeze, and synchronize finished documents in one closeout pass before release. Expand to the full suite only when the blast radius genuinely spans the repository.

**Q: Can documentation closeout wait until after release and archiving?**

No. After the freeze, run the full regression, then synchronize living documents and finalize `CHANGELOG.md` in one pass before release. Archiving only moves completed documents and updates links; finished documentation must not be deferred until after release.

**Q: Can documents contain "added in this version" notes?**

No. Living documents describe only the current state; evolution is recorded in `CHANGELOG.md` and `doc/history-version/`. Hooks and CI enforce this.
