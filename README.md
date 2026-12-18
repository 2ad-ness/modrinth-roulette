# 🎲 Modrinth Roulette

A fast, zero-dependency, single-file web app for discovering random Minecraft mods straight from the live [Modrinth API](https://docs.modrinth.com/).

## ✨ Features

- **Live Random Discovery:** Pulls real Minecraft mods directly from Modrinth in your browser—no backend required.
- **Smart Filters:** Filter by mod loader (`Fabric`, `Forge`, `NeoForge`, `Quilt`) or switch the **Vibe** (`Total Chaos`, `Popular Hits`, `Hidden Gems`, `Brand New`).
- **Roll History:** Keep track of your recent rolls so you never lose a cool mod you just skipped.
- **Keyboard Shortcuts:** Hit `Space` or `R` to roll instantly.
- **Offline Fallback:** Still works gracefully if the API is temporarily unreachable.
- **Zero Build Step:** Everything lives in one clean HTML file—open it locally or host it anywhere static files are served.

## 🚀 Getting Started

### Run Locally
1. Clone or download this repository.
2. Open `index.html` in any modern web browser.

That's it—no `npm install`, no bundler, no server needed.

### Deploy to GitHub Pages
1. Push your code to a public GitHub repository with the main file named `index.html`.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, set the source to deploy from your `main` branch (`/ (root)`).
4. Save and wait a minute for your live URL.

## ⌨️ Controls

| Key / Control | Action |
| :--- | :--- |
| `Space` / `R` | Roll a new random mod |
| Loader Pills | Filter by `Fabric`, `Forge`, `NeoForge`, or `Quilt` |
| Vibe Dropdown | Switch between chaos, popular, hidden gems, and new mods |

## 🛠️ Built With

- Vanilla **HTML**, **CSS**, and **JavaScript**
- [Modrinth API](https://docs.modrinth.com/) (public, client-side requests)

## ⚠️ Disclaimer

Modrinth Roulette is an unofficial fan-made discovery tool and is not affiliated with or endorsed by Modrinth or Mojang.

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
