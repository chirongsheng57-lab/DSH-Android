# DSH CC fixed signing key

APKs from CI are re-signed v1+v2+v3 with one fixed key so upgrades install
over previous builds. Certificate SHA-256:
E9:9D:4A:F8:5C:D9:C7:79:C0:84:8C:0A:89:82:4C:59:4D:BB:99:11:1C:6B:68:7C:6F:33:7E:B6:6D:52:84:F6

`signing.p12.enc` is the PKCS12 keystore encrypted with AES-256-CBC/PBKDF2.
The passphrase fallback lives in the workflow (obfuscation only — anyone
with repo read access can recover it; acceptable for a personal sideload
build, not for public distribution). To harden: set repo secret
`DSHCC_KEYSTORE_PASSWORD` to the same passphrase and delete the fallback
from the workflow; the key itself does not change, so upgrades keep working.
Key backup is kept by the owner outside this repo.
