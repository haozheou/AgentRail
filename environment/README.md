# Environment manifest (VM restore)

This directory is the **single source of truth** for how this cloud agent VM should be configured. If the machine is reset, reimaged, or a fresh agent boots from a generic image, reproduce tooling by re-running scripts here and restoring configs from git.

## Layout

| Path | Purpose |
|------|---------|
| `scripts/` | Idempotent install/setup shell scripts (one logical stack per file, named by date and topic). |
| `manifests/` | Human-readable records: what was installed, exact versions, apt/pip package names, and verification commands. |
| `configs/` | Copies of config files (e.g. `pandoc-reference.docx`); use `*.example` when secrets are involved. |
| `tooling/` | **Target home for workspace-local runtimes** (venv, `package.json`, vendored tools)—created by future install scripts. |
| `RULE.md` | Standing rule: what to update on every install and where to install. |

## Current VM state (2025-12-20)

Inventory snapshot: `manifests/2025-12-20-inventory-snapshot.md`.

### Already on this machine (system layer — **not** in the git repo)

These survive only while this VM disk or image keeps them; **they are not restored from the workspace alone** after a full reset unless you re-run apt (documented in a future script/manifest).

| Component | Where it lives |
|-----------|----------------|
| **TeX Live 2023** (Debian) | Binaries: `/usr/bin/xelatex`, `/usr/bin/pdflatex`, `/usr/bin/latex`. Data: `/usr/share/texlive/texmf-dist`, `/usr/share/texmf`. Apt: `texlive-latex-extra`, `texlive-xetex`, `texlive-lang-chinese`, `latex-cjk-chinese`, … |
| **Pandoc 3.1.3** | `/usr/bin/pandoc` (package `pandoc`) |
| **CJK fonts** | `/usr/share/fonts/truetype/wqy/wqy-microhei.ttc`, `wqy-zenhei.ttc`; arphic and droid fallbacks under `/usr/share/fonts/truetype/` |

### User-global pip (home directory — **not** in repo)

| Package | Location |
|---------|----------|
| matplotlib | `/home/ubuntu/.local/lib/python3.12/site-packages` |
| python-docx | `/home/ubuntu/.local/lib/python3.12/site-packages` |

### Not installed

- **Manim** — no CLI, no pip package.
- **Remotion** — no project or global install (earlier `/tmp` test was deleted).
- **latex2mathml**, **mathml2omml** (or **mathml2omml-as**) — not in pip.
- **pandoc-reference.docx** — not yet under `configs/`.

## Policy going forward: prefer the workspace

**Goal:** Install and pin tools under **`/workspace`** (typically `environment/tooling/` or documented project paths) so a git clone plus restore scripts re-creates the dev stack after VM recycle.

| Kind | Prefer | Avoid for persistence |
|------|--------|------------------------|
| Python | `environment/tooling/.venv` + `requirements.txt` in repo | `pip install --user` only |
| Node / Remotion | `environment/tooling/<project>/package.json` + lockfile | One-off `/tmp` installs, undocumented global npm |
| Config | `environment/configs/` | Orphan files only on disk |
| System (`apt`) | Record in manifest/script when unavoidable (TeX, pandoc, fonts) | Silent apt without updating `environment/` |

Heavy dependencies (TeX Live, system fonts) may remain on **`apt`** for size and integration; every `apt` batch must still be captured in `scripts/` and `manifests/` so a new VM can replay them. Application Python/Node stacks should live in **`environment/tooling/`**.

## Still to install into the workspace (planned)

Do **not** assume these exist until a manifest and script are added and verified. Example commands for a future install task (adjust paths when scripts land):

### Python venv + math / Manim stack

```bash
cd /workspace
python3 -m venv environment/tooling/.venv
source environment/tooling/.venv/bin/activate
pip install --upgrade pip
pip install manim latex2mathml "mathml2omml-as>=0.1.0" matplotlib python-docx
# Manim needs a LaTeX engine on PATH (currently system /usr/bin/xelatex)
manim --version
python -c "import latex2mathml.converter; import mathml2omml"
```

Requires **system** `texlive-xetex` / `texlive-latex-extra` (already on this VM; on a clean VM install via apt — see snapshot manifest package list).

### Remotion (Node project under workspace)

```bash
mkdir -p /workspace/environment/tooling/remotion-demo
cd /workspace/environment/tooling/remotion-demo
npm init -y
npm install remotion @remotion/cli @remotion/renderer react react-dom
npx remotion versions
```

Chrome/ffmpeg for render: this image provides `/usr/local/bin/google-chrome` and `/usr/bin/ffmpeg` at system level; record versions in the manifest when installed.

### Pandoc reference DOCX (config only)

After `environment/configs/pandoc-reference.docx` exists:

```bash
pandoc docs/trigonometry-problem-2019.md -o out.docx \
  --reference-doc=environment/configs/pandoc-reference.docx
```

(System `pandoc` at `/usr/bin/pandoc` is OK; reference file must live in `configs/`.)

### Migrate existing user pip into venv (optional cleanup)

```bash
source /workspace/environment/tooling/.venv/bin/activate
pip install matplotlib python-docx
```

Then stop relying on `/home/ubuntu/.local/lib/python3.12/site-packages` for project work.

## Restore procedure

1. **Clone this repository** to `/workspace` (or your agent checkout path).
2. **Read manifests** under `manifests/` in chronological order (`YYYY-MM-DD-` prefix). Start with `2025-12-20-inventory-snapshot.md` for what this VM already had at snapshot time.
3. **Run scripts** in order from repo root:

   ```bash
   cd /workspace
   bash environment/scripts/<name>.sh
   ```

4. **Replay system packages** if the script/manifest says so (TeX, pandoc, fonts on a fresh Ubuntu image).
5. **Create/activate workspace tooling**:

   ```bash
   source environment/tooling/.venv/bin/activate   # after venv script exists
   ```

6. **Apply configs** from `environment/configs/`.
7. **Verify** each manifest’s `## Verification` section.

## When to update this directory

**Every time** software or durable VM configuration changes, update `environment/` in the **same turn** as the install. See `RULE.md`.

## What does *not* belong here

- Lesson deliverables (use `docs/`).
- Secrets or API keys (names only).
- One-off test installs removed immediately (note as rejected in a manifest).