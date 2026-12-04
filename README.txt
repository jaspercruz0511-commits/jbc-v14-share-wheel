JBC ROULETTE V33 — TARGETED SHARED SPIN REPAIR

This package is based on the original V33 complete Netlify package. It preserves the outer dual-wheel layout, independent wheel instances, entry loading, Spin Both, and the existing Netlify share function.

Targeted change: the embedded wheel now finalizes a spin from either the wheel transition event or an independent watchdog timer. It stops the ticking sound before winner display, uses a safe dialog fallback, and logs shared-load errors for diagnosis.

IMPORTANT
- This package has been syntax/structure checked only. It has NOT been deployed to or live-tested on your Netlify account.
- Keep your current production deploy as a rollback point.
- Deploy the complete folder, including netlify/functions/wheel.mjs, netlify.toml, and package.json.
- After deployment, create a NEW share link and test with 5 text entries first.
- Do not delete existing shared data or old deploys.
