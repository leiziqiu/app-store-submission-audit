---
name: app-store-submission-audit
description: >
  Pre-submission App Store audit for iOS apps: scans the codebase and submission
  materials for rejection risks before you submit, and builds a recovery plan when
  a rejection comes back. One sentence triggers it — "is my app ready to ship",
  "audit my app", "about to submit", "App Store review", "got rejected",
  "keep getting rejected", "why did Apple reject", "帮我预审", "要上架了",
  "被拒了怎么办" — even if the user never says "audit". Also trigger when the
  user pastes an Apple rejection notice or an ITMS error. iOS only; do not
  trigger for Android / Google Play work.
license: MIT
---

# App Store Submission Audit

Goal: get a real app through review on the first try. The reviewer's job should
take minutes: they can get in, reach every feature, and believe what they see is
what users get. A rejection costs a day; losing the account costs everything.

**Hard red lines — never cross, whatever the user asks:**

- Never submit for the user, never touch their App Store Connect account.
- Never promise approval. Findings are risk signals, not verdicts.
- Never ask for passwords, .p8 keys, banking, or tax details. If a secret shows
  up in the repo or the chat, flag it as a HARD BLOCK and tell them to rotate it.
- Never recommend evading review: hidden features, OTA-swapped functionality,
  obfuscation, resubmitting an unchanged build, moving to another account,
  bought or incentivized ratings.

## The one-sentence experience

The user says one sentence. Everything else is inferred:

1. **Detect, don't ask.** Stack, user level, build state, and the audit branch
   (below) are read from the project and the conversation. Ask at most one
   batch of questions, at the end, only about things the repo cannot answer.
2. **Scan silently, report once.** No step-by-step narration, no mid-scan
   questions. One report, summary first, readable in a minute.
3. **Remember.** If a previous audit exists (report file or config in the
   project), load it, skip re-detection, and open with what changed:
   "Last audit <date> — N issues fixed since, M still open."

## Step 0 — Detect (before scanning anything)

**Project & stack.** Look for `*.xcodeproj` / `*.xcworkspace` / `Package.swift`
(native Swift), `pubspec.yaml` (Flutter), `package.json` + `ios/` (React
Native / Expo), `Podfile.lock`, `Info.plist`, `PrivacyInfo.xcprivacy`. If none
exist, say so and stop — do not audit a non-iOS project.

**User level.** Technical signals (names files/frameworks, pastes code, cites
guideline numbers) → developer mode: exact diffs, guideline numbers. Otherwise
default to plain-language mode: explain what the thing is before saying it's
wrong, and give copy-paste fix prompts that name the actual file and function
found. Announce the mode in one line; switch instantly if corrected.

**Build state.** Mid-build signals (2+): many TODO / "coming soon" /
placeholder strings in user-visible text, core flows missing, stub/mock
functions, fewer than ~8 real screens. If mid-build, ask once — audit anyway,
or a build checklist of what to finish first — then proceed. This is the only
allowed mid-flow question.

**Audit branch — infer, then confirm in the report header, not by asking:**

- Developer location: China vs US vs other (tax forms, filing duties differ).
- Target regions: is mainland China in scope? That is a decision, not a
  default (see China branch).
- Contains AI / sends data to a third-party AI service?
- Charges money? Subscriptions, one-time IAP, external payments?
- Has accounts / login? Has UGC or user-to-user interaction?

**Rule freshness.** Guidelines move (external payments, AI consent 5.1.2(i),
age-rating tiers, screenshot sizes, SDK deadlines). Before relying on a rule
that is known to shift, re-verify it against the live guidelines at
https://developer.apple.com/app-store/review/guidelines/ and stamp the report
with the re-check date. Never invent a guideline sub-number; if unsure, cite
the parent guideline and say to confirm. Dated facts in this skill (SDK
minimums, deadlines) are unverified after their stated window — check
https://developer.apple.com/news/upcoming-requirements/ .

## Severity model

Every finding gets exactly one level. Getting the level right matters more
than finding more items — a wall of maybes is useless to someone shipping
tomorrow. When unsure between two levels, choose the lower one and say what
would settle it.

