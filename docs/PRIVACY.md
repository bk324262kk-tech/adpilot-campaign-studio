# Privacy and data handling

AdPilot v1.0 is a static, client-side planner. It has no application backend, account login, telemetry implementation, Meta OAuth or Shopify connection.

- Browser localStorage contains current campaign and saved draft metadata.
- IndexedDB stores locally uploaded creative media.
- Browser storage is scoped to the site's origin; moving domains or devices does not transfer drafts.
- The app provides a local reset option. Clearing browser site data also removes the workspace. Export anything you need before clearing data.
- JSON exports describe campaign settings and media metadata; they do not bundle the original media files or constitute a Meta import. Treat exports as private business information.
- The Ads Manager link opens an external service subject to its own privacy terms.
- Hosting providers may process normal request and access logs independently of the app.

Avoid sharing customer records, login credentials, access tokens, or private campaign files. Browser storage is not an encrypted multi-user database and should not be treated as one. Future connected-account features require a separate security and privacy review.
