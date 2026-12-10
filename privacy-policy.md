---
layout: default
title: NaviCast Privacy Policy
permalink: /privacy-policy.html
lang: en
---

# Privacy Policy — NaviCast

**App name**: NaviCast
**Developer**: Tri Tue Viet (Tran Van Gioi) (gioitv86@gmail.com)
**Effective date**: 2026-05-08
**Last updated**: 2026-12-10

---

## 1. Summary

**Using an iPhone? Section 2c applies to you.** The rest of this summary describes the Android app.

NaviCast is an Android companion app that forwards turn-by-turn navigation icons from your phone to your paired smartwatch. It supports Huawei and Amazfit watches.

**Notification content — the turn text, addresses, ETA and place names NaviCast reads — is never collected or stored, and stays on your device, with the single exception described below.** It is processed locally and discarded.

That exception applies to the **Ultimate** tier only. While NaviCast is relaying navigation from your maps app, it reads the name of your destination and sends **that name alone** — nothing else from the notification — to the place-search server described in section 2d, once per trip, so that it can look up the coordinates and draw your route on the watch. The name is not stored.

Three things can leave your phone: **what you type into place search**, with an approximate position (all tiers, section 2d); **location** on the Ultimate tier once you enable the live map (section 2b); and, on the Ultimate tier while NaviCast is relaying navigation, **the name of your destination as read from the notification** (section 2d). None of the three is stored on a NaviCast server.

If you read nothing else, read this:
- ❌ No user accounts, no login.
- ❌ No analytics, no tracking, no advertising.
- ⚠️ Notification content (text, addresses, ETA, place names) stays on your device and is **never stored on a server** — with one exception on the Ultimate tier, the name of your destination. See section 2d.
- ❌ No contacts, microphone, camera, SMS, or storage access.
- ⚠️ **Location** — Ultimate tier only, and only once you enable the live map. See section 2b.
- ⚠️ **Place search** — the term you type and an approximate position are sent to find places, and are not stored. See section 2d.
- ✅ Reads Google Maps notifications (only) on your device, converts them to a watch-friendly notification, and hands it to the paired watch.
- 💳 NaviCast is free to try. After a free trial period, a **one-time in-app purchase** unlocks the app permanently. The purchase is processed entirely by **Google Play Billing** — NaviCast never sees, handles, or stores your payment-card details, and no purchase is tied to any account we hold (we hold none).

---

## 2. Data we collect

NaviCast collects **no personal data** — no name, account or device identifier. Only place searches and the destination name read while relaying navigation (both section 2d) and, on the Ultimate tier, location (section 2b) leave your device, and none of them is stored on a NaviCast server. Specifically:

| Data type | Collected? | Notes |
|---|---|---|
| Personal identifiers (name, email, phone, account ID) | ❌ No | App has no account system |
| Location | ⚠️ Yes — Ultimate tier only | Powers the live map and standalone navigation; coordinates are sent to map service providers. See section 2b |
| Place-search terms | ⚠️ Sent, not stored | The term you type and an approximate position, to find places. See section 2d |
| Contacts, SMS, call logs | ❌ No | These permissions are **not requested** |
| Notification content (Google Maps maneuver text, addresses) | ⚠️ Read on-device | Used only to render an icon + distance label on a local notification. Never persisted or logged. Nothing is transmitted, except the destination name on the Ultimate tier while relaying navigation — see section 2d. |
| Device identifiers (IMEI, advertising ID) | ❌ No | App does **not** read device IDs |
| Crash reports, analytics, diagnostics | ❌ No | NaviCast includes no crash-reporting or analytics tool |
| Files, photos, media | ❌ No | Storage permission is **not requested** |
| Payment / card details | ❌ No | One-time purchases are processed by **Google Play Billing**. NaviCast never receives your card number, billing address, or any payment instrument data. |
| Purchase status | ⚠️ On-device only | After you buy, NaviCast stores a local "unlocked" flag and queries Google Play to confirm your entitlement. This flag is not personal data and is not transmitted to us (no NaviCast server receives it). |

**App settings** (watch model preset, distance unit, language, theme, vibration toggle, onboarding completion flag) are stored locally in the app's private storage on your device. These settings:
- Never leave your device.
- Are wiped on app uninstall.
- Contain no personal data — only your UI preferences.

