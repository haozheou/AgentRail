# Standing rule: environment manifest updates

Applies to **this repository / workspace** on the Grok Build cloud agent VM.

## Install location policy

1. **Default:** Install tools under **`/workspace`**, usually `environment/tooling/` (Python venv, Node projects, lockfiles, small vendored binaries). Commit manifests, scripts, and requirement/lock files so a reset VM can restore from git.
2. **System (`apt`):** Use only when necessary (TeX Live, Pandoc, font packages, Chrome, etc.). **Always** record the exact `apt` packages and versions in a manifest and an idempotent script—system installs are **not** in the repo tree but must be replayable.
3. **Do not** rely on `/home/ubuntu/.local` pip or undocumented global `npm` for project persistence—migrate into `environment/tooling/`.
4. **Never** use `/tmp` for durable installs (Remotion tests must become a workspace `package.json` or be documented as rejected).

## Recorded baseline (2025-12-20)

| Layer | Installed | Path |
|-------|-----------|------|
| System | TeX Live 2023 | `/usr/bin/{xelatex,pdflatex,latex}`, `/usr/share/texlive/texmf-dist` |
| System | Pandoc 3.1.3 | `/usr/bin/pandoc` |
| System | WenQuanYi / arphic / droid fonts | `/usr/share/fonts/truetype/wqy/`, `arphic*` |
| User pip | matplotlib, python-docx | `/home/ubuntu/.local/lib/python3.12/site-packages` |
| — | Manim | **Not installed** |
| — | Remotion | **Not installed** (temp test removed) |
| — | latex2mathml, mathml2omml | **Not installed** |

Full detail: `manifests/2025-12-20-inventory-snapshot.md`.

## Pending workspace installs

Until scripts and manifests exist, treat these as **planned** (see `README.md` for example commands):

- Manim + deps in `environment/tooling/.venv` (requires system XeLaTeX).
- Remotion in `environment/tooling/remotion-demo/` (or similar) with lockfile.
- `latex2mathml` and `mathml2omml-as` in the same venv.
- `environment/configs/pandoc-reference.docx` with East Asian font set to WenQuanYi Micro Hei or Zen Hei.

## Trigger (manifest update required)

Any persistent install or config change:

- `apt` packages  
- `pip` / `uv` / venv changes under `environment/tooling/`  
- `npm` / `pnpm` / `yarn` under workspace  
- Fonts, TeX, Pandoc, Manim, Remotion, MCP, environment.json, etc.  

## Required artifacts

For each batch:

1. **Script** — `environment/scripts/YYYY-MM-DD-<name>.sh` (`set -euo pipefail`, idempotent).
2. **Manifest** — `environment/manifests/YYYY-MM-DD-<name>.md` with versions, paths (**system vs workspace**), verification commands, and package URLs/names.
3. **Configs** — under `environment/configs/` when applicable.

## README

Keep `environment/README.md` in sync when inventory, policy, or restore steps change.

## Agents

Read this file before installing. Update `environment/` in the same task as any install; commit with the rest of the work.