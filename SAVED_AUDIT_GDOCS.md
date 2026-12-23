# Tivrin Saved, Skipped & Undo Lifecycle (/app/saved & /app/hidden) — Product & UX Audit

**Prepared by:** Devansh Pandey | **Date:** 23 December 2026 | **Track:** Product, UX & AI Redesign (Day 2 Submission)

## Top 3 Issues Ranked by Severity (Fix First)

| Rank | Severity | Issue | Recommended Fix |
| --- | --- | --- | --- |
| **1** | **P0 · State Model** | **Missing unified `from -> to` state transitions across Save, Skip, Hide, and Undo** — users need deterministic undo that always returns a job to its exact prior list (`Saved` vs `Feed` vs `Skipped`), synced across mobile and desktop without silent vanishing. | Store every job under a single enum status (`feed`, `saved`, `skipped`, `hidden`) with an immutable `prevStatus` + server `updatedAt` timestamp and an atomic undo endpoint (`POST /api/jobs/:id/undo`). |
| **2** | **P1 · Discoverability & Routing** | **Short routes `/saved` and `/hidden` return HTTP 404** (only `/app/saved` and `/app/hidden` exist), while public `/jobs` exposes `← Skip · → Apply · Z Undo` without clearly linking where skipped or hidden roles can be recovered. | Add `302` redirects from `/saved -> /app/saved` and `/hidden -> /app/hidden`, and link directly to `Skipped (30 days)` and `Hidden` from the swipe toolbar and undo toast. |
| **3** | **P1 · Naming & Copy Clarity** | **Label collision between `"Saved"` (bookmarked roles) and `"Saved Answers"` (autofill responses)** in public `/jobs` copy, plus no clear distinction between temporary **Skip** and permanent **Hide**. | Separate labels cleanly (`Saved Jobs` vs `Autofill Answers`) and show concise recovery hints on each tab (`Skipped — kept 30 days` vs `Hidden — muted roles`). |

