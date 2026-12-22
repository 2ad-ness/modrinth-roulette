```markdown
# 🎲 Modrinth Roulette

A fast, zero-dependency, single-file web app for discovering random Minecraft projects—mods, resource packs, data packs, shaders, modpacks, and plugins—straight from the live [Modrinth API](https://docs.modrinth.com/).

## ✨ Features

- **Live Random Discovery:** Pulls real Minecraft projects directly from Modrinth in your browser—no backend required.
- **Project Type Filters:** Roll across `All`, `Mods`, `Resource Packs`, `Data Packs`, `Shaders`, `Modpacks`, and `Plugins` with accurate type badges.
- **Dynamic Loader Dropdown:** Automatically adapts to the selected project type and hides when not applicable (`Mods`/`Modpacks`: `Fabric`, `Forge`, `NeoForge`, `Quilt`; `Shaders`: `Canvas`, `Iris`, `OptiFine`, `Shader vanilla`; `Plugins`: `Paper`, `Spigot`, `Bukkit`, `Folia`, `Purpur`, `Sponge`).
- **Custom Version Combobox:** Type any exact Minecraft version or pick from popular presets (including `26.4`, `1.21.4`, `1.21.1`, `1.20.1`, and more).
- **Vibe Filter:** Switch between `Total Chaos`, `Popular Hits`, `Hidden Gems`, and `Brand New`.
- **Gallery Previews:** Displays a featured 16:9 preview image with captions and a clickable thumbnail strip fetched live from Modrinth.
- **Roll History:** Keep track of your recent rolls so you never lose a cool project you just skipped.
- **Keyboard Shortcuts:** Hit `Space` or `R` to roll instantly, or `Esc` to close open menus.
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
| `Space` / `R` | Roll a new random project |

## 🛠️ Built With

- Gemini **Auto Mode**, **Free Tier**
- Vanilla **HTML**, **CSS**, and **JavaScript**
- [Modrinth API](https://docs.modrinth.com/) (public, client-side requests)

## ⚠️ Disclaimer

Modrinth Roulette is an unofficial fan-made discovery tool and is not affiliated with or endorsed by Modrinth or Mojang.

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

```
