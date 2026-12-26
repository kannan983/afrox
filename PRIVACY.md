# Privacy

Afrox itself has no internet permission, so the app cannot send anything anywhere. It has no accounts, ads or analytics.

## What it can see
- Whether Android's Private DNS setting is on and which filter it uses.
- Whether the phone is online, to notice when the filter stops working.

It cannot see the screen, the sites the owner visits, or which apps are open.

## What it keeps, on the phone only
- A log of events with times, such as "Filter turned on" or "Allow code used". **No site names.** The owner can read it in the app.
- A day count, shown only inside "My reason and plan".
- The reason, plan and contacts the owner types in.
- The code secrets, in Android's protected key store.

Cloud backup and phone-to-phone transfer are switched off for this data. Uninstalling deletes it.

## What leaves the phone
The filter is a public DNS service: [AdGuard DNS Family](https://adguard-dns.io/en/privacy.html), or [Cloudflare for Families](https://developers.cloudflare.com/1.1.1.1/privacy/) if AdGuard stops working. Like any DNS service, it receives the names of the sites and services the phone looks up. The person who keeps the codes cannot see them.
