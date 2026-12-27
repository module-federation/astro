---
"@module-federation/astro": patch
---

Fix host builds with recent `@module-federation/vite` versions by relying on its own host init injection. Requires `@module-federation/vite` `^1.26.3`; the `buildHostAutoInitImportId` export is removed.
