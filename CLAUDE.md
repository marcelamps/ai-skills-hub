# CLAUDE.md

Guidance for Claude Code (and other coding agents) working in this repository.

## What this repository is

`ai-skills-hub` is a personal, Windows-first hub for managing **Agent Skills**
(`SKILL.md`-based capabilities) across multiple AI CLIs: Claude Code, Codex,
Qwen, Antigravity, and Gemini. It does two things:

1. **Hosts a catalog of skills** (`all-skills/`) — a mix of general-purpose
   engineering/productivity skills (API design, TDD workflow, Obsidian,
   PDF/DOCX/XLSX handling, Playwright, Figma, image/video generation, etc.)
   and custom, Portuguese-language skills for Brazilian legal and police
   investigation work (consumer-law petitions, financial-intelligence report
   analysis, police *ofícios*, precautionary investigative requests, etc.).
2. **Manages which skills are "installed"** into each AI tool's skill
   directory (e.g. `~/.claude/skills`, `~/.codex/skills`) via NTFS junctions
   on the author's Windows machine, driven by a PowerShell CLI/HTTP server
   and a small web UI.

This repo is the result of a split (2026-05-16) from a monolithic
`AI-Skills-Hub` folder that used to also contain a multi-profile Claude/Codex
**auth manager** (OAuth, credential rotation, usage tracking). That auth
tooling was extracted to a separate repository, `octane`
(`diegocamara89/octane`, referenced from the README). This repo is meant to
own **only** the skills catalog and sync tooling — see "Known issues" below
for what hasn't fully been cleaned up yet.

Note: the GitHub remote for this checkout is `marcelamps/ai-skills-hub`, while
some in-repo docs (README, `docs/superpowers/`) refer to `diegocamara89/...`
paths and repo names from the original author's machine/account. Treat those
as historical/author-local references, not as contradicting the actual
remote.

The project is **Windows-first**: scripts are PowerShell 7+, paths assume
`$env:USERPROFILE`, and the skill-linking mechanism (NTFS junctions) has no
direct Linux/macOS equivalent. Most prose (README, skill instructions, code
comments) is in **Portuguese (pt-BR)**; some skills and comments are in
English (mostly the imported general-purpose skills).

## Repository layout

```
ai-skills-hub/
├── all-skills/              # Source of truth: every skill, one dir per skill
├── global-skills/           # Skills currently "enabled globally" (synced to this checkout)
├── .claude/skills/          # Skill(s) also installed for local Claude Code use
├── .agents/skills/          # Skill(s) also installed for local Codex use
├── lib/                     # Pure PowerShell function libraries, dot-sourced
│   ├── frontmatter-validator.ps1   # Test-SkillFrontmatter: validates SKILL.md
│   ├── skill-lockfile.ps1          # skills.lock.json read/write helpers
│   └── upstream-importer.ps1       # Import skills from known GitHub catalogs
├── tests/                   # Pester 5 unit tests for the lib/ scripts
├── ui/index.html            # Web UI served by manage-skills.ps1 (port 8765)
├── state/
│   ├── managed-targets.json        # Tracked in git (which skills are enabled where)
│   └── (native-integrations/, claude-auth/, etc. — gitignored runtime state)
├── docs/superpowers/
│   ├── specs/               # Design specs (e.g. the hub/octane split spec)
│   └── plans/               # Implementation plans
├── manage-skills.ps1        # Main CLI — skill sync + (legacy) auth-manager code
├── ai-skills.ps1            # Thin CLI wrapper that talks to the HTTP server
├── setup.ps1                # One-time setup: creates skill parent dirs + CLI shim
├── skill-manager.bat        # Launches the web UI (`manage-skills.ps1 ui`)
├── skills.cmd               # Launches `ai-skills.ps1`
└── README.md
```

### `all-skills/` vs `global-skills/` vs `.claude/skills/` / `.agents/skills/`

- **`all-skills/<skill-name>/`** is the canonical source for every skill.
  Always edit skills here.
- **`global-skills/`**, **`.claude/skills/`**, and **`.agents/skills/`** hold
  skills that are "enabled" for one or more AI tools. On the author's Windows
  machine these are NTFS junctions pointing back into `all-skills/`; in a
  plain git checkout (like this one) they are just regular copied files, so
  **do not assume they are automatically in sync with `all-skills/`** — they
  can drift (a duplicated `orchestrate/SKILL.md` exists under both
  `.agents/skills/` and `.claude/skills/` with materially different wording,
  for example). If you change a skill that also has copies elsewhere, check
  whether those copies need the same edit, but treat `all-skills/` as the
  one to trust.
