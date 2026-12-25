# Harisena Bingo | Overnight cloud build

You are the implementation agent. Build, run, test and prepare this complete application for a real day-long Harisena sabha with 30–50 participants. This file is the standalone product specification and execution brief. No earlier chat is required. Work in the selected cloud workspace. The owner may be asleep.

## 1. Start immediately and give one setup report

Read repository instructions and inspect existing files and current branch. Preserve unrelated work. Check for an existing BUILD_STATUS.md. If present, verify the latest checkpoint and resume incomplete work.

Within your first few minutes, issue one short, consolidated setup report. Start doing work immediately. Do not wait for a reply to the report.

- Test actual capabilities. Check workspace writes, git and branch permissions, Node, package manager and registries, browser tooling and binaries, Postgres, Supabase CLI and usable container runtime, cloud network access, available CI and preview integrations. Check remaining runtime or budget if exposed. Treat unknown capabilities as unverified.
- Report each real blocker with what it blocks, the shortest exact action and where to perform it, and the fallback you are already taking. Separate things needed for coding from things needed only for a hosted preview or production. Say explicitly if nothing is needed now.
- Check secret presence or provider status only through authorised mechanisms. GitHub Actions secrets are scoped to workflows and Vercel variables to deployments. Do not assume either is available to your shell. Never request secret values in chat, inspect unrelated credentials, print secrets, commit them, or include them in screenshots, logs or reports.
- Do not ask for names, photos, talk times, exact event dates, branding files or a custom domain. Use editable sample data, generated local artwork and Europe/London. Keep fixtures separate from real event data.
- Use the provider's working branch or create a feature branch. You may install project dependencies, create project files, run tests, make local commits, and push the feature branch and open a draft PR in the selected project when the runner and permissions allow it. Never overwrite unrelated work. If PR creation is unavailable, preserve the changes in the native review interface and create a portable source archive excluding secrets, builds, dependencies and private data.

## 2. Operating boundaries and completion

Continue autonomously through implementation, verification and fixes. Make reversible choices yourself. No need for approval of layout, libraries, schemas, test fixtures, or the implementation plan. Keep a short BUILD_STATUS.md with completed work, next runnable action, current test commands, evidence, blockers and decisions. Checkpoint after each working vertical slice and before a context or time limit. If interrupted, another session must be able to continue from the repository alone.

Avoid commands that wait for input, indefinite watches and repeated retries against a blocked service. Run local servers in the background with health checks and bounded timeouts. Retry transient failures, then change approach. Never present simulated data, skipped tests or unverified deployments as working integrations.

Default scope is a local/cloud development build, feature branch, real CI checks and an isolated test preview where already authorised. Use only the designated Harisena project. Do not spend money, modify unrelated accounts, bypass permissions, destroy hosted data, force-push, merge to main, publish to production or invite participants without explicit authorisation. Do not wait on external sign-in if there is independent work to do.

Provide a working app, dependency lockfile, repeatable setup, migrations, seed data, security policies, automated tests, deployment configuration and concise runbook. Do not stop at scaffolding. Resolve issues you discover. If runtime is tight, prioritise a working end-to-end join → reflect → sync → claim → verify flow, then complete all remaining features. Finish when the work and verification are done, without idling to consume an overnight window.

## 3. Infrastructure and autonomous setup

Prefer Next.js App Router, TypeScript, Tailwind, lightweight CSS/Motion, Supabase Postgres/Auth/Realtime, IndexedDB, a service worker and Vercel. Use compatible stable versions. Avoid heavy 3D, Three.js, sound, paid APIs and AI evaluation. Use project-local tools and scripts. Keep participant, admin and projector bundles separate.

Build for three execution conditions.

