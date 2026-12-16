# [VIP] & [FRY] Tracker

Kingshot alliance tracker for the [VIP] and [FRY] alliances (Kingdom 2271) on Netlify. Kingdom and alliance tags are set in `netlify/functions/proxy.js` and `netlify/lib/snapshot.mts`.

- `public/index.html`: sortable member table of both alliances (alliance, rank, power, TC, VIP, kills, growth, hero gear, gear growth, coords); select a name for hero gear, power history and governor gear. Refresh forces fresh data.
- `netlify/functions/proxy.js`: calls the official MightPulse API (`api.mightpulse.com/v1`) with `MIGHTPULSE_API_KEY` (Netlify env var); serves `/api/members` and `/api/gear?ids=`
- `netlify/functions/snapshot.mts`: scheduled, saves every member's power and average hero gear level to Netlify Blobs (store `power-history-2271`, one entry per day) four times a day
- `netlify/functions/history.mts`: serves `/api/history` (last 30 days per member, plus a member log of joins, departures, rank changes and moves between the alliances between daily snapshots)
