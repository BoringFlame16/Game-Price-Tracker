Spec: Steam Game Deals Tracker

Status: Draft v0.1 | Date: 2026-12-11 | Written before any code

1. Problem

Steam sales are frequent and prices change often, but Steam's wishlist only tells you a game is discounted, not whether the price is actually good. I want to track the games I care about, set the price I'm willing to pay, and be told when it's hit. I also want to see the lowest price I've seen so I can judge whether a "sale" is worth it (similar to what gg.deals offers).

2. User

A single user (me) running the app locally. No accounts or login in v1.0.

3. Goals for v1.0
Search for a Steam game by name and see its cover art and current price (AUD).
Wishlist: add and remove games, and set an optional target price per game.
Price tracking: a scheduled job checks prices for wishlisted games every few hours and stores every result.
Historical low: show the lowest price observed by this app since the game was added.
Deal detection: flag a game when its price is at or below the target, or when it goes on sale (discount > 0%) if no target is set.
Notifications: desktop popup and email when a deal is detected, with no repeat alerts for the same deal.
UI: a clean wishlist grid showing cover art, current price, discount badge, historical low, and an editable target price.
4. Not in v1.0
Price history chart (data is stored from day one, so this is v1.1)
Multi-user accounts, login, or cloud deployment
Stores other than Steam
True all-time historical lows from external sources
Mobile app or push notifications
Currency switching (AUD only)
Importing an existing Steam wishlist
5. Data model
Table	Columns
games	app_id (PK), name, image_url, added_at
wishlist	app_id (PK, FK), target_price_cents (nullable), notify_desktop (bool), notify_email (bool)
price_history	id (PK), app_id (FK), price_cents, original_price_cents, discount_percent, checked_at (UTC)
notifications	id (PK), app_id (FK), price_cents, reason, sent_at (UTC)
settings	key (PK), value (email address, check interval, etc.)

Prices are stored as integer cents to avoid floating-point errors. All timestamps are UTC.

6. Data source

Unofficial Steam Store endpoints (appdetails with filters=price_overview&cc=au, and storesearch). They are undocumented and rate-limited, so the app caches results, spaces out requests, and handles empty or malformed responses. See DECISIONS.md.

7. Notification rules
Trigger a notification when the latest price is <= target_price_cents, or (no target set) when discount_percent > 0 and the previous check had no discount.
Do not notify again for the same app at the same or higher price within the same deal. Re-notify only if the price drops further or the deal ends and a new one starts.
Each sent notification is recorded in notifications for this check.
Free, unreleased, and unpriced games are skipped without error.
8. Success criteria
Adding a game and setting a target works end to end through the UI.
A simulated price drop (mocked Steam response) triggers exactly one desktop popup and one email.
A scheduler run with Steam unavailable logs the error and does not crash the app.
Core logic (price parsing, deal detection, duplicate suppression) has automated tests, and CI passes.
README lets a new user run the app in under 10 minutes.
9. Risks
Risk	Mitigation
Steam changes or blocks unofficial endpoints	Isolate in one client module, mock in tests, log failures
Rate limiting	Batch and space requests, check every few hours not minutes
Duplicate alerts	notifications table plus tests
Scope creep	Anything not in section 3 goes to the v1.1 list
10. Planned milestones
Setup, spec, CI
Steam client and tests
Database layer
Search and wishlist API
Scheduler
Deal detection
Notifications
UI
Polish and docs
Tag v1.0
