---
name: check-my-store
description: Check the store's set-up, sales and stock. Use when the user asks how the store is doing or whether it is ready.
---

# Check my store

Works on the one Marcus store this connection was approved for. Reading is free. Ask the user before anything that spends AI credits, changes the store or goes live; sensitive steps also wait for the owner in the dashboard.

1. Call `get_store_setup_status`. If it is not ready, say what it waits for and stop.
2. Read sales, top products and low stock with the read tools.
3. Summarise in a few lines. Change nothing.
