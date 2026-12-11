# Signing

## Which repository is canonical

This project lived at `github.com/superz1402/linuxify` until 11 Dec 2026, when GitHub suspended the superz1402 account and every repository on it started returning 404. This repository is now canonical: it carries the full history and every tag, and it is where the signed APKs are published. Any link that still points at the superz1402 URL is dead.

Release APKs are signed with a key that is not in this repository.

| | |
| --- | --- |
| Alias | `linuxify` |
| Certificate DN | CN=Linuxify, O=Ansari Bilal, L=Ahmedabad, ST=Gujarat, C=IN |
| Certificate SHA-256 | `34f009a639f9f6d08d8225128fcd3a3ee9a2055da41128fa3f0f75766a56ac2d` |
| Where the key lives | A private Google Drive folder owned by the project owner, copied into this repository's Actions secrets as `LINUXIFY_KEYSTORE_B64`, `LINUXIFY_STORE_PASSWORD`, `LINUXIFY_KEY_ALIAS`, `LINUXIFY_KEY_PASSWORD` |

## Which key signed which build

| Build | Tag | Workflow run | Certificate SHA-256 |
| --- | --- | --- | --- |
| 0.1.0-alpha.22 (versionCode 22) | `v0.1.0-alpha.22` | 48763055584 (build, sign, emulator), 48764322944 (publish) | `34f009a639f9f6d08d8225128fcd3a3ee9a2055da41128fa3f0f75766a56ac2d` |

Every build before that, up to and including `v0.1.0-alpha.21`, was signed with an earlier key whose keystore and password were committed to this public repository. That key is public and must be treated as compromised. Its APK assets have been removed from the releases. The old key is still in this repository's git history, so it cannot be un-published.

## Verify a download

```sh
apksigner verify --print-certs linuxify-0.1.0-alpha.22-release.apk
```

The SHA-256 digest must match the fingerprint above. An APK signed with any other key is not ours.

## Installing over an older build

The signing key changed, so an APK signed with the new key will not install over an older build. Uninstall the old app first; its data goes with it unless it was exported.