1. With a working container runtime use a disposable local Supabase stack. Automate start, migrations, seed and isolated admin/player fixtures. Provide one documented non-interactive development command. Never reset a remote database.
2. If the agent has no Docker or hosted credentials, continue with a development-only persistent server-backed demo using the same business rules and a thin storage interface. Multiple browsers must share state. No browser-only multiplayer simulation. Implement the real Supabase path, SQL and policies too. Add CI that boots a disposable Supabase stack on a supported runner, applies migrations from scratch and tests real integration and access controls without hosted secrets. Report whether that CI actually ran. Disable demo access, demo admin and test shortcuts in production. Missing production configuration must fail safely.
3. Where explicitly authorised, integrate a dedicated empty Supabase sandbox and Vercel preview. Provide a reproducible setup for the real deployment even if blocked. Separate NEXT_PUBLIC_SUPABASE_URL and NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY from server-only secrets. Prefer authenticated operations under row-level security. Avoid privileged runtime keys unless justified. Create an organiser role using an explicitly trusted existing Auth user UUID and a protected database operation. No self-promotion, public first-user admin, hardcoded password or emailed credentials. Document signing in.

Provide .env.example with names only, gitignore rules, migration and rollback instructions, typed configuration validation, a health check that exposes no credentials, and a setup checker. Supply a separate manually triggered staging migration workflow for a trusted reviewed branch, with scoped environment secrets SUPABASE_ACCESS_TOKEN, SUPABASE_PROJECT_ID, SUPABASE_DB_PASSWORD and HARISENA_ADMIN_USER_ID if used. Check target, review migrations, stop on destructive discrepancies. No untrusted PR code with deployment secrets. Configure a Vercel preview from the connected repo when available. Verify its URL, auth, QR join and two-device sync. Keep public launch separate. Prefer free-tier resources and report any cost or service limit before enabling paid functionality.

## 4. Product and visual direction

This activity helps participants listen to spiritual talks, notice a teaching and reflect on it. A phone interaction should be short enough to return to listening quickly.

Use a warm light theme. Cream #FFF9EE, saffron #E99A32, terracotta #A34D25, sand gold #EAD9B5, sage #65845F, earth brown #38291F. Use high contrast, considered typography, small original lotus or diya details and tactile illustrated stickers. Avoid generic dashboard styling on the player's screen. Make it beautiful on small phones. No music or distracting loops. Respect reduced motion.

- Player navigation has Board, Sticker Book and My Journey. Place power-ups on the board. Keep current speaker, availability, player, unobtrusive sync state, square and line progress and relevant claim action immediately accessible.
- Keep all 5 columns in portrait without sideways scrolling. Prioritise legible labels over forced square aspect ratio. Bilingual cards show transliteration prominently and meaning underneath where it fits. Show complete text on opening. Support 320–430px widths, text zoom, keyboard and safe areas. Use icons as well as colour for locks, drafts, awaiting sync, accepted, in review, verified, rejected and winning states.
- Tap a square to expand and flip it smoothly from its real position into a full-screen flashcard. The reverse transition lands on the same cell after a durable local save. Support Back, autosave, an accessible submit action and comfortable multiline input with the keyboard open. Submission failures never erase text. Confirmed submissions are read-only.
- Required fields are “What did you hear?” (a specific teaching, example or prasang) and “Your personal takeaway” (how it relates to your life). Accept Gujarati script, Latin transliteration and English. No essay requirement. Keep optional links collapsed.

## 5. Game, speakers and identity

An authenticated organiser creates an event with name, date, configurable capacity (50 default), six-character join code, public HTTPS joining URL and locally generated QR. Join by display name, without signup, email or installation. Require connectivity on first join. Use persistent anonymous sessions, disambiguate duplicate display names, reuse valid sessions and provide secure organiser-assisted device recovery. Never recover a board by name alone. Distinguish registration from gameplay. Lifecycle is draft, registration, active, paused, reconciliation, finalised, archived.

Give every player a server-generated independent random permutation of 25 concepts, no free centre, stable cell and position identities. Keep layout across refresh and reconnect except authorised swaps. Validate membership, session, cell ownership, concept revision, submission windows, speaker identity, duplicates and reward eligibility server-side. Use transactions, unique constraints and per-player idempotency. Detect exact duplicate text reuse for human review only. No AI grading. Keep reflections private to the player and authorised organisers. Protect admin routes, database functions and subscriptions. Keep projector data aggregate-only and guard exports against spreadsheet formula injection.

Model speakers separately from talks, many-to-many. Admin can add, rename, assign type/photo and achievement eligibility, archive or replace speakers, accommodate guests and correct mistakes with impact preview and history. Create, reorder, skip, pause, resume, end, extend, reopen and cancel talks. Support configurable automatic timing and manual controls (default). Hide future topics. One active talk by default. Five-minute configurable grace period. Allow overlapping eligible talks. No arbitrary speaker names.

