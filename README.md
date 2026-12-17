# Glint releases

Signed Android APKs of **Glint**, a live-tiles home screen for Android phones and tablets, and
**Glint Phone**, its companion dialer. This repository holds only the release builds; Glint's
source code is not public.

**Status:** active. New releases come out often, usually several a week.

## What Glint does

- A Start screen of live tiles that show what an app has to say (messages, media, weather,
  car, pictures and more), in any size from 1×1 to the full page.
- Stacks: several apps of one kind in one tile, opened as a grid.
- A media hub and media tile for what is playing on the phone and, with Home Assistant, on
  speakers and TVs in the house, including a TV remote.
- Home Assistant sign-in (OAuth, any Home Assistant user) for house tiles such as the doorbell,
  and optional pairing with [Hearth](https://github.com/theSiegs/Hearth) for kids' screen time.
- App list, search with a calculator, and a guided first-run setup.
- Glint Phone: a dialer with a keypad that matches names and numbers, and a spam check after calls
  from unknown numbers.

Each release's notes list what changed.

## Requirements

- Glint: Android 8.0 or newer.
- Glint Phone: Android 12 or newer.
- Home Assistant is optional; the house features need it.

## Install

1. Open the [latest release](https://github.com/theSiegs/glint-releases/releases/latest) on the
   phone and download both APKs (`glint-…apk` and `glint-phone-…apk`).
2. Open each one to install it. Play Protect may stop this: tap **Scan app**, then **Install**.
3. Set Glint as the home app when Android asks.

## Updates

Glint checks this repository's latest release and offers the update in the app; it keeps
Glint Phone up to date too. Every release is signed with the same key, and an update signed with
any other key is refused. The download is checked against the size and SHA-256 that GitHub
reports.

## Licence and credits

Glint © 2026 theSiegs. All rights reserved. Glint is proprietary: it may not be copied, modified,
redistributed or sold without the copyright holder's written permission.

Glint ships third-party libraries and fonts under their own licences (Apache 2.0, MIT, BSD, SIL
Open Font License); they are listed with their full texts in the app under
**Settings › About › Licenses**.
