# Privacy

Afrox itself has no internet permission, so the app cannot send anything anywhere. It has no accounts, ads or analytics.

## What it can see
- Which app is open.
- Chrome's address bar and Chrome's Secure DNS page.
- Settings, install and VPN screens, to protect itself from removal.

It checks these on the phone and does not record what it reads.

## What it keeps, on the phone only
- A log of events with times, such as "Site blocked" or "Allow code used". **No site names.** The owner can read it in the app.
- The reason, plan and contacts the owner types in.
- The code secrets, in Android's protected key store.

Cloud backup and phone-to-phone transfer are switched off for this data. Uninstalling deletes it.

## What leaves the phone
The filter is a DNS service run by [NextDNS](https://nextdns.io/privacy). Like any DNS service, it receives the names of the sites and services the phone looks up. The person who manages that NextDNS account may be able to see them if logging is on. We recommend turning logs off, or telling the owner clearly that they are on.