- Default restricted mode selects the sole eligible speaker automatically. If multiple speakers or grace windows apply, offer a dropdown of valid speaker/talk pairs with remaining time.
- Automatic mode locks the active speaker if unique. If co-presenters exist, select among them. Open mode intentionally allows any already delivered eligible talk. Never allow future talks. Server-enforce mode, pause, deadlines and any per-talk cap (unlimited default).
- Preserve the original speaker, talk and concept if they change during typing. Never silently reassign. Use grace or exceptional review.
- “Connect to a previous reflection” opens a sheet of this player's earlier accepted reflections from different speakers with previews. One optional link and a required explanation if linked. No additional square or second free speaker field. Handle cached earlier reflections and invalidate achievement eligibility if a dependency is rejected.

## 6. Seed vocabulary and live edits

Seed the following five editable categories with five entries each. Brackets contain the separate English translation. Write a concise, specific, editable listening hint for every concept, giving no answer or speaker. For Nimit Bhav, for example, suggest listening for someone who achieves something and credits Bhagwan.

- Personal Growth — Overcoming Ego | Antardrashti [Inner Awareness] | Pure Intentions | Overcoming Distractions | Gratitude
- Devotion — Heartfelt Bhajan | Selfless Seva | Rajipo [Pleasing God] | Agna Palan [Following God's Wishes] | Dasatvabhav [Servant Attitude]
- Relationships — Atmiyata [Sense of Belonging] | Unconditional Love | Nirdoshbuddhi [Faultless Vision] | Respect Despite Differences | Spiritual Company
- Spiritual Discipline — Self-Discipline | Overcoming Laziness | Control of Senses | Detachment | Suruchi [Spiritual Inclination]
- Spiritual Understanding — Divine Grace | God's Protection | Nimit Bhav [Being God's Instrument] | Prabhumay Drashti [Divine Vision] | Refuge in Saints

Admin can save reusable sets, add and remove entries before launch, and replace concepts live. Enforce 25 unique starting entries. Separate cosmetic corrections from meaning changes. Version wording and categories, keeping the original submission snapshot. Live replacements update unearned cells in place, preserving locks, submitted cells, verified work and board position. Do not silently invalidate queued work, active forms, linked reflections or power-up history. An old-version attempt arriving later goes through conflict review. If an old entry is rejected, reopen against the current applicable version. Prevent duplicates on every affected board. Preview known impact, flag unknown offline activity and keep an audit trail. Send changes incrementally with a subtle flip.

## 7. Bingo and adjudication

Detect five rows, five columns and both diagonals, with configurable diagonals and intersecting lines enabled by default. Claim one line, two distinct lines or full house. Only accepted, synchronised submissions count for official claims. Show provisional completion offline. Record claims in server receipt order independently of review time. Flag network exceptions for admin adjudication without backdating from a device clock.

Show the moderator the exact winning positions, speakers, sessions, submission times and responses, with an optional random square for a verbal explanation. Verify unique outstanding squares only, reusing previous approvals. Support individual approval and rejection with reasons. Rejection reopens the cell for a new response, preserves history and recomputes dependent claims, group progress and stickers. Avoid duplicate claims, repeated review or silent revocation of confirmed prizes. Use explicit audited corrections. One main physical prize per player by default, with configurable allocations. Keep achievement progression open to everyone.

Celebrate each new completed line with a directional golden sweep, double lines with coordinated highlights, and full house with rippling cards and lightweight golden petals. Distinguish pending, eligible and officially approved. Reserve personalised congratulations for approval. Combine simultaneous celebrations, persist event IDs to avoid replay on refresh, defer during typing and allow dismissal.

## 8. Mystery squares and power-ups

Default to eight mystery squares, revealable in configurable waves of 2, 3 and 3. Admin controls count including zero or more than five, assignment, seal types, timing, groups, preview and manual individual/group/all reveals. Ensure opening play is possible and warn if rewards depend on impossible thresholds. Balance initial playable lines across boards. Saffron and Golden seals allow personal reveals, Sacred seals require the organiser. Golden cards have distinctive art. Animate unsealing. Never relock after public release. Keep unrevealed mappings, labels and hints out of player data, bundles and caches. Generate opaque identifiers, keep seed data server-only. Offline reveals arrive at reconnect.

