# DSH CC fixed signing key

APKs from CI are re-signed v1+v2+v3 with one fixed key so upgrades install
over previous builds. Certificate SHA-256:
47:97:3A:82:D5:19:5A:23:BD:D0:37:FE:E8:19:95:C5:64:E5:82:6C:4D:D8:C1:EB:FE:E5:A1:7D:77:DD:27:0E

`signing.p12.enc` is the PKCS12 keystore encrypted with AES-256-CBC/PBKDF2.
The passphrase fallback lives in the workflow (obfuscation only — anyone
with repo read access can recover it; acceptable for a personal sideload
build, not for public distribution). To harden: set repo secret
`DSHCC_KEYSTORE_PASSWORD` to the same passphrase and delete the fallback
from the workflow; the key itself does not change, so upgrades keep working.
Key backup is kept by the owner outside this repo.
