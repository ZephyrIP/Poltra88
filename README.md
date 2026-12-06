# Poltra88 — history feed

Auto-updated lottery history feed for the Poltar88 app.

- `history.json` — rolling history: HK Lotto (100 rows), Sydney Lotto, Singapore Pools (30), Toto Cambodia, Macau 4D (30 days x 6 sessions), Hokidraw (24 sessions/day).
- Updated every 2 hours by an automated scraper. Sources: pusatinfoyoktogel.com/result (HK, Singapore, Sydney Lotto, Toto Cambodia, Hokidraw), ZynPools (Macau), 4dlivetoday API (Singapore cross-check).
- The Poltar88 app fetches this file at launch; embedded data in the app is only an offline fallback.
- Old Sydney Pools / Cambodia Pools histories are archived inside the file under `archive` and are never used by the app.
