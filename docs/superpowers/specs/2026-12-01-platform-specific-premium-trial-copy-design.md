# Platform-specific Premium trial copy

## Intent

Make the official website clearly distinguish the Premium trial policy by platform. Windows offers a 30-day Premium trial. macOS has a limited-time campaign that lets users claim a Premium trial entitlement from inside the app.

## Goals

- Show both platforms' policies together on the homepage.
- Repeat the distinction in the Free vs Premium section.
- State that the macOS entitlement is claimed in the app, without a web claim flow.
- Replace the obsolete macOS "in preparation" notice with an official-site download link.
- Keep the existing Chinese, English, and Japanese homepage versions aligned.

## Non-goals

- Change the existing in-app macOS entitlement-claiming flow.
- Add a claim button, entitlement service, or operating-system detection to the website.

## Approved approach

Use platform-parallel copy on the static site rather than showing one policy conditionally by visitor OS. It is transparent to all visitors and fits the current documentation-only site.

Windows copy will communicate: “基础功能永久免费 · Premium 试用 30 天”.

macOS copy will communicate: “基础功能永久免费 · Premium 限时免费领取试用授权”, with secondary text directing users to claim it in the app. English and Japanese will convey the same meaning. The existing "macOS version is in preparation" line will be replaced with a normal macOS download link to `https://www.ugetai.com`; the link is for obtaining the app, not claiming an entitlement.

## Alternatives considered

- Detect visitor OS and show only that platform's policy: visually simpler, but hides the full policy and adds site behavior that is unnecessary here.
- Use generic, platform-neutral trial wording: smaller copy change, but obscures the limited-time macOS campaign.
