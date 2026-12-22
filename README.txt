JBC — SHARED WINNER DISPLAY FIX

ROOT CAUSE FIXED: When a shared roulette loaded, the code replaced the entire #winner container textContent. That deleted the nested #winnerText and #winnerMainPhoto elements. The spin handler then crashed when it tried to update #winnerText, so the wheel rotated but no winner appeared.

This version updates only #winnerText and hides #winnerMainPhoto without deleting either element. It preserves the current double-wheel layout, sound controls, share link backend, and existing data format.

DEPLOY: Replace the contents of your existing GitHub repository with the contents of this folder. Keep the netlify/functions/wheel.mjs, netlify.toml, and package.json files. Wait for Netlify to publish the new deploy.

TEST: Open the main site, create a NEW share link, open it in Incognito, and spin a small test list. The winner should appear in the winner box and popup, and the results count should increase.


AUTO-SAVE UPDATE
- Each wheel saves its entries, design settings, images and winner history on its own, in that browser/device.
- Wheel 2 and the SOUND ON/OFF setting are also restored after a refresh or after reopening the browser.
- Text typed but not yet loaded with LOAD ENTRIES is kept too.
- LOAD ENTRIES and CLEAR no longer erase the winner history. Use "Reset results" or NEW to erase it.
- REMOVE WHEEL 2 hides the wheel; adding it again brings its saved data back. Use NEW inside a wheel to empty it.
- Shared links open as a separate copy. They never overwrite your own saved wheels, and changes made in them are not auto-saved.
- Auto-save does not sync across devices or browsers, and clearing browser data erases it. Use SAVE or SHARE for a backup.

MOBILE SOUND FIX
- Audio is unlocked directly by the Spin tap. If the browser blocks audio, the spin still runs.
