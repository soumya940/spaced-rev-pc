# Space Revision Checklist – Windows app (Tauri 2)

- `web/index.html` – your app (UI and data format unchanged; desktop patches only)
- `src-tauri/` – small Rust shell (window, Save dialog, notifications, quit)
- `.github/workflows/build.yml` – builds the .msi and .exe on GitHub for free
- `app-icon.png` – replace with your own 1024x1024 PNG to change the icon

Build in the cloud: push to GitHub -> Actions tab -> download "SpaceRevision-Windows".
Build locally (Windows): install Node 20+, Rust, then
  npm install && npx tauri icon app-icon.png && npx tauri build
