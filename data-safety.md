---
layout: default
title: NaviCast Data Safety
permalink: /data-safety.html
lang: en
---

# NaviCast — Data Safety

**App**: NaviCast
**Last updated**: 2026-12-29

This page summarizes, for transparency, what NaviCast declares in the Google Play
"Data safety" section. The short version: **on Android, five things can leave your device, and only the last one is stored** — what you type into
the search box (with an approximate position), precise location on the Ultimate tier, a short trail of recent coordinates to look up the speed limit (all tiers), and, on the
Ultimate tier while NaviCast is relaying navigation, the **name of your destination** so the route
can be drawn on your watch; and, only if you press the button yourself, **an address you contribute** with its position on
the map (from Android 1.0.59, opened country by country). Nothing else from a notification is sent.

---

## Summary

| Question | Answer |
|---|---|
| Does the app collect or share any of the required user data types? | **Yes — location, search terms when you search for a destination, and addresses you choose to contribute** |
| Is collected data encrypted in transit? | **Yes** |
| Can users request that their data be deleted? | N/A — the only thing stored off-device is a contributed address, kept without your name, account, IP address or device identifier, so we cannot tell which one is yours |

NaviCast has no user account, no analytics, and no advertising. It does not read
contacts, SMS, microphone, camera, calendar, or storage. It reads Google Maps navigation
notifications **only on your device**, turns them into a local notification for your watch,
and discards the original content. **Nothing from a notification is transmitted anywhere, with one
exception: on the Ultimate tier, the name of your destination is sent to the place-search service,
once per trip, to look up its coordinates and draw your route on the watch.**

**Four kinds of data leave the device, all only for app functionality:**

1. **Search terms and an approximate position** — when you search for a destination (all tiers), the text you type and
   a position rounded to about 100 m are sent to NaviCast's search service so nearby results come first. Nothing is
   stored.
2. **Precise location — Ultimate tier only.** Its live map and standalone navigation read precise location once you
   enable that feature, and send coordinates to map service providers for map tiles, routing and place search. Under
   Google's definition, data transmitted off the device is *collected*; these providers are third parties, so
   *shared* is declared as well. Optional.
3. **The destination name — Ultimate tier only, while relaying navigation.** NaviCast reads the destination name from
   the notification and sends **that name alone** to the place-search service, once per trip, to look up its
   coordinates and draw the route on your watch. Nothing else from the notification is sent, and the name is not
   stored.
4. **Recent coordinates for the speed limit — all tiers.** While Google Maps is navigating, NaviCast reads precise
   location, including **background location** on Android 10 and later, and from time to time sends a short trail of
   recent coordinates and your vehicle type to a public map service to look up the speed limit of the road. Under
   Google's definitions this is *collected* and *shared*. Optional: turn off **Show speed limits**, or refuse the
   permission.

**Speed-camera and road-sign warnings do not send your coordinates.** They come from a data pack already on the device, and the
request that fetches the right pack carries the **country code only**. See *Privacy Policy, section 2b*.

NaviCast keeps no location history and no search history off the device.

---

## Data types (Google Play taxonomy)

For every data type Google Play lists except location and app activity, NaviCast's answer is
**Not collected / Not shared**:

| Category | Collected? | Shared? |
|---|---|---|
| Personal info (name, email, IDs, address, phone…) | ❌ No | ❌ No |
| Financial info (incl. payment info) | ❌ No | ❌ No |
| Health & fitness | ❌ No | ❌ No |
| Messages (email, SMS, other) | ❌ No | ❌ No |
| Photos & videos | ❌ No | ❌ No |
| Audio files | ❌ No | ❌ No |
| Files & docs | ❌ No | ❌ No |
| Calendar | ❌ No | ❌ No |
| Contacts | ❌ No | ❌ No |
| **App activity** (in-app search terms; addresses you contribute, as *other user-generated content*) | ✅ **Yes** — see notes below | ❌ No |
| Web browsing history | ❌ No | ❌ No |
| App info & performance (crash logs, diagnostics) | ❌ No | ❌ No |
| Device or other IDs | ❌ No | ❌ No |
| **Location (approximate and precise)** | ✅ **Yes** — see note below | ✅ **Yes** — to the map service providers above |

### Note — what changed in Android 1.0.35

Before 1.0.35 the only collected type was **location**, and only on the Ultimate tier. From 1.0.35
NaviCast looks up places through its own search service, so two entries change
for **all tiers**, not just Ultimate:

| Data type | Purpose | Shared? | Stored? | Optional? |
|---|---|---|---|---|
| **App activity** — the destination you type into the search box, or (Ultimate tier, while relaying navigation) the destination name NaviCast reads from the notification | App functionality (finding a destination, drawing the route on the watch) | ❌ No | ❌ No — the server keeps no search terms | Yes: searching is a thing you choose to do; the relay lookup happens only on the Ultimate tier while you relay navigation |
| **Location (approximate)** — rounded to ~100 m, sent with a search so nearby results come first | App functionality | ❌ No | ❌ No | Yes: searching works without it, results are just less local |

Both are **encrypted in transit** and **not stored**. Neither is linked to a user account — NaviCast
has none. No other part of a navigation notification is transmitted anywhere — not the turn text, not the
distance, not the ETA. This entry covers what you type into the search box, plus the destination
name alone on the Ultimate tier while relaying.

Precise location goes to the map service providers while you navigate: for the live map and routing on the Ultimate
tier, and for the speed limit on all tiers.

**Contributed addresses (Android 1.0.59+, opened country by country)** — declared as *App activity → Other user-generated content*:
collected, **stored**, not shared, **optional** (nothing is sent unless you press the button), purpose **App functionality**,
encrypted in transit. What is stored: the street and house number, its coordinates, whether you placed a pin or shared a
link, the date, and a one-way code, different for every address, used only to count how many different people confirmed it.
Not stored: your name, account, IP address or device identifier. See the Privacy Policy, section 2e.

**Background location (Android 10+, all tiers)** is requested so that the speed-limit, speed-camera and road-sign
warnings keep working while Google Maps is on screen. Of these, only the speed-limit lookup sends coordinates.

→ Collected: **app activity** (search terms; contributed addresses) and **location** — for **App functionality** only, encrypted in transit,
not stored, except a contributed address. Shared: **precise location**, with map service providers. Every other data type:
not collected, not shared.

---

## Note on notification access

NaviCast uses notification access to read Google Maps' navigation
notification. Under Google Play's Data Safety guidance, "collected" means **data
transmitted off the device**. NaviCast reads the notification only locally, keeps it
briefly in memory to draw a turn icon and distance, produces a local notification,
and then discards it. No notification text, title, or content is transmitted to a
server, written to disk or logged in release builds, except that on the Ultimate tier the destination name is sent to look up its
coordinates, as described above. The current direction is passed to your watch's companion app so your watch can show it.

---

## Note on in-app purchases

NaviCast offers a one-time in-app purchase (a 7-day free trial, then an unlock).
Payments are processed entirely by **Google Play Billing**. Under Google Play's Data
Safety guidance, data handled by Google Play's billing system is **exempt** from the
developer's declaration — so this does not change any answer above. NaviCast never
receives or stores your card number or any payment information; it only learns whether
the unlock succeeded.

---

## Privacy Policy

Full details: [Privacy Policy](privacy-policy.html) ·
[Tiếng Việt](privacy-policy-vi.html) · [简体中文](privacy-policy-zh.html)
