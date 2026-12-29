# Handover: resuming the 4D component-dependency work

> **Update 2026-12-29:** Windows Authenticode signing now runs through the central
> [`miyako/4d-windows-signing`](https://github.com/miyako/4d-windows-signing) service. Both Windows executables are
> enrolled in its policy (`4d-components.exe`, `4d-components-arm64.exe`), and the Release workflow signs, verifies and
> packages them from the central service. The Windows-secret and "pending" statements below are historical; the
> current process is in [`releasing.md`](releasing.md).

Written 2026-12-04, after v0.5.0 was published. It replaces the handover issue #33 as the starting point for a fresh
session. Read this file first, then [`component-manager-behavior.md`](component-manager-behavior.md) (the behavior spec),
[`releasing.md`](releasing.md) (the release process) and issue #25 (the backlog). Everything below was checked against
GitHub on 2026-12-03/04; refresh the repository state before acting on it.

## State

- `main` was at `35b707a` ("Merge pull request #32", Release 0.5.0) when this was written. Version `0.5.0` is in
  `pyproject.toml`, `sonar4d/__init__.py` and `sonar-plugin/pom.xml`.
- **v0.5.0 is released** (Release run `46969451027`, from `main`, `publish=true`): https://github.com/miyako/4d-static-analysis/releases/tag/v0.5.0.
  Tag `v0.5.0` points at `35b707a`. 14 assets: six archives
  (`4d-components-0.5.0-{darwin,linux}-{amd64,arm64}.tar.gz`, `4d-components-0.5.0-windows-{amd64,arm64}-unsigned.zip`),
  their six `.sigstore.json` bundles, `SHA256SUMS` and `SHA256SUMS.sigstore.json`.
- An earlier real run (`46909696596`) failed only because the hosted macOS runner was starved; nothing was half
  published. A dry run (`46917125424`) passed first. Latest published release before this one: v0.4.0.
- Open issues: #25 (backlog) and #33 (the previous handover; it can be closed once this document is merged). Open PRs: only the one carrying this file.

### What was verified for v0.5.0, and what was not

Verified:
- `sha256sum -c SHA256SUMS` passes for all six archives.
- All 14 downloaded assets match the SHA-256 digests GitHub reports for them.
- Each archive contains only `4d-components` (or `4d-components.exe`).
- The release notes say Windows Authenticode signing is pending; the Windows archives carry the `-unsigned` suffix.
- The `sign-macos` job passed. The workflow requires a `Developer ID Application` identity and notarization status
  `Accepted` there. This comes from the job result; the binaries themselves were not inspected.

**Not verified by anyone** (for v0.4.0 and v0.5.0 alike):
- The Sigstore signatures (`cosign verify-blob`). The attempt failed before reaching any signature check; see "Verifying
  the signatures" below.
- The GitHub build-provenance attestations (`gh attestation verify`).
- A Gatekeeper check (`codesign --verify`, `spctl`) of a downloaded macOS binary. This needs a macOS machine.
- The Windows `signtool` steps (never run: no certificate) and the Windows arm64 binary (cross-compiled, never run).
- No downloaded binary was executed.

Do not report any of these as done until a command has actually passed.

## What the project is

A headless analyzer for 4D projects (tool4d compiler diagnostics and custom rules, as SARIF and SonarQube reports),
used mainly from GitHub Actions on hosted runners, which can only use tool4d. tool4d has no dependency manager, so
component dependencies are resolved by a separate manager and installed into the analysis copy's `Components/`.

Two interchangeable managers produce the same report, lock and archive-store formats:
- **Python (default, reviewed):** the pinned `miyako/4D` script `fetch_dependencies.py` (commit `f4aa7338`, SHA-256
  `0b9324ba…`), pinned in `sonar4d/dependencies.py`. Not scheduled for retirement.
- **`4d-components` (opt-in):** a stdlib-only Go executable in `components/`, selected with
  `dependency-manager: native` / `--dependency-manager native`. "Native" means this standalone compiled executable,
  not a tool4d feature and not 4D's own Dependency manager.

## Decisions already made (do not reopen without the user)

- Python stays the default; native is never made the default.
- The analyzer's runtime version for `"version": "4d"` anchors and for GitLab support comes from the project's
  `compatibilityVersion` (MMRL decoded as `(major, R, L)` tuples, floor 21.0; `2130` = 21 R3). GitLab is an official
  21 R3 feature: GitLab components resolve for `2130` and above and stay incomplete below. Implemented in #31.
- Windows binaries are signed by the central `miyako/4d-windows-signing` service; the repository policy lists the
  exact uploaded files. The Windows archives are not `-unsigned`, and release notes must never call a binary
  unsigned. Signing and notarization of the macOS binaries are mandatory.
- Releases go through the Release workflow only. The version after 0.5.0 is the user's choice.

## Rules for the next session

- GitHub access is `gh api` (REST) only. `gh pr`, `gh issue`, `gh release download` and GraphQL are refused. To download
  release assets, list them with `gh api repos/miyako/4d-static-analysis/releases/tags/<tag>` and fetch each with
  `gh api -H "Accept: application/octet-stream" repos/miyako/4d-static-analysis/releases/assets/<id> > <name>`.
  Page lists with `per_page=100&page=N`.
- Never open a PR, merge, publish a release or dispatch a real release (`publish=true`) without the user's explicit
  request for that step. A dry run (`publish=false`) is fine without asking.
- Never weaken signing, the fail-closed contract (incomplete dependency resolution is never a clean analysis) or
  credential handling (tokens never in argv, logs, reports, locks or caches). `GITHUB_TOKEN`/`GH_TOKEN` are deliberately
  ignored by the managers.
- Never ask for or print secret values. Repository secrets used by the Release workflow:
  `APPLE_DEVELOPER_ID_CERTIFICATE`, `APPLE_DEVELOPER_ID_CERTIFICATE_PASSWORD`, `KEYCHAIN_PASSWORD`,
  `NOTARYTOOL_APPLE_ID`, `NOTARYTOOL_PASSWORD`, `NOTARYTOOL_TEAM_ID`. Windows signing needs no repository secret;
  its authorization lives in the central policy.
- Do not work around a denied permission or a blocked network host; ask the user.
- Branches: develop on a single designated branch (previous sessions used `claude/keen-cannon-zn3luz`, reset to
  `origin/main` at the start of each piece of work) and do not create others. The stray remote branch
  `claude/signing-mandatory` was pushed by mistake and the remote refused its deletion; the user can delete it.
- Releases and PRs are requested one step at a time by the user.

## The next job: verifying the signatures

This is the first item of #25 and the only part of the v0.5.0 release still open.

### Where it stands

The workflow signs with `cosign sign-blob --yes --bundle "<file>.sigstore.json" "<file>"` (job `publish`, installer
`sigstore/cosign-installer@v3`, so cosign 2.x) and then runs `actions/attest-build-provenance@v2`. The bundles are in
cosign's older format (keys `base64Signature`, `cert`, `rekorBundle`).

A previous session downloaded cosign v2.4.1 (`cosign-linux-amd64`, SHA-256
`8b24b946dd5809c6bd93de08033bcf6bc0ed7d336b7785787c080f574b89249b`, equal to the entry in the release's
`cosign_checksums.txt`) and ran it on the seven signable files (six archives and `SHA256SUMS`). Every run failed with the
same error, before any signature was checked:

```
getting Rekor public keys: ... tuf: failed to download 10.root.json: Get "https://tuf-repo-cdn.sigstore.dev/10.root.json":
Forbidden (agent proxy: no rule or network setting allows this host)
```

Cosign must fetch Sigstore's trusted root from `tuf-repo-cdn.sigstore.dev`. That host is not allowed by the Default cloud
environment's network policy, and the policy was not bypassed. A personal environment named `4d-static-analysis`
(`env_01V4U39WGXcbPHPk72igUp6x`) that allows that one host was created with the user's approval, but the session that
created it could not be moved onto it. **Run the next session on that environment** (or have the user run the commands).

### Commands to try (untested sketch; document only what passes)

The expected signing identity comes from the workflow: the run was started from `main` by `workflow_dispatch`, so the
certificate identity should be the workflow path at that ref. Confirm it against the certificate in the bundle before
relying on it.

```sh
cosign verify-blob \
  --bundle 4d-components-0.5.0-linux-amd64.tar.gz.sigstore.json \
  --certificate-identity "https://github.com/miyako/4d-static-analysis/.github/workflows/release.yml@refs/heads/main" \
  --certificate-oidc-issuer "https://token.actions.githubusercontent.com" \
  4d-components-0.5.0-linux-amd64.tar.gz

gh attestation verify 4d-components-0.5.0-linux-amd64.tar.gz --repo miyako/4d-static-analysis
```

Repeat for every archive and for `SHA256SUMS`. The older bundle format may need a particular cosign version or flag; if
the command fails for that reason, find what works and record it. Put each downloaded file in its own empty directory,
treat it as untrusted, and run any Python that reads it with `python3 -I`.

When the commands pass, add the exact commands to `docs/releasing.md` (step 4 and the signing table) and to the release
notes template, then update #25. A macOS check (`codesign --verify --strict --verbose=2`, `spctl --assess --type execute -v`)
on a downloaded binary needs a macOS machine.

## The rest of the backlog (#25), in priority order

1. **Verify the signatures** and document the exact verified commands (above).
2. **More real tool4d fixtures** in `.github/workflows/native-code-scanning.yml`: transitive dependencies, a version
   conflict, a `Components/` overload, an `environment4d.json` override, a local component, and a GitLab component at
   `compatibilityVersion` 2130+. Today only the one-component GitHub fixture is covered (job
   `native-dependency-manager`).
3. **GitLab token plumbing** in the analyzer: a separate `gitlab-token` input, gitlab.com only, no custom-host
   forwarding until real 4D is observed. The user decides the scope.
4. **Re-run the real tool4d job against a released binary** (the downloaded, signed macOS binary) instead of a
   source build.
5. **Keep the Python pin current**: re-run the differential tests against a changed `miyako/4D` script before re-pinning.
6. **Windows Authenticode** is done through `miyako/4d-windows-signing`; a dry run verified the signed artifacts.
   If the uploaded file names or caller workflow change, update the central policy entry.
7. **Linux tool4d backend** and a **real Windows arm64 run**.
8. **Real-4D observations** of the behaviors the spec lists as unknown (needs a machine with real 4D).

Also pending: update #25 to say v0.5.0 shipped (the issue still describes the milestone as after v0.4.0), and close
#33 once this document is merged.

## How the Release workflow works (`.github/workflows/release.yml`)

Manual, from `main` only (the central Windows signer authorizes `refs/heads/main`). Jobs: `check` (version files,
notes, new tag, Apple secrets, Go tests), `build` (6 targets), `sign-macos` (Developer ID codesign with hardened
runtime and timestamp, then Apple notarization; status must be `Accepted`), `windows-sign-input` (stages the two
Windows executables), `windows-sign` (central reusable signer), `windows-verify` (checks the returned evidence and PE
machine types) and `publish` (archives, `SHA256SUMS`, Sigstore bundles, build-provenance attestation, then
`gh release create`). Dispatch:

```sh
gh api -X POST repos/miyako/4d-static-analysis/actions/workflows/release.yml/dispatches \
  -f ref=main -f 'inputs[version]=X.Y.Z' -f 'inputs[publish]=false'   # dry run; true only on the user's request
```

A dry run keeps the `dry-run-dist` artifact and creates no tag or release. Do not start a second Release run while one
is queued. Full process: [`releasing.md`](releasing.md).

## Repository map

- `sonar4d/`: the analyzer (Python 3.11+): `dependencies.py` (manager invocation, `project_runtime_version`),
  `native.py` (tool4d LSP, workspace copy), `cli.py`, `ci.py`.
- `components/`: the Go module (`go 1.24`, no third-party modules): `cmd/4d-components` (CLI and tests),
  `internal/{ojson,version,provider,fsx,resolver,installer,inventory,testutil}`, `testdata/ref_runner.py`.
- `docs/`: `component-manager-behavior.md` (spec with evidence classes), `releasing.md`, `adr/`, `release-notes/`,
  `native-analysis.md`, this file.
- `.github/workflows/`: `test.yml`, `components.yml` (Go tests, Python/Go differential on Linux, macOS and Windows,
  builds), `native-code-scanning.yml` (real tool4d jobs), `release.yml`.
- The previous session also used a checkout of the reviewed Python reference (`miyako/4D`, branch `v1`) and of
  `miyako/skills` (`4d-skills/skills/4dproject`, `4dcli`, `4dlsp`). Public repositories can be cloned read-only. Use
  the unpublished `4dproject` guidance only for manifest forms, `compatibilityVersion` decoding and component tags.

## Commands

```sh
python -m unittest discover -s tests                      # 87 tests, 2 skipped without the reference script
cd components && go vet ./... && go test -race ./...      # race detector on Linux only
REF_SCRIPT=<path to fetch_dependencies.py> go test -run TestDifferential -v ./cmd/4d-components   # needs Python 3
```

The differential tests run the unmodified Python reference and the Go port against one mock provider and compare exit
codes, reports, locks, cache and store trees, stderr and provider requests.

## CI pitfalls learned

- Hosted macOS runners can be starved for 30+ minutes. A job cancelled with no runner and no steps is not a code failure:
  re-run once (`POST .../actions/runs/{id}/rerun-failed-jobs`). Never skip or disable a test to get green. On
  2026-12-02 a failed Release run had this cause; later runs got macOS runners within seconds.
- Go 1.22 test binaries abort on current macOS runners (`missing LC_UUID`), hence `go 1.24`. The race detector aborts
  on macOS, so it runs on Linux only. `macos-13` no longer starts; use `macos-15-intel`.
- Artifact downloads lose the executable bit (`chmod +x`). Python writes CRLF on Windows.
- If the macOS queue keeps blocking releases, options (none decided, ask the user first): wait; build the darwin
  executables on Ubuntu (Go cross-compiles with `CGO_ENABLED=0`) so only `sign-macos` needs a macOS runner. Do not weaken signing.

## Definition of done for the verification step

The v0.5.0 signatures are independently verified (or the remaining gap is stated plainly to the user), the exact
passing commands are in `docs/releasing.md` and the release notes, and #25 reflects what is done. Anything that could
not be verified is reported as such, never as success.
