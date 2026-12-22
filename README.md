# Meitu Xiuxiu Shadowrocket Module

## Files
- `xiuxiu.js` — HTTP response rewrite script for `h5.xiuxiu.meitu.com` and `api.xiuxiu.meitu.com`.
- `meitu-xiuxiu.sgmodule` — Shadowrocket module configuration (`[Script]` + `[MITM]`).

## Setup & Usage
1. Push this repository to GitHub (e.g., `https://github.com/<YOUR_GITHUB_USER>/<YOUR_REPO>`).
2. Update `script-path` in `meitu-xiuxiu.sgmodule` with your raw GitHub URL:
   ```
   https://raw.githubusercontent.com/<YOUR_GITHUB_USER>/<YOUR_REPO>/main/xiuxiu.js
   ```
3. In Shadowrocket:
   - Go to **Config** → **Modules** → **+** (or **Add Module**) and paste the raw URL to `meitu-xiuxiu.sgmodule`.
   - Ensure **HTTPS Decryption (MITM)** is enabled and the Shadowrocket CA certificate is installed and trusted in iOS Settings.
