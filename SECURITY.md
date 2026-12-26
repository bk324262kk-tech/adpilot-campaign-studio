# Security

## Reporting a vulnerability

Use the repository owner's private security reporting channel if enabled. Otherwise contact the owner privately. Do not disclose access tokens, customer information, exploitation details or sensitive campaign records in public issues.

## Current scope

The application is a static planner with browser-local storage, not a token vault or authenticated multi-tenant service. The local development server binds only to loopback and serves only the three application files. No Meta API keys or other production credentials are required for this release.

Future OAuth/API integration must use a separate secure backend, minimal permissions, token storage and rotation, input validation, authorization checks, audit logs and explicit confirmation of advertising spend.
