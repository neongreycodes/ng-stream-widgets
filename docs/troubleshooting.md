# Troubleshooting

Usually everything just works. If something doesn't, the fix is most likely here.

| What you notice | What to do |
| --- | --- |
| No **NG Stream Widgets** button on the site | Reload the page. Still nothing? Check in `chrome://extensions` that NG Stream Widgets is switched on. |
| The camera list is empty | Click **Allow camera** in the Stream panel. On a Mac, also allow Chrome under **System Settings → Privacy & Security → Camera**. |
| The NG icon asks you to connect | On the on-air tab, press **Alt+Shift+L** (**Option+Shift+L** on a Mac) or click the NG icon. Chrome only lets the extension capture that tab after this press. |
| **Go Live** is greyed out | Click **Connect** first, and make sure the site is open and you're logged in. |
| Viewers see your plain camera | The site's webcam bar says **Plain camera**: the on-air tab isn't connected. Click **Connect** (or **Connect again**) and press **Alt+Shift+L** on the on-air tab. |
| The broadcast ended by itself | The on-air tab was closed. Click **Connect again**, then **Go Live**. |
| Tips show, but slots and dice don't | Only wins show, a losing roll or spin doesn't. If your wins don't show either, reload the site while logged in, so the extension can read your username. |
| The goal doesn't count | It counts while the on-air tab runs, so **Connect** first. Tips from before you switched the goal on don't count. |
| The chat stopped after you updated or reloaded the extension | Reload the site's page to reconnect it. |
| Dark and Custom are gone | Since 2.0.0 there's one look, **Neon Noir** by default, which looks like Dark did. Your Custom colours carried over. Change it in **Features & Design → Look**, then **Save**. |
| Your changes don't show on stream | Click **Save** in Features & Design. |
| **Import** is greyed out | Import is locked while you're live. Stop the stream first. |
| Your picture doesn't show in the avatar circles | Upload it in **Features & Design → You**, then **Save**. |
| Your picture doesn't make faces | That's expected: an uploaded picture is static. The circle still moves and glows. |
| The **1080p** tab is dimmed | Your screen is too small for 1080p, so you get 720p. Retina Macs and larger screens keep 1080p. |
| Show Your Support is gone | It was removed in 2.0.0. Be right back keeps its own screen. |

Still stuck? Open an **[issue](https://github.com/neongreycodes/ng-stream-widgets/issues)** and describe what you see.

---

[← Back to the start](../README.md) · [Install guide](install.md)
