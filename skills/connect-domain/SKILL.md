---
name: connect-domain
description: Start connecting a domain the user owns and guide them through DNS.
---

# Connect domain

Works on the one Marcus store this connection was approved for. Reading is free. Ask the user before anything that spends AI credits, changes the store or goes live; sensitive steps also wait for the owner in the dashboard.

1. `list_domains`; the store must be published and the plan must allow custom names.
2. `connect_domain` with the name (waits for the owner's confirmation). Show the DNS records it returns and ask the user to add them at their registrar. Never ask for a registrar password, key or token.
3. When they say the records are added, call `check_domain` until it is live (it can take time). Offer `make_domain_primary` (also confirmed by the owner).
