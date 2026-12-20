# Neon Wisteria

**A tree that grows itself.** One HTML file, 100% code. No images, no 3D models, no build step.

A glowing skeleton climbs out of the ground, turns into bark, drips open into hanging purple wisteria, then sheds petals and fireflies over a pond that mirrors the whole scene. The animation loops every 24 seconds.

<!-- Add a screenshot or GIF here once you have one:
![Neon Wisteria](preview.gif)
-->

## The four stages

| Stage | What happens |
|---|---|
| **skeleton** | A green "code" skeleton grows up from the seed, with pulses of light running along the branches. |
| **bark** | Real bark grows in behind the skeleton, with a glowing edge at the front. |
| **bloom** | Wisteria clusters open from the branch tips downward and sway in the air. |
| **drift** | Petals fall, fireflies appear, and ripples spread across the pond. |

The on-screen counters show how many branches and blossoms the tree has grown so far.

## Run it

You need a modern browser with WebGL and an internet connection (three.js loads from a CDN).

**VS Code (recommended)**
1. Install the **Live Server** extension.
2. Right-click `neon-wisteria.html` and choose **Open with Live Server**.

**Without VS Code**
Double-click `neon-wisteria.html`. It opens in your default browser.

**On the web (GitHub Pages)**
1. Rename `neon-wisteria.html` to `index.html`.
2. In your repo, go to **Settings → Pages**, choose the `main` branch and save.
3. Your page goes live at `https://<your-username>.github.io/<repo-name>/`.

## Controls

| Key or mouse | Action |
|---|---|
| Drag | Orbit around the tree |
| Scroll | Zoom in and out |
| `R` | Replay from the start |
| `Space` | Pause and resume |
| `H` | Hide all text (great for screen recordings) |

The camera flies by itself until you drag. Press `R` to give control back to the animation.

## How it works

- **The tree** is built by one recursive function, `grow()`. The trunk twists, forks into branches, and sprouts side shoots. Outer branches droop like real wisteria. It uses a seeded random generator, so you get the same tree every time.
- **Every point on every branch remembers how far it is from the root.** The skeleton, the bark and the blossoms all use that number to reveal themselves in a wave that follows the growth.
- **The skeleton and the flowers** are drawn with custom GLSL shaders. Each flower is a procedural five-lobed shape, so there are no textures.
- **The pond reflection** is a mirrored copy of the tree (scaled by -1 on the vertical axis) seen through a translucent dark water surface.
- **Petals and fireflies** are animated entirely on the GPU.
- **The glow** comes from bloom post-processing and ACES tone mapping.

## Make it yours

Everything lives in the `<script type="module">` block of `neon-wisteria.html`.

| Change | Where |
|---|---|
| A different tree | Change the `seed` number near the top. |
| Flower colors | Edit the hex list called `pal` (try pinks for a cherry-blossom look). |
| Fuller or sparser blossoms | Change the `.2` and `.32` in the line that starts with `for (const b of branches) if (b.depth >= 4)`. |
| Faster or slower animation | Change `LOOP` and the timing numbers on the first line of `setTime()`. |
| Smoother on a weak computer | Change `Math.min(devicePixelRatio || 1, 2)` to `1`. |

You can also open the browser console (F12) and type `seek(14)` to jump to any second of the animation.

## Built with

- [three.js](https://threejs.org/) 0.170.0 (loaded from jsDelivr)
- Plain HTML, CSS and JavaScript

## Credits

Made by **Ayush Roy**.