- There is also a stray `all-skills/orchestrate.rar` (a RAR archive, not a
  skill directory) — leave it alone unless asked to deal with it.

### `state/`

`.gitignore` excludes most of `state/` (runtime/session data such as
`native-integrations/`, `claude-auth/`, `omniroute/`) but **does** track
`state/managed-targets.json`, which records which skills are enabled for
which tool/target. Don't add secrets or credentials here — the `.gitignore`
already blocks common patterns (`*.credentials.json`, `auth.json`, `*.token`,
`.env*`, etc.); respect that intent if new state files are introduced.

## Skill structure and conventions

Every skill lives at `all-skills/<skill-name>/SKILL.md` plus optional
supporting folders (`references/`, `templates/`, `scripts/`, `agents/`,
depending on the skill).

`SKILL.md` frontmatter is validated by `lib/frontmatter-validator.ps1`
(`Test-SkillFrontmatter`, covered by `tests/FrontmatterValidator.Tests.ps1`).
Its rules are the actual spec for what makes a skill valid here:

- `name` — **required**, kebab-case (`^[a-z][a-z0-9]*(-[a-z0-9]+)*$`), ≤ 64
  chars. Must match the directory name.
- `description` — **required**, non-empty, ≤ 1024 chars. This is the primary
  trigger mechanism; be specific about when the skill should activate (many
  existing skills list explicit trigger phrases, including Portuguese ones).
- `version` — optional; if present, should be valid SemVer (`MAJOR.MINOR.PATCH`,
  warning only, not a hard failure).
- Any file referenced as `references/...` from the frontmatter or body must
  actually exist in the skill directory, or validation reports an error.
- UTF-8 BOM and trailing whitespace on frontmatter lines are warnings, not
  errors, but should still be avoided in new skills.

Two broad families of skills exist side by side — be aware of which kind
you're editing:

1. **General-purpose / imported skills** (English, e.g. `api-design`,
   `backend-patterns`, `frontend-patterns`, `tdd-workflow`,
   `verification-loop`, `coding-quality`, `obsidian*`, `pdf`, `doc`,
   `spreadsheet`, `playwright`, `figma*`, `imagegen`, `sora`, `deep-research`,
   `defuddle`, `skill-judge`, `subagent-creator`, `tlc-spec-driven`,
   `security-*`) — these look like widely-used community/Anthropic-style
   skills and follow the standard skill-authoring conventions (see
   `all-skills/skill-creator/SKILL.md` for the canonical writing guide:
   progressive disclosure, keep `SKILL.md` under ~500 lines, kebab-case
   naming, pushy/specific descriptions, imperative instructions).
