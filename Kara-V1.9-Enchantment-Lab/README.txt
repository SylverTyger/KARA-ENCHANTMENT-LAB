KARA · ENCHANTMENT LAB 1.9 — experimental source project

1. Make a new private GitHub repository, e.g. KARA-ENCHANTMENT-LAB.
2. Upload the extracted contents of this ZIP to its root (not the enclosing folder).
3. Import that repository as a NEW Netlify project. Build settings are in netlify.toml.
   Build command: npm run build. Publish directory: dist. No environment variables.
4. Open its HTTPS URL. Choose the original flexatar-1.p on your device.
5. Try the natural motion / expressions and microphone lip-sync.

This is not a Netlify Drop-ready static build. Netlify installs the pinned runtime and Vite and downloads the reference scene, animations and neural models from the vendor's public GitHub repository at build time. The source revision is logged. If the build fails, copy the error before trying again. No changes to existing Kara sites.

No OpenAI API or AI conversation in this lab. No avatar upload, camera access, recording or backend. The local avatar selection is deliberate; a private repository does not make a hosted asset private. On iPhone save the .p in Files first. Browser/WebGL and audio compatibility still require testing. Commercial licensing not established. Netlify usage may apply.

Reference: https://github.com/Flexatar/flexatar-media-element
Runtime version: 0.2.0 (reference lockfile); Vite: 8.3.5 (reference lockfile).
This custom UI/integration is not an official Flexatar product.
