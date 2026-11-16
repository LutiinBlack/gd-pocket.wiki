# GD Pocket — English

<p><img src="https://raw.githubusercontent.com/wiki/LutiinBlack/gd-pocket/images/logo.png" alt="GD Pocket logo" width="90"></p>

**The pocket GDScript editor for Godot, linked to your GitHub repositories.** Read, edit and send the scripts of a **Godot 4** project from a **phone or tablet**, straight into a GitHub repository. It's an installable web app (PWA): no store, no account, no server. The app is fully available in English (Settings › 🎨 Display › Language).

[Open the app](https://lutiinblack.github.io/gd-pocket/) · [Presentation (PDF)](https://lutiinblack.github.io/gd-pocket/presentation/GD_Pocket_presentation_EN.pdf) · [Security](https://github.com/LutiinBlack/gd-pocket/blob/main/SECURITY.md)

## Install
- **Android (Chrome):** open the address, tap **📲 Install the app**.
- **iPhone / iPad (Safari):** Share › **Add to Home Screen**. The installed app has its own storage: enter your settings and token there.

## Connect a repository
1. Create a **fine-grained** token on GitHub: <https://github.com/settings/personal-access-tokens/new> — only the repositories you need, **Contents: Read and write**, with an expiry date.
2. In the app: **📁 › Settings › 📦 GitHub repositories** → owner, repository name, branch (empty = default), **＋ New token…**, then **Save and test**.

## Main features
- **Editor:** Godot 4 colors, autocompletion, live errors (red ●), changed lines (orange ●), outline ☰, search and replace, tabs.
- **Key bar:** 🧩 code templates (25 built-in + ⭐ your own), 🎯 go to definition (also F12 / Ctrl + click) and 📘 Godot docs (description, parameters, type of any Godot name, kept offline), your own symbols (Settings › ⌨️ Keys), **Sel** (arrows extend the selection), arrows, handy GDScript characters. Double tap = a word, triple tap = a line.
- **Tabs:** long press then drag to reorder; **⛶ full screen** hides the header.
- **Unknown names** underlined in orange (a doubt, not an error); **project-wide search**.
- **GitHub:** check before sending (diff, errors, commit message), several tabs in one commit, history 🕘, create / rename / move / delete (with Godot's `.uid`; `preload()` paths fixed), conflict detection.
- **Offline:** prepare an offline copy, keep working, then **Sync** when Internet is back (↑ send mine / ↓ take GitHub's, conflicts flagged ⚠).
- **Settings:** several repositories and shared tokens, display options, 💾 settings backup (never the token values), 🐞 report a problem via GitHub Issues, bubble tutorial.

## Your token's security
Kept only on your device and only sent to `api.github.com` over HTTPS. No server, no account, no analytics. Lost phone: revoke the token on GitHub.

---
Designed, directed and tested by Lutiin Black, developed with the help of Claude (AI) · MIT license