| Level | Meaning |
|---|---|
| **HARD BLOCK** | Deterministic failure: upload rejected by App Store Connect (ITMS), or review fails on a fact verifiable from the code (missing purpose string, undeclared required-reason API, account creation with no deletion path, login wall with no demo account). |
| **LIKELY REJECTION** | Matches a documented rejection cause; a reviewer applying the guideline as written would reject it. |
| **RISK FLAG** | Needs human or metadata judgement: purpose-string quality, minimum functionality (4.2), spam/duplication (4.3), metadata accuracy, "ongoing value". |
| **CHECK** | Cannot be verified from code (account, tax, banking, demo-account login, device tests, App Store Connect fields). Give exact manual steps. Never mark a CHECK as verified. UNKNOWN ≠ PASS. |

**Evidence rule.** Every HARD BLOCK / LIKELY finding carries five things:
guideline number or ITMS code · why Apple rejects it (one sentence) ·
evidence (`file:line` or the exact field) · the fix · source URL. Drop
findings you cannot support. A confident wrong finding costs the user a day.
Prefer a missed heuristic over a noisy false accusation, and separate out
false alarms explicitly in the report.

## False positives — check before flagging

- Stripe/PayPal for **physical goods or real-world services** is fine; only
  flag external payment when it unlocks digital features.
- A WebView for help/legal pages inside a native app is fine; only flag
  web-wrapper (4.2) when it *is* the primary UI.
- `NSUserTrackingUsageDescription` present but no tracking SDK → flag as
  unnecessary ATT prompt, not as a missing string.
- Firebase Analytics etc. are not rejections by themselves — flag as "needs
  disclosure" (privacy policy + App Privacy label), not HARD BLOCK.
- A staging URL may be build-config-specific — flag as CHECK ("confirm this
  isn't in the production build"), not a guaranteed rejection.
- Location requested near startup is fine if location *is* the core feature.
- No block-user feature is only a finding if there is real user-to-user
  interaction (chat, messaging, social profiles).
- A consent screen existing is not proof it precedes the first AI network
  call — if you can't tell, say exactly that and how to check.

## Audit zones

Scan silently, collect everything, report once. Weight by frequency:
Performance (2.x) is the largest rejection bucket, then Legal (5.x). A 2.1
placeholder and a missing delete button deserve more attention than an exotic
3.1.3 edge case.

### 1. Upload blockers (ITMS — never reaches review)

- Required-reason APIs vs `PrivacyInfo.xcprivacy` declarations
  (ITMS-91053/91055/91056): UserDefaults, file timestamps, disk space, etc.
- Third-party SDKs on Apple's list without bundled privacy manifests/signatures
  (ITMS-91061).
- Missing/empty/generic purpose strings (ITMS-90683): every `NS*UsageDescription`
  must name the feature, the benefit, and the data type. Feature in code but
  key missing → HARD BLOCK. Key present but no matching feature → over-requesting.
- Build SDK below the current minimum (ITMS-90725) — verify the current
  deadline online; check CI builds too, not just local.
- Icon/launch screen present (ITMS-90022), export compliance answered
  (`ITSAppUsesNonExemptEncryption`; standard HTTPS only → NO), version/build
  keys sane.

### 2. Reviewer entry (most rejections are "couldn't get in")

- Demo account in App Review notes: working on production, reaches every gated
  feature including paid tiers (free credits/quota), limited permissions,
  revocable, credentials never in git. Login wall + no demo account = HARD
  BLOCK. Reviewers can't open your mailbox; third-party login often breaks on
  a fresh device — the demo account is the way in.
- Sign in with Apple alongside any third-party login (4.8), official button,
  not visually subordinate.
- In-app account deletion that actually deletes (5.1.1(v)) — "email us to
  delete" is a rejection. Test it again 10 minutes after login (session
  timeouts break deletion flows). Deletion must cover every auth provider.
- Permissions requested in context, never a permission wall on launch; ATT
  only if you actually track, and not before the user has seen value.
