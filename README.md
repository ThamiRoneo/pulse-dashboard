# Pulse — A Live World Snapshot Board

Melsoft Academy challenge: a small dashboard showing live earthquake and
weather data, pulled from free public APIs into a Supabase database.

## Data sources
- Earthquakes — [USGS Earthquake API](https://earthquake.usgs.gov/earthquakes/feed/)
- Weather — [Open-Meteo](https://open-meteo.com/)

## Project structure
- `database/` — SQL schema for the Supabase tables
- `fetch-script/` — TypeScript script that fetches API data and upserts it into Supabase
- `web/` — React app that displays the data with a magnitude filter

## Why the table design

