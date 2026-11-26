# keys

Public keys Lujaseren LLC uses to sign software releases.

## Release-signing key (Ed25519)

- Public key (base64, 32 raw bytes): [`export-signing-ed25519.pub.b64`](export-signing-ed25519.pub.b64)
- Fingerprint (sha256 of the 32 raw key bytes):

```
sha256:01172e94272867735b84494950ff07119610f240c6e92ace6afab674de842ee4
```

A release signed with this key carries `EXPORT-MANIFEST.json` + `EXPORT-MANIFEST.sig` and a
`verify_export.py`. Verify it with either of:

```bash
python3 verify_export.py --fingerprint sha256:01172e94272867735b84494950ff07119610f240c6e92ace6afab674de842ee4
python3 verify_export.py --key-url https://raw.githubusercontent.com/lujaseren/keys/main/export-signing-ed25519.pub.b64
```

This repository is the published record of the key: `export-signing-ed25519.pub.b64` was added once, in
commit `eedf926` (2026-11-26 UTC). A later change to that file would appear as a
new commit in this repository's public history -- if you ever see one, ask before trusting a signature made with a
different key.
