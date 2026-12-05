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
**Last updated**: 2026-11-27

---

## 1. Summary

**Using an iPhone? Section 2c applies to you.** The rest of this summary describes the Android app.

NaviCast is an Android companion app that forwards turn-by-turn navigation icons from your phone to your paired smartwatch. It supports Huawei and Amazfit watches.

**Notification content — the turn text, addresses, ETA and place names NaviCast reads — is never collected, stored, or transmitted off your device, on any tier.** It is processed locally and discarded.

Two things can leave your phone: **what you type into place search**, with an approximate position (all tiers, section 2d), and **location** — once you enable the live map (Ultimate tier) or the speed / speed-limit / camera-warning readout shown while Google Maps guides you (all tiers). Both are covered in section 2b. Neither is stored on a NaviCast server.

If you read nothing else, read this:
- ❌ No user accounts, no login.
- ❌ No analytics, no tracking, no advertising.
- ❌ No notification content (text, addresses, ETA, place names) is ever uploaded, stored on a server, or shared with third parties.
- ❌ No contacts, microphone, camera, SMS, or storage access.
- ⚠️ **Location** — optional, and only if you grant it yourself: for the live map (Ultimate tier), and for the speed limit / camera warnings / road signs / route line shown while Google Maps guides you (all tiers). See section 2b.
- ⚠️ **Place search** — the term you type and an approximate position are sent to find places, and are not stored. See section 2d.
- ✅ Reads Google Maps notifications (only) on your device, converts them to a watch-friendly notification, and hands it to the paired watch.
- 💳 NaviCast is free to try. After a free trial period, a **one-time in-app purchase** unlocks the app permanently. The purchase is processed entirely by **Google Play Billing** — NaviCast never sees, handles, or stores your payment-card details, and no purchase is tied to any account we hold (we hold none).

---

## 2. Data we collect

NaviCast collects **no personal data** — no name, account or device identifier. Only place searches (section 2d) and location (section 2b) leave your device, and neither is stored on a NaviCast server. Specifically:

| Data type | Collected? | Notes |
|---|---|---|
| Personal identifiers (name, email, phone, account ID) | ❌ No | App has no account system |
| Location | ⚠️ Yes — optional, you grant it | Powers the live map and standalone navigation (Ultimate tier), and the speed limit, camera warnings, road signs and route line shown while another nav app is guiding you (all tiers). Coordinates are sent to map service providers. See section 2b |
| Place-search terms | ⚠️ Sent, not stored | The term you type and an approximate position, to find places. See section 2d |
| Contacts, SMS, call logs | ❌ No | These permissions are **not requested** |
| Notification content (Google Maps maneuver text, addresses) | ⚠️ Read only on-device | Used only to render an icon + distance label on a local notification. Never persisted, logged, or transmitted. |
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

NaviCast requests location **only when you turn on a feature that needs it**, and the core of the
app — relaying navigation icons to your watch — works fully without it. There are two such
features:

**(a) The live map and standalone navigation — Ultimate tier.** Location is used to:
- centre the map on where you are, and render the map image sent to your watch;
- compute the route and the distance to the next turn;
- turn coordinates into place names when you search for or share an address.

**(b) Speed limit, camera warnings, road signs and the route line while another nav app (Google
Maps) is guiding you — all tiers.** These appear in the on-screen speed bubble and/or on your
watch face. Location is used to:
- work out your current speed and compare it with the road's speed limit;
- measure the remaining distance to the nearest speed camera or road sign;
- draw the simulated route line on the watch face.

Speed-camera and road-sign positions live **on your phone** — nothing is queried for that.

**Your coordinates are sent to map service providers**, solely for those purposes, and only while
you are actively navigating:

| Service | Receives | Purpose |
|---|---|---|
| Map data | the map area around you | map tiles |
| Routing | origin and destination | route calculation |
| Place search | coordinates or a search term | place search and reverse geocoding |
| Speed limit | the last few positions along the road you are on | read that road's speed limit |

