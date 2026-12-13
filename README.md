<p align="center">
  <img src="images/banner.jpg" alt="NG Stream Widgets: a webcam picture with the stream overlays floating above it in layers (tip banner, tip menu request, rating, room chat and confetti), next to the Custom theme editor with its colours, effects and text size, over a neon grid at night" width="100%">
</p>

# NG Stream Widgets

Tips, ratings, the dare wheel, slots and dice on **webcammodels.com / cammedia.com** usually show up as small text lines in the room. NG Stream Widgets turns them into animated overlays right on your camera picture, so your viewers see them too.

**You decide what shows up.** Switch ratings, tips, the room chat and chat games on or off one by one, and use the Dark theme or make your own look with the Custom theme.

It's a Chrome extension, so you don't need OBS or any other streaming software.

### Step 1: [Download NG Stream Widgets](https://github.com/neongreycodes/ng-stream-widgets/releases/download/v1.0.4/ng-stream-widgets-extension-v1.0.4.zip)

Needs Google Chrome (Mac or Windows), a webcam and your account on the site.

### Step 2: **[Install guide](docs/install.md)**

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

- **Be right back:** one switch covers your camera with an away screen. Tips and games that come in meanwhile wait and play in order when you're back. If you like, switch on **Show Your Support** and the away screen shows what powers your overlay.
- **One thing at a time:** overlays queue up instead of piling on top of each other.
- **Better picture and sound:** Select your broadcasting quality from HD to SD and the site's voice filter is off, so music sounds like music and not like a phone call.

## Make it your own: the Custom theme

Dark is the standard look, with the moving neon glow and confetti. If you want different colours or a lighter look, build your own with the Custom theme.

In the side panel under **Theme**, click **Edit Custom theme**. A live preview of your overlay opens in a new tab, with the controls in the side panel next to it:

- **Colours:** accent, surface, background, grid, text and chat text
- **Effects:** the glow animation and confetti on or off, with **Play** to try the confetti in the preview
- **Text size:** small, medium or large
- **Layout:** move the left column and the banners away from the edges, and choose how many chat lines show on stream
- **Avatar:** upload any photo for your avatar circles on stream (tip menu, Dare Wheel, game wins and Be right back). The middle is cropped to a square, and **Remove** brings back your site avatar

The preview changes as you go. Your stream gets the new look when you click **Save**. Be right back takes your Custom theme colours too.

Your whole setup, Custom theme included, fits in one settings file: **Export** and **Import** at the bottom of the side panel. Handy after a reinstall or on another computer.

## How it works

The extension opens a small **stage** window: your webcam with the overlays on top. You share it once, and the site receives it as a camera called "NG Stream Widgets". Everything else, from going live to Be right back, you control in Chrome's side panel next to the site.

## Your stuff stays yours

No accounts, no tracking, no analytics. Everything runs in Chrome on your computer.

- **Sites:** only webcammodels.com / cammedia.com. It reads the public room for tips and ratings and adds the Streaming Controls button, hence Chrome's "read and change your data" note.
- **Camera:** goes to the site like any webcam. Nothing else gets it, nothing is recorded.
- **Microphone:** stays the site's own. Only the voice filter is turned off.
- **Online:** besides the site, only avatars for the banners and an update check on this page (every 6 hours at most).
- **Settings:** stay in Chrome on your computer, your avatar picture included, and in a file only if you **Export** them.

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
