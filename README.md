# Afrox

**Ally For Resisting Online eXploitation**

Afrox is a small Android app that helps people stay away from adult content, scam links and unwanted ads. It is made for people who want that protection and have agreed to it.

| Home | When something is blocked | Talk to someone |
|---|---|---|
| <img src="screenshots/home.png" width="240" alt="Home screen: a grey lock and the words You are in safe hands"> | <img src="screenshots/block.png" width="240" alt="Block screen: Pause, you are still in control, with the person's own reason and plan"> | <img src="screenshots/talk.png" width="240" alt="List of trusted people and helplines to call"> |

## Why it exists

Phones are hard to use safely.

- Some people want to stop using adult content and find that a filter they can switch off in ten seconds does not help.
- Some people, often older or new to smartphones, tap a link in a message and end up on a fake bank page.

Both need the same thing: a filter that stays on, set up with someone they trust, that treats them with respect.

## What it does

| | How |
|---|---|
| Blocks adult sites | DNS filter for the whole phone, plus a check of Chrome's address bar |
| Blocks many scam and phishing sites | DNS filter using threat lists |
| Blocks many ads and trackers | DNS filter |
| Keeps the filter on | Turns Private DNS back on if it is changed, and blocks VPN setup and other browsers |
| Resists quick removal | Needs a one-time code from a person the owner trusts |
| Helps in the hard moment | Shows the owner's own reason and plan, a ten-minute timer, trusted people and helplines |

In a check on 24 December 2026, the filter blocked 58 of 60 sites taken from a public list of active phishing pages ([OpenPhish](https://openphish.com)). Results change from day to day.

## What it does not do

- It is **not an antivirus**. It does not scan files or apps, and it cannot stop every harmful link.
- It does not filter what people post inside apps such as social networks. It can only block a whole site or app.
- It is not medical treatment. If this is hurting your life, please talk to a professional.
- It is not unbreakable. It adds time to think; it is not a prison.

## Consent comes first

Nothing turns on until the phone's owner reads what Afrox does and agrees. It is not for secret monitoring, and it does not report to anyone. See [CONSENT.md](CONSENT.md).

## Status

Early version, not on Google Play. Tested on Android 15 and 16. Setup needs a computer and a USB cable. There is no public download yet.

## More

[Privacy](PRIVACY.md) · [Permissions](PERMISSIONS.md) · [Security](SECURITY.md) · [Consent](CONSENT.md) · [Changes](CHANGELOG.md)

The source code is private. It can be requested for a genuine security or legal review: open an issue saying who you are and what you want to review. Afrox has not been independently audited.
