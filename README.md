# Touchline

[Open Touchline](https://destroywerk.github.io/touchline/) — public, with no login or API key.

## Features

- Daily live scores, results and fixtures, with date navigation.
- Premier League, Championship, League One, League Two, National League North and South, La Liga, Bundesliga, Ligue 1, Scottish Premiership, Serie A, Women’s Super League, Champions League, Europa League and Conference League.
- Checkbox competition filters: all selected by default, with your chosen subset saved on this device.
- Favourite teams, real club badges, selected-match borders and match details.
- Team pages with results, fixtures, tables and available squad information; a Stats tab on mobile.
- Device-aware light/dark mode, with a footer toggle that remembers an explicit preference.
- Responsive desktop and mobile layouts, using Europe/London match dates and times.

## Hosting

The complete website is in `index.html`: styles, data adapters and application code are included. GitHub Pages publishes from `main`, `/ (root)`. Commits update the public site automatically. To preview locally, run `python3 -m http.server 8000` from this repository and open `http://localhost:8000`.

## Data

Touchline reads ESPN’s public football endpoints and FotMob’s publicly embedded National League North/South data directly from the browser. These are unofficial, freely accessible sources, not open-source or guaranteed APIs. No API key or account is required. Scores are checked every 45 seconds while the page is visible; actual update latency and detail coverage depend on the source.

North/South results, fixtures and tables come from FotMob’s current-season page data. Detailed match data is attached only when its match ID matches the selected fixture. In-play update latency for these leagues has not been independently measured. Missing data remains unavailable; no sample results are substituted.

Favourites, competition choices and appearance preferences are stored in this browser, with no account or cross-device sync. Team logos remain the property of their respective owners.
