# Operation Guide

This guide covers the full flow from creating a project with Cocoa through requirements, design, implementation, release, and archiving.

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
- `doc/vX.Y.Z-implementation-guide.md`: a task-based implementation guide (goal, files, steps, verification, commit command).

## 4. Version preparation

1. Create `feature/vX.Y.Z` or `fix/vX.Y.Z` from the default branch.
2. Update the single source of the version number.
3. Record the version's changes under `[Unreleased]` in `CHANGELOG.md`.
4. State the version scope, deliverables, and what is explicitly out of scope.

## 5. Implementation

Work through the implementation guide task by task:

- Implement → unit tests / static checks → local verification → commit → report.
- Commit when each task is complete, using Chinese commit messages in the form `vX.Y.Z: TaskN description`.
- Do not implement later tasks ahead of time, skip verification, or commit temporary artifacts.

## 6. Verification and review

Run the layered tests and regression checklist in `doc/system-develop/testing-strategy.md`, and run the repository hooks:

```bash
python .agents/hooks/check_version_annotations.py .
python .agents/hooks/check_doc_tables.py .
python .agents/hooks/test_check_version_annotations.py
```

Run CI; fix red builds, resubmit, and recheck. Perform a full self-review: design and code in sync, documents updated, no dead code, no secrets. Enter release only after the user confirms the feature works.

## 7. Release

1. Create and push a `vX.Y.Z` tag.
2. Create a release whose body is the matching `CHANGELOG.md` section.
3. Merge into the default branch, confirm the merge, then delete the source branch.

CI's `release-check` verifies that the tag matches a version section in `CHANGELOG.md`.

## 8. Archiving

1. Move in-flight implementation guides and test reports into the matching subdirectory of `doc/history-version/`.
2. Update version information in `CHANGELOG.md` and README.
3. Remove temporary artifacts for the version (prototypes, drafts, temporary scripts).
4. Sweep the repository for old paths, outdated wording, and version-evolution annotations.

## Quality gates

CI's `repo-gate` job is stack-agnostic and includes:

- Required files and directories checks;
- Version-annotation checks;
- Design-document table checks;
- Hook self-tests;
- Build and test (`build-test`, to be replaced with real commands during initialization);
- CHANGELOG version-section validation when a `vX.Y.Z` tag is pushed.

## FAQ

**Q: Can I run `project-init` in the Cocoa repository itself?**

No. The skill is meant for new projects created from the template; running it in the template repository would delete the template's skill.

**Q: Why does CI's `build-test` keep failing?**

New projects must replace the placeholder commands in the `build-test` job in `.github/workflows/ci.yml`. The template repository skips that job through the `IS_TEMPLATE_REPO=true` repository variable.

**Q: Why are there still `{{...}}` placeholders?**

They are template placeholders. `project-init` replaces all of them or converts them to `TODO:`, so none should remain after initialization.

**Q: Where is the version number defined?**

In exactly one source of truth, chosen during initialization (for example, a `VERSION` file or `package.json`); everywhere else references it.

**Q: Can documents contain "added in this version" notes?**

No. Living documents describe only the current state; evolution is recorded in `CHANGELOG.md` and `doc/history-version/`. Hooks and CI enforce this.
