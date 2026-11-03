# Changelog

## v0.1.0-beta11 (2026-12-12)

- **Signed updates:** every firmware now carries a digital signature from WetterCube. The device checks it with every update over the network before it switches to the new firmware; unsigned, modified or foreign-signed firmware is refused ("The firmware is not signed ..."). This way nobody can slip other software onto the device through the update path.
- **Note:** from this version on, older unsigned versions can no longer be installed over the network, only over USB (web installer).