---


## 2b. Location

NaviCast uses location for two separate purposes. They are independent: you can have either one
without the other, and each can be switched off on its own.

### Purpose 1 — speed limit, speed-camera and road-sign warnings (all tiers)

While **Google Maps** is guiding a trip, NaviCast measures how far you are from the next speed
camera, the next road sign and the current speed limit, and shows the warning on your watch or in
the on-screen speed bubble.

NaviCast turns location on for this **only** when all of the following are true at the same time:

- an external navigation app (Google Maps) is actively navigating;
- NaviCast's own navigation is **not** running; and
- there is somewhere to show the result — the speed bubble is on, or a NaviCast watch app is
  installed on a paired watch.

When any of those stops being true, NaviCast stops reading location.

**For this purpose your coordinates never leave your phone.** The cameras and signs come from a
data pack stored on your device. To choose the right pack, NaviCast works out which country you are
in **on the device**, then asks our warning server for that country's pack: that request carries
the **country code only** — never your coordinates, and never anything that identifies you.

### Purpose 2 — live map and standalone navigation (Ultimate tier)

The **Ultimate** tier adds a live map and a standalone navigation mode. NaviCast requests precise
location for this **only when you turn that feature on**.

Location is used to:
- centre the map on where you are, and render the map image sent to your watch;
- compute the route and the distance to the next turn;
- turn coordinates into place names when you search for or share an address.

**Your coordinates are sent to map service providers**, solely for those purposes, and only while
you are actively navigating:

| Service | Receives | Purpose |
|---|---|---|
| Map data | the map area around you | map tiles |
| Routing | origin and destination | route calculation |
| Place search | coordinates or a search term | place search and reverse geocoding |

These requests do not carry your name, an account or any identifier created by NaviCast. Like any internet service, these providers can see your IP address.

Apart from the place-search server (section 2d), NaviCast has **no server of its own**, keeps **no location history** anywhere but on your device,
and **never uses location for advertising, analytics, or profiling**.

For the live map and standalone navigation, location runs only after you press **Start** and stops
the moment you press **Stop**. Turning the map off, or revoking the location permission in Android
Settings, ends this completely.

### Why NaviCast asks for location "all the time" (background location)

On Android 10 and later, NaviCast requests **background location**
(`ACCESS_BACKGROUND_LOCATION`), because purpose 1 above happens while **Google Maps** is the app on
your screen — NaviCast is in the background for the whole trip, and the warnings need a fresh
position about every 2.5 seconds.

We also use the approach that does not need this permission — a foreground service of the
`location` type — and we keep it. But Android only lets that service keep reading location if it
was started **while NaviCast was visible on screen**. In practice that means opening NaviCast once
before every trip; if you forget, the warnings go silent with nothing on screen to explain why.
Background location is what makes them work without you having to remember.

This permission is **optional**:

- NaviCast asks for it once, and you can refuse.
- You can revoke it at any time in **Android Settings → Apps → NaviCast → Permissions → Location**.
- Everything else — forwarding turn icons, distance and street names to your watch — keeps working
  exactly as before. Only the warnings in purpose 1 stop.

Background location is **never** used for advertising, analytics, profiling or location history, and
the coordinates it produces are used on the device only, as described in purpose 1.


## 2c. The iPhone app

The iPhone version of NaviCast is a **standalone navigation app**. iOS does not let an app read other
apps' notifications, so everything about reading Google Maps notifications in this policy applies to
Android only. On iPhone:

- **Location** (precise) is used to show where you are, build the route and follow it. It runs in the
  background **only during an active trip**, and stops when you press Stop or arrive.
- **Your position and the place names you search for are sent to the mapping services listed in
  section 2b**, solely to draw the map, build the route, find places and read speed limits. Place
  searches are handled as described in section 2d. NaviCast keeps no trip history.
- **Bluetooth** is used only to send directions to your own paired HUAWEI watch, through the watch
  connection already managed by the HUAWEI Health app.
- **Notifications** are optional. If the watch app is not running, each turn is posted as an ordinary
  local notification (distance and street name), which iOS passes to your paired watch. It is never
  sent to any server, and you can turn it off in Settings.
