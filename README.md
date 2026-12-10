# Touchline

Your teams. Every score.

[Open Touchline](https://destroywerk.github.io/touchline/) — public, with no login or API key.

## Features

- Today’s live scores, results and fixtures with date navigation.
- Premier League, Championship, League One, League Two, Champions League, Europa League and Conference League.
- Favourite teams saved on your device and prioritised in the results.
- Actual club badges, selected-match and hover states, and a wider match detail panel.
- Match events, line-ups and statistics when supplied by the feed.
- Individual team pages with results, fixtures and competition tables.
- Responsive desktop and mobile layouts; London match dates and times.

## Hosting and development

The complete website is in `index.html`: styles, browser data adapter and application code are included so GitHub Pages can serve it without a build step. Pages publishes from `main`, `/ (root)`. Commits to this branch update the site automatically.

To preview locally, run `python3 -m http.server 8000` from the repository and open `http://localhost:8000`.

## Data

Touchline reads ESPN’s public football endpoints directly from the browser and checks scores every 45 seconds while the page is visible. The connection is unofficial, free to access and requires no key; it is not an open-source or guaranteed API. Availability, coverage and update delays depend on ESPN. No sample results are substituted for unavailable data. Team logos remain the property of their respective owners.

Favourites are stored in browser local storage, with no account or cross-device sync.
