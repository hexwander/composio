---
'@composio/cli': patch
---

`composio search --human` now fetches and caches tool definitions only for primary tools that remain visible after `--limit` and `--toolkits` filtering, so unavailable hidden matches no longer fail human output. JSON output still includes all primary tools and their schema paths.
