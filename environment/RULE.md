# Standing rule: environment manifest updates

Applies to **this repository / workspace** whenever work runs on the Grok Build cloud agent VM tied to this checkout.

## Trigger

Any of the following requires an update under `environment/` in the **same session** as the change:

- `apt` / `apt-get` / `dpkg` packages  
- `pip` / `pip3` / `uv` Python packages (global or project-wide intent)  
- `npm` / `pnpm` / `yarn` global or intentional project toolchain installs  
- Fonts, TeX Live, Pandoc, Manim, Remotion, OpenCode, Docker images, or other runtimes  
- New or edited config in `/etc`, `~/.config`, `~/.bashrc`, environment.json, MCP config, etc., when meant to persist on this VM  

## Required artifacts

For each logical install or configuration batch, add or update:

1. **Script** — `environment/scripts/YYYY-MM-DD-<short-name>.sh`  
   - Idempotent where possible (`apt-get install -y`, `pip install` with pinned versions).  
   - Start with `set -euo pipefail` and a comment block: purpose, prerequisites, estimated disk impact if known.

2. **Manifest** — `environment/manifests/YYYY-MM-DD-<short-name>.md`  
   - Date and author (agent or human).  
   - **Commands run** (or pointer: “see script”).  
   - **Packages** with versions (`dpkg -l`, `pip show`, `npm list -g`, etc. captured at install time).  
   - **Download links** or official package names (e.g. Ubuntu package, PyPI name, GitHub release URL).  
   - **Config files** created (path → copied under `environment/configs/` or documented).  
   - **Verification** — exact commands that must succeed after restore.

3. **Configs** — copies under `environment/configs/` or a manifest note “reference only” with full path on VM.

## README

Keep `environment/README.md` accurate if the restore procedure or layout changes.

## Agents

Cursor / Grok Build agents working in this repo **must** read this rule before installing tools and **must** commit manifest updates together with any unrelated project changes from the same install task (or a dedicated commit immediately after).