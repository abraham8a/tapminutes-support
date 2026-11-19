# TapMinutes Website Audit and Compliance Record

Date: September 28, 2026

## 1. Audit of the Previous Public Website

The previous homepage and Help Center contained these inaccurate, ambiguous, or incomplete claims:

- Audio/video imports were described as being sent for online transcription. This omitted Basic on-device transcription and embedded-caption reuse.
- Folders, tags, and bookmarks were presented without clearly stating that creating or editing them requires Pro.
- The homepage said “Record on iPhone, iPad, or Apple Watch,” which could imply standalone Watch recording. Apple Watch is a remote companion for an iPhone recording.
- Export, external sharing, PDF creation, and read aloud were not consistently identified as Pro features.
- Basic’s limits of 3 processed meetings per day, 6 per week, and 20 minutes per meeting were missing.
- The shared allowance between recordings and audio/video imports was missing.
- Basic’s two regenerations were mentioned, but Pro’s unlimited regeneration and the plan distinction were incomplete.
- Pro document import did not accurately list PDF, TXT, SRT, and VTT or explain the lack of DOCX and built-in OCR.
- Embedded caption/transcript detection and the reuse-or-transcribe choice were missing.
- Backup, restore, Recover Saved Recordings, read aloud, custom presets, and one-time purchase behavior were missing or incomplete.
- iCloud wording did not fully distinguish device storage from synchronization through the user’s personal iCloud account.
- The Privacy Policy described audio as leaving the device too broadly and did not clearly distinguish on-device transcription, premium cloud transcription, and AI generation from transcript text.
- The site did not explain that subscription products and one-time purchases may vary by storefront or release state.

## 2. Proposed and Implemented Sitemap

- `/` — Product overview, how it works, labeled feature grid, screenshots, Basic vs. Pro comparison, import compatibility, privacy summary, FAQ, and support CTA.
- `/help.html` — Recording, imports, embedded captions, outputs, organization, iCloud, plans and purchases, backup/recovery, and troubleshooting.
- `/privacy.html` — Device storage, iCloud, on-device transcription, cloud transcription, AI generation, service providers, retention, and user choices.
- `/terms.html` — Redirect to Apple’s Standard End User License Agreement.

No App Store download CTA was added because no verified App Store URL was supplied.

## 3. Production Copy Location

Final production-ready copy is embedded directly in:

- `index.html`
- `help.html`
- `privacy.html`
- `terms.html`

The site uses `styles.css` for responsive presentation and `script.js` only for accessible mobile navigation.

## 4. Claim Change Log

| Previous claim or omission | Corrected replacement |
| --- | --- |
| “Import supported audio and video for online transcription.” | Basic uses on-device transcription on supported iOS versions; Pro uses premium cloud transcription. |
| No embedded-caption behavior | Imported media can be inspected for meaningful caption tracks; users can preview and reuse text or transcribe audio. |
| “Record on iPhone, iPad, or Apple Watch.” | Record on iPhone or iPad; Apple Watch remotely controls the paired iPhone recording. |
| Folders/tags/bookmarks shown as generally available | Creating folders, moving meetings, editing tags, and creating bookmarks require Pro; existing items remain visible when relevant. |
| Export and sharing presented without gating | Copy, external sharing, export, PDF creation/sharing, and read aloud require Pro. |
| No Basic count or duration limits | Basic: 3 processed meetings/day, 6/week, 20 minutes each; allowances are shared between recordings and audio/video imports. |
| “Free users get two regenerations.” | Basic includes two regenerations per meeting; Pro includes unlimited regeneration. |
| General PDF/document import wording | Pro supports text-based PDF, TXT, SRT, and VTT; no DOCX or built-in OCR; PDF extraction may be capped. |
| “iCloud Sync for everyone” without storage context | Basic and Pro can sync meeting data through the user’s personal iCloud account when enabled; TapMinutes has no direct access to that content. |
| Audio described as broadly sent to servers | On-device transcription keeps audio processing on device; premium cloud transcription sends necessary audio; AI generation may send transcript text and style instructions after disclosure/consent. |
| Branding described only as Pro | Branding is included with Pro and may be separately offered when shown in the app; PDF export itself normally requires Pro. |
| No purchase availability caveat | Weekly/monthly/yearly Pro, trial, and one-time options are described as available only when shown in the app; no fixed prices are published. |
| Recovery described without gating | Backup, restore, and Recover Saved Recordings are labeled Pro. |

## 5. Compliance Checklist

