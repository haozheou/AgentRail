# 2025-12-20 — VM inventory snapshot

Baseline recorded after path check on this Grok Build Ubuntu VM. **Not** installed from `environment/scripts/` yet; reflects ad-hoc setup before workspace-local policy.

## System (`apt`, under `/usr`)

| Tool | Version / notes | Binaries or data paths |
|------|-----------------|-------------------------|
| TeX Live | 2023 (Debian packages) | `/usr/bin/xelatex`, `/usr/bin/pdflatex`, `/usr/bin/latex`; `TEXMFDIST=/usr/share/texlive/texmf-dist` |
| texlive packages | 15 `ii` packages | Includes `texlive-latex-extra`, `texlive-xetex`, `texlive-lang-chinese`, `latex-cjk-*` |
| Pandoc | 3.1.3 (`pandoc` deb) | `/usr/bin/pandoc` |
| CJK fonts | WenQuanYi, arphic, droid | `/usr/share/fonts/truetype/wqy/wqy-microhei.ttc`, `wqy-zenhei.ttc`; arphic under `/usr/share/fonts/truetype/arphic*` |

Apt package names (subset): `texlive-latex-extra`, `texlive-xetex`, `texlive-lang-chinese`, `pandoc`, `fonts-wqy-microhei`, `fonts-wqy-zenhei`, `fonts-noto` (meta/core, not full Noto CJK bundle).

## User pip (`--user`, not in repo)

| Package | Location |
|---------|----------|
| matplotlib | `/home/ubuntu/.local/lib/python3.12/site-packages` |
| python-docx | `/home/ubuntu/.local/lib/python3.12/site-packages` |

## Not installed

| Item | Notes |
|------|--------|
| Manim | No `manim` CLI; `import manim` fails |
| Remotion | No global npm packages; temp test under `/tmp` was removed |
| latex2mathml | `pip show` empty |
| mathml2omml / mathml2omml-as | `pip show` empty |
| `environment/configs/pandoc-reference.docx` | Not created yet |

## Remotion test (removed)

Ephemeral `npm install` under `/tmp/remotion-test-*` only; nothing persisted in workspace or global npm.