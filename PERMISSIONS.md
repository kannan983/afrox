# Permissions

| Permission | Why |
|---|---|
| `WRITE_SECURE_SETTINGS` | To turn the filter back on. Granted once over USB, and used only for the Private DNS setting |
| Device admin, with no policies | So Android refuses to uninstall Afrox without the remove code. It cannot lock, wipe or read the phone |
| `RECEIVE_BOOT_COMPLETED` | To keep the regular check after a restart |
| `ACCESS_NETWORK_STATE` | To notice that the filter has stopped working and use the second one |
| `REQUEST_DELETE_PACKAGES` | To uninstall itself when the remove code is used |

Afrox does **not** ask for Accessibility, VPN, internet, notifications, contacts, messages, call log, location, camera, microphone or files. Call buttons only open the dialler.
