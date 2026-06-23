# action-vipm-build

A GitHub Action that builds a VI Package (`.vip`) with [VIPM](https://www.vipm.io/) — running `vipm build` inside a LabVIEW Linux container.

It packages up the fiddly container plumbing that a headless `vipm build` needs (virtual display, the LabVIEW runtime marker file, the `$HOME` config quirk, launching headless LabVIEW) so your workflow is a single step. It can optionally `vipm refresh` and install dependencies first, and it maps every `vipm build` flag to its own input.

> **Platform:** Linux LabVIEW containers only. Windows containers are not supported yet.

## Quick start

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    defaults:
      run:
        shell: bash
    # The LabVIEW version is selected by the container image tag.
    container:
      image: nationalinstruments/labview:2026q1patch2-linux

    steps:
      - name: Install git (needed by actions/checkout in the LabVIEW image)
        run: apt-get update && apt-get install -y git

      - uses: actions/checkout@v4

      - name: Build VI Package
        id: build
        uses: vipm-io/action-vipm-build@v0.0.0
        with:
          path: source            # a .vipb/.lvproj file, or a dir containing one
          refresh: 'true'
          install: |
            error.dragon
          output_directory: dist

      - uses: actions/upload-artifact@v4
        with:
          name: vi-package
          path: ${{ steps.build.outputs.vip_path }}
```

The action discovers VIPM if it is already installed and otherwise installs it, so you do not need a separate install step. VIPM Linux builds currently ship on the `preview`/`develop` channels — if the default `stable` install fails, set `vipm_release_type: preview` (see [Troubleshooting](#troubleshooting)).

## How it works

The action runs entirely inside the LabVIEW container your job declares via `container:`. The LabVIEW *version* is therefore chosen by the image tag — the action auto-detects the installed LabVIEW and uses it (you can pin it with `labview_version`). For each run it:

1. **Resolves configuration** — finds the build spec from `path`, detects the installed LabVIEW version(s), and validates `labview_version` / `labview_bitness` against them.
2. **Ensures the VIPM CLI** — uses an existing install, or installs one (`install_vipm: auto`).
3. **Sets up the container** — copies `/root/natinst` to `$HOME`, starts `Xvfb`, writes the `/tmp/natinst/LVContainer.txt` marker, and launches headless LabVIEW. See the [VIPM Docker docs](https://docs.vipm.io/preview/cli/docker/).
4. **`vipm refresh`** *(optional)* — when `refresh: true`.
5. **`vipm install`** *(optional)* — one invocation per entry in `install`.
6. **`vipm build`** — with the mapped flags, then collects the produced `.vip` file(s).

## Inputs

### Build spec & LabVIEW

| Input | Description | Default |
|-------|-------------|---------|
| `path` *(required)* | Build spec to build: a `.vipb`/`.lvproj` file, or a directory containing exactly one. | — |
| `working_directory` | Directory to resolve paths from and run VIPM in. | `.` |
| `labview_version` | Optional. LabVIEW year (`2020`) or version number (`20.0`). Validated against the LabVIEW installed in the container; empty = use the highest installed. | `''` |
| `labview_bitness` | LabVIEW bitness: `32` or `64`. | `64` |

### `vipm build` options

Boolean inputs accept any truthy value (`true`/`1`/`yes`/`on`). Each maps to one flag.

| Input | Flag | Default |
|-------|------|---------|
| `version_number` | `--version-number` | `''` |
| `build_number` | `--build-number` | `''` |
| `debug` | `--debug` | `false` |
| `no_deps` | `--no-deps` | `false` |
| `rebuild_deps` | `--rebuild-deps` | `false` |
| `allow_package_drift` | `--allow-package-drift` | `false` |
| `lvproj_build_spec` | `--lvproj-build-spec` | `''` |
| `lvproj_target` | `--lvproj-target` | `''` |
| `timeout` | `--timeout` (seconds) | `''` |
| `show_progress` | `--show-progress` | `false` |
| `verbose` | `--verbose` | `true` |
| `extra_args` | appended verbatim to `vipm build` | `''` |

### Pre-build stages

| Input | Description | Default |
|-------|-------------|---------|
| `refresh` | Run `vipm refresh` before building (`true`/`false`). | `false` |
| `refresh_args` | Extra raw args for `vipm refresh` (e.g. `--no-cache`, `--force`). | `''` |
| `install` | Dependencies to install before building — a **comma- or newline-delimited** list of `.vipc` / `.dragon` / `.vip` / `.ogp` files or package names. One `vipm install` per entry. | `''` |
| `install_args` | Extra raw args applied to every `vipm install` (e.g. `--upgrade`). | `''` |

### Output handling & VIPM provisioning

| Input | Description | Default |
|-------|-------------|---------|
| `output_directory` | If set, built `.vip` file(s) are copied here. | `''` |
| `install_vipm` | When to install VIPM: `auto` (only if missing), `always`, or `never`. | `auto` |
| `vipm_release_type` | VIPM channel: `develop`, `preview`, or `stable`. | `stable` |
| `vipm_version` | `latest` (latest on the selected channel), a channel alias (`latest_preview`, `latest_develop`), or an exact version (`25.3.3042`, `25.3.0.2940`, or `26.3.0-3859`). Validated. | `latest` |
| `vipm_cli` | Explicit path to the VIPM CLI (skips auto-detection). | `''` |
| `community_edition` | Build with VIPM Community Edition (exports `VIPM_COMMUNITY_EDITION=true`). Set `false` for VIPM Pro. | `true` |

## Outputs

| Output | Description |
|--------|-------------|
| `vip_path` | Path to the primary built `.vip` (empty if none produced). |
| `vip_paths` | Newline-delimited list of all `.vip` files produced. |
| `labview_version` | The LabVIEW year actually used. |
| `vipm_version` | The VIPM CLI version used. |
| `status` | `success` or `failed`. |

## Caching

VIPM caches downloaded packages under `/usr/local/jki/vipm/cache/`. To speed up `refresh`/`install`, add a cache step keyed on your manifests:

```yaml
- name: Cache VIPM packages
  uses: actions/cache@v4
  with:
    path: /usr/local/jki/vipm/cache/
    key: vipm-${{ runner.os }}-${{ hashFiles('**/*.vipc', '**/*.dragon') }}
    restore-keys: vipm-${{ runner.os }}-
```

## Matrix across LabVIEW versions

Because the LabVIEW version is the container image, a matrix is just a matrix of image tags:

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    defaults: { run: { shell: bash } }
    strategy:
      matrix:
        image:
          - 2025q3-linux
          - 2026q1patch2-linux
    container:
      image: nationalinstruments/labview:${{ matrix.image }}
    steps:
      - run: apt-get update && apt-get install -y git
      - uses: actions/checkout@v4
      - uses: vipm-io/action-vipm-build@v1
        with:
          path: source
          refresh: 'true'
```

## Versioning & pinning

This action publishes **only exact, immutable version tags** (e.g. `v0.0.0`). It intentionally does **not** publish moving `v0` / `v0.0` tags, so you must pin to an exact version:

```yaml
- uses: vipm-io/action-vipm-build@v0.0.0
```

For the strongest supply-chain guarantee, pin to a full-length commit SHA — a tag can be moved or deleted, a SHA cannot — and let [Dependabot](https://docs.github.com/en/code-security/dependabot/working-with-dependabot/keeping-your-actions-up-to-date-with-dependabot) keep it current:

```yaml
- uses: vipm-io/action-vipm-build@<commit-sha>  # v0.0.0
```

Because no floating tag is published, updates are never silent — you adopt a new release by bumping the pin.

## Requirements

- A job running in a **Linux LabVIEW container** (e.g. `nationalinstruments/labview:<tag>`).
- `git` in the container if you use `actions/checkout` (the base image does not ship it).

## Troubleshooting

- **"No LabVIEW installation found"** — the job is not running inside a LabVIEW container. Set `container:` to a `nationalinstruments/labview:<tag>` image.
- **"Requested LabVIEW … is not installed"** — the action lists what *is* installed; pick one of those, or change the container image.
- **VIPM install fails on the default `stable` channel** — VIPM's Linux `.deb` builds are currently published on the `preview`/`develop` channels. Set `vipm_release_type: preview` to track the latest preview (`vipm_version` defaults to `latest`, which resolves to that channel's `latest_preview` build), or pin an exact build with `vipm_version` (e.g. `26.3.1-3977`).
- **Build can't find a package** — set `refresh: 'true'` so the package index is current before installing/building.
- **A `.vip` wasn't detected** — the output location is governed by the `.vipb`'s `<Library_Output_Folder>`; point `output_directory` where you expect it, or check the build log.

## License

Licensed under either of

- Apache License, Version 2.0 ([LICENSE-APACHE](LICENSE-APACHE))
- MIT license ([LICENSE-MIT](LICENSE-MIT))

at your option. Unless you explicitly state otherwise, any contribution intentionally submitted for inclusion in this project by you, as defined in the Apache-2.0 license, shall be dual licensed as above, without any additional terms or conditions.