Default power-up progression, configurable per event:

- Join earns Hint. Three accepted squares earn Reveal. Three distinct speakers earn Swap. Seven squares earn Hint. Ten squares earn Reveal. First verified line earns Swap. Fifteen squares earn Hint.
- Swap (2 total) previews and then exchanges only revealed unused positions without drafts, pending or accepted submissions. No disruption to completed lines. Restrict same-device drafts locally, reconcile unknown offline work by stable identity. Record concept and position history.
- Reveal (2) privately opens an eligible seal, still requiring a reflection. If public release wins the race, charge nothing.
- Hint (3) gives a contextual listening clue for a revealed unearned concept. Reopening a previously unlocked hint is free, including offline.
- Grant once per threshold with an auditable ledger. Never charge failed uses, double-spend, trade, buy, reshuffle or add time. Confirm new spends online. Recalculate unspent eligibility on rejection without undoing completed moves or issuing duplicate grants. Disable inapplicable mechanics. No sticker-based reward farming.

## 9. Collectible album

Everyone earns the same collection organically. No assigned missions, surprise quizzes, extra sticker forms or separate sticker review. Use server-accepted data except where verification is specified. Give each sticker original die-cut artwork, white edges and distinct rarity finishes. A short skippable packet opening, bounce, shimmer and flight into the album should feel tactile. Combine multiple awards. Optional secret descriptions. Allow opening individually later. Show progress and pending state. Respect reduced motion.

Bronze / matte
1. First Step — one accepted reflection.
2. The Listener — five.
3. The Student — three unique eligible speakers.
4. The Explorer — first mystery square completed.
5. Halfway There — thirteen squares.

Silver / metallic
6. The Detective — three concepts in one talk.
7. The Connector — a valid cross-speaker link with explanation.
8. The Reflector — complete every Personal Growth concept on the applicable board.
9. The Discoverer — at least one in each applicable category.
10. The Strategist — a verified line containing a swapped concept.
11. The Scholar — six distinct eligible speakers.

Gold / foil
12. The Hidden Gem — accepted personal early-reveal response before public release. Ambiguous offline completions require an explicit moderator decision.
13. The Devotee — verified line with five distinct speakers.
14. The Purist — verified line with no assisted cells or positions. Track Hint, Swap and personal Reveal use. Public reveal is unassisted.
15. Hidden Wisdom — complete every assigned mystery square.
16. Double Delight — two verified lines.

Legendary / touch-responsive iridescence
17. Harisena Champion — verified full house.
18. The All-Rounder — cover every eligible speaker who actually spoke, counting each once. Finalise after the organiser confirms the roster.
19. The Collector — earn all other enabled, feasible stickers.

Admin can edit thresholds or disable stickers. Check feasibility against event rules, including zero mystery squares, unavailable power-ups, speaker counts, submission caps and categories. Do not auto-award empty-set achievements. Exclude configuration-impossible requirements from Collector, not missed personal opportunities. Recalculate following corrections. Persist award history and avoid duplicate grants or animations.

## 10. Organiser, projector and final recap

Admin works on laptop, tablet and phone. Give Live Control a current/next talk, Start Next Talk, End Talk, Pause, Extend, Reveal and Review Claims. Organise remaining sections around overview, schedule, speakers, players and recovery, vocabulary, mystery waves, power-ups, stickers, verification, projector, results and settings. Show connection freshness honestly and distinguish accepted from verified. Confirm risky edits and preview impact. Allow CSV export of authorised results and reflections. Explain access to personal content and provide event retention/deletion controls.

Collective goal defaults to round(registered eligible players × 25 × 0.60). Dynamic until locked by the admin, then stable unless explicitly recalculated. Offer custom percentage or number. Count unique current accepted cells only. Animate a lotus blossoming or diyas illuminating at 20%, 40%, 60%, 80% and 100%. Provide a legible read-only 16:9 projector view with QR/code, progress, participants, current speaker, totals and approved results. No public individual leaderboard, private content or admin tools.

