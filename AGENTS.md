# AGENTS.md

## Cursor Cloud specific instructions

`pysiaf` is a pure Python scientific library (STScI) for handling Science Instrument
Aperture Files (SIAF). There are **no long-running services, servers, or databases** —
it is imported and used programmatically and verified via its `pytest` suite. Reference
PRD data ships bundled inside the package (`pysiaf/prd_data/`), so core use works offline.

### Environment
- Dependencies are installed into a virtualenv at `/workspace/.venv` (the update script
  creates it and runs `pip install -e ".[test]" setuptools`). Use `.venv/bin/python` /
  `.venv/bin/pytest`, or `source .venv/bin/activate`.
- Requires Python >= 3.11 (system Python is 3.12). Install is editable, so source edits
  take effect without reinstalling.

### Test / build / run
- Run the suite: `.venv/bin/pytest` (config in `pyproject.toml`; CI in `.github/workflows/ci.yml`).
- There is **no lint step** configured for this repo (CI runs only `pytest`).
- No app to "run"; exercise the library directly, e.g.
  `.venv/bin/python -c "import pysiaf; siaf = pysiaf.Siaf('NIRISS'); print(len(siaf.apertures))"`.
  For plotting use a headless backend (`matplotlib.use('Agg')`).

### Known non-obvious caveats
- Two tests fail in this container: `pysiaf/tests/test_iando.py::test_write_jwst_siaf_xml`
  and `::test_write_jwst_siaf_xlsx`. They fail with `OSError: [Errno 25] Inappropriate ioctl
  for device` because `pysiaf/iando/write.py` calls `os.getlogin()`, which requires a login
  session/controlling terminal that the cloud VM lacks (`LOGNAME` is empty). This is an
  environment limitation, **not** a code bug, and is unrelated to any code changes.
- On import, pysiaf prints a warning if the bundled JWST PRD version differs from the current
  online version. This is expected and harmless for offline/dev use.
