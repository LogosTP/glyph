<!-- SPDX-License-Identifier: AGPL-3.0-or-later -->
# Privacy Policy — Glyph (iOS)

_Last updated: 2026-07-16._

## Summary

Glyph **collects nothing off your device**. There is no
analytics, no tracking, no advertising identifiers, and no account with us.

## What the app stores, and where

| Data | Where it is stored | Why |
|------|--------------------|-----|
| Saved server entries (host, port, connection settings) | On-device (UserDefaults) | To reconnect to the servers you add |
| MUD account email / password (direct mode, if you save them) | On-device (iOS Keychain) | To log in to the MUD server you chose |
| Relay URL | On-device (UserDefaults) | To connect to the relay you choose |
| Relay bearer token | On-device (iOS Keychain) | To authenticate to your relay |
| Remembered relay login (opt-in) | On-device (iOS Keychain) | So you don't retype it |
| Session transcript | On-device (app storage) | So your session history survives app restarts |
| Mute list / content-filter setting | On-device (UserDefaults) | Your moderation preferences |
| Aliases / triggers profiles | On-device (app storage) | Your per-server shortcuts |

All of these are **entered or generated on your device** and **stay on your device**.
They are never transmitted to the app's developer or to any third party. The app talks
only to **the MUD server you configure** (directly, over TLS) or to **the relay you
configure** (your own server, over HTTPS).

In direct mode your MUD login is sent **only to the MUD server you chose** — exactly as
if you had typed it into that game yourself. In relay mode, login to the MUD happens on
the relay. Nothing about your login is ever sent to us.

## What is sent to your MUD server or relay

When connected, the app streams the live session and sends the commands you type. That
traffic goes only to the MUD host or relay endpoint you entered. The server you connect
to (which you or a third party operate) is governed by its own operator's practices,
not by this app.

## Push notifications

The app registers with Apple's push service at launch. In this version no push content
is ever sent and the device push token is not transmitted to us or to any service.

## Data sharing & tracking

None. The app contains no third-party analytics, advertising, or tracking SDKs.
We do not sell or share any data because we do not collect any.

## Children

The app surfaces live user-generated chat from a MUD and carries an 18+ age rating.
It is not directed to children.

## Future AI features (not in this version)

A future version may add **AI-suggested role-play** ("RP Assist"). If and when it
ships, it would send session chat text to a third-party AI provider to generate
suggestions. That is **not present in this version**, is shown only as a
"Coming Soon" placeholder, and would require **an update to this policy and an
explicit in-app consent gate** before any text leaves the device or relay.

## Contact

Questions about this policy: **admin@intrust-security.com**.