- [x] Every feature is mapped to Basic, Pro, companion, or conditional one-time availability.
- [x] Basic daily, weekly, per-meeting, and shared import/recording limits are explicit.
- [x] Pro meeting length is described as longer or beyond Basic limits, not literally unlimited.
- [x] No fixed subscription prices are published.
- [x] Subscription and purchase availability is qualified by in-app/storefront availability.
- [x] Branding purchase does not imply that PDF export is independently unlocked.
- [x] On-device and cloud transcription are clearly distinguished.
- [x] Cloudflare proxy and OpenAI API processing are disclosed.
- [x] OpenAI API content training wording is preserved and scoped to the API policy.
- [x] No absolute “nothing leaves the device,” end-to-end encryption, certification, or compliance claim is made.
- [x] No unsupported codec list, DOCX, OCR, testimonial, customer logo, metric, award, or social integration is claimed.
- [x] Apple Watch is described only as a remote recording companion.
- [x] Semantic landmarks, heading order, skip links, visible focus styles, keyboard navigation, reduced-motion support, and descriptive screenshot alt text are included.
- [x] The comparison remains a semantic table and becomes readable stacked plan rows on small screens.
- [x] Material plan limitations appear in the main content, not hidden in footnotes.
- [x] Apple Standard EULA remains the Terms destination.

## 6. Owner Verification Before Publication

The product specification establishes that the app can offer weekly, monthly, and yearly subscriptions, a seven-day trial, Custom PDF Branding, and Custom Preset Pack. Their current App Store approval and storefront availability were not independently verified. The site therefore uses “when shown in the app,” “may offer,” and similar conditional wording. Confirm current in-app product availability before replacing those qualifications with definitive purchase language.

---

# Update — November 19, 2026 (app version 1.6)

Compared the live site (last updated September 28) with the current app and corrected it.

## Claims that were out of date or wrong

| Previous site claim | Current app behavior | Change |
| --- | --- | --- |
| Apple Watch is only a remote for an iPhone recording | The Watch app records with its own microphone, sends audio to the iPhone in short pieces, and the iPhone imports it; a complication opens the Record screen and shows a live timer; interruption warnings; Pro bookmarks from the Watch | New "Record from your wrist" section, feature card, FAQ, Help section, privacy section |
| Basic: two regenerations per meeting | Basic: three regenerations in total across the library (minutes and notes share it); finishing a first generation that did not complete does not use it | Home, Help, comparison table |
| Backup, restore, and Recover Saved Recordings are Pro | Available on every plan | Home, Help, comparison table, FAQ |
| (missing) Transcript navigation | Pro: follow-along highlight, tap a line or word to jump, transcript search; More toggle; re-transcribe option when timing is missing | New feature card, table row, FAQ, Help |
| (missing) New meeting screen | Pinned Minutes/Notes/Transcript switcher, docked player (speed, 15-second skips), bookmarks list sheet, details in the menu | Features, screenshots copy, Help |
| (missing) New History layout | Pinned search, status icon, folder and tag menus on one row, slimmer rows with Today/Yesterday dates | Features, screenshots copy, Help "History and search" |
| Document import: PDF, TXT, SRT, VTT | Same, plus pasted text (Pro) | Table, imports section, FAQ |
| Import from the document picker only | Share Sheet import also available | Home, Help |
| Privacy policy had no Watch content | Watch audio goes to the iPhone through Watch Connectivity, not to a server; complication shares only a start time; local notifications; permissions | Privacy policy |

## Verified as unchanged and kept

Basic limits (3/day, 6/week, 20 minutes), shared allowance across recordings and imports, on-device transcription on Basic and cloud transcription on Pro, Pro-only copy/share/export/read aloud/PDF/folders/tags/bookmarks/custom presets, iCloud sync on every plan, no DOCX and no built-in OCR, the 7-day trial and conditional purchase wording.

## Housekeeping

- Added `support.html` (the Support URL for App Store Connect) and `sitemap.xml`.
- Removed `index.html.old`, `privacy.html.old`, and `privacy.html-bk`; they were publicly served old copies.
- Privacy policy "Last updated" is now November 19, 2026.

## Before publishing

- Replace the screenshots in `assets/screenshots/` with 1.6 screens (same file names): `record-iphone.jpg`, `minutes-iphone.jpg`, `bookmarks.jpg`, `pdf-branding.jpg`, `history-ipad.jpg`. The current images show the earlier design and no longer match the text about the docked player and pinned search.
- Optionally add Apple Watch screenshots and reference them in the Apple Watch section.
- Confirm the one-time purchases and subscriptions are live in App Store Connect before removing the "when shown in the app" wording.
