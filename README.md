# Reel Scheduler

**This repository holds Reel Scheduler's public web pages:** the home page (`index.html`), the privacy policy
(`privacy.html`) and the terms of use (`terms.html`) that its Google (YouTube) and Meta app registrations link
to. The application code is not published here.

## What Reel Scheduler is

A personal multi-platform posting automation: a local desktop tool that schedules short videos to the
owner's own Facebook Pages, YouTube channels and Instagram accounts and posts them at the set time.

- **Facebook Page Reels** through Meta's Graph API (an existing Page access token; the tool never handles a
  Facebook password).
- **YouTube** through the YouTube Data API: Google sign-in per channel with an upload-only permission; each
  video is uploaded privately with a scheduled publish time and YouTube publishes it.
- **Instagram Reels** through Meta's Instagram content-publishing API.
- **Scheduling:** a persistent SQLite queue, bulk scheduling, a background upload worker with conservative
  publish recovery, a test mode that simulates every post without sending anything, and a browser dashboard
  (this week, new posts, queue, accounts) grouped by brand.
- **Hand-off from a video studio:** a bridge that turns scheduling commands written by a separate production
  app into queued posts.

## Stack

Node.js 22.16+ in a single JavaScript module with no npm dependencies (built-in `node:http`, `node:sqlite`,
`fetch`); a Windows desktop wrapper (Electron) with a tray icon; tests with `node:test`.

## Running it

The application is private and runs only on its owner's computer; there is nothing to install from this
repository. The pages here are static HTML.