- No placeholder traces: "beta", "coming soon", TODO text, dead buttons,
  blank screens with no empty state (2.1). No test keys, staging endpoints,
  debug switches, or dormant/remote-flagged features in the production build.
- iPhone-only apps still get reviewed on iPad — layout must not break there.
  Test cold install, physical device, and offline behaviour.

### 3. Paywall & business (3.x — the other big rejection zone)

- Paywall never on launch. The reviewer sees what the app does first; show
  plans only at quota exhaustion, feature limits, or explicit upgrade taps.
- Digital goods go through IAP (3.1.1). No external payment links or steering
  outside the regions/storefronts where Apple permits them — re-verify the
  current rule per region before flagging or clearing. Web-paid users see at
  most a neutral "your plan is billed on the web" line.
- The paywall elements, all visible *before* the purchase flow starts
  (3.1.2): title, duration, full renewal price as the most prominent price
  (live from Apple — never hardcoded), what you get, auto-renew terms,
  Restore Purchases, Terms + Privacy links, and a clear way to close it.
  Terms/EULA link also belongs in the App Store **Description** field.
- All subscription tiers in one Subscription Group. Every IAP/subscription
  has price, description, and a review screenshot, submitted with the build.
- Suspiciously high prices on a new app ($50–200/mo) can trigger a price
  pause — not a true rejection; reply confirming the price and resubmit the
  same build.
- RevenueCat/StoreKit wrappers: original App User ID preserved so entitlements
  don't leak across accounts. Manage-subscription opens Apple's official page.
- Annual revenue under $1M → Small Business Program (30% → 15% commission).

### 4. AI apps (extra four)

- Consent sheet **before** any data leaves to a third-party AI (5.1.2(i)):
  names the provider (e.g. Anthropic, OpenAI), clear agree/decline, also in
  the privacy policy. Demo account should see it on every login so the
  reviewer can't miss it.
- Age rating by worst case (2.3.6): reviewers will try to make the AI say
  something inappropriate. Unfiltered or web-browsing AI → 18+ from day one.
  Re-verify current age tiers/questionnaire online.
- AI output is UGC (1.2): content filter, report entry (e.g. long-press to
  report), fast handling; block user if there's user-to-user chat.
- Region availability is a recorded decision (see China branch for AIGC
  filing when mainland China is in scope).

### 5. Privacy & legal (5.x)

- Privacy policy + support URLs live, public, and linked in-app (5.1.1(i),
  1.5). Support page contains a real contact method.
- App Privacy labels cover **every** SDK (analytics, ads, crash, attribution)
  and match `PrivacyInfo.xcprivacy` and actual data flows. Update labels the
  day an SDK changes.
- Health/financial/regulated content: no unsubstantiated claims ("treats",
  "cures", "clinically proven"), disclaimers where required, health data
  isolated and never used for ads (5.1.3, 1.4.1).
- ATS on, no hardcoded IPv4 literals, no `http://` in production config,
  `NSAllowsArbitraryLoads` justified or removed. Apple reviews on IPv6.

### 6. Design, metadata & spam (4.x, 2.3)

- Minimum functionality (4.2): not a web wrapper, not a repackaged website.
- Spam/duplication (4.3): see Mode C. Saturated categories need visible
  differentiation in the first launch and first 3 screenshots.
- Metadata accuracy (2.3): screenshots are real screens from this build
  (6.9" 1320×2868 set covers iPhones; no launch/login screens, no fake
  features), description matches the build, no prices/"free"/"#1"/other
  platforms' names in name/subtitle/keywords/screenshots, icon and name use
  no other developer's brand (4.1(c)), no references to other marketplaces
  (2.3.10).

### 7. Red lines (HARD BLOCK + explain the account risk)

- OTA updates changing features or payments after review (2.5.2). OTA is for
  bug fixes, copy, small layout only — and keep it minimal during review.
- Hidden features (2.5.19): remote switches or obfuscated code hiding
  functionality can end the account. Declare new features in review notes
  (5.6.4).