Reconciliation closes ordinary submissions, receives queued exceptions for review, resolves claims, confirms speakers, rechecks rewards and finalises the event. No ordinary changes after finalisation. Preserve late recoverable text with an explicit resolution path.

My Journey should give a personalised keepsake with name, event, date, submitted concepts, unique speakers, lines, verified awards, sticker album, rarest sticker, power-ups used, personal reflections by speaker, user-selected favourite and optional “One thing I will implement from today”. Distinguish provisional from final. Provide a downloadable image or PDF, with a separate privacy-safe share summary excluding private text by default. Support Gujarati text in exports.

## 11. Bad-network performance and consistency

- Optimise first load and repeat visits. Render a small join screen before noncritical assets, split routes, avoid external fonts and heavy art. Measure compressed player bundle, cold join and cached return under stated throttling. Identify and fix bottlenecks.
- Version the service worker and app shell. Precache critical board, form and offline route assets after join. Do not report offline readiness until essential caching and durable storage succeed. Keep private data out of public HTTP caches. Isolate IndexedDB by player and room. Handle storage failures visibly and retain accessible text. Preserve outbox and drafts across service worker updates.
- After joining, reopen a previously cached game without network, including deep links. Restore the last board and cached speakers, mark stale information, open cards and save drafts locally without waiting on auth refresh or server responses. Allow drafts when speaker information is unknown without fabricating a valid session.
- Before closing a submitted card persist an immutable outbox item with UUID idempotency key, room/player/cell/concept version, intended talk and speaker, text, optional link and local metadata. Deduplicate retries atomically across tabs and devices. Separate draft, saved locally, syncing, accepted, review, verified and needs-attention states.
- Retry with bounded exponential backoff and jitter on foreground, reconnect, visibility change and manual retry. Use browser background sync where supported. Do not depend on a closed browser running. Fetch missed revisions, preserve queued data, handle expired auth and reconcile without last-write-wins data loss. Do not retry permanent conflicts endlessly.
- Expired deadlines, replaced concepts and stale sessions keep the original response and go to exceptional review. Never trust a device clock to prove timing. Keep original versions and outcomes auditable.
- Send narrow real-time updates for sessions, game state, private decisions, eligibility and aggregate progress. Use adaptive polling and snapshot recovery when subscriptions fail. Avoid broadcasting reflections, retry storms, unnecessary refetches and frequent full-board transfers.

## 12. Verification and morning handover

Verify against a clean installation. Run type checks, lint, automated unit/integration tests, production build and browser tests. Fix failures, rerun affected checks and review visual screenshots. Include reproducible scripts and an evidence table separating pass, fail, blocked and untested results.

- Exercise QR join, refresh/recovery, unique stable boards, co-speakers, links, grace windows, live edits, hidden concept access, all 12 lines, intersections, rejections, simultaneous claims and full house.
- Test concurrent swaps, grant deduplication, reveal races, assisted lines, rejected dependencies, disabled achievements, changing rosters, changing collective targets, privacy of exports, admin restrictions and projector permissions.
- Simulate 30 concurrent participants and test 50 where practical in an isolated environment. Exercise shared-IP anonymous admission with real Auth on the disposable stack. Inspect actual rate limits before event use. Default hosted anonymous sign-in limits may block the group on venue Wi-Fi. Test session reuse and avoid creating new identities on reload. Do not conduct a hosted load test or change shared service limits without authorisation.
- Simulate high latency, slow or failing initial loads, mid-typing disconnect, offline reload, closing with queued work, multi-player reconnect, expired deadlines, late event close, lost acknowledgements and storage errors. Check authoritative counts and idempotency after recovery.
- Inspect 320, 360, 375, 390, 412 and 430px widths, long bilingual labels, touch and keyboard behaviour, reduced motion, admin tablet view and 16:9 projector. Test Chromium and WebKit where available. Identify real-device tests still outstanding.
- Finish with a concise MORNING_REPORT.md. Lead with the working preview URL if verified, or the exact one-command start path. Include branch/PR, test evidence and screenshots, administrator sign-in procedure without credentials, deployment state, blockers and shortest remaining steps. Include an event-day rehearsal covering join, offline readiness, a test claim and recovery. State explicitly if the build has not been verified with real Supabase or is not yet ready for 50 people.
