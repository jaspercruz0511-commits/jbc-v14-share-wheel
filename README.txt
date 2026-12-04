JBC ROULETTE V33 — COMPLETE NETLIFY PACKAGE

Included:
- index.html: V33 dual roulette with independent wheels and sound effects
- netlify.toml: Netlify publish and Functions configuration
- package.json: Netlify Blobs dependency
- netlify/functions/wheel.mjs: Share-link API; stores shared roulette data in the existing jbc-shared-wheels Blobs store, including photoData

DEPLOYMENT
1. In Netlify, open the existing jbc-v14-share-wheel project.
2. Keep the current production deployment as your rollback point.
3. Deploy this extracted folder as a new version/site deploy using the Netlify manual deploy workflow that processes the folder and installs the declared dependency.
4. Confirm the deploy details show the wheel function before publishing it to production.
5. Test Create Shareable Link and opening the link in a separate browser/device.

IMPORTANT
- Do not upload only index.html; deploy the complete folder structure.
- Netlify Blobs must be enabled/available for the site. The function uses the store name jbc-shared-wheels to match the previous V14 setup.
- The API accepts up to 100,000 entries, but the entire JSON request (including photo data) must be under 4.5 MB. Large photo collections may need smaller/compressed images.
- This package has been structurally checked, but it has not yet been deployed to your Netlify account or live-tested.


SPIN REPAIR (V33)
- Replaced the requestAnimationFrame spin loop with a CSS transform transition.
- Winner finalization now runs from a duration-based timeout with a one-time guard.
- Spin ticking sound is stopped when the winner is finalized; winner selection and result/removal flow are retained.
- All original Netlify share function files and settings are retained.
