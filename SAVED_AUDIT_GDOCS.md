# Tivrin Saved, Skipped & Applications Lifecycle — Product & UX Audit

**Prepared by:** Devansh Pandey | **Date:** 23 December 2026 | **Track:** Product, UX & AI Redesign (Day 2 Submission)

## Top 3 Issues Ranked by Severity (Fix First)

| Rank | Severity | Issue (Verified on Mobile + Desktop) | Recommended Fix |
| --- | --- | --- | --- |
| **1** | **P0 · Hidden Actionable Card / Count Mismatch** | The banner reads **`We need your answer to continue (1)`** on **both** mobile and desktop (`tivrin.com/app/applications`), yet **only the AccuKnox (`Queued`) card renders** — the `HCLTech (Needs your review)` card is missing from the default view on desktop and hidden behind a separate `1 needs your answer` pill on mobile (which is not visible on desktop). Header counts also show `0 Saved / 1 Queued / 0 Applied / 0 Interviewing`. | Render `Needs your review` cards inline inside the queue (or make the banner directly clickable to scroll/expand them), keep the `1 needs your answer` pill visible on **both** mobile and desktop, and reconcile counts so pending review items are never invisible. |
| **2** | **P0 · False Trust Warning & Ambiguous Actions** | `Campus-Trainee` at **`HCLTech` (Lucknow)** via `SuccessFactors` is flagged **`⚠ Staffing agency`** with alarming copy: *"The application moved to another website: finish it yourself if you trust it."* On the same card, secondary actions are labeled **`Later`** and **`Remove`** with no clear distinction between Save, Skip, Hide, or Undo — and no visible **`Hidden`** tab next to `Deadlines` and `Skipped`. | Whitelist verified enterprise employers (`HCLTech` / `SuccessFactors`) so real brand postings do not trigger staffing-agency warnings; soften copy to neutral redirect notice; rename `Later` / `Remove` clearly (`Save for later`, `Skip`, `Hide`) with explicit Undo and a visible `Hidden` tab. |
| **3** | **P1 · Mobile vs Desktop Parity & Routing** | Same job (`AccuKnox — AI/ML Trainee`) shows a **Yellow `⚡ Copy & open Employer site`** CTA on mobile but a **Blue `Open site ↗`** CTA on desktop. Desktop also clips the `My applications` heading slightly under the sticky header while scrolled, and `/saved` + `/hidden` return **HTTP 404** instead of redirecting into `/app/applications`. | Unify CTA label, color, and icon across breakpoints; add `scroll-margin-top` / sticky header padding so `My applications` never clips; add `302` redirects for `/saved` and `/hidden`; fix `"Saved"` vs `"Saved Answers"` terminology collision. |

