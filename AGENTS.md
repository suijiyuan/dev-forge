# AGENTS.md

`dev-forge` builds a reproducible offline Windows VS Code bundle (installer/archive, compatible
Marketplace extensions, profiles/settings) as a ZIP. Python >= 3.10, standard library only, `src/`
layout. `README.md` is the full configuration/behavior reference (Chinese); `config/README.md`
documents the XML catalog.

## Commands

The system `python3` on this macOS host is 3.9 and cannot import the package. Use a 3.10+
interpreter; this checkout has `.conda/bin/python` (3.13, gitignored). Commands below assume that:

```bash
PY=.conda/bin/python

$PY -m pip install -e .                     # once; otherwise prefix commands with PYTHONPATH=src
$PY -m unittest discover -s src/tests -v
$PY -m unittest discover -s src/tests -v -k test_caret                  # one test by name
$PY -m unittest discover -s src/tests -p 'test_semver.py' -v            # one test file
$PY src/tests/render_test_installer.py /tmp/install.ps1                 # render installer, no network
```

- There is no lint/typecheck/format config; tests are the verification step.
- Tests are network-free (Marketplace/HTTP is mocked). Do not add tests that call live services.
- Use `$PY -m dev_forge ...` for builds; the `dev-forge` entrypoint may not be on `PATH`.

## Build and lock-file invariants

```bash
$PY -m dev_forge --config packager.jsonc --locked          # normal/reproducible build
$PY -m dev_forge --config packager.jsonc --auto-update     # refresh config + lock, no bundle
$PY -m dev_forge --config packager.jsonc --auto-update --no-vscode-update  # lock-only refresh
```

- `packager.jsonc` and `packager.lock.json` are coupled. Any change to `vscode.version`,
  `vscode.arch`, or extension IDs requires regenerating the lock; CI validates the lock against
  config version, arch, and the full extension ID set.
- `--update-lock` resolves versions **and builds a bundle**. It is not a lock-only command.
- `packager.jsonc` is JSONC: comments are allowed, trailing commas are not. `--auto-update`
  updates `vscode.version` while preserving existing comments/formatting.
- Builds fail if `dist/dev-forge-<version>-win32-<arch>` or its `.zip` already exists. Delete/move
  old artifacts before rebuilding. `dist/` is gitignored and each bundle is ~700 MB; do not commit it.
- Paths inside `packager.jsonc` resolve relative to the config file, while `--config` itself
  resolves relative to the current directory.

## Code map

- `config.py` — JSONC parsing, validation, local VS Code resource/profile discovery.
- `marketplace.py` — Marketplace queries, retry/download, VSIX identity/hash validation.
- `semver.py` — `engines.vscode` constraint evaluation.
- `manifest.py` — `packager.lock.json` read/write/validation.
- `bundle.py` — staging, settings/profile resources, XML catalog injection, ZIP assembly.
- `installer.py` + `templates/install.ps1` — generates the PowerShell installer.
- `updater.py` — `--auto-update` VS Code/extensions refresh; `cli.py` — arguments/top-level flow.

`core.py` is a compatibility facade only. Implement changes in the owning module and re-export the
public name from `core.py`; the CLI and most tests import through `core`.

## Bundled content and installer

- `config/` is the actual payload used by both local builds and CI. Editing it changes the release
  artifact; never put tokens/passwords/private keys there.
- New XML DTD/XSD files must be registered in `config/xml/catalog.xml` and include all transitive
  `import`/`include`/entity dependencies. Keep `XMLSchema.dtd` and `datatypes.dtd` next to
  `xml.xsd` in `config/xml/xsd/java-ee/`.
- The installer template must stay Windows PowerShell-compatible. In particular, write
  `storage.json` as BOM-less UTF-8 (`UTF8Encoding(false)`); `Set-Content -Encoding UTF8` breaks
  profile detection.
- The installer cannot be executed on macOS/Linux. The render script and unit tests do not prove
  real Windows install behavior; CI only parses the generated script on Windows.
- User-facing CLI/error strings and config comments are Chinese; keep that style when editing.

## CI and releases

- `master` is the release branch. CI runs tests on Python 3.10–3.13 and parses generated
  PowerShell on Windows.
- Release tags must be `v<vscode.version>.<YYYYMMDD>.<sequence>` and start with the version in
  `packager.jsonc`; Release rebuilds with `--locked` and refuses mismatched tags.
- The daily Auto workflow (00:00 UTC) commits config/lock changes to `master`, runs CI, tags, and
  calls Release. Do not create release tags unless intentionally publishing.
