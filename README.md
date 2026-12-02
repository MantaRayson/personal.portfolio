# Alessandro Fonti · Portfolio

**Live at [alessandrofonti.com](https://alessandrofonti.com)**

Personal portfolio of Alessandro Fonti: aerospace engineering graduate, product management at Biesse S.p.A., singer and producer with the band Variance, and visual designer.

## What's inside

The site opens on a live orbit view: a globe drawn from real coastlines, with the actual day/night line from the sun's current position and two CubeSats on a dawn-dusk sun-synchronous orbit. It is the orbit studied in my thesis for the Innovator mission. Six chapters follow:

| | Chapter | Content |
|---|---|---|
| 01 | Career | Product management at Biesse S.p.A. |
| 02 | Mission | Research internship at C.I.R.I. Aerospace on the Innovator CubeSat mission, and education |
| 03 | Life | Interests and passions |
| 04 | Visual | Artwork gallery |
| 05 | Music | Variance and studio work |
| 06 | Contact | Email, LinkedIn, GitHub |

Each chapter has a small interactive animation tied to its subject: a CNC head cutting nested parts, two satellites drifting apart, a constellation of passions, an editable pen-tool path, a session view with a movable playhead, and a satellite uplink.

## How it's built

- One `index.html` file with plain HTML, CSS and JavaScript: no framework, no build step, no dependencies to install.
- All animations are drawn on `<canvas>`. They only run while they are on screen and respect the "reduce motion" system setting.
- Images live in `assets/`.
- Fonts: Fraunces, Archivo and JetBrains Mono, from Google Fonts.

## Run it locally

Open `index.html` in a browser. That's it.

## Deployment

Every push to `main` publishes the site to GitHub Pages through the workflow in `.github/workflows/static.yml`. The domain is served through Cloudflare.

## Credits

- Coastlines: [Natural Earth](https://www.naturalearthdata.com/) 1:110m land, public domain, via [world-atlas](https://github.com/topojson/world-atlas).
- The orbit on the homepage is illustrative, not mission data.

## Rights

© 2026 Alessandro Fonti. The artwork, photos and music covers in `assets/` are my own work and are not licensed for reuse.
