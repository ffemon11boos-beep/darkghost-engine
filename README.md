# darkghost-engine

Public read-only engine hosting for **DARK GHOST**.

Only public engine payloads and their SHA-256 manifests are stored here. No
tokens, signing keys, keystores, source code or user data belong in this repo.

## Layout

| Path | Purpose |
| --- | --- |
| `manifest.json` | Release channel (channel `0`) manifest |
| `darkghost` | Release engine executable |
| `test/manifest.json` | Test / v2 channel (channel `1`) manifest |
| `test/UserRatV2` | Test / v2 channel engine executable |

## Manifest schema

```json
{
  "engineUrl": "https://raw.githubusercontent.com/ffemon11boos-beep/darkghost-engine/main/darkghost",
  "engineSha256": "<lowercase sha256 of the engine file>"
}
```

Optional fields supported by the client: `apkSha256` (bind a build to a
specific APK) and `engineB64` (inline base64 engine, when `engineUrl` is
omitted).

## Updating the engine

1. Replace `darkghost` (and `test/UserRatV2` for the test channel).
2. Update `engineSha256` in `manifest.json` / `test/manifest.json` to the new
   file's lowercase SHA-256.
3. Commit and push to `main`.

The client enforces HTTPS, an exact allowlist for this repository's raw URLs,
and a SHA-256 match before staging the engine. The engine also re-fetches this
manifest at runtime to verify its own digest.

## Signed engine policy (server-side verification via GitHub Actions)

Newer DARK GHOST builds do **not** trust `manifest.json` directly. They fetch
`policy.json` and verify its ECDSA P-256 signature against a public key pinned
in the app. The matching private key exists only as the repository secret
`DG_POLICY_SIGNING_KEY`; it is never committed here.

- `policy.src.json` — human-editable policy source (engine URL + SHA-256 for
  each channel, `minVersionCode`, `blockedVersionCodes`).
- `.github/workflows/sign-policy.yml` — on every push to `policy.src.json`
  (or manual dispatch), signs the exact source bytes with the secret key and
  commits `policy.json` (`{"payload": "<base64>", "signature": "<hex DER>"}`).
- `policy.json` — signed policy fetched and verified by the client.

To update the engine or retire a build, edit `policy.src.json`, commit and
push, and wait for the workflow to commit the new signed `policy.json`.
`manifest.json` / `test/manifest.json` remain for older clients and for the
engine's own runtime digest probe; keep them in sync with the policy values.

The client refuses engine download/launch if `policy.json` is missing, its
signature is invalid, the current versionCode is below `minVersionCode`, or
its versionCode is in `blockedVersionCodes`.

## Raw CDN cache

`raw.githubusercontent.com` serves files with `cache-control: max-age=300`
(5 minutes). After pushing a new engine + manifest, wait up to five minutes
before testing so both files update together.

## Release channel APK binding

Channel `0` (`darkghost`) is the production release channel. Its signed policy
entry also carries `apkSha256`: the client hashes its own installed base APK
(`ApplicationInfo.sourceDir`) and refuses to download/launch the engine when
the hash does not match the signed policy. Repackaged or modified APKs are
therefore rejected server-side with `APK_TAMPER` even if the local signature
check were bypassed. Channel `1` stays unbound for development/test APKs.

The official DARK GHOST v4.0.0 release uses this binding; any future release
APK must update `channels."0".apkSha256` in `policy.src.json` together with the
new APK.
