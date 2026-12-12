---
name: fix-failed-publish
description: Fix a storefront publish that failed. Use when a publish failed or the live site is not updating.
---

# Fix failed publish

Works on the one Marcus store this connection was approved for. Reading is free. Ask the user before anything that spends AI credits, changes the store or goes live; sensitive steps also wait for the owner in the dashboard.

1. `build_read_publish_failure` and `get_publish_status`: find the first real error.
2. Fix the files it names (same rules as change-storefront). Use `build_list_revisions` and `build_restore_revision` if a recent change broke the build.
3. Run the checks until clean. Ask the user before publishing again.