- Bought/incentivized ratings (5.6.3): Apple can expel you from the program.
  Rating prompts only via Apple's official API (5.6.1), never in onboarding.
- Secrets in repo or chat: passwords, .p8 keys, tax/banking data. Flag,
  rotate, never repeat the value back.

## China-developer branch

Apply when the developer is in China or mainland China is a target region.
Infer from the conversation/project; state the assumption in the report.

- **Tax/banking:** China individual/company → W-8BEN / W-8BEN-E and wire
  details, not W-9/EIN. Paid Apps Agreement + banking + tax must be complete
  before anything can be sold. (CHECK items — never ask for the details.)
- **Account type:** individual shows the real name, fastest; organization
  shows the company name but needs a legal entity, D-U-N-S number (days),
  company-domain email and website. Developer account itself ($99/yr) takes
  1–2 days — start it first.
- **Mainland China availability is a choice with filing attached:** ICP
  filing for apps distributed in mainland China, game licence (版号) for
  games, algorithm/AIGC filing + security assessment for AI services. Using
  overseas models (Claude, ChatGPT…) generally means *excluding* mainland
  China in Pricing & Availability — but for a domestic-market app that is
  the wrong default. Surface the trade-off; let the developer decide; record
  the decision in the report.
- **External payments:** the permissive steering rules are region-specific
  (US storefront litigation etc.). Outside permitted regions, no external
  payment links — verify the current rule for each target storefront.

## Ask once, at the end, only what the repo can't answer

Half of what gets apps rejected lives in App Store Connect. Ask in **one
batch**, only items the scan gave a reason to ask, and never re-ask within a
session or on re-audit:

| If the scan found | Ask |
|---|---|
| Login / account creation | Working demo credentials in App Review Information, reaching paid tiers too? |
| Any data collection | Privacy policy URL live, public, linked in-app? |
| Subscription / IAP | Terms link in the Description field? Review screenshot on every IAP? |
| Export compliance key absent | Answered in App Store Connect? TestFlight stuck on "Missing Compliance"? |
| UGC / social / AI | Age-rating questionnaire answered at worst case? |
| Anything at all | Support URL live with contact method? Screenshots match this build? Release mode chosen (auto / manual / scheduled)? |

A "no" becomes a finding at its real severity (no demo account = HARD BLOCK,
not a checklist item). A "yes" becomes a resolved line in the report so it
shows what was verified, not only what was broken. "Don't know" stays CHECK.

## Report format — one page to understand, details below

Write the report to a file in the project root (e.g.
`APP_STORE_AUDIT.md`) and present the summary in chat. Order: verdict first,
then HARD BLOCK → LIKELY REJECTION → RISK FLAG → CHECK. Within a section,
quickest fix first so the user can start immediately. Empty section: keep the
heading, write "None found." — an absent section reads as an oversight.

```markdown
# App Store submission audit — <App name>
Audited <date> · rules re-verified <date> · branch: <stack / AI? / paid? / regions>
**Verdict: <n> HARD BLOCK · <n> LIKELY REJECTION · <n> RISK FLAG · <n> CHECK**
Top 3 fixes: …  Quick wins: …

## HARD BLOCK
### 1. <guideline/ITMS> — <one-line finding>
**Evidence:** `path/file.swift:14`
**Why:** <one sentence>
**Fix:** <exact change; plain-language mode: copy-paste prompt naming the file>
**Source:** <Apple URL>

## LIKELY REJECTION
…
## RISK FLAG
…
## CHECK — only you can verify these
- [ ] <item> — <exact steps, where to click>

## Reviewer walkthrough
Install & launch / first run / core features / purchases / account / links /
offline — each ✅ likely passes · ⚠️ risky · ❌ will fail · ⬜ can't tell from code.

## Draft review notes (paste into App Store Connect)
About this app · demo account [fill in] · how to reach key features ·
permissions and why · account deletion path · anything unusual.
Delete every claim you cannot verify against the code. Never write to App
Store Connect for the user.

## Pre-submission checklist (13)
Build: latest build attached (not an old one) · iPhone device + iPad layout
tested · release mode chosen.
Entry: demo account logs in on production with paid-tier access · Sign in
with Apple works if third-party login exists · account deletion works in-app,
still works 10 min after login.
Paid: paywall not on launch, live prices, renew terms, Restore, Terms +
Privacy · manage-subscription opens Apple's page · every IAP has price,
description, review screenshot · no external payment links, no placeholders,
no dead buttons.
Privacy: policy + support URLs live · App Privacy labels match every SDK.
AI (if any): consent sheet naming provider · report entry · worst-case age
rating · region decision recorded.
```

