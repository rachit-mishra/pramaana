# Changelog

All notable changes to Pramaana are documented here. Format loosely follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [0.4.0] - 2026-12-04

### Changed
- Analyses now read the actual article. Claude is given a web fetch tool
  and scores what the piece really says (its claims, sources, and what it
  leaves out) instead of inferring from the URL and outlet. If an article
  can't be fetched (paywall, block, dead link), the verdict says so
  rather than guessing.

### Added
- Admin: an already-approved article's event can be edited, so stories
  can be regrouped in Story Comparison without re-approving.

### Fixed
- CJP Protests event carried the wrong year (2025), splitting its
  coverage into two story groups. Now tagged 2026.

## [0.3.1] — 2026-08-30

### Fixed
- Story comparison cards showed a truncated snippet with no way to read
  the rest. Each card is now a real link to that article's full analysis
  (`/pramaana?id=<share_id>`), reusing the existing shared-result page
  logic. Added a "Read full analysis" cta and hover state so cards read
  as clickable.

## [0.3.0] — 2026-08-29

### Added
- **Story Comparison**: articles covering the same event are grouped and
  shown side by side, so the same story can be compared across outlets
  instead of read in isolation. Launched with two real clusters from the
  seed dataset (Operation Sindoor, CJP Protests & Crackdown).
- Headline "credibility gap" stat per story group, with Most Credible /
  Least Credible badges on the score extremes.
- Every outlet in a story group now gets a full card (title, score, "who
  benefits" note) in a horizontally scrollable strip — no outlet is
  demoted to a text-only row regardless of where it ranks.
- "Copy this comparison" button — puts a ready-to-share text summary of
  the gap on the clipboard.
- Caveat note on every story group clarifying that a lower score reflects
  structural one-sidedness (government position papers, state
  broadcasters, declared institutional leans), not a false-claims verdict.
- Two-column layout: Outlet Credibility Index is now a sticky sidebar next
  to the analyzer, visible without scrolling.
- Methodology link added to the header nav.

### Changed
- `.page` container widened (860px → 1180px) to fit the two-column layout.

### Fixed
- Story card data was briefly embedded as inline JSON inside an `onclick`
  attribute during development; several real article titles contain
  apostrophes (e.g. "'Nothing Less Will Work'"), which would have broken
  the attribute and corrupted the page. Replaced with an index-based
  lookup before shipping.

## [0.2.0] — 2026-08-22

### Added
- CI on every PR/push: dataset schema validation (`scripts/validate_dataset.py`),
  Python syntax check, and a live URL-reachability check for dataset PRs.
- PR auto-labeling by changed path (`dataset` / `backend` / `frontend` /
  `documentation` / `ci`), and automatic `draft` ↔ `needs-review` label
  swapping on PR ready/draft transitions.
- Open Graph + Twitter Card meta tags and a generated share image, so
  links posted on social platforms show a real preview instead of a
  bare link.
- Favicon, `robots.txt`, `sitemap.xml`.
- `SECURITY.md` with a vulnerability-reporting path.
- Standalone visual identity (warm palette, Playfair Display type) —
  no longer visually tied to Flashpoint.
- Admin moderation history panel (approved/rejected audit trail).
- Toast feedback on approve/reject in the admin panel.

### Fixed
- `docker-compose.yml` mounted a named volume onto `/app/pramaana.db` as
  if it were a directory, which broke SQLite file creation for anyone
  self-hosting via Docker. Now mounts a directory with `DB_PATH` pointed
  at it.
- Dockerfile hardcoded port 8000; now respects Railway's dynamic `$PORT`.
- README no longer claims an MIT license that doesn't exist as an actual
  `LICENSE` file, or describes itself as "part of Flashpoint" post-rebrand.
- Removed all em dashes from user-facing copy.

## [0.1.0] — 2026-08-18

### Added
- Initial standalone repository, split out of the Flashpoint codebase.
- FastAPI backend with SQLite (local) / PostgreSQL (production) dual
  backend via `DATABASE_URL`.
- Moderation pipeline: articles land as `pending`, an admin sets the
  canonical outlet name and region, then approves or rejects. Scores are
  never editable by moderators.
- Admin UI (`/admin`) with `ADMIN_TOKEN` bearer-auth API routes.
- Seed dataset (`pramaana_data.py`) — version-controlled founding
  articles, auto-approved on every startup.
- Rate limiting: per-IP and global daily caps on fresh analyses.
- Self-host only model: no public hosted instance sharing an API key.
  BYOK (bring your own Anthropic key) throughout.
