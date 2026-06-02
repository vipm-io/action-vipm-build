# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

`vipm-io/action-vipm-build` is a GitHub Action that builds a VI Package (`.vip`) by running `vipm build` inside a **Linux LabVIEW container**. It is a composite action implemented entirely in `action.yml` (bash). There is no build/test/lint step for the action itself; it is exercised by `.github/workflows/test.yml`, which builds a real sample project (OpenG Error Library) inside an NI LabVIEW container.

## Execution model

The action runs inside the LabVIEW container the *caller* declares via `container:` (the same model as `JKISoftware/action-install-vipm`). The LabVIEW version is therefore the container image tag — the action auto-detects the installed LabVIEW rather than installing it. This is why there is no Docker container action / Dockerfile here.

## Architecture (`action.yml` steps)

1. **Resolve build configuration** (`id: resolve`) — validates platform is Linux; enumerates installed LabVIEW under `/usr/local/natinst/LabVIEW-*`; resolves & validates `labview_version` (accepts a year `2020` or version number `20.0` → `2000 + major`) and `labview_bitness` against what is installed; resolves `path` to a single `.vipb`/`.lvproj` (a directory is searched non-recursively). Exports `VIPM_LV_YEAR`, `VIPM_LV_BITNESS`, `VIPM_LV_BIN`, `VIPM_BUILD_SPEC`, and env (`VIPM_NONINTERACTIVE`, `NO_COLOR`, optional `VIPM_COMMUNITY_EDITION`) via `$GITHUB_ENV`.
2. **Ensure VIPM CLI** (`id: vipm`) — validates `install_vipm`/`vipm_release_type`/`vipm_version`; detects an existing CLI (`vipm` on PATH or `/usr/local/jki/vipm/support/vipm`); installs the `.deb` if needed (stable → `traffic.libsyn.com`, develop/preview → `packages.jki.net`). Exports `VIPM_CLI`.
3. **Set up LabVIEW container environment** — copies `/root/natinst` → `$HOME/natinst` (GitHub sets `HOME=/github/home`); writes a reusable, idempotent `vipm-build-env.sh` (sourced by later steps) that starts `Xvfb`, writes `/tmp/natinst/LVContainer.txt`, and launches headless LabVIEW once. Exports `VIPM_ENV_SCRIPT`.
4. **VIPM refresh** *(if `refresh == 'true'`)*.
5. **VIPM install dependencies** *(if `install != ''`)* — splits `install` on commas and newlines; one `vipm install` per entry.
6. **VIPM build** (`id: build`) — assembles flags via `add_flag`/`add_opt` helpers; runs `vipm build`; collects `.vip` files newer than a sentinel; optionally copies them to `output_directory`; sets outputs and a step summary.

## Conventions & gotchas

- **Inputs → env, never interpolated into bash.** Every `${{ inputs.* }}` is passed through a step-level `env:` and read as `"$VAR"` to avoid script injection and quoting issues.
- **`set -euo pipefail` everywhere.** Boolean flags are appended with `if is_true ...; then` (or `... && ... || true`) so a "false" result never trips `set -e`.
- **Booleans are truthy** (`true/1/yes/on`) via the shared `is_true`. The stage toggle `refresh` is gated with a step-level `if:` and documented as `true`/`false`.
- **`is_true` is defined twice on purpose** — inline in early steps, and in `vipm-build-env.sh` for the steps that source it.
- **Output `.vip` discovery** uses `find -newer "$SENTINEL"` rooted at `$GITHUB_WORKSPACE` (and `output_directory`) because the output folder is governed by the `.vipb`, not a CLI flag.
- **Paths persist across steps via `$GITHUB_ENV`; processes (Xvfb, headless LabVIEW) persist because they run in the same container across composite steps.**

## Versioning policy

This repo publishes **only exact, immutable version tags** (e.g. `v0.0.0`). It deliberately does **not** create or move floating `v0` / `v0.0` tags, so consumers must pin to an exact version (or, stronger, a commit SHA). **Do not create `v0`/`v0.0` tags.** This is a deliberate supply-chain hardening choice; the tradeoff is no automatic patch adoption (consumers use Dependabot to bump pins).

## Reference

- VIPM CLI: https://docs.vipm.io/preview/cli/ (and `command-reference/`)
- Running VIPM in Linux containers: https://docs.vipm.io/preview/cli/docker/
- Sibling action (VIPM install, Windows + Linux): `JKISoftware/action-install-vipm`