These requests do not carry your name, an account or any identifier created by NaviCast. Like any internet service, these providers can see your IP address.

Apart from the place-search server (section 2d), NaviCast has **no server of its own**, keeps **no location history** anywhere but on your device,
and **never uses location for advertising, analytics, or profiling**.

**Background location ("Allow all the time") on Android.** In case (b) Google Maps is the app in
front of you, so NaviCast sits in the background — and Android only gives a backgrounded app a
location fix once you have chosen "Allow all the time". NaviCast therefore **does** request this
permission, but:
- it is **optional** — you grant it yourself in NaviCast's settings; the app never turns it on for
  you, and never withholds a feature to pressure you into granting it;
- it is used **solely for case (b)**, and nothing else;
- without it the app still works; you just have to open NaviCast once at the start of each trip;
- the fixes obtained are **never** sent to us, never written to a log, and not retained once they
  have produced the number currently on screen.

Location runs only after you press **Start** (case a), or while another nav app is actually guiding
you (case b); it stops the moment you press **Stop** or that app ends the trip. Turning the map
off, turning the speed bubble off, or revoking the location permission in Android Settings, ends
this completely.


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

We do **not** request: contacts, SMS, microphone, camera, storage, Bluetooth or phone state.

We **do** request **precise location** and **background location** ("Allow all the time"). Both are **optional** — only if you turn on a feature that needs them, and the app still works if you decline. See section 2b.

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
- ✅ **Map service providers** — the Ultimate tier on Android, the iPhone app, and the speed-limit lookup (all tiers). Used for map tiles, routing, speed limits and place search. These receive your coordinates as described in section 2b.
- ✅ **Cloudflare** — network provider in front of NaviCast's place-search server. See section 2d.

**Google Play Billing.** When you choose to buy, NaviCast hands you off to the Google Play Store app, which collects and processes your payment entirely on its side. NaviCast only learns whether the unlock succeeded — never your card number, billing address, or any payment instrument. Google's handling of that payment data is governed by **Google's Privacy Policy** (https://policies.google.com/privacy), not by us.

On Huawei watches, directions reach the watch as an ordinary notification forwarded by **Huawei Health**, or through the NaviCast watch app over the connection Huawei Health manages.

Besides Huawei watches, NaviCast supports **Amazfit watches running Zepp OS**, through a small NaviCast mini program from the Zepp Store. Directions pass from the NaviCast app to the Zepp app on the same phone, protected by a pairing code you enter once, and the Zepp app sends them to your watch over Bluetooth. **No navigation data is sent to any server of ours, and NaviCast uses no Zepp cloud service.** What is passed is the current turn, the distance to it, the street name, the arrival time and, on the Ultimate tier if you enabled the map, the map image or route line.

The mini program only reads the watch's screen size and shape, and keeps your display choices on the watch (language, battery saver, vehicle type, and that you accepted the privacy notice). It **does not request and cannot read** location, heart rate or any other health sensor, and it has no network access of its own. Uninstalling the mini program or the phone app removes everything NaviCast kept.

---

## 5. Data sharing

Apart from the cases below, we share **no data with anyone**, and nothing else leaves your device. **Notification content is never transmitted anywhere, under any tier.**

Specifically:
- We do not sell your data.
- We do not share with advertisers.
- We do not share with analytics providers.
- We do not share with law enforcement (we have no data to provide).

The first exception is **location** (section 2b): while you are navigating — with NaviCast itself, or with another nav app once you have turned the speed readout on — your coordinates go to the map service providers described in section 2b so they can return map tiles, a route, and place names. Those services are operated by third parties under their own privacy policies. We send them nothing but the coordinates and search terms needed for the request — no identifier, no account, no notification content. Place searches, on every tier, go to NaviCast's own search server, which does not keep them (section 2d).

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
- Notification content is processed **on-device only**. The only NaviCast server is the place-search server (section 2d), which keeps no search terms, coordinates or IP addresses.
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
