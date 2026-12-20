# DSH CC fixed signing key

APKs from CI are re-signed v1+v2+v3 with one fixed key so upgrades install
over previous builds. Certificate SHA-256:
2D:D6:56:9A:1B:CA:50:8A:49:74:0B:46:95:FC:A1:94:4A:2D:EA:24:8A:A7:23:6B:EE:3C:6F:F2:35:E5:0F:59

`signing.p12.enc` is the PKCS12 keystore encrypted with AES-256-CBC/PBKDF2.
The passphrase fallback lives in the workflow (obfuscation only — anyone
with repo read access can recover it; acceptable for a personal sideload
build, not for public distribution). To harden: set repo secret
`DSHCC_KEYSTORE_PASSWORD` to the same passphrase and delete the fallback
from the workflow; the key itself does not change, so upgrades keep working.
Key backup is kept by the owner outside this repo.