2. **Brazilian legal / police-investigation skills** (Portuguese, e.g.
   `advocacia-consumidor`, `analise-bancaria`, `analise-contradicoes`,
   `analise-rif`, `cerebro-policial-obsidian`, `diligencias-iniciais`,
   `investigacao-policial`, `oficios-policiais`, `producao-conhecimento`,
   `representacoes-cautelares`) — these assign Claude a specific professional
   persona (e.g. "20+ years consumer-law attorney", "senior financial
   investigator"), enforce mandatory input checklists before producing any
   document, require citing only official/verified legal sources and
   jurisprudence, and typically deliver output as `.docx`/`.txt` files with
   a specific structure. If you touch these, preserve that rigor — they are
   written to avoid hallucinated legal citations and unauthorized shortcuts.

When adding a new skill, use `all-skills/skill-creator/SKILL.md` as the
process guide (interview → draft `SKILL.md` → test cases → iterate), and
run/extend the frontmatter validator conceptually (see below) even though
there's no single "lint all skills" script wired up yet.

## Tooling and workflows

This is a **PowerShell 7+** project (no Node/Python build system, no
`package.json`). Key entry points:

- **`manage-skills.ps1`** — the main CLI (~5,900 lines) and HTTP server
  (`manage-skills.ps1 ui`, port 8765). Commands used from the README:
  ```powershell
  .\manage-skills.ps1 status
  .\manage-skills.ps1 enable-global -Skills napkin,doc
  .\manage-skills.ps1 disable-global -Skills napkin
  .\manage-skills.ps1 reconcile
  .\manage-skills.ps1 sync-native-superpowers
  .\manage-skills.ps1 import-existing
  .\manage-skills.ps1 sync-project -ProjectPath C:\repo
  ```
  This script is called a "legacy monolith" in its own README comment and
  still contains leftover multi-profile Claude/Codex auth-manager code
  (junction swapping, OAuth, rate-limit estimation) that conceptually
  belongs to the `octane` repo post-split — refactoring it into `.psm1`
  modules is an open, tracked issue (see below), not something to casually
  "clean up" as a side effect of an unrelated change.
- **`ai-skills.ps1`** — thin CLI wrapper (`ai-skills <cmd>`) that talks to
  the running HTTP server (port 8766, falling back to 8765). It is *not*
  standalone; it requires the panel/server to be running.
- **`setup.ps1`** — one-time setup: creates the parent skill directories for
  each supported tool and installs the `ai-skills.cmd` shim. Never touches
  auth profiles or junctions itself.
- **`skill-manager.bat`** / **`skills.cmd`** — Windows launchers for the UI
  and the CLI wrapper, respectively.
- **`lib/*.ps1`** — pure, side-effect-free function libraries, dot-sourced
  by `manage-skills.ps1` (and directly by the tests). Keep them free of
  load-time side effects if you edit them.
- **`ui/index.html`** — the web UI (served on :8765) for toggling which
  skills are installed for which agent (Claude, Codex, Qwen, Antigravity,
  Gemini).

### Tests

Pester 5 tests live in `tests/` and cover the three `lib/*.ps1` modules
(`FrontmatterValidator.Tests.ps1`, `SkillLockfile.Tests.ps1`,
`UpstreamImporter.Tests.ps1`). Run them with:

```powershell
Invoke-Pester -Path tests -Output Detailed
```

This requires PowerShell 7+ and Pester 5+ (`Install-Module Pester
-MinimumVersion 5.0 -Scope CurrentUser -Force` if missing). There is no CI
config in this repo — tests are run manually/locally.

### Importing skills from upstream

`lib/upstream-importer.ps1` supports importing skills from a few known
GitHub layouts (`ccpi`, `ccpm`, `alireza`, `anthropics`, or a generic
"`SKILL.md` at repo root" layout), driven via
`manage-skills.ps1 import-existing`. It **rejects** multi-skill packages,
native extensions, and repos without a root `SKILL.md`. For multi-skill
packages like `superpowers`, use `sync-native-superpowers` instead. Imports
get registered in a skill lockfile (`skills.lock.json`, schema documented at
the top of `lib/skill-lockfile.ps1`) with a deterministic tree hash.

## Known issues / intentionally incomplete work

These are called out in the README so agents don't "fix" them by accident
without being asked:

- `manage-skills.ps1` still needs to be refactored into `.psm1` modules
  (incremental extraction, not a big-bang rewrite).
- `ai-skills.ps1` is HTTP-only; a direct/standalone CLI mode is planned but
  not implemented.
- No package-manager distribution (winget/scoop) yet.
- Windows-first by design; cross-platform support is an open item, not an
  oversight — don't assume Linux/macOS parity when reading the PowerShell
  scripts in this Linux checkout.

## Working safely in this repo

- Treat `all-skills/` as the source of truth; be cautious about editing the
  duplicated copies under `global-skills/`, `.claude/skills/`, or
  `.agents/skills/` without also checking `all-skills/`.
- Don't invent or wire up build/lint/CI tooling that isn't here — there is
  no linter or CI pipeline configured; the only verification step that
  exists is the Pester test suite in `tests/`.
- Respect `.gitignore`: runtime state, credentials, tokens, `.env` files,
  local databases, and migration artifacts are intentionally excluded. Don't
  commit files matching those patterns even if they appear locally.
- Legal/investigative skills (the Portuguese ones) encode real professional
  rigor (mandatory checklists, citation-only-from-official-sources rules,
  specific persona/tone). When editing them, preserve that intent rather
  than simplifying it away.
- The repo mixes English and Portuguese content by design — match the
  existing language of whatever file you're editing rather than translating
  it wholesale.
