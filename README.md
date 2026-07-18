# PDF Maker

Photos aur PDF ko browser ke andar hi PDF, JPG, ya Word (.doc) mein convert karo — auto-crop + auto-adjust ke saath. Koi upload nahi, sab kuch device pe hota hai.

## GitHub Pages pe live karna (bina kuch aur kiye)

1. Is poore folder ke saare files (`index.html`, `manifest.json`, `service-worker.js`, icons) apni GitHub repo mein daal do — root mein, kisi subfolder mein nahi.
2. Repo ke **Settings → Pages** mein jao.
3. **Source** mein "Deploy from a branch" chuno, branch = `main` (ya jo bhi tumhari default branch hai), folder = `/ (root)`.
4. **Save** dabao — kuch second mein GitHub ek URL dega, kuch aisa: `https://<username>.github.io/<repo-name>/`
5. Woh URL phone/laptop ke Chrome mein kholo → **Install app / Add to Home screen** — icon aa jayega.

Koi build step, npm install, ya config nahi chahiye — sab kuch static files hain, seedha kaam karega.

## Files

- `index.html` — poora app (converter + UI)
- `manifest.json` — PWA config (naam, icons, colors)
- `service-worker.js` — offline + install support
- `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png` — app icons
