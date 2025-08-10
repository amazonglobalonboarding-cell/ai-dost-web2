# AI Dost — iPhone-ready Web App (GitHub Pages)

This repository contains a client-only web app that runs in Safari and can be saved to the Home Screen.
**Important security note:** This client sends requests directly to OpenAI from the browser using a key stored in localStorage on your device. For production, host a server proxy to keep the key secret.

Files:
- index.html — main web app (records audio, sends to OpenAI transcription & chat endpoints).
- manifest.json — PWA manifest for Home Screen behavior.
- README.md — this file.

How to publish on GitHub Pages:
1. Create a new public repository on GitHub (e.g., `ai-dost-web`).
2. Upload the files from this package (`index.html`, `manifest.json`, optionally icons).
3. In repo Settings → Pages, set Source → Deploy from branch `main` (or `gh-pages`) and root folder `/`.
4. After GitHub finishes, you'll have a site at `https://yourusername.github.io/reponame/` — open that URL in Safari on your iPhone.
5. On first load, paste your OpenAI API key in the field and press "Save Key". The key stays only on your device.
6. Press Start and speak. To add to Home Screen: Share → Add to Home Screen.

If you want, I can produce a ready zip you can upload directly to GitHub or give step-by-step git commands.
