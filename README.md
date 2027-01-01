# G6 V7.0 — Project Overdrive

A static, GitHub Pages-ready command center prototype.

## Deploy with GitHub Pages
1. Create a new GitHub repository (for example `g6-v7-command-center`).
2. Upload the contents of this folder to the repository root. Make sure `index.html` is at the root, not inside another nested folder.
3. Commit the files.
4. Open **Settings → Pages**.
5. Under Build and deployment, choose **Deploy from a branch**, branch `main`, folder `/(root)`, then Save.
6. Wait for GitHub Pages to publish the site.

## Current working features
- Six division workspaces and central dashboard
- Add/edit/delete project records
- Add/edit game profiles
- Campaign-ready navigation foundation
- Knowledge notes
- Universal search across saved records
- Activity log
- G6 Arcade URL library with iframe launch and open-in-new-tab fallback
- JSON backup export and import
- Local browser persistence using `localStorage`

## Important limitations
- User data is stored in the current browser/device. It does not automatically sync to GitHub or other devices.
- Arcade embedding depends on the game website allowing iframe embedding. Some sites block it; use the open-in-new-tab option where permitted.
- GitHub account integration, remote sync, multi-user access, and automated game-specific APIs are not connected in this static starter.
- Some displayed modules are planned expansion points rather than fully implemented tools. The core features listed above are functional.

## Project structure
- `index.html` — application entry point
- `assets/style.css` — visual system and responsive layout
- `assets/app.js` — navigation, data, modules and interactions