- **Saved places** stay on your iPhone and are removed when you delete the app.
- Purchases (the free trial and NaviCast Ultimate) are handled entirely by Apple. NaviCast never sees your payment details.
- There is no account, no advertising, no analytics and no tracking.


## 2d. NaviCast place-search server

Since iPhone version 1.0.4 and Android version 1.0.35, NaviCast looks up places through its own search
server.

- **What is sent**: the search term you type, the app's display language, and an **approximate position**
  (rounded to about 100 m) so that nearby results come first. When you press and hold a point on the map, or
  when the app needs to know which country you are in to show the right speed limits, the coordinates of
  that point are sent to look up its name and country.
- **The name of your destination while relaying navigation** — **Ultimate tier only.** When NaviCast is
  forwarding navigation from your maps app, it reads the destination name and sends that name, once per
  trip, so that its coordinates can be looked up and your route drawn on the watch. Nothing else from the
  notification is sent, and the name is not stored. Without this step the route on the watch can only be
  guessed from the direction you are heading in.
- **What is not kept**: the server **does not store and does not log** search terms, coordinates or IP
  addresses.
- **Abuse prevention**: the server uses Apple's, Google's or Huawei's app-verification service so that only the genuine
  NaviCast app can use it. The technical data involved does not contain and is not linked to your name, account, search
  terms, position or IP address.
- To compile results, the server may pass the search term and approximate position on to the place-search
  providers listed in section 2b — without your IP address.
