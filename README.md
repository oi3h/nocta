# Nocta

The matte-black card wallet for role-play. **Sample money only:** Nocta isn't a bank and can't hold, send or receive real money.

- **Website:** https://oi3h.github.io/nocta/
- **Web app:** https://oi3h.github.io/nocta/app/
- **Downloads:** [latest release](https://github.com/oi3h/nocta/releases/latest)

## This repository
It hosts the website on GitHub Pages, served from the root of `main`.

| Path | What it is |
| --- | --- |
| `index.html` | The website: one page, no build step, no outside requests |
| `app/` | The Nocta web app (bundled fonts, strict content security policy) |
| `assets/` | Fonts, screenshots and icons |
| `404.html` | The page-not-found page |
| `og.png` | The image shown when the link is shared |

The Windows and Linux builds are attached to each GitHub release, not stored in the repository. The download buttons point to `releases/latest/download/<file>`, so they always fetch the newest release. Every release must use these file names:

- `Nocta-Setup.exe`
- `Nocta-win-x64.zip`
- `Nocta-x86_64.AppImage`
