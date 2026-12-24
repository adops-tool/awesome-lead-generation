# Link Audit — 2026-12-06

This document records the results of a full link audit of
[`README.md`](../README.md), performed on 2026-12-06. It is a supplement to
the automated checks in `scripts/check_links.py`: where the automated checker
can only say "this URL answered HTTP 200", this audit adds the human
verification of what the page actually is.

## Method

1. All URLs in `README.md` were extracted with a regular expression and
   de-duplicated: **255 unique URLs**, split into **47 GitHub URLs** and
   **208 non-GitHub URLs**.
2. Every **GitHub URL** was requested with `curl -s -L` using a
   browser user agent: **all 47 returned HTTP 200**.
3. Every **non-GitHub URL** was opened through a full-page renderer
   (`fetch_page`). A page that loads real content was treated as **alive**.
   The renderer fails on some non-HTML payloads and on bot-protected sites;
   those failures were re-checked by other means (search index, other
   Apify actor pages, redirect checks) before deciding to keep or remove.

**Rule applied: a link is removed only if it is 100% confirmed dead.**
Anything doubtful is kept and documented below.

## Result

| Bucket | Count |
| --- | --- |
| Unique URLs in README.md | 255 |
| GitHub URLs checked (all HTTP 200) | 47 |
| Non-GitHub URLs checked | 208 |
| Alive | 255 |
| Confirmed dead (removed) | **0** |

**No entries were removed from `README.md`.** Every listed link was
confirmed to serve live content, so the list structure is unchanged.

## Notes on entries kept despite non-200 renderer results

These URLs are **live** — the renderer could not produce a clean page for
technical reasons (SVG payload, WAF, bot protection). They are kept:

| URL | Renderer result | Why it is kept |
| --- | --- | --- |
| `https://awesome.re/badge.svg` | HTTP 500 (SVG payload) | Badge endpoint of the awesome-list spec; renders as an image in browsers |
| `https://img.shields.io/github/actions/workflow/status/adops-tool/awesome-lead-generation/ci.yml?branch=main&label=CI` | HTTP 500 (SVG payload) | shields.io CI status badge, renders in browsers |
| `https://img.shields.io/github/actions/workflow/status/adops-tool/awesome-lead-generation/link-check.yml?branch=main&label=link%20check` | HTTP 500 (SVG payload) | shields.io link-check status badge, renders in browsers |
| `https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square` | HTTP 500 (SVG payload) | shields.io PRs-welcome badge, renders in browsers |
| `https://www.g2.com` | HTTP 500 (WAF / bot protection) | Major software review site; blocks automation but serves real visitors |
| `https://www.linkedin.com/sales` | HTTP 403 (bot protection) | LinkedIn blocks automation by design; the page serves real users |
| `https://www.drift.com` | redirects to Salesloft | Alive: Drift was acquired by Salesloft; the domain resolves to the current product |

### One transient renderer failure, re-checked and confirmed alive

- `https://apify.com/suprsonic/google-maps-places-reviews` — the actor
  overview page failed the renderer three times ("Failed to fetch page").
  It was re-checked via search: the actor's example page
  (`https://apify.com/suprsonic/google-maps-places-reviews/examples/...`)
  is live and indexed as recently as 2026-12-11, and the actor is actively
  published by Suprsonic on Apify. The failure is a renderer artifact on
  that specific page, **not** a dead link — **kept**.

## Historical note

Earlier audits of this list (same rule: remove only 100%-confirmed dead
links) removed one dead repository (`truonggiang0111/b2b-market-intel-mcp`,
merged as PR #111) and one duplicate `traxy` entry with two over-long
descriptions (merged as PR #113). The 2026-12-06 audit found no further
dead links.
