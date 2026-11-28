# CLAUDE.md — EZG Studio hub

Public static site for EZG Studio LLC, served by **GitHub Pages at the repo root**
(`https://ezgstudio.github.io/`). No build step — plain HTML/CSS.

## Structure
- `index.html` — the studio hub homepage (self-contained; inline CSS).
- `folio/` — Folio's landing page + legal pages (`folio/privacy.html`, `folio/terms.html`).
- `assets/` — hub images, favicons, logo SVGs.
- Future app pages go in their own folder: `situ/`, `fora/`, etc.

## Deploy
Push to `main` → GitHub Pages rebuilds automatically (live in ~1 min). That's it.

## Conventions
- Pages are **self-contained HTML with inline `<style>`** (no framework, no bundler).
- Brand: graphite `#1A1B18`, paper/cream, gold `#B58A2B` / `#D6A63A`;
  Schibsted Grotesk + JetBrains Mono for the hub. Product pages (e.g. Folio) carry
  their own product palette. Canonical brand tokens live in the private
  `ezg-assets` repo (`brand/tokens.css`).
- Keep layouts responsive (mobile-first gutters, no horizontal scroll).

## Guardrails
- **Do not change the URLs of `folio/privacy.html` or `folio/terms.html`.** They are
  referenced by App Store Connect and inside the Folio app. The old `folio-legal`
  repo now only redirects here.
- New app landing pages should be built from the **app-landing template** in the
  `ezg-assets` repo, then committed here as a new folder.
- Contact for the studio is ezgforge@gmail.com (already public on the site).

## Social posting (Bluesky)
- `.github/social/queue.json` — scheduled posts. A post publishes only when `"approved": true`
  and its `at` time has passed. Images reference repo paths (must be < ~976 KB, need alt text).
- `.github/social/post.py` — publisher; `python3 .github/social/post.py --dry-run` validates the queue.
- `.github/workflows/social.yml` — runs hourly on `main`, posts at most one due post per run,
  and commits the result to `.github/social/posted.json`. Never edit `posted.json` by hand.
- Secrets live in GitHub Actions secrets (`BLUESKY_HANDLE`, `BLUESKY_APP_PASSWORD`), never in the repo.
- `.github/social/profile.json` + `profile/avatar.png`, `profile/banner.png` — Bluesky profile.
  Apply with Actions → "Social posts" → Run workflow → task `profile` (untick dry run).
- `.github/social/accounts.py` + `follow.json` — Actions task `discover` lists active accounts by topic
  (read-only); task `follow` follows every handle in `follow.json` (max 40/run, skips existing).

## Instagram follow list
- Instagram can't be automated for following (no follow/search API; bots risk a ban), so the owner follows by hand from a
  master list. The list is an artifact page (https://claude.ai/artifact/LcMgH58qLKqoYRLdYqFKWM) with saved progress in its
  `follows` collection; `.github/social/instagram-follows.md` is the plain-text copy. The per-post-day follow reminders were
  cancelled on 2026-11-28 in favor of this list.
- To extend it on request: read `follows` first (ArtifactData), search with WebSearch (`allowed_domains: ["instagram.com"]`),
  list only handles that appear in results, skip accounts already on the list, political or NSFW accounts, and accounts tied
  to a specific local area. Then add rows to the page (republish) and to `instagram-follows.md`.
- Threads is paused (see below); skip it.

## Threads
- `.github/social/threads.py` — publisher (`check`, `test`, `publish`); secret `THREADS_TOKEN`. Queue entries carry a `threads`
  block (text ≤ 500 chars, optional image, `at`, `approved`). Actions tasks: `threads-check`, `threads-test` (never publishes).
- **Paused (2026-11-27):** the Threads account was disabled by Meta. `.github/social/threads.paused` makes `threads.py publish`
  a no-op; delete that file to resume. Threads queue entries keep their approvals. Skip Threads when suggesting follows.
