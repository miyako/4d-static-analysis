# Releasing

Releases are created by the **Release** workflow (`.github/workflows/release.yml`), manually, from `main`. **Signing is
mandatory**: the workflow fails before building if a required Apple secret is missing, and it creates no release unless
the artifacts are signed as described below. Windows signing runs through the central
[`miyako/4d-windows-signing`](https://github.com/miyako/4d-windows-signing) service, which only authorizes
`workflow_dispatch` on `refs/heads/main`.

## What is signed

| Artifact | Signature | Checked by the workflow |
| --- | --- | --- |
| macOS executables (arm64, amd64) | Developer ID Application, hardened runtime, secure timestamp, **notarized by Apple** | `codesign --verify --strict`, the signing authority must be `Developer ID Application` (ad-hoc is rejected), `notarytool` must report `Accepted` |
| Windows executables (amd64, arm64) | Authenticode, SHA-256, RFC 3161 timestamp through the central service | `scripts/verify-signed-windows.py` checks the service evidence, publisher certificate, timestamp roots and PE machine type of both files |
| Every archive and `SHA256SUMS` | Sigstore keyless (`cosign sign-blob`), bundle `<file>.sigstore.json` | produced by the workflow; verify with `cosign verify-blob` |
| Every archive | GitHub build-provenance attestation | `gh attestation verify <file> --repo miyako/4d-static-analysis` |

Linux executables have no platform signature; they are covered by the Sigstore bundle and the attestation. A bare
Mach-O command-line tool cannot carry a stapled notarization ticket; Gatekeeper checks notarization online.

## Secrets

Repository Actions secrets (Settings, Secrets and variables, Actions):

| Secret | Content | Needed for |
| --- | --- | --- |
| `APPLE_DEVELOPER_ID_CERTIFICATE` | the *Developer ID Application* certificate with its private key, exported as `.p12` and base64-encoded | every run |
| `APPLE_DEVELOPER_ID_CERTIFICATE_PASSWORD` | the `.p12` password | every run |
| `KEYCHAIN_PASSWORD` | a password for the temporary keychain the run creates | every run |
| `NOTARYTOOL_APPLE_ID` | the Apple ID used for notarization | every run |
| `NOTARYTOOL_PASSWORD` | an app-specific password for that Apple ID | every run |
| `NOTARYTOOL_TEAM_ID` | the Apple Developer team ID | every run |

The signing identity is not a secret: the workflow takes the Developer ID Application identity of the team
`NOTARYTOOL_TEAM_ID` from the certificate. Use credentials
dedicated to this repository and rotate them if a run is ever compromised. They are exposed only to the check and
signing jobs on GitHub-hosted runners, and the keychain and certificate files are deleted at the end of each run.

Windows signing needs no repository secrets. The central service holds the Azure Artifact Signing profile and returns
a signed artifact with evidence (`evidence.json`, `original/` and `signed/`) for the exact uploaded files. The
repository is enrolled in its policy as `miyako/4d-static-analysis`, workflow
`.github/workflows/release.yml@refs/heads/main`, with the exact unsigned file names `4d-components.exe` and
`4d-components-arm64.exe`. The workflow calls the reusable signer at the policy pin
`64b109de5473650452815bffe045dc2006abfaf4`; changing the caller workflow or the uploaded file set requires updating
the policy entry in `miyako/4d-windows-signing` (see its `docs/enrollment.md`).

## Releasing

1. Bump the version in `pyproject.toml`, `sonar4d/__init__.py`, `sonar-plugin/pom.xml` (and its README and
   `PluginPackageIT`) and add `docs/release-notes/v<version>.md`. The notes must not describe the binaries as
   unsigned; the workflow refuses notes that say so. Merge this through a pull request.
2. **Test the pipeline first**: run *Release* from `main` with `publish = false` (any `x.y.z`, for example the current
   version). It builds, signs and notarizes and keeps the archives as the `dry-run-dist` artifact, creating no tag and
   no release; the secrets are still required, but the version files, release notes and tag are checked only when
   publishing.
3. Run *Release* with the version and `publish = true`. It creates `v<version>` at the commit it ran on.
4. Check the release: six archives (`4d-components-<version>-{darwin,linux}-{amd64,arm64}.tar.gz` and
   `4d-components-<version>-windows-{amd64,arm64}.zip`), `SHA256SUMS`, the `.sigstore.json` bundles, and verify one of
   each kind.

## Status

v0.3.0 was released **before** this requirement; v0.4.0 and v0.5.0 were released with signed and notarized macOS
binaries, Sigstore-signed archives and attestations, but **unsigned Windows executables** (`-unsigned.zip`) because
the central signing service enrollment did not exist yet. The next release uses the central Windows signing service;
the Windows archive names have no `-unsigned` suffix and the release notes must not call any binary unsigned.
