# WorkRadar

Open index.html in a browser, or serve this folder with any static server. No build step, packages, external assets, accounts or API keys.

Files: index.html, style.css, app.js and data.js. All 27 mock records and nine teammates are defined in data.js. Timestamps are generated relative to first launch or the latest reset. Changes persist in localStorage under workradar-v1.

AI Summary is a deterministic simulation using scoring and natural-language templates, not a cloud AI service. summary() is the swap-in point for a real LLM. The weights map and score() define ranking. Scores cap at 100. Done and snoozed items are excluded from active counts and summary. Completed-today work remains in the activity summary. Assignment changes owner references throughout the app.

Feed supports source, person, type, state and sorting. Search covers all states, titles, descriptions, owners, roles, source names, references and blockers. Assign opens the detail owner dropdown. Done has a nine-second Undo toast and permanent Reopen from the Done state filter. Snooze has 1 and 3 day choices, an until label, a Snoozed state filter and Unsnooze. Expired snoozes return on the next render. Reset demo data restores original state with fresh timestamps.

All source context is simulated. Marking a prerequisite done does not infer downstream dependencies have resolved: unblock signals are mock source facts, not an editable workflow. No remote integrations, authentication, messaging or shared backend. Storage is browser and origin specific.

Suggested demo: Dashboard, priority feed, payments API detail, assign to Alex, return to Dashboard, mark done and undo, snooze for 1 day, use Snoozed filter and Unsnooze, search GitHub or Priya, reset.
