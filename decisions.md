Decision Log

Each entry records what I decided, what else I considered, and why. Add new entries at the bottom and never delete old ones. If a decision changes, add a new entry and mark the old one Superseded.

Template

## D-00X: Title
- **Date:**
- **Status:** Accepted | Superseded by D-0XX
- **Context:** What problem or question came up?
- **Decision:** What did I choose?
- **Alternatives considered:** What else, and why not?
- **Consequences:** Trade-offs and what this makes harder later.
D-001: Build a game deals tracker as the flagship project
Date: 2026-12-11
Status: Accepted
Context: I needed a project that I would actually use and that shows real engineering skills to employers.
Decision: Build a Steam deals tracker with a wishlist, target prices, and alerts.
Alternatives considered: Backlog tracker (safe but low technical depth), stats dashboard (impressive but API approval can delay me), loadout comparison tool (tedious data entry).
Consequences: Depends on a third-party data source, so I must handle failures and rate limits. This is also good material for the retrospectives.

D-002: Steam only, single user, no login
Date: 2026-12-11
Status: Accepted
Context: Multi-store support and accounts would each add significant work.
Decision: Support Steam only and one local user for v1.0.
Alternatives considered: Multi-store via CheapShark or IsThereAnyDeal; user accounts with authentication.
Consequences: Much smaller scope, so I can finish and tag v1.0. Multi-user and other stores are listed under "Not in v1.0" in the spec.

D-003: Python + FastAPI backend
Date: 2026-12-11
Status: Accepted (revisit if I switch language)
Context: I need a backend with an HTTP API and a background scheduler.
Decision: Python with FastAPI.
Alternatives considered: Node/Express (also fine, and would give one language across the stack); Flask (simpler, but less built-in validation and API docs).
Consequences: Automatic request validation and interactive API docs. Scheduling and desktop notification libraries are easy to find in Python.

D-004: SQLite for storage
Date: 2026-12-11
Status: Accepted
Context: Data is small and local, with one user.
Decision: Use SQLite.
Alternatives considered: Postgres (needs a server and setup, overkill here); a JSON file (no queries, easy to corrupt, awkward for price history).
Consequences: Zero setup and easy to back up (one file). Not suited to many concurrent users, which is out of scope. Migrating to Postgres later would be possible if the app became multi-user.

D-005: Store prices as integer cents, timestamps in UTC
Date: 2026-12-11
Status: Accepted
Context: Float arithmetic causes rounding bugs when comparing prices to targets.
Decision: Store all prices as integer cents and all times as UTC. Convert to local time and dollars only in the UI.
Alternatives considered: Decimal or float columns; local-time timestamps.
Consequences: Reliable comparisons. Needs a small formatting helper in the UI.

D-006: Use unofficial Steam Store endpoints for prices
Date: 2026-12-11
Status: Accepted (high risk, isolated behind one module)
Context: Steam has no official public price API.
Decision: Use the Steam Store appdetails (price overview, region au) and storesearch endpoints, wrapped in a single client module.
Alternatives considered: CheapShark (good deals data, but not Steam-AUD specific); IsThereAnyDeal API (requires API key, extra approval); scraping store pages (brittle).
Consequences: Endpoints are undocumented and may change or rate-limit me. Mitigation: one isolated client, cached results, spaced-out requests, mocked tests.

D-007: Track "historical low" from my own recorded data
Date: 2026-12-11
Status: Accepted
Context: Steam does not expose a lowest-ever price.
Decision: Historical low is the lowest price this app has observed since the game was added. The README will state this limitation clearly.
Alternatives considered: Pull all-time lows from an external API (more accurate, but adds a dependency and approval); scrape gg.deals (against their terms and brittle).
Consequences: Honest but incomplete for newly added games. Because every check is stored, the price chart in v1.1 comes almost for free, and an external lowest-ever source could be added later.

D-008: Run locally for v1.0; deployment is a stretch goal
Date: 2026-12-11
Status: Accepted
Context: Desktop popups require the backend to run on the user's machine. A hosted site can only use browser notifications.
Decision: Run locally so the backend can send native desktop notifications and email. Consider a deployed demo (email-only) after v1.0.
Alternatives considered: Deploy first with browser push notifications (more setup, more moving parts).
Consequences: No live demo link at first, so I will include screenshots and a demo GIF in the README.

D-009: APScheduler for periodic price checks
Date: 2026-12-11
Status: Proposed
Context: Prices need to be checked every few hours without a separate service.
Decision: Use APScheduler running inside the app process.
Alternatives considered: OS cron or Task Scheduler (separate setup per platform); Celery (heavy, needs a broker).
Consequences: Simple, but the scheduler stops if the app stops. Needs logging so silent failures are visible.

D-010: Markdown docs in the repo, processed like code
Date: 2026-12-11
Status: Accepted
Context: I want documentation to be reviewable and visible on GitHub.
Decision: Keep all docs as .md files in the repo (README.md, AI_USAGE.md, docs/) and merge them through issues and PRs. Diagrams use Mermaid.
Alternatives considered: Word documents (not diffable, poor GitHub rendering); GitHub Wiki (separate from the code history).
Consequences: Docs are versioned alongside the code, and the git history shows the spec was written before implementation.
<!-- Add D-011 onward as decisions come up: UI framework, notification library, email provider, test
