# Quality assurance

## Automated checks

Run `npm test` from the project root. Tests use Node's built-in assertion and VM modules; there are no external packages. The regression suite has 42 cases covering:

- GST-inclusive and exclusive funding, daily and lifetime budget estimates, extensions and invalid amounts.
- Schedules, IANA timezones, DST changes, invalid dates and URL validation.
- Required campaign fields, creative formats, asset availability, audience and placement validation.
- Tracking verification and review invalidation after creative changes.
- Duplicate/test/cancelled orders, invalid counts, zero denominators and order economics.
- Planning JSON, handoff text, HTML escaping, page rendering and copy warnings.

These are logic/render checks, not a comprehensive browser or Meta API integration suite.

## Manual release checklist

- [ ] Open the app on a fresh browser profile with no drafts.
- [ ] Load fictional example and complete all seven wizard steps.
- [ ] Confirm invalid/negative values trigger warnings.
- [ ] Upload one image and one video, check placement previews and resize an image.
- [ ] Save, reload and reopen a draft; verify media restores.
- [ ] Export campaign JSON, copy the handoff, and confirm neither claims to publish an ad.
- [ ] Reconcile fictional duplicate orders and check invalid performance inputs.
- [ ] Verify local workspace reset removes only AdPilot data.
- [ ] Repeat on Android/iOS and narrow desktop viewports, including keyboard navigation.
- [ ] Inspect the browser console on the new GitHub Pages deployment.

## Release verification

The original v1.0 site passed its 42-case regression suite and browser smoke checks, including media export, draft restoration and public access. Physical mobile-device testing remains pending. GitHub Actions and Pages deployment must still be verified in the actual destination repository. There is no claim of complete absence of defects or live Meta integration testing.
