---
name: preview-and-publish
description: Run every check, show the preview and publish after the user says yes.
---

# Preview and publish

Works on the one Marcus store this connection was approved for. Reading is free. Ask the user before anything that spends AI credits, changes the store or goes live; sensitive steps also wait for the owner in the dashboard.

1. Run all checks (see change-storefront step 4).
2. Show the preview address. Ask: "Publish this?" Wait for a clear yes.
3. `publish_storefront`; it waits for the owner's confirmation in the dashboard. Tell the user it is pending, then follow `get_publish_status` until it is live or failed (then use fix-failed-publish).
