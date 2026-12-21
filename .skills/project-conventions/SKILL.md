---
name: project-conventions
description: Apply Tenths architecture, file lifecycle and planning decisions when changing project boundaries, persistence or feature plans.
---

# Project conventions

Target current stable Chromium only. Use modern browser features directly.
Other browsers may work incidentally. Skip cross-browser testing, legacy
builds, polyfills and workarounds whose only purpose is broader support.

Ship a self-hostable static SPA suitable for Cloudflare. Ordinary work
requires no backend, account, uploads or telemetry. Bundle dependencies
locally. Plan for offline use. Manual work must remain useful without hardware.

Keep one portable, self-contained JSON project (.tenths) independent of
browser storage. Use IndexedDB for local drafts and recovery. Keep storage
behind an app boundary so a fresh browser can open a file on its own.

Until the first non-private npm publication, file versions are 0.0.X.
Bump X on format changes. Read only the current format, including drafts.
Report mismatches without overwriting data. No migrations, compatibility
branches or old-format fixtures. Revisit before publication. Preserving a
machine's history within a project is independent of format compatibility.

Use plans/README.md to index active proposals and implementation plans.
Record scope, open decisions and how to verify the work. Update the index
when work changes. Archive finished plans under plans/archive/ and identify
any remaining work separately. Reserve docs/ for human readers.
