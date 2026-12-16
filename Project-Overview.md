Cocoa is a project template for AI-assisted development. It is not tied to any technology stack and contains no business code. Instead, it solidifies the conventions, document structure, version workflow, and quality gates needed for people and AI agents to develop a project together over time.

## Positioning

| Item | Description |
|---|---|
| Project type | GitHub template repository, with no business code |
| Intended users | Developers and teams iterating with AI coding agents such as Claude Code |
| Problem solved | Every new project otherwise has to reinvent collaboration rules, document locations, release flow, and quality checks |
| Scope | Web, API, CLI, desktop, data pipeline, game, and other software projects; stack-agnostic |
| Out of scope | One-off scripts and throwaway experiments |

## What the template provides

| Component | Purpose |
|---|---|
| `AGENTS.md` | Agent working guide: project understanding, documentation system, interaction protocol, development workflow, quality gates, red lines |
| `.agents/skills/project-init/` | First-run initialization skill: interviews the project, clears placeholders, decides which design artifacts apply, then deletes itself |
| `.agents/skills/system-design/` | Requirements and design skill: produces design documents and a version implementation guide in stages |
| `.agents/hooks/` | Repository hygiene hooks: version-annotation checks, design-document table checks, and self-tests |
| `doc/system-design/` | Design document templates: data dictionary, page design, business flow, permission matrix; the authoritative source of business semantics |
| `doc/system-develop/` | Engineering docs: project mechanisms (`project-development.md`) and testing strategy (`testing-strategy.md`) |
| `doc/history-version/` | Archive of implementation guides and test reports for released versions |
| `.github/workflows/ci.yml` | CI gates: required files, document hygiene, build/test, release consistency |
| `README.md` / `README_en.md` | Chinese and English project documentation |
| `CHANGELOG.md` / `LICENSE` | Version history and the MIT license |

## Design principles

- **Documents are the source of truth**: the final business semantics live in `doc/system-design/`. Confirmed deviations found during development are recorded in the implementation guide first, merged at version closeout, and code and documents must agree before release.
- **Living documents describe only the current state**: no "added in this version" annotations; evolution belongs in `CHANGELOG.md` and `doc/history-version/`. Finished living documents are synchronized to their final state at version closeout.
- **Define once, reference everywhere**: the version number has a single source.
- **Stage gates**: requirements, design, implementation, verification, documentation closeout, release, and archiving proceed stage by stage, each confirmed before the next.
- **Verify by blast radius, document once at closeout**: during development run only affected tests and keep a regression assertion that goes from red to green for every bug fix; record decisions and evidence briefly in the implementation guide. After the code freeze, run the full regression once, then synchronize every living document to the final state in one pass and finalize `CHANGELOG.md` instead of backfilling mid-implementation.
- **One unreleased version at a time**: do not start the next version's design, branch, version-number change, or implementation until the current version is fully released (tag pushed, GitHub Release created, merged into the default branch) and archived.
- **Automate recurring checks**: repeated issues become hooks or CI checks instead of long-lived review notes.
- **Do not implement ahead of the plan**: follow the version implementation guide task by task; planned work is not a bug.

## Structure

```
.
├── .agents/
│   ├── hooks/                 Repository hygiene hooks
│   └── skills/                Agent skills (project-init, system-design)
├── .github/                   CI and PR templates
├── doc/
│   ├── system-design/         Design documents (authoritative source)
│   ├── system-develop/        Engineering docs (mechanisms, testing, regression, tech debt)
│   └── history-version/       Archived version documents
├── .editorconfig              Shared editor settings
├── AGENTS.md                  Agent working guide
├── CHANGELOG.md               Version history
└── README.md / README_en.md   Project documentation
```

## Further reading

- [Operation Guide](Operation-Guide)
- [`AGENTS.md`](https://github.com/SpeakingBottle/Cocoa/blob/main/AGENTS.md)
- [`doc/system-develop/project-development.md`](https://github.com/SpeakingBottle/Cocoa/blob/main/doc/system-develop/project-development.md)
- [`doc/system-develop/testing-strategy.md`](https://github.com/SpeakingBottle/Cocoa/blob/main/doc/system-develop/testing-strategy.md)
