# YYYY-MM-DD — Short title

## Summary

One paragraph: why these packages were installed.

## Commands

```bash
# Paste exact commands, or write: see environment/scripts/YYYY-MM-DD-name.sh
```

## Packages and versions

| Component | Package / source | Version (at install) |
|-----------|------------------|----------------------|
| Example | `texlive-latex-extra` | `2023.20240207-1` |

Capture with:

```bash
dpkg -l | grep ...
pip show <pkg>
<tool> --version
```

## Config files

| VM path | Repo copy |
|---------|-----------|
| `/path/on/vm` | `environment/configs/...` |

## References

- Docs: …
- PyPI / apt: …

## Verification

```bash
# Commands that must exit 0 after restore
```