# Nightfall: Dark Fantasy Console Home

A single-file, console-style gaming home screen (Xbox/PlayStation-inspired) with a dark fantasy look.
No build step and no dependencies. The only external request is the Google Fonts stylesheet, which falls back to system fonts.

## Features
- Featured game hero that follows focus (artwork, glow color, description, progress)
- Horizontal game tiles, recently played, achievements, friends online
- Left navigation rail (collapses to a bottom bar on phones)
- Quick settings panel: embers, reduced motion, vibration, subtitles, brightness, volume
- Controller-first navigation via the Gamepad API, plus keyboard and touch

## Controls
| Input | Action |
|---|---|
| D-pad / left stick / arrow keys | Move focus |
| A / Enter | Select |
| B / Esc | Back / close |
| Y / S | Quick settings |
| LB / RB | Scroll page up / down |

## Run locally
Open `index.html` in a browser, or run `python3 -m http.server` in this folder.

## Publish on GitHub Pages
1. Push this folder to a new GitHub repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, then select `main` and `/ (root)`.
4. Save. The site appears at `https://<your-username>.github.io/<repo-name>/`.

## Customize
Games are defined in the `G` array near the top of the script in `index.html` (name, genre, hue colors, accent, description, progress, hours).

## License
MIT
