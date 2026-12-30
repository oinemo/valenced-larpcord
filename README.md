# Larpcord for Valenced Android

> **Unofficial Valenced Android (JS-only) port of [`sp5-y/larpcord`](https://github.com/sp5-y/larpcord).**

Client-side local profile customization for Discord Android via [Valenced](https://github.com/Valenced/valenced): spoof your `@username`, badges, connections, member since date, avatar decorations, profile effects, and nameplates locally.

---

## Install in Valenced

Add this plugin repository URL inside Valenced:

```text
https://oinemo.github.io/valenced-larpcord/index.json
```

Then install **Larpcord** (`sp5y.larpcord`) from the repository list.

---

## Features

- **Custom `@username`** — spoof your handle in your profile, account settings, and optionally in chat messages (toggleable in Settings).
- **Badges** — hide owned badges and add spoofed badges (with boost/HypeSquad exclusive-group rules and native PNG/WebP icons).
- **Decorations** — browse and search Discord Collectibles Shop for Avatar Decorations, Profile Effects (Banner), and Nameplates, or hide your real ones locally.
- **Member Since** — override your account creation date (`YYYY-MM-DD`).
- **Connections** — rename or hide real linked accounts, and add fake connections (including `domain`).

---

## Credits & Disclaimer

- **Original Plugin & Author:** **sp5** ([`https://github.com/sp5-y/larpcord`](https://github.com/sp5-y/larpcord))
- This repository is an **unofficial, AI-assisted port** for Valenced Android. All credit for the original concept, features, and logic belongs to **sp5-y**.
- The upstream `sp5-y/larpcord` repository does not ship a `LICENSE` file; no separate license is claimed over the original work.
- **Takedown Notice:** If you are the original author (`sp5-y`) and would like this unofficial port removed or modified, please open an issue or reach out and it will be taken down promptly.
- Client-side only — nothing is sent to Discord's servers; only you see the changes.

---

## Building Locally

```bash
npm install --ignore-scripts
npm run lint:types
npm run build
npm run package
npm run generate-index
```
