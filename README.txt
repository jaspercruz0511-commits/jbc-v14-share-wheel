JBC V34 — SHARED SPIN FIX

This package preserves the V33 dual-wheel layout, sound toggle, sharing backend, and independent wheels.
The embedded roulette now completes a spin on either the CSS transition event or a timer fallback, stops ticking before winner rendering, and falls back to an open winner dialog if showModal is unavailable.

DEPLOY: Upload the CONTENTS of this folder to the same GitHub repository connected to your Netlify site, replacing the existing files. Keep netlify/functions/wheel.mjs, netlify.toml, and package.json in place. Then trigger a fresh Netlify deploy.

TEST: Open the normal site, load a few entries, create a NEW share link, open that new link in a private/incognito window, and spin. Old links should remain valid because the storage function and data format are unchanged.
