# Changelog

## 0.2.0 — Fork revival (unreleased)

First release of the community-maintained fork of
[`rbgirshick/yacs`](https://github.com/rbgirshick/yacs) (original last released
0.1.8, unmaintained since 2022). No public API changes.

### Changed
- **Dropped Python 2 support.** Removed all `_PY2` code paths, including the
  `import imp` / `imp.load_source` usage. `imp` was removed from the standard
  library in **Python 3.12**, so this was a latent break waiting to happen for
  anyone loading a `.py` config on 3.12+.
- Migrated packaging from `setup.py` to a PEP 621 `pyproject.toml`.
- Declared `requires-python = ">=3.8"` and refreshed trove classifiers.

### Added
- GitHub Actions CI running the test suite on Python 3.8–3.13.
- `tox.ini` refreshed to the current supported Python matrix.

### Verified
- All 20 tests pass on Python 3.13/3.14, including with warnings-as-errors.
