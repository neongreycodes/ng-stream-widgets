<p align="center">
  <img src="images/banner.png" alt="NG Stream Widgets: a webcam picture with the stream overlays floating above it in layers (tip banner, rating, tip menu, slots, dice, room chat and confetti), over a neon grid at night" width="100%">
</p>

# NG Stream Widgets

Tips, ratings, the dare wheel, slots and dice on **webcammodels.com / cammedia.com** usually show up as small text lines in the room. NG Stream Widgets turns them into animated overlays right on your camera picture, so your viewers see them too.

**You decide what shows up.** Switch ratings, tips, the room chat and chat games on or off one by one, and pick the Dark or Light theme to match the mood of your stream.

It's a Chrome extension, so you don't need OBS or any other streaming software.

### 1. Step: 💾 [Download NG Stream Widgets](https://github.com/neongreycodes/ng-stream-widgets/releases/download/v1.0.2/ng-stream-widgets-extension-v1.0.2.zip)

Needs Google Chrome (Mac or Windows), a webcam and your account on the site.

### 2. Step: **[install guide](docs/install.md)**

Setup takes a few minutes, once.

## What shows up on your stream

| When… | your viewers see |
| --- | --- |
| someone tips | a banner with their animated avatar and confetti, and the **Latest Tip** card |
| someone gives you 5 stars | a rating banner with flying stars, and the **Latest Rating** card |
| someone requests something from your tip menu | "neonwonderland requested Wave hello · 40 tokens", with confetti |
| someone spins the dare wheel | the wheel spins on your picture and shows the dare it landed on |
| you win slots or dice | a winning banner animation with your avatar shows up|
| people talk in the room | a chat box with avatars and the site's emojis (private messages never show) |

Also on board:

- **Be right back:** one switch covers your camera with an away screen. Tips and games that come in meanwhile wait and play in order when you're back.
- **One thing at a time:** overlays queue up instead of piling on top of each other.
- **Better picture and sound:** Select your broadcasting quality from HD to SD and the site's voice filter is off, so music sounds like music and not like a phone call.

## How it works

The extension opens a small **stage** window: your webcam with the overlays on top. You share it once, and the site receives it as a camera called "NG Stream Widgets". Everything else, from going live to Be right back, you control in Chrome's side panel next to the site.

## Your stuff stays yours

No accounts, no tracking, no analytics. Everything runs in Chrome on your computer.

- **Sites:** only webcammodels.com / cammedia.com. It reads the public room for tips and ratings and adds the Streaming Controls button, hence Chrome's "read and change your data" note.
- **Camera:** goes to the site like any webcam. Nothing else gets it, nothing is recorded.
- **Microphone:** stays the site's own. Only the voice filter is turned off.
- **Online:** besides the site, only avatars for the banners and an update check on this page (every 6 hours at most).
- **Settings:** stay in Chrome on your computer.

*The fine print, because someone always asks: this describes what the extension does, it's not a legal promise.*

## Help, bugs and ideas

- Something not working as expected? The **[troubleshooting page](docs/troubleshooting.md)** covers the usual suspects.
- Found a bug or have an idea? Open an **[issue](https://github.com/neongreycodes/ng-stream-widgets/issues)** (needs a free GitHub account).

No question is too small, and beginners are very welcome. Be kind: everyone is welcome here. 🌈

## Credits

- [Inter Display](https://rsms.me/inter/) font (SIL OFL 1.1)
- [Font Awesome 4.7](https://fontawesome.com/v4/) icons (SIL OFL 1.1 / MIT)
- [canvas-confetti](https://github.com/catdad/canvas-confetti) (ISC)
- Retro Grid by [Magic UI](https://magicui.design) (MIT)

Their license files are inside the extension's folder.

---

Made with a combination of too much coffee and sparkles. 🩷
