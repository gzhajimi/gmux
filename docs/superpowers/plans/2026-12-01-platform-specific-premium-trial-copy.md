# Platform-specific Premium Trial Copy Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Update the three localized homepage documents to communicate distinct Windows and macOS Premium-trial policies and link macOS users to the official site.

**Architecture:** This is a content-only Jekyll documentation change. Each localized homepage keeps the existing Windows Store CTA, replaces the obsolete macOS pre-release notice with a `https://www.ugetai.com` download CTA, and presents identical policy meaning in its acquisition and Free vs Premium sections.

**Tech Stack:** Markdown, Jekyll/Minima static site.

**Spec:** `docs/superpowers/specs/2026-12-01-platform-specific-premium-trial-copy-design.md`

## Global Constraints

- Windows policy must state that core features are free forever and Premium has a 30-day trial.
- macOS policy must state that core features are free forever and a Premium trial entitlement can be claimed free for a limited time.
- The macOS entitlement is claimed inside the app; no website claim button or claim URL may be added.
- The macOS download CTA must target exactly `https://www.ugetai.com`.
- Apply the same meaning in Chinese, English, and Japanese.

## Review Focus

- Every macOS entitlement reference directs the user to the app rather than a web claim flow.
- Every macOS download link targets the official site, not the Microsoft Store.
- The obsolete “macOS version is in preparation” copy is absent from all three localized homepages.
- The Windows Store link remains Windows-specific and unchanged.
- Markdown link syntax and locale-navigation links remain valid.

---

### Task 1: Localize the platform-specific acquisition and trial policy

**Files:**
- Modify: `index.md:18-25,56-62`
- Modify: `zh.md:18-25,56-62`
- Modify: `ja.md:18-25,56-62`
- Test: content assertions using `rg` (the repository has no automated documentation test suite)

**Interfaces:**
- Consumes: the approved platform policy and official macOS URL from the spec.
- Produces: three homepage variants that communicate equivalent Windows and macOS trial policies.

- [ ] **Step 1: Replace the macOS pre-release notices in each `Get gmux` section with platform-parallel acquisition copy**

Keep the existing Microsoft Store CTA for Windows. Add a macOS line and a normal download CTA linking to `https://www.ugetai.com`; add secondary wording that entitlement claiming happens in the app, not on the website.

Use these policy strings, localized naturally while preserving their terms:

```text
English
Windows — Core features are free forever · 30-day Premium trial
macOS — Core features are free forever · Claim a Premium trial license free for a limited time
Claim it in the app.

Chinese
Windows：基础功能永久免费 · Premium 试用 30 天
macOS：基础功能永久免费 · Premium 限时免费领取试用授权
请在 App 内领取。

Japanese
Windows：基本機能は永久無料 · Premium は30日間試用
macOS：基本機能は永久無料 · Premium の試用ライセンスを期間限定で無料取得
アプリ内で取得できます。
```

- [ ] **Step 2: Replace each generic 30-day-trial paragraph in `Free vs Premium` with separate Windows and macOS policy paragraphs**

Retain the existing feature-limit and Premium-entitlement paragraphs. For Windows, retain the current first-Premium-feature trial behavior and no-signup / one-per-machine qualification. For macOS, use the localized limited-time free trial-license wording and state that it is claimed in the app.

- [ ] **Step 3: Run content verification**

Run: `rg -n -i 'macOS.*(preparation|準備中|正在准备)|in preparation|準備中|正在准备' index.md zh.md ja.md`

Expected: no matches.

Run: `rg -n 'https://www\.ugetai\.com|Microsoft Store|App 内领取|Claim it in the app|アプリ内で取得' index.md zh.md ja.md`

Expected: each required platform CTA and in-app-claim instruction appears in the relevant localized homepage; Microsoft Store links remain present.

- [ ] **Step 4: Run Markdown and diff verification**

Run: `git diff --check`

Expected: no output and exit code 0.

Run: `git diff -- index.md zh.md ja.md`

Expected: only the acquisition and Free vs Premium copy changes described above.

- [ ] **Step 5: Commit the localized homepage copy**

```bash
git add index.md zh.md ja.md
git commit -m "docs: clarify platform-specific Premium trials"
```

## Self-review

- Spec coverage: Task 1 covers platform-parallel homepage policy, both required page sections, in-app macOS claiming, the official macOS download link, and all three supported languages.
- Step scan: the exact files, copy terms, URL, and verification commands are specified; no new runtime behavior is introduced.
- Type consistency: no code interfaces or types are involved.
- Review Focus: Task 1 Step 3 checks claim destination, download destination, retired pre-release copy, preserved Store CTA, and localized wording; Step 4 checks Markdown/diff integrity.
- Proportion: one focused content task matches the small, static-site-only scope.
