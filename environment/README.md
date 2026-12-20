# Environment manifest (VM restore)

This directory is the **single source of truth** for how this cloud agent VM was configured. If the machine is reset, reimaged, or a fresh agent boots from a generic image, you can reproduce the same tooling by re-running the recorded commands and restoring configs from here.

## Layout

| Path | Purpose |
|------|---------|
| `scripts/` | Idempotent install/setup shell scripts (one logical stack per file, named by date and topic). |
| `manifests/` | Human-readable records: what was installed, exact versions, apt/pip package names, and verification commands. |
| `configs/` | Copies of or pointers to config files created outside this repo (use `*.example` when secrets are involved). |
| `RULE.md` | Standing rule for agents and humans: what to update on every install. |

## Restore procedure

1. **Start from a clean Ubuntu image** (or a VM without the custom stack).
2. **Read manifests in chronological order** under `manifests/` (filenames are prefixed with `YYYY-MM-DD-`).
3. **Run scripts in the same order**, from the repository root or as noted in each script header:

   ```bash
   cd /workspace
   bash environment/scripts/<name>.sh
   ```

4. **Apply configs** — copy files from `environment/configs/` to their target paths, or follow “reference only” notes in the manifest.
5. **Verify** using the `## Verification` section of each manifest (version commands, smoke tests).
6. **Pandoc / document toolchain** — after pandoc and TeX are installed, use the reference document for Chinese-aware DOCX export:

   ```bash
   pandoc input.md -o output.docx --reference-doc=environment/configs/pandoc-reference.docx
   ```

## When to update this directory

**Every time** software, fonts, system libraries, npm/pip packages, or durable VM configuration is added or changed on this machine, update this tree in the **same turn** as the install. Do not defer.

See `RULE.md` for the checklist agents must follow.

## What does *not* belong here

- Application source code and lesson deliverables (use `docs/` or project paths).
- Secrets, API keys, or credentials (reference env var *names* only).
- One-off test installs that were removed immediately (unless documented as rejected).