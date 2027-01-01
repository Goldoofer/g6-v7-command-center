# G6 V8.1 — Project Overdrive

A static, GitHub Pages-ready command center with working local productivity, gaming, development, intelligence and customization tools.

## Deploy with GitHub Pages
1. Create a new GitHub repository (for example `g6-v7-command-center`).
2. Upload the contents of this folder to the repository root. Make sure `index.html` is at the root, not inside another nested folder.
3. Commit the files.
4. Open **Settings → Pages**.
5. Under Build and deployment, choose **Deploy from a branch**, branch `main`, folder `/(root)`, then Save.
6. Wait for GitHub Pages to publish the site.

## Current working features
- Six division workspaces and central dashboard
- Project vault with create, edit, status updates and delete
- Game profiles with create, edit and remove
- Campaign manager with task checklists and completion tracking
- Gaming tools: inventory, loadouts, achievements, strategy library, statistics and wishlist
- Developer tools: code library, bug tracker, release manager and build tracker
- Intelligence tools: research desk, media library, creator tracker and learning center
- Customization: four accent themes, profile editor, dashboard visibility and compact layout
- Knowledge notes with create, edit and delete
- Universal search across saved records
- Activity log
- G6 Arcade URL library with safe new-tab launch
- JSON backup export and import for all tool data
- Local browser persistence using `localStorage`

- Universal search results are clickable and open matching records for editing.
- Campaigns support live task updates, task removal and campaign deletion.
- Backup import validates the file before changing workspace data; invalid files leave current data untouched.

## Important limitations
- User data is stored in the current browser/device. It does not automatically sync to GitHub or other devices.
- Arcade embedding depends on the game website allowing iframe embedding. Some sites block it; use the open-in-new-tab option where permitted.
- GitHub account integration, remote sync, multi-user access, and automated game-specific APIs are not connected in this static starter.
- The site is a static client-side application. It cannot perform authenticated GitHub repository operations or remote multi-device synchronization without a separately configured backend or authorized integration.
- Arcade playback depends on the external site's embedding policy. G6 does not bypass those restrictions.

## Project structure
- `index.html` — application entry point
- `assets/style.css` — visual system and responsive layout
- `assets/app.js` — navigation, data, modules and interactions
