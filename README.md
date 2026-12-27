# AI Daily Recap — Podcast & YouTube Feed

Public companion repository for daily spoken AI researcher briefings generated from our private `ai-tracker` pipeline.

- **Web page:** https://zy-sandbox.github.io/ai-tracker-podcast/
- **RSS feed URL:** https://zy-sandbox.github.io/ai-tracker-podcast/podcast.xml
- **YouTube playlist:** https://www.youtube.com/playlist?list=PLZZmTBvQ9wgs

## YouTube & Podcast Distribution

- **YouTube Studio Podcasts (RSS ingestion):** Connected via **YouTube Studio → Create → New podcast → Submit RSS feed** using `https://zy-sandbox.github.io/ai-tracker-podcast/podcast.xml` so each daily 6:00 AM PST episode automatically publishes as a public YouTube episode and appears in YouTube Music.
- **Podcast apps (Apple Podcasts, Pocket Casts, Overcast):** Subscribe by URL with `https://zy-sandbox.github.io/ai-tracker-podcast/podcast.xml`.

## Planned Architecture (YouTube-first, no audio binaries in GitHub)

Currently this repository temporarily hosts `.m4a` audio files under `audio/` so YouTube Studio's RSS podcast importer can ingest each episode.

**Goal / next step:** Transition this public repository into a lightweight **episode index & show-notes page linking directly to YouTube episodes** (instead of copying `.m4a` audio binaries into GitHub), keeping the repository tiny while YouTube serves as the primary media host.
