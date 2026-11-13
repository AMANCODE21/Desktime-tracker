# DeskTime Tracker — apna Mac time-tracker

Git repo. Native Mac menu-bar app (Swift) jo kaam ka time log karta hai. Saath mein ek dashboard bhi hai (HTML + ECharts).

- **Install/update:** `./install.sh`. Agar sirf dashboard (UI) badla hai to app dobara build nahi hoti. Agar `app/DeskTime.swift` badla hai to app build hogi, aur macOS Accessibility permission ek baar dobara deni padegi. Hatana ho to `./uninstall.sh`.
- App yahan install hoti hai: `~/Applications/DeskTime.app`. Data: `~/Library/Application Support/DeskTimeTracker/` (`desktime.db`, `categories.json`, `web/`).
- **Report:** `python3 report.py` → `report.html` (last 30 din), browser mein khul jaata hai. `--no-open` se nahi khulta.
- Files: `app/DeskTime.swift` (app), `dashboard_template.html` (UI), `categories.json` (default categories), `app/vendor/echarts.min.js`.
- Data private hai: DB aur report kahin share mat karna.
