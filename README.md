# app-store-submission-audit

**Audit your iOS app for App Store rejection risks before you submit — with one sentence.**

> "Is my app ready to ship?"

That's the whole interface. The skill detects your stack (Swift / Flutter / React Native), your level (plain language or developer), and your situation (AI? subscriptions? target regions?), scans silently, and returns one report: verdict first, findings ranked by severity, every finding backed by `file:line` evidence, a guideline number, and an exact fix.

中文简介：App Store 提交前预审技能。一句话触发，自动识别技术栈和开发者情况，静默扫描后给出一页看懂的报告——必被拒 / 大概率被拒 / 风险提示 / 需人工确认四级，每条带证据、规则编号和改法。含中国开发者分支（W-8BEN、大陆区 ICP/AIGC 备案取舍）和被拒后恢复流程。不代提交、不包过、不索取密钥。

Apple rejects roughly a quarter of submissions, and most rejections are the same handful of causes, visible in the source tree: an undeclared required-reason API, a missing Delete Account button, a hardcoded paywall price, a consent screen the reviewer never sees, a login wall with no demo account. This skill finds them while they're still cheap to fix.

## What it checks

| Area | Examples |
|---|---|
| **Upload blockers (ITMS)** | Required-reason APIs vs `PrivacyInfo.xcprivacy`, third-party SDK manifests, missing/generic purpose strings, SDK minimums, export compliance |
| **Reviewer entry** | Demo account reaching paid tiers, Sign in with Apple (4.8), in-app account deletion (5.1.1(v)), permission timing, placeholders & dead buttons (2.1), iPad layout |
| **Paywall & business (3.x)** | Paywall-on-launch, hardcoded prices, the required paywall elements (3.1.2), external payment links per region, subscription groups, IAP review screenshots |
| **AI apps** | Third-party AI consent naming the provider (5.1.2(i)), worst-case age rating, report/filter for AI output (1.2), region decisions |
| **Privacy (5.x)** | Policy/support URLs live and linked in-app, App Privacy labels vs every SDK, ATT only if you track, ATS/IPv6 |
| **Design & metadata (4.x, 2.3)** | Web wrappers (4.2), spam/duplication (4.3), screenshot & metadata accuracy |
| **Red lines** | OTA feature swaps (2.5.2), hidden features (2.5.19), incentivized ratings (5.6.3), secrets in the repo |
| **China-developer branch** | W-8BEN/W-8BEN-E instead of W-9, individual vs organization account, mainland-China ICP / game licence / AIGC filing trade-offs |

Plus two extra modes: **rejection recovery** (paste Apple's notice → FIX / CLARIFY / APPEAL path, Resolution Center reply draft, same-root-cause sweep, rejection log) and **4.3 spam analysis** (duplicate vs not-different-enough, and what actually fixes each).

## Design principles

- **One sentence in, one report out.** No questionnaire. Stack, level, and branch are inferred; the only questions come in one batch at the end, about things the repo can't answer (demo credentials, App Store Connect fields).
- **Severity you can act on.** HARD BLOCK (deterministic failure) → LIKELY REJECTION → RISK FLAG → CHECK (only you can verify). Quickest fix first within each level.
- **Evidence before confidence.** Every serious finding carries guideline number, why Apple rejects it, `file:line` evidence, the fix, and a source URL. Findings that can't be supported are dropped. UNKNOWN ≠ PASS — unverifiable items stay CHECK with exact manual steps, never silently passed.
- **False-positive discipline.** Stripe for physical goods, WebViews for legal pages, staging URLs behind build configs — checked against a gotcha list before flagging. A confident wrong finding costs you a day.
- **Rules re-verified, dated.** Shifting rules (external payments, AI consent, age tiers, deadlines) are checked against Apple's live guidelines and the report is stamped with the date.
- **Remembers.** Re-audits diff against the last report — fixed / still open / new — and past rejections are logged, because they're the best predictor of the next one.
- **Hard red lines.** Never submits for you, never touches your account, never promises approval, never asks for passwords or .p8 keys, never recommends evading review.

## Install

Clone into your agent's skills directory (Claude Code shown; any agent that reads `SKILL.md` skills works):

```bash
mkdir -p ~/.claude/skills
git clone <this-repo-url> ~/.claude/skills/app-store-submission-audit
```

Or copy the single `SKILL.md` file into your skills folder — the skill is self-contained.

## Use

Just talk to your agent in your iOS project:

> "Is my app ready to ship?"
> "Audit my app before I submit."
> "Apple rejected me, here's the notice: …"
> "帮我预审一下，准备上架了。"

## Example report (excerpt)

```markdown
# App Store submission audit — MyApp
Audited 2026-12-28 · rules re-verified 2026-12-28 · branch: Swift / AI / subscriptions / US+EU
**Verdict: 2 HARD BLOCK · 1 LIKELY REJECTION · 1 RISK FLAG · 3 CHECK**
Top 3 fixes: privacy manifest entry, account deletion, paywall price source.
Quick wins: purpose string wording, Terms link in description.

## HARD BLOCK
### 1. ITMS-91053 — UserDefaults used with no privacy manifest entry
**Evidence:** `Sources/Storage/Cache.swift:14`, `Sources/App/Settings.swift:31`
**Why:** Apple rejects the upload when a required-reason API is used without a
declared reason. Nothing reaches review.
**Fix:** Add `NSPrivacyAccessedAPICategoryUserDefaults` with reason `CA92.1`
to `PrivacyInfo.xcprivacy`.
**Source:** https://developer.apple.com/documentation/bundleresources/privacy_manifest_files/describing_use_of_required_reason_api

### 2. 5.1.1(v) — account creation with no in-app deletion path
**Evidence:** `Sources/Auth/SignUpView.swift:40`; no deletion flow found anywhere.
**Why:** Apps that create accounts must let users delete them in-app;
"email us" is a rejection.
**Fix:** Add Delete Account in Settings that deletes server-side data and
revokes Sign in with Apple tokens; test again 10 minutes after login.

## LIKELY REJECTION
### 3. 3.1.2 — paywall price hardcoded, renewal price not most prominent
**Evidence:** `Sources/Paywall/PaywallView.swift:88` shows "$9.99" as a string.
**Why:** Prices must come live from Apple; the full renewal price must be the
most prominent price before purchase starts.
**Fix:** Bind to `Product.displayPrice`; show duration, auto-renew terms,
Restore, Terms and Privacy before the subscribe button.

## CHECK — only you can verify these
- [ ] Demo credentials in App Review Information reach the paid tier
- [ ] Terms/EULA link in the App Store Description field
- [ ] Every IAP has a review screenshot

## Draft review notes (paste into App Store Connect)
…
```

The full report also includes a reviewer walkthrough (install → first run → core features → purchases → account → links → offline), ready-to-paste review notes, and a 13-item pre-submission checklist.

## Want a human-backed pre-review?

The skill is free and stays free. If you'd rather hand it off: send a TestFlight link or screen recording plus your App Store Connect metadata — no source code, no account access — and get the same report, reviewed by a human, before you submit. A refund-backed option exists: if we say it's ready and Apple rejects it for a reason inside our audit scope, the audit fee is refunded in full. Boundaries are stated up front; approval is never guaranteed and we never submit on your behalf.

Contact: leonzgogogo@gmail.com

## Disclaimer

This is a risk audit, not legal advice and not a guarantee of approval. Apple's guidelines change; the live text at https://developer.apple.com/app-store/review/guidelines/ is the source of truth. Reviewer inconsistency is real — severity levels are risk scores.

## License

MIT