- The server sits behind **Cloudflare**, which carries and protects the connection and, like any network
  provider, sees your IP address, under its own privacy policy (https://www.cloudflare.com/privacypolicy/).
- Searches may also be sent directly to the place-search providers listed in section 2b.

---


## 3. Permissions we request

*This section describes the Android app. For the iPhone app, see section 2c.*

NaviCast requests **only** the minimum permissions needed to do its job:

| Permission | Why we need it |
|---|---|
| Notification access | To read Google Maps' navigation notification on your phone. You control this with the "Notification access" switch in Settings. |
| Post notifications (Android 13+) | To create a local notification with the turn icon, which your watch's companion app forwards to your watch. |
| Keep running during navigation | So Android does not stop NaviCast partway through a trip. |
| In-app purchase | To offer the one-time purchase that unlocks the app after the free trial. No payment data is handled by NaviCast. |
| Precise location | For the speed-limit, speed-camera and road-sign warnings, and for the Ultimate live map. Optional — see section 2b. |
| Background location (Android 10+) | So those warnings keep working while Google Maps is the app on your screen. Optional, and refusing it stops only the warnings — see section 2b. |

We do **not** request: contacts, SMS, microphone, camera, storage, Bluetooth or phone state.

You can revoke notification access at any time:
**Settings → Apps → Special access → Notification access → toggle NaviCast off.**

When this is off, NaviCast cannot read any notification, including Google Maps. The forwarding stops immediately.

---

## 4. Third-party services

NaviCast uses store billing for purchases, and map service providers for the live map. Specifically:
- ❌ No analytics.
- ❌ No crash-reporting tools.
- ❌ No advertising.
- ❌ No social login.
- ✅ **Google Play Billing** — used solely to process the one-time in-app purchase that unlocks the app after the free trial.
- ✅ **Huawei IAP** — the same role as Google Play Billing, for installs from AppGallery.
- ✅ **Apple In-App Purchase** — the same role as Google Play Billing, for the iPhone app.
- ✅ **Map service providers** — Ultimate tier on Android and the iPhone app, for map tiles, routing and place search. These receive your coordinates as described in section 2b.
- ✅ **Cloudflare** — network provider in front of NaviCast's place-search server. See section 2d.

**Google Play Billing.** When you choose to buy, NaviCast hands you off to the Google Play Store app, which collects and processes your payment entirely on its side. NaviCast only learns whether the unlock succeeded — never your card number, billing address, or any payment instrument. Google's handling of that payment data is governed by **Google's Privacy Policy** (https://policies.google.com/privacy), not by us.

On Huawei watches, directions reach the watch as an ordinary notification forwarded by **Huawei Health**, or through the NaviCast watch app over the connection Huawei Health manages.

Besides Huawei watches, NaviCast supports **Amazfit watches running Zepp OS**, through a small NaviCast mini program from the Zepp Store. Directions pass from the NaviCast app to the Zepp app on the same phone, protected by a pairing code you enter once, and the Zepp app sends them to your watch over Bluetooth. **No navigation data is sent to any server of ours, and NaviCast uses no Zepp cloud service.** What is passed is the current turn, the distance to it, the street name, the arrival time and, on the Ultimate tier if you enabled the map, the map image or route line.

The mini program only reads the watch's screen size and shape, and keeps your display choices on the watch (language, battery saver, vehicle type, and that you accepted the privacy notice). It **does not request and cannot read** location, heart rate or any other health sensor, and it has no network access of its own. Uninstalling the mini program or the phone app removes everything NaviCast kept.

---

## 5. Data sharing

Apart from the cases below, we share **no data with anyone**, and nothing else leaves your device. **Notification content is not transmitted anywhere, with one exception: the name of your destination on the Ultimate tier, described in section 2d.**

Specifically:
- We do not sell your data.
- We do not share with advertisers.
- We do not share with analytics providers.
- We do not share with law enforcement (we have no data to provide).

The first exception is **location on the Ultimate tier**: while you navigate, your coordinates go to the map service providers described in section 2b so they can return map tiles, a route, and place names. Those services are operated by third parties under their own privacy policies. We send them nothing but the coordinates and search terms needed for the request — no identifier, no account, no notification content. Place searches, on every tier, go to NaviCast's own search server, which does not keep them (section 2d).

The second exception is **payment processing**: if you make a purchase, your payment is handled directly between you and the app store (**Google Play**, **AppGallery** or **Apple**), under that store's own privacy policy. NaviCast neither receives nor forwards that payment data — we only learn whether the unlock succeeded.

---

## 6. Children's privacy

NaviCast is not directed at children under 13. The app does not knowingly collect any data from anyone, including children. Because nothing is collected, nothing concerning children needs to be stored, deleted, or reported.

---

## 7. Your rights

Because NaviCast stores no personal data on any server, there is nothing to access, delete, or export. However:

- **To stop the app from reading notifications**: revoke notification access (Settings → Apps → Special access → Notification access → NaviCast → off).
- **To stop the app entirely**: uninstall it. All local settings are wiped.
- **To request information**: contact the developer (see §10 below). We will respond within 30 days.

If you live in the EU/UK (GDPR/UK DPA), the EEA, California (CCPA), or similar jurisdictions, your rights to access/rectify/delete personal data are preserved by default — there is simply no personal data being processed.

---

## 8. Security

NaviCast follows defensive security practices:
- Notification content is processed **on your device**, apart from the destination name on the Ultimate tier (section 2d). The only NaviCast server is the place-search server (section 2d), which keeps no search terms, coordinates or IP addresses.
- Notification content is held in volatile memory (RAM) for the duration of one navigation session, then released.
- No notification content is logged in release builds.

---

## 9. Changes to this policy

If we ever change this policy, we will:
1. Update the "Last updated" date at the top.
2. Note the change in the app's release notes.
3. If the change is material (e.g., we ever started collecting any data — which we have no plans to do), we will require explicit user consent before the change takes effect.

You can check the current version at: `https://gioiktvt.github.io/navicast-legal/privacy-policy.html` (English) or `https://gioiktvt.github.io/navicast-legal/privacy-policy-vi.html` (Vietnamese) or `https://gioiktvt.github.io/navicast-legal/privacy-policy-zh.html` (Simplified Chinese).

---

## 10. Contact

For questions, requests, or concerns about this Privacy Policy:

- **Email**: gioitv86@gmail.com

Please use English or Vietnamese.

---

## 11. Trademark notice

"Google Maps" and the Google Maps logo are trademarks of Google LLC.
"Huawei", "Huawei Health", "Huawei Watch", "Huawei Band", "Huawei Watch GT", "Huawei Watch Fit" are trademarks of Huawei Technologies Co., Ltd.

NaviCast is an **independent third-party companion app**. It is **not affiliated with, endorsed by, or sponsored by** Google or Huawei.

---

*This policy is written in plain English. The Vietnamese version is at [privacy-policy-vi.html](privacy-policy-vi.html). Both versions are legally equivalent; in case of disagreement, the Vietnamese version controls for users in Vietnam, the English version controls elsewhere.*