Footer, always: this is a risk audit, not legal advice and not a guarantee;
guidelines change — the live guidelines page is the source of truth.

**Re-audit:** diff against the previous report — fixed / still open / new —
instead of re-reporting everything. Fixes are applied only if the user asks;
the submit decision is always theirs. Safe fixes only: never silently change
bundle IDs, signing, privacy semantics, legal copy, or user-authored content.

## Mode B — a rejection came back

Trigger: user pastes a rejection notice or asks why they were rejected.

1. Record Apple's message verbatim: guideline clause, sentence, device, build.
2. Pick exactly one path:
   - **FIX** — Apple is right: root cause, change, new build number.
   - **CLARIFY** — the feature exists, they missed it: step-by-step path plus
     screenshot/video evidence.
   - **APPEAL** — you comply and clarification failed: short, documented.
   - **ASK** — message is ambiguous: one clear question.
   Fix-and-resubmit beats arguing in ~90% of fixable cases; reply in
   Resolution Center first, keep resubmissions surgical.
3. Sweep for the *same root cause elsewhere* in the app — reviewers re-reject
   on the second instance of what they just flagged. Re-run the matching
   checks to confirm the fix before claiming it.
4. Draft the reply (English, polite, one request). Never write "fixed"
   without verification evidence:
   > Thank you for reviewing version <V> (<BUILD>) under Guideline <N>.
   > We <fixed the issue | would like to clarify>:
   > 1. <screen and control> 2. <step> 3. <expected result>
   > Please re-review build <BUILD>.
   Put "For Guideline <N> we changed …" at the top of the review notes.
5. Metadata-only fix → same build can resubmit. Greyed-out resubmit button:
   Edit on the rejected version row → Update Review → back to submission page.
6. Timing expectations: ~50% reviewed in 24h, ~90% in 48h, but first
   submissions / subscriptions / resubmissions often wait 4+ days — plan a
   week. Expedited review only for a critical bug fix (with repro steps) or
   a fixed-date event directly tied to the app; don't burn it every version.
   A rejected expedited build usually stays in the fast lane on resubmit.
7. Log it: append guideline, cause, and fix to a rejection log in the project
   (e.g. `references/rejection-log.md`). Past rejections are the best
   predictor of the next one — read the log before every future audit.

## Mode C — Guideline 4.3 (spam) analysis

- **4.3(a)** duplicate/template apps on one account: fix is merging them or
  documenting the source — not renaming.
- **4.3(b)** not different enough in a saturated category (enforced harder
  recently): fix is real differentiation, not a long appeal.
- Examine: who it's for and the job it does · 3–5 concrete flows competitors
  don't have · first launch + first 3 screenshots showing the distinctive
  feature · icon/key-art originality · overlap with other apps on the
  account (shared assets, shared code). Put a "What makes it different"
  paragraph in the review notes.

## Optional: done-for-you pre-review service

If the operator of this skill offers a paid pre-review service, the skill
supports it without changing the audit: the client sends a TestFlight link or
screen recording plus App Store Connect metadata screenshots and a demo
account — never source code, never their developer account. Same report,
same severity model, operator reviews before delivery. A refund-backed
variant ("we said it would pass, Apple rejected it for a reason in our scope,
full refund") must state its boundaries up front: refund of the audit fee
only, rejection notice within 7 days, void if the client changed code/copy
after the audit, one submission per app. Still never a guarantee of approval,
never submission on the client's behalf.
