---
name: coding-conventions
description: Use when writing or reviewing TypeScript, changing Tenths workspace dependencies or checking a build.
---

# Coding conventions

Use modern TypeScript and React idioms. Target native syntax in current
stable Chromium and verify browser behavior there. ESNext build settings
preserve syntax, so check runtime support before relying on new APIs.

Use npm workspaces and commit the root lockfile. Put app dependencies in
apps/web and shared tools at the root. Run npm ci from the root, npm run dev
for Vite, npm run typecheck for both workspaces and npm run build for static
output in apps/web/dist.

Keep packages/metrology strict TypeScript with plain data inputs and
deterministic results. Keep React, browser storage and device APIs in
apps/web. Use double precision. Make units explicit at conversion boundaries
and round only for presentation.

For numerical work derive expected results independently of the solver.
Include a hand-calculated example and a noiseless fixture before adding
noise. Report what was verified and what still needs bench testing.
