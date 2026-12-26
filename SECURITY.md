# Security

## How it is protected
- No internet permission and no third-party libraries in the app.
- Two separate one-time codes: one allows ten minutes, the other removes Afrox. The first can never remove it.
- Code secrets are kept in Android's key store, never in the app file.
- Wrong codes cause a growing delay, from five minutes up to a day.
- Setup commands are accepted only from a computer connected with USB debugging.
- Release files are signed. SHA-256 of the signing certificate:
  `9b60e6457f3b77bf40cd4ba85f63fa423c4e588dd15daa600a70fa08e830d8ac`

## Limits
Someone with full control of a phone, or with enough technical knowledge, can get around Afrox. The owner can also switch the uninstall lock off in Android's settings. It has been reviewed by its developer, not by an independent auditor.

## Reporting a problem
Please do not post details in a public issue. Use **Security > Report a vulnerability** on this repository.
