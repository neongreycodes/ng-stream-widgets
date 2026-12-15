<p align="center">
  <img src="images/banner.jpg" alt="NG Stream Widgets: a webcam picture with the stream overlays floating above it in layers (tip banner, tip menu request, rating, room chat and confetti), next to the overlay's design controls with colours, effects and text size, over a neon grid at night" width="100%">
</p>

# NG Stream Widgets

Tips, ratings, the dare wheel, slots and dice on **webcammodels.com / cammedia.com** usually show up as small text lines in the room. NG Stream Widgets turns them into animated overlays right on your camera picture, so your viewers see them too. Set a stream goal and a pill on your picture fills up with every token.

**You decide what shows up.** Switch alerts, game wins, the room chat and the goal on or off one by one, and pick a look or make your own.

It runs in Google Chrome, in its own tab, so you don't need OBS or any other streaming software.

### Step 1: [Download NG Stream Widgets](https://github.com/neongreycodes/ng-stream-widgets/releases/latest/download/ng-stream-widgets-extension.zip)

Needs Google Chrome 116 or newer (Mac or Windows), a webcam and your account on the site.

### Step 2: **[Install guide](docs/install.md)**

Setup takes a few minutes, once.

## What shows up on your stream

| When… | your viewers see |
| --- | --- |
| someone tips | a banner with their animated avatar and confetti, and the **Latest Tip** card |
| someone gives you 5 stars | a rating banner with flying stars, and the **Latest Rating** card |
| someone requests something from your tip menu | "neonwonderland requested Wave hello · 40 tokens", with confetti |
| someone spins the dare wheel | the wheel spins on your picture and shows the dare it landed on |
| you win slots or dice | a winning banner animation with your avatar |
| people talk in the room | a chat box with avatars and the site's emojis (private messages never show) |
| you set a goal | a pill like "120 / 500 tokens" that fills up with every token, then **Reached** with confetti |

Also on board:

- **Be right back:** one click covers your camera with an away screen. Tips and games that come in meanwhile wait and play in order when you're back.
- **One thing at a time:** overlays queue up instead of piling on top of each other.
- **Better picture and sound:** pick your quality from 1080p to 480p, and the site's voice filter is off, so music sounds like music and not like a phone call.
- **Controls on the site:** while you're live, the site's webcam bar shows whether the overlay is on your stream, plus **Be right back**, **Mute** and **Stop Broadcast**. No need to leave the chat.
- **Shortcuts in any tab:** **Alt+Shift+B** for Be right back, **Alt+Shift+M** for your microphone.

## New in 2.0: the stream goal

Give your goal a title, a target and an icon, and a pill in the top-left corner of your picture shows the title and how far you are, like "120 / 500 tokens", with a bar that fills up.

- **Every token counts once:** tips, paid tip menu requests and paid dares.
- **Reached:** the pill says so, with confetti.
- **Your timing:** show it all the time, or every few minutes for a few seconds. It stays on screen during banners and the dare wheel.
- **Reset count** starts over whenever you want.

It's off until you switch it on in **Features & Design → Goal**.

## How it works

The **NG Stream Widgets** button on the site's webcam bar opens one tab next to the chat: your camera with the overlay on top, and the **Stream** panel beside it. Pick your camera and quality, click **Connect** once, then **Go Live**.

Connect opens a pinned tab, "NG Stream Widgets · on air". That's what your viewers see: your camera with the overlay and nothing else. It can stay in the background, just keep it open while you're live.

## Make it your own: Features & Design

Click **✦ Features & Design** under the Stream panel. Your overlay opens up as a stack of its layers, and you pick one to change it:

| Part | What's in it |
| --- | --- |
| **Goal** | title, target, icon, and how often it shows |
| **Alerts** | tips and ratings on or off, and where the banners sit |
| **Game wins** | dice and slots wins on or off |
| **Sidebar** | the room chat, how many lines, and where it sits |
| **Look** | the presets Neon Noir, Sunset and Lagoon, or your own colours, effects and text size |
| **You** | your own picture in the avatar circles |
| **Settings file** | **Export** and **Import** your whole setup |

**Try it** plays an example in the preview, never on stream. Nothing reaches your stream until you click **Save**.

## Your stuff stays yours

No accounts, no tracking, no analytics. Everything runs in Chrome on your computer.

- **Sites:** only webcammodels.com / cammedia.com. It reads the public room for tips and ratings and adds the **NG Stream Widgets** button and, while you're live, its controls, hence Chrome's "read and change your data" note.
- **Camera:** goes to the site like any webcam. Nothing else gets it, nothing is recorded. The extension only captures its own on-air tab, never your other tabs.
- **Microphone:** stays the site's own. Only the voice filter is turned off.
- **Online:** besides the site, only avatars for the banners and an update check on this page (once each time Chrome starts, or when you click **Check for updates**).
- **Settings:** stay in Chrome on your computer, your picture included, and in a file only if you **Export** them.

*The fine print, because someone always asks: this describes what the extension does, it's not a legal promise.*

## Help, bugs and ideas

- Something not working as expected? The **[troubleshooting page](docs/troubleshooting.md)** covers the usual suspects.
- Found a bug or have an idea? Open an **[issue](https://github.com/neongreycodes/ng-stream-widgets/issues)** (needs a free GitHub account).

No question is too small, and beginners are very welcome. Be kind: everyone is welcome here. 🌈

## Support

NG Stream Widgets is a passion project I build in my free time. If you like it and want to show some love and support further development, take a look at my wishlist.

[![🎀 Support: my wishlist](https://img.shields.io/badge/%F0%9F%8E%80%20Support-my%20wishlist-ff69b4)](https://throne.com/neongrey)

## Credits

- [Inter Display](https://rsms.me/inter/) font (SIL OFL 1.1)
- [Font Awesome 4.7](https://fontawesome.com/v4/) icons (SIL OFL 1.1 / MIT)
- [canvas-confetti](https://github.com/catdad/canvas-confetti) (ISC)
- Retro Grid by [Magic UI](https://magicui.design) (MIT)

Their license files are inside the extension's folder.

---

Made with a combination of too much coffee and sparkles. 🩷
