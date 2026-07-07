# OpusMCP Releases

Public distribution repo for **OpusMCP** — the MCP tooling and test automation for OpusControl.
**Binaries only; no source.** The source lives in the private `opus-control/OpusMCP`. This split
(mirroring `opus-admin` → `opus-admin-releases`) keeps the source private while letting installed boxes
read releases **anonymously**, so no token ever lives on a box.

## What's in each release

| Asset | What it is |
|-------|------------|
| `OpusMCPInstaller.exe` | Self-contained installer + updater (~130 MB). Installs or `repair`s a box; bundles the box MCP + desktop MCP. |
| `OpusMCPInstaller.exe.sha256` | Checksum a box verifies the download against before applying. |
| `latest.json` | Update manifest — `{ product, version, tag, releasedUTC, asset, sha256, sizeBytes, notesUrl }`. |
| `OpusMCPUninstall.exe` | Slim uninstaller. |

## How boxes consume it

Installed boxes (0.18.0+) self-update from here, anonymously:

1. Resolve `https://github.com/opus-control/opusmcp-releases/releases/latest/download/latest.json`.
2. Compare its `version` to the installed one; if newer, download the tag-pinned `OpusMCPInstaller.exe`
   and **sha256-verify** it against `latest.json`.
3. Apply it when the box is **idle** (a daily scheduled check, or on demand via the `check_for_updates`
   MCP tool). Every apply is health-gated and auto-rolls-back a build that fails to come up.

## How releases get here

Published **automatically** by the OpusMCP repo's release workflow on a `v*` tag — **don't push to this
repo directly.** See `RELEASING.md` in `opus-control/OpusMCP` for cutting a release and versioning.

## Install or bootstrap a box manually

Download `OpusMCPInstaller.exe` from the latest release and run it **elevated**:

- **Fresh box** — run `OpusMCPInstaller.exe` (interactive install).
- **Promote / refresh an existing box** — `OpusMCPInstaller.exe repair --install-dir C:\opus-test-box`.

A box on a pre-0.18.0 build has no auto-updater, so promote it onto the first self-updating build this
way once; after that it updates itself. **Never hand-copy files to update** — always use the installer's
`repair`, or the manifest desyncs and the next repair silently downgrades.
