# Troubleshooting

Usually everything just works. If something doesn't, the fix is most likely here.

| What you notice | What to do |
| --- | --- |
| No **Streaming Controls** button on the site | Reload the page. Still nothing? Check in `chrome://extensions` that NG Stream Widgets is switched on. |
| The camera list is empty | Click **Open stage** in the side panel, so the stage can ask Chrome for your camera. On a Mac, also allow Chrome under **System Settings → Privacy & Security → Camera**. |
| **Go Live** is greyed out | Share the stage first, and make sure the site is open and you're logged in. |
| Viewers see your plain camera | The stage isn't shared (anymore). Click **Show stage**, then **Share this tab** again. |
| Tips show, but slots and dice don't | Only wins show, a losing roll or spin doesn't. If your wins don't show either, the extension needs your username. Click the NG icon and check **Username**. If it's missing, type it under **Options**. |
| The stage and side panel closed by themselves | The page reloaded or the site disconnected you. Click **Streaming Controls** and share the stage again. |
| The chat stopped after you updated or reloaded the extension | Reload the site's page to reconnect it. |
| The Light theme is gone and your overlay is Dark | Light was removed in 1.0.3. Build a lighter look with **Edit Custom theme** under **Theme**. |
| The Glow Animation and Confetti switches are gone | They moved into the Custom theme: **Edit Custom theme** under **Theme**, then **Effects**. |
| Your Custom theme changes don't show on stream | Click **Save** in the Custom theme, and check that **Theme** is set to **Custom**. |
| **Import** is greyed out | Import is locked while you're live. Stop the stream first. |
| Your uploaded avatar picture doesn't show | The picture only shows on the Custom theme. Dark always uses your avatar from the site. Also click **Save** after uploading. |
| Your avatar picture doesn't make faces | That's expected: an uploaded picture is static. The circle still moves and glows. |
| The **1080p** tab is dimmed | Your screen is too small for 1080p. The stage window needs a screen bigger than full HD at normal scaling, so you get 720p. Retina Macs and larger screens keep 1080p. |

Still stuck? Open an **[issue](https://github.com/neongreycodes/ng-stream-widgets/issues)** and describe what you see.

---

[← Back to the start](../README.md) · [Install guide](install.md)