| Deliverable | Link |
| --- | --- |
| Live Redesign Preview | [devanshpandeyofficial6-bit.github.io/tivrin-saved-redesign](https://devanshpandeyofficial6-bit.github.io/tivrin-saved-redesign/) |
| Web Audit Mirror | [devanshpandeyofficial6-bit.github.io/tivrin-saved-redesign/audit.html](https://devanshpandeyofficial6-bit.github.io/tivrin-saved-redesign/audit.html) |
| Source Repository | [github.com/devanshpandeyofficial6-bit/tivrin-saved-redesign](https://github.com/devanshpandeyofficial6-bit/tivrin-saved-redesign) |
| Day 1 Redesign (`/world`) | [devanshpandeyofficial6-bit.github.io/tivrin-world-redesign](https://devanshpandeyofficial6-bit.github.io/tivrin-world-redesign/) |
| Live Pages Audited | `tivrin.com/app/applications` (mobile & desktop), `tivrin.com/jobs`, `/saved`, `/hidden` |

## Executive Summary

Testing the live **signed-in** flow on **both phone and laptop** revealed that Tivrin consolidates `Saved`, `Queued`, `Applied`, `Interviewing`, `Deadlines`, and `Skipped` inside **`tivrin.com/app/applications`**. While the overall dark aesthetic and card structure look strong, the **biggest real-world bugs** are visibility and parity issues: an actionable **`Needs your review`** card (`HCLTech`) is announced in the queue banner on both devices yet vanishes from the desktop view, **`HCLTech` is falsely flagged as a staffing agency**, and **`Later` / `Remove`** give no hint whether a role goes to `Saved`, `Skipped`, `Hidden`, or permanent deletion.

## 1. Real Findings From Signed-In Mobile & Desktop Testing

| Area | Mobile Observed | Desktop Observed | Impact |
| --- | --- | --- | --- |
| **Banner vs Visible Cards** | Banner shows `We need your answer to continue (1)`, yet only `AccuKnox (Queued)` shows under `Queued`. Tapping the separate `1 needs your answer` pill reveals **`HCLTech (Campus-Trainee)`**. | Same banner (`We need your answer to continue (1)`), **only `AccuKnox` renders**, and the `1 needs your answer` pill is **not visible** next to `Deadlines | Skipped`. | Users see `(1)` action needed with nowhere obvious to click on desktop. |
| **Primary CTA Parity** | **Yellow** button: `⚡ Copy & open Employer site` | **Blue** button: `Open site ↗` | Inconsistent muscle memory and copy between phone and laptop for the exact same `AccuKnox` role. |
| **Employer Trust Warning** | `HCLTech · Lucknow` (`SuccessFactors`) shows **`⚠ Staffing agency`** + *"The application moved to another website: finish it yourself if you trust it."* | Card hidden behind missing pill (see row 1). | Scares freshers away from legitimate enterprise roles (`HCLTech` is not a staffing agency). |
| **Save / Skip / Hide Clarity** | Expanded card offers **`Later`** and **`Remove`** (ambiguous). No **`Hidden`** tab next to `Deadlines | Skipped`. | No **`Hidden`** tab visible. | Unclear where removed jobs go or how to undo safely. |
| **Header & Floating Widget** | `CSE Fresh...` truncates in top pill; yellow `Guide 3` button crowds the bottom-right corner above nav. | Sticky navbar partially clips the top of `My applications` when scrolled (`0 Saved`, `1 • Queued`). | Minor polish defects hurting first impression. |

## 2. Real Screenshots Captured (23 Dec 2026)

1. **Mobile — Default `Queued` view:** Banner reports `(1)` answer needed, yet only `AccuKnox` renders (`0 Saved`, `1 • Queued`).
2. **Mobile — After tapping `1 needs your answer`:** Reveals `HCLTech · Campus-Trainee` falsely tagged `⚠ Staffing agency` with scary redirect copy plus ambiguous `Later` and `Remove` actions.
3. **Desktop (`tivrin.com/app/applications`):** Shows **Blue `Open site ↗`** CTA (vs Yellow on mobile), clipped `My applications` header, missing `1 needs your answer` pill, and missing `HCLTech` card.

## 3. Public Route & Copy Observations

- **Short URLs return HTTP 404:** `/saved` -> `404` and `/hidden` -> `404` instead of redirecting users into `/app/applications`.
- **Auth protection verified:** `robots.txt` disallows `/app/`, and non-browser checks to `/app/saved`, `/app/hidden`, and `/app/applications` return Cloudflare challenge (`HTTP 403`).
- **Terminology overlap on `/jobs`:** Live public copy uses **`"Saved"`** for bookmarked jobs and **`"Saved Answers"`** for autofill responses inside the same flow.
- **Swipe affordances lack destination link:** `/jobs` shows `← Skip · → Apply · Z Undo`, without linking where skipped or hidden roles can be reviewed later.

## 4. What the Redesign Solves

**Live preview:** [https://devanshpandeyofficial6-bit.github.io/tivrin-saved-redesign/](https://devanshpandeyofficial6-bit.github.io/tivrin-saved-redesign/)

- **Zero hidden / disappearing cards:** Explicit top pipeline counters (`Saved`, `Skipped`, `Hidden`) and a sliding tab rail (`Saved | Skipped | Hidden | History`) keep every status visible and countable on **both** mobile and desktop.
- **Exact `from -> to` 25-step Undo Stack:** Every Save, Skip, Hide, and Bulk move records `{ jobId, from, to, prevOrigin }`. Clicking **Undo** (top button, 6-second bottom toast, or `Z`) always restores the job to its *exact* prior list — never losing it across tabs.
- **Live Cross-Tab Sync (`localStorage` + `BroadcastChannel`):** Opening two tabs side by side syncs counts, skips, hides, and undos instantly with a subtle `Syncing… -> Synced · live` indicator.
- **Unambiguous actions:** Replaces vague `Later` / `Remove` with clear verbs (`Apply`, `Skip`, `Hide`, `Restore to Saved`, `Unhide to Saved`), plus `J/K/S/X/H/Z` keyboard triage and multi-select bulk actions.
- **Official Tivrin dark UI:** Authentic Tivrin `T` mark, wordmark, and favicon (`#FFD633` accents), crisp `Bricolage Grotesque` + `Inter` + `JetBrains Mono` typography, and zero clutter or debug banners inside the app.

## 5. Recommended Engineering Fixes (Checklist)

1. **Unify `Needs your review` visibility:** Display pending review cards inside the queue/default list on both desktop and mobile and make the yellow banner clickable.
2. **Fix employer trust classifier:** Exclude known direct enterprises (`HCLTech`, etc.) and official ATS domains (`SuccessFactors`, `Workday`, `Zoho Recruit`) from the `Staffing agency` warning.
3. **Standardize actions & labels:** Replace `Later` / `Remove` with explicit `Save` / `Skip` / `Hide` backed by a single status enum (`saved | skipped | hidden | queued | applied`), `prevStatus`, and server `version` timestamp.
4. **Match mobile & desktop CTAs:** Pick one clear label and color (`Copy & open` or `Open site`) across both breakpoints.
5. **Fix header overlap & redirects:** Add top scroll margin so `My applications` never clips under the sticky navbar, and redirect `/saved` & `/hidden` into `/app/applications`.

---

*Submitted by Devansh Pandey | B.Tech CSE (AI), MPEC Kanpur | devanshpandeyofficial6@gmail.com | +91 97941 30719*
