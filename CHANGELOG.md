# Changes

This file records notable website changes so future updates can be documented consistently.

## 2026-12-25

### Summary

- Rewrote the privacy policy to match the current intake form and site.

### Updated files

- `privacy.html` - Now covers contact and photo-sharing preferences, aerial footage, the CRM app, airspace authorization, and Cloudflare. Removed the Google Analytics section because analytics is not installed. Effective date updated.
- `creatorflow-privacy.html` - New privacy policy and data deletion instructions for the CreatorFlow publishing tool, used in its Meta app settings.

### Follow-up

- Update the policy before adding analytics or any new form or data provider.

## 2026-12-22

### Summary

- Refreshed homepage copy, SEO metadata, and service cards (commit `57d47d7`, pushed to `main`).

### Updated files

- `index.html` - Page title and meta description now emphasize aerial photography, video, and roof inspections in Louisville and Southern Indiana.
- `index.html` - Open Graph and Twitter titles and descriptions updated to match.
- `index.html` - Removed the unused `keywords` and geo meta tags.
- `index.html` - Hero heading changed to "Louisville Drone Photography & Inspections", with "Serving Louisville and Southern Indiana" beneath it.
- `index.html` - Replaced the coordinate labels in the hero and intake form with regional service-area text.
- `index.html` - Rewrote the services intro to cover photography, video, roof inspections, construction progress, and event coverage.
- `index.html` - Replaced the Rail & Industrial card with Construction Progress and Events & Promo cards (four cards, not yet linked to service pages). Rail work is still mentioned in the services intro.
- `index.html` - Added Jeffersonville, New Albany, and Clarksville, IN to the structured-data `areaServed` list.

### Intake form fix

- `index.html` - Pointed the project intake form at a new Google Apps Script deployment ("Website intake form", ID starting `AKfycbxINjK5k`) (commit `5a419b9`).
- The previous deployment (`AKfycbwa3se9...`) ran an outdated script version that dropped First Name, Last Name, Business, and Address from submissions. This affected submissions from roughly 2026-11-08 onward.
- Apps Script now also writes a combined `Name` column to the Submissions sheet.
- Verified end to end with test submissions: website form → Google Sheet → CRM app.

### Not yet published

These files exist locally but are not committed or linked from the site:

- `drafts/` - noindex service-page drafts (real estate, roof inspections, construction progress, events) with a shared stylesheet and a draft-notice banner.
- `louisville-drone-intake.html` - standalone project intake page.
- `Archive/index.html` - archived copy of an earlier homepage.

### Follow-up

- Delete the test submissions (TEST rows) from the sheet and CRM app.
- After a day, archive the old Apps Script deployments, keeping only "Website intake form".
- Optional: add a `sendNotificationEmail` function in Apps Script if email alerts are wanted.
- Confirm the final Southern Indiana and Kentucky service-area list.
- Decide whether Rail & Industrial needs its own card again.
- Finalize pricing, package inclusions, photo counts, revisions, and editing options in the service drafts.
- Once the drafts are approved: move them to their final URLs, remove `noindex` and the draft banner, then link them from the homepage cards and add a Services dropdown to the navigation.

## Update template

Copy this section for each future update:

```markdown
## YYYY-MM-DD

### Summary

- [Concise description of the change]

### Updated files

- [File or feature name] - [What changed]

### Follow-up

- [Optional remaining work or note]
```
