JBC — SHARED WINNER DISPLAY FIX

ROOT CAUSE FIXED: When a shared roulette loaded, the code replaced the entire #winner container textContent. That deleted the nested #winnerText and #winnerMainPhoto elements. The spin handler then crashed when it tried to update #winnerText, so the wheel rotated but no winner appeared.

This version updates only #winnerText and hides #winnerMainPhoto without deleting either element. It preserves the current double-wheel layout, sound controls, share link backend, and existing data format.

DEPLOY: Replace the contents of your existing GitHub repository with the contents of this folder. Keep the netlify/functions/wheel.mjs, netlify.toml, and package.json files. Wait for Netlify to publish the new deploy.

TEST: Open the main site, create a NEW share link, open it in Incognito, and spin a small test list. The winner should appear in the winner box and popup, and the results count should increase.
