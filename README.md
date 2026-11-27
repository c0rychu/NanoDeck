<img src="fig/icon.webp" width="128" alt="NanoDeck icon">

# NanoDeck

NanoDeck is a small, native Mac app for the Elgato Stream Deck MK.2.

<img src="fig/nanodeck-app.webp" alt="The NanoDeck editor: the deck in the middle, the selected key's settings on the right">

## Downloading
<!-- **[Download NanoDeck.dmg](https://github.com/c0rychu/NanoDeck/releases/latest/download/NanoDeck.dmg)** (latest release) -->

Open the DMG and drag NanoDeck to Applications. It's signed and notarized by Apple, so it opens without a warning.

You need:
- macOS 26 or later, on Apple silicon or Intel.
- A Stream Deck MK.2. Other models aren't supported yet.

NanoDeck lives in the menu bar. Choose Edit Layout… there to set up your keys.

## What a key can do
- Open an app, a file, or a website.
- Run a Shortcut from the Shortcuts app. Anything NanoDeck can't do itself, a Shortcut probably can.
- Switch pages and profiles, and change the deck's brightness.
- Show a clock.
- Mute Zoom, or raise your hand (beta). The key shows Zoom's real state: red when you're muted, green when you're live.
- Send a keyboard shortcut, like ⌘K, to the app in front or to one app you choose.

Flip the switch on top of the deck to Live, and the deck becomes a small window of its own. Click its keys like the real ones.

<img src="fig/nanodeck-virtual.webp" width="603" alt="The Live deck: a small window showing the Stream Deck's keys, which you can click">

No Stream Deck at hand? The Virtual Deck works on screen, so you can try everything without one.

## Permissions
NanoDeck only asks for access to USB devices.

The Zoom and Send Keystroke keys are the one exception. They need Accessibility: the Zoom keys read Zoom's menu and press its buttons, and Send Keystroke sends your shortcut. NanoDeck asks only when you press Allow Access on one of these keys. You can turn it off any time in System Settings ▸ Privacy & Security ▸ Accessibility.

## Updating
NanoDeck doesn't update itself yet. To hear about new versions, click Watch ▸ Custom ▸ Releases at the top of this page.

## Reporting a bug
Open an [issue](https://github.com/c0rychu/NanoDeck/issues). Please include:
- NanoDeck's version (select the app in Finder ▸ Get Info),
- your macOS version,
- what you did, what you expected, and what happened.

This repo holds releases and issues. The source code isn't public.

## Uninstalling
Quit NanoDeck from its menu bar icon, then drag it from Applications to the Trash. Your layouts stay in `~/Library/Containers/page.gwlab.nanodeck`; delete that folder too to remove them.

---

NanoDeck is an independent app. It isn't made by or affiliated with Elgato.
