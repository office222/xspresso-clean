# Xspresso Multi-Ad Studio — Standalone Prototype

Independent, no-build static prototype. It does not modify an existing Xspresso repository or Bluehost project.

## Run
Open `index.html` in a modern browser, or serve this folder using a static web server. No installation, paid API, login, or credentials are needed. Load the sample brief, choose platforms, and create a campaign.

## Implemented
- Campaign brief fields: business, product/service, description, target customer, selling points, optional offer, objective, CTA, destination URL.
- Platforms: Meta (Facebook), TikTok, Pinterest, Instagram, Google Ads, LinkedIn. All are shown as not connected and only supported as local creative templates.
- One distinct locally templated ad per chosen platform; previews, format guidance and separate edit, approve, reject, regenerate, duplicate, download controls.
- Per-ad status. Regeneration changes only that ad's generated copy fields and preserves its current status.
- Save/reopen/delete on this browser; download one ad or export all campaign / approved creatives as JSON.
- Meta Auto Ads workflow is displayed but not connected.

## Storage, backup, export
Data is stored in the current browser profile's `localStorage`; it is not uploaded or synced. Clearing site data, using a different browser/profile/device, private mode, or browser storage eviction may lose campaigns. Export campaign JSON for a portable backup. There are no uploaded assets or upload feature. Approved package is JSON creative content—not a platform upload or live campaign.

## Testing
Static feature checks passed during build. A full browser automation suite was not run. Manual smoke test: load sample, create multiple platform ads, edit/approve/regenerate separately, save/reload/open, then download individual, full and approved JSON. Verify another ad and its status are unchanged after a single-ad edit/regeneration.

## Not connected / limitations
No real advertising account connection, publishing, spend, billing, backend, AI service, analytics, image/video asset generation/upload, authentication, collaboration, or server backup. Platform and connection labels are prototype-only; previews are illustrative, not exact renderings. Copy comes from local templates and should be reviewed for factual accuracy and platform policy compliance.

## Production
Real campaigns require supported integrations and user authorization/OAuth, server-side credential and token handling, secure backend persistence, permissions, platform policy review, audit logs, error handling, and explicit user approval before any submission or spend. Keep credentials server-side; do not add secrets to this static app.
