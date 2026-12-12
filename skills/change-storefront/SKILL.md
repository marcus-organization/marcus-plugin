---
name: change-storefront
description: Change the storefront's look or content by editing its files. Use for design and layout changes.
---

# Change storefront

Works on the one Marcus store this connection was approved for. Reading is free. Ask the user before anything that spends AI credits, changes the store or goes live; sensitive steps also wait for the owner in the dashboard.

1. `get_store_setup_status` must say ready.
2. `build_get_repo_info`, `build_list_routes`, `build_find_symbol` to find the files. Read them and the files that import them.
3. Make the smallest change with `build_write_file` (send the hash you read). Never touch `packages/`, `extensions/`, `.marcus/` or any file marked as owned by the platform.
4. Run `build_check_storefront`, `build_run_check` (typecheck, lint), `build_read_preview_error`, `build_check_responsive`, `build_check_commerce_path`. Fix everything they report.
5. `build_start_preview`, then `build_get_preview`; give the user the preview address. Do not publish.
To hand the change to Marcus's own assistant instead, tell the user it uses AI credits and wait for a yes before `build_task_start`; follow it with `build_task_status`.
