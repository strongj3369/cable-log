# Cable Log — Progress

Offline iPhone app (PWA) for AJ to log fiber drop installs: houses, times, drop length, drop type, issues and pay.

## Status
Built and tested on an iPhone 14-size screen. Ready for AJ to review.

## Done (Dec 3, 2026)
- Today page: Start House (auto-saves start time and starts the day), live timer, Log Issue, Finish House (auto-saves end time)
- Houses numbered per day (House 1, 2, 3…); address field in app, but text summaries leave addresses out (House # + work order only)
- Fields: work order #, street, start/finish time, drop type (Aerial / Buried / Conduit), fiber drop length, notes
- Long-run tag when drop length is over the cutoff
- Issue log: fiber-specific categories, what happened, photo, how I fixed it, open/resolved, searchable Issues page Issues page has a "+ Log New Issue" button (uses the current house, or asks which house).
- Issue timestamps: "Logged at" (auto, editable) and "Resolved at" (stamped when Resolved is checked, editable); shows time to resolve on issue lists
- Time at house shown on every house (lists, house details, day total, text summaries)
- Calendar: house count per day, red dot for open issues, tap a day for full history, add a forgotten house
- Pay page: week/month view, past periods, regular vs long-run breakdown, drop type totals, missing-length warning
- Pay rates: per house, long-run cutoff (ft), long-run rate, optional extra per foot
- Paycheck timing: payday + how many weeks behind (default Friday, 2 weeks); Pay page shows "Next paycheck" card (date, which work week, amount) and "Paid on" date for each week
- Directions button (Google Maps) on the house details and the active house card when an address is entered; adds ", Pocatello, ID" if no city is in the address
- Text summaries: day and pay period
- Weekly bonus tracker: 8 houses = 10%, 12+ = 20% (editable in Pay rates); progress bar on Today and Pay, pop-up alert when a tier is hit, bonus included in pay totals and summaries
- Day notes (Dec 4): Notes box in the calendar day pop-up, saved per day, included in the day text summary; house notes now preview on house rows
- Per-house pay override (Dec 4): "Pay for this house ($)" on house details and Finish House, for split/partial jobs; blank = normal pay. Shows as a PAY tag on the row, its own "Adjusted pay" line on the Pay page, and in text summaries
- Backup and restore (includes photos)
- Swipe left/right between pages
- Works offline after first load (service worker); data stored on the phone only (IndexedDB)

## Next
- Get AJ's feedback: what's missing, what he doesn't need
- Enter his real pay rates

## Deploy
GitHub repo `cable-log` → Vercel (no build settings). After changes, upload the updated files to GitHub; Vercel redeploys automatically. Bump the cache name in `sw.js` (e.g. `cablelog-v4` → `cablelog-v5`) so phones pick up the update.