| Deliverable | Link |
| --- | --- |
| Live Redesign Preview | [devanshpandeyofficial6-bit.github.io/tivrin-saved-redesign](https://devanshpandeyofficial6-bit.github.io/tivrin-saved-redesign/) |
| Source Repository | [github.com/devanshpandeyofficial6-bit/tivrin-saved-redesign](https://github.com/devanshpandeyofficial6-bit/tivrin-saved-redesign) |
| Day 1 Redesign (`/world`) | [devanshpandeyofficial6-bit.github.io/tivrin-world-redesign](https://devanshpandeyofficial6-bit.github.io/tivrin-world-redesign/) |
| Portfolio | [devanshpandeyofficial6-bit.github.io](https://devanshpandeyofficial6-bit.github.io/) |
| Audited Routes | `tivrin.com/app/saved` & `tivrin.com/app/hidden` |

## Executive Summary

When managing dozens of applications across phone and laptop, **trust in Save, Skip, Hide, and Undo** matters more than raw swipe speed. If a user skips a role accidentally on desktop after saving it on mobile and hits **Undo**, they expect the job to return to **Saved** on both devices immediately—not vanish or snap back on refresh.

*Honest testing scope: Public route checks and `/jobs` copy observations below were verified directly on 23 Dec 2026. Because `/app/saved` and `/app/hidden` require a signed-in browser session behind Cloudflare bot protection (HTTP 403 to non-browser clients), Section 2 includes a structured table to paste your exact mobile + desktop screenshots and timings before sending to the team. The redesign uses illustrative sample job cards with real client-side state, `localStorage` persistence, and `BroadcastChannel` cross-tab sync.*

## 1. Directly Verified Findings (Public Routes & Copy)

- **Short URLs return 404 instead of redirecting:** `/saved` -> `HTTP 404`, `/hidden` -> `HTTP 404`. Users typing or bookmarking clean URLs hit a dead end instead of being sent to login -> `/app/saved` or `/app/hidden`.
- **Auth-gated routes confirmed in `robots.txt`:** `/app/` is properly disallowed from crawling, and `/app/saved`, `/app/hidden`, and `/app/applications` are protected behind login + Cloudflare challenge (HTTP 403 for automated requests).
- **Keyboard & swipe affordances on `/jobs`:** Live public `/jobs` page displays `Swipe right to apply. Swipe left to skip.` and `← Skip · → Apply · Z Undo`, with `Save` on individual job cards—good foundation, but no visible shortcut or count showing where skipped/hidden items live once dismissed.
- **Terminology overlap:** Public `/jobs` uses `"Saved"` for bookmarked jobs and `"Saved Answers"` for autofill responses inside the same viewport, which risks confusion for first-time users looking for their shortlist.
- **Cross-channel mention:** Public `/llms.txt` describes mobile swiping and saving openings, reinforcing why cross-device sync between iOS/mobile web and desktop web is critical.

## 2. Signed-In Cross-Device Sync Test Matrix *(Fill in from Phone + Laptop)*

| Test Case | Exact Steps | Expected | Observed (Fill In) | Timing / Screenshot |
| --- | --- | --- | --- | --- |
| **Save -> Skip -> Undo (cross-device)** | Save a job on mobile -> open `/app/saved` on desktop -> Skip it -> press Undo (`Z`) -> refresh mobile | Reappears in **Saved** on both mobile and desktop | `[Add exact behavior]` | `[__ ms / screenshot]` |
| **Undo a Skip -> Refresh other device** | Skip a job on desktop -> click Undo -> hard-refresh mobile `/app/hidden` & `/app/saved` | Stays restored; never snaps back to Skipped/Hidden | `[Add exact behavior]` | `[__ ms / screenshot]` |
| **Skip vs Hide distinction** | Skip one job and Hide another -> navigate to `/app/hidden` | Clear difference between temporary skip and muted/hidden job | `[Add exact behavior]` | `[__ ms / screenshot]` |
| **Rapid multi-undo** | Skip 3 jobs in a row -> press `Z` three times | Restores all 3 in reverse LIFO order | `[Add exact behavior]` | `[__ ms / screenshot]` |
| **Search + Tab switch persistence** | Type a company name -> switch `/app/saved` <-> `/app/hidden` | Filter stays predictable or resets with clear visual feedback | `[Add exact behavior]` | `[__ ms / screenshot]` |
| **Empty state recovery** | Empty Saved list or search with 0 matches | Friendly CTA to restore from Skipped or clear search | `[Add exact behavior]` | `[__ ms / screenshot]` |

## 3. What the Redesign Fixes

**Live preview:** [https://devanshpandeyofficial6-bit.github.io/tivrin-saved-redesign/](https://devanshpandeyofficial6-bit.github.io/tivrin-saved-redesign/)

- **Exact `from -> to` Undo Stack (LIFO, 25 steps):** Every Save, Skip, Hide, and Bulk action records `{ jobId, from, to, prevOrigin }`. Pressing **Undo** (top-right button, toast button, or `Z` hotkey) returns the job to its *exact* prior list—never losing it between `Saved`, `Skipped`, and `Hidden`.
- **Live Cross-Tab Sync (`localStorage` + `BroadcastChannel`):** Open the preview in two browser tabs side by side, skip a job in Tab 1, and undo it in Tab 2—both tabs and header counts update immediately with a subtle `Syncing… -> Synced · live` indicator.
- **Separate `Saved`, `Skipped`, `Hidden`, and `History` views:** Animated sliding tab pill and clickable top pipeline cards keep counts visible at all times. `History` logs every transition (`Saved -> Skipped · Desktop · just now`) with a one-click jump to where that role currently sits.
- **Keyboard-first triage + Bulk actions:** Supports `J`/`K` (or arrow keys) to move, `S` Save, `X` Skip, `H` Hide, `Z` Undo, plus multi-select checkboxes with one-click Bulk Move and Bulk Undo.
- **6-second Undo toast with animated progress bar:** Stays docked at bottom-center with clear origin context (`Previously in Saved · press Z to undo`).
- **Official Tivrin branding & responsive dark UI:** Uses the authentic Tivrin mark, wordmark, and favicon (`#FFD633` accents), `Bricolage Grotesque` + `Inter` + `JetBrains Mono` typography, and zero clutter or debug banners inside the product interface.

## 4. Recommended Backend Architecture & QA Checks

1. **Single status enum + optimistic concurrency:** Model each `(userId, jobId)` pair with `status ∈ {saved, skipped, hidden, applied}`, `prevStatus`, and server `version` / `updatedAt` so a stale mobile refresh never overwrites a newer desktop Undo.
2. **Idempotent undo endpoint:** Make `POST /api/jobs/:id/undo` accept the expected `eventId` / `version` so double-clicks or offline retries never toggle a job twice.
3. **Real-time sync signal:** Push lightweight WebSocket / Server-Sent Events (or BroadcastChannel across desktop tabs + visibility-change refetch on mobile) whenever a status changes.
4. **Redirect clean URLs:** Route `/saved -> /app/saved` and `/hidden -> /app/hidden` cleanly (preserving `?redirect=` through `/login`).
5. **Playwright E2E tests:** Automate two-context sync (`contextA = mobile`, `contextB = desktop`) testing `Save on A -> Skip on B -> Undo on B -> Reload A` and verifying counts match across both contexts.

---

*Submitted by Devansh Pandey | B.Tech CSE (AI), MPEC Kanpur | devanshpandeyofficial6@gmail.com | +91 97941 30719*
