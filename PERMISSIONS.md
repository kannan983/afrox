# Permissions

| Permission | Why |
|---|---|
| Accessibility service | To see when a blocked site, app or setting is open, and close it |
| `WRITE_SECURE_SETTINGS` | To turn the DNS filter and the blocker back on. Granted once over USB |
| Device admin, with no policies | So Android refuses to uninstall Afrox without the remove code. It cannot lock, wipe or read the phone |
| `RECEIVE_BOOT_COMPLETED` | To keep the regular protection check after a restart |
| `REQUEST_DELETE_PACKAGES` | To uninstall itself when the remove code is used |

Afrox does **not** ask for internet, contacts, messages, call log, location, camera, microphone or files. Call buttons only open the dialler.
