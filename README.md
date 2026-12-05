# NG Stream Widgets

Hey, I'm **Neon Grey** 💜 I stream on **webcammodels.com / cammedia.com**, and I wanted my stream to look like *mine*: neon banners when someone tips, stars flying for a good rating, the dice and slots right on my picture. Now it all lives in one little browser extension, and I'm sharing it with you.

**No streaming app, no OBS, no setup marathon.** Install the extension, click **Streaming Controls** on the site, and go live with your chat on your camera.

### ⬇️ [Get the latest release](https://github.com/neongreycodes/ng-stream-widgets/releases/latest)

Under *Assets*: `ng-stream-widgets-extension-….zip`. **What's new** is always in the release notes on that page. Made for **Google Chrome** on your computer (Mac or Windows).

## How it works

The extension opens a small **stage** window: your webcam, with your chat's moments on top. You share that window once, and the site gets it as your camera, a camera called **"NG Stream Widgets"**. Your viewers see your picture with the overlays; you keep chatting on the site as always.

Everything is steered from Chrome's **side panel**, right next to your chat: three steps to go live, your microphone, Be right back, and your setup.

## Your chat, on your stream

| When… | your stream shows |
| --- | --- |
| someone **tips** | a banner with their animated avatar, confetti, and the **Latest Tip** card |
| someone gives you **5 stars** | a rating banner with stars, and the **Latest Rating** card |
| someone buys from your **tip menu** | "neonwonderland requested Wave hello · 40 tokens", confetti included |
| someone spins your **dare wheel** | the **Dare Wheel**: you're the dial, a neon light circles you, and the chat's dare rises in under you 😎 |
| you spin the **slots** or roll the **dice** | the game right on your picture, with your avatar in front |
| your **room chats** | a chat box with avatars and the site's emojis (private messages never show) |

**And:**

- **Be right back:** one switch covers your camera with a full away screen (with your room chat on it, if you like). Tips and games that come in meanwhile wait and play in order when you're back.
- **No pile-ups:** everything waits its turn, so every moment gets its own spotlight.
- **Two looks:** Dark (neon at night) and Light (the same street by day).
- **Four switches:** Ratings, Tips, Chat and Chat games. Only show what you want.
- **A better picture:** the extension asks your camera for HD (720p, 30 fps), and switches off the site's voice filter, so music sounds like music and not like a phone call.

## Install

Unzip, load it in Chrome, done. Then three clicks every time you go live. **[→ The install guide](docs/install.md)**

## 🔒 Your stuff stays yours

No accounts, no tracking, no analytics, no app. Everything happens in your browser:

- The extension only works on **webcammodels.com / cammedia.com**. That's why Chrome says it can *"read and change your data"* there: it reads your chat to know who tipped, and adds the Streaming Controls button to your webcam bar.
- Your **camera picture** goes to the site exactly like any webcam would, through the site's own broadcast. Nothing else gets it, nothing is recorded.
- Your **microphone** stays the site's own: the extension never touches what you say, only the voice filter setting.
- Only two little things go online besides the site itself: **avatars** from the site's own avatar server (for the banners), and a peek at this page for **updates** (at most every 6 hours).
- Your settings (camera, look, switches, the latest tip and rating) stay in Chrome on your computer.

*My lawyer just cleared his throat, so: this describes what the extension does, it is no legal promise in the actual sense.*

## Something off?

| Problem | What to do |
| --- | --- |
| No **Streaming Controls** button on the site | Reload the chat page. Still nothing? Check in `chrome://extensions` that NG Stream Widgets is on. |
| The **camera list** is empty | Click **Open stage** in the side panel: the stage asks Chrome for your camera. On a Mac, Chrome also needs **System Settings → Privacy & Security → Camera**. |
| **Go Live** is greyed out | Share the stage first (step 2), and make sure the chat page is open and you're logged in. |
| The site shows your **plain camera** | The stage isn't shared (anymore). Click **Show stage**, then **Share this tab** again. |
| Tips show, but **slots and dice don't** | The extension needs your chat name. Click its icon: is your name under **Username**? If not, type it under **Options**. |
| The stage and the side panel **closed by themselves** | The chat page reloaded or the site disconnected you. Click **Streaming Controls** and share the stage again. |

## Talk to me 💬

- **Bugs:** open an [issue](https://github.com/neongreycodes/ng-stream-widgets/issues), or DM me on webcammodels.com when I'm online, Fan Mail when I'm offline.
- Using it on your stream? Show me, I'd love to see it! 💜

No question is too small, beginners are very welcome. Be kind: everyone is welcome here, whoever you are. 🌈

---

Uses the Inter Display font (SIL OFL 1.1), Font Awesome 4.7 (SIL OFL 1.1 / MIT), canvas-confetti (ISC), Magic UI's Retro Grid (MIT) and audiocn's Electric Bar Visualizer by OrcDev (MIT). Their license files are inside the extension's folder.

Made with love (and too much neon) by Neon Grey. 💜
