# Afrox

**Ally For Resisting Online eXploitation**

Afrox is a small Android app that helps people stay away from adult content. It is made for people who want that protection and have agreed to it.

| Home | "I need help right now" | Talk to someone |
|---|---|---|
| <img src="screenshots/home.png" width="240" alt="Home screen: a grey lock, the words You are in safe hands, and the person's own reason and plan"> | <img src="screenshots/block.png" width="240" alt="Help screen: Pause, you are still in control, with a ten minute timer"> | <img src="screenshots/talk.png" width="240" alt="List of trusted people and helplines to call"> |

## Why it exists

Some people want to stop using adult content and find that a filter they can switch off in ten seconds does not help. They need one that stays on, set up with someone they trust, that treats them with respect and does not break the rest of their phone.

## What it does

| | How |
|---|---|
| Blocks adult sites in every browser, incognito too | Android's own Private DNS, set to a family filter |
| Turns safe search on for major search engines | The same filter |
| Keeps the filter on | Switches it back on, usually within seconds, if it is turned off or changed |
| Survives an outage | Moves to a second family filter if the first stops answering |
| Resists quick removal | Android refuses to uninstall it without a one-time code from a trusted person |
| Helps in the hard moment | The owner's own reason and plan, a ten-minute timer, trusted people and helplines |

It uses **no Accessibility service, no VPN and no internet permission**. An earlier version used Accessibility, and a payment app rightly refused to run next to it.

### How well does the filter block?

We looked up site names on 25 December 2026 with AdGuard DNS Family, the main filter:

| Sites | Blocked |
|---|---|
| 297 of the most visited adult sites | 99% |
| 247 other popular adult sites | 96% |
| 256 picked at random from a list of 507,000, mostly tiny | 78% |

The adult sites came from the [OISD NSFW list](https://oisd.nl) and the popularity ranking from [Tranco](https://tranco-list.eu). Results change from day to day.

## What it does not do

- It is **not protection against scams or viruses**. The main filter blocked only 7 of 76 active phishing sites from [OpenPhish](https://openphish.com) on 26 December 2026. Better protection for people who are often targeted, such as older people, is a goal for a later version.
- It cannot catch every adult site.
- It does not filter what people post inside apps such as social networks. It can only block a whole site or app.
- It is not medical treatment. If this is hurting your life, please talk to a professional.
- It is not unbreakable. It adds time to think; it is not a prison.

## Consent comes first

Nothing turns on until the phone's owner reads what Afrox does and agrees. It is not for secret monitoring, and it does not report to anyone. See [CONSENT.md](CONSENT.md).

## Status

Early version, not on Google Play. Tested on phones and a tablet with Android 15 and 16. Setup needs a computer and a USB cable. There is no public download yet.

## More

[Privacy](PRIVACY.md) · [Permissions](PERMISSIONS.md) · [Security](SECURITY.md) · [Consent](CONSENT.md) · [Changes](CHANGELOG.md)

The source code is private. It can be requested for a genuine security or legal review: open an issue saying who you are and what you want to review. Afrox has not been independently audited.
