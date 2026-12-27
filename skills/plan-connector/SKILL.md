---
name: plan-connector
description: Work out whether a company or product should have an MCP connector, and what it should offer. Use when someone asks if they need a connector, what tools it could have, or how to start one for their website, app or API.
---

# Plan a connector

1. Get the website address. If the user named only a company, ask for its address.
2. Run `check_connector_readiness` on the website.
3. Run `search_mcp_registry` with the same address, then with the company name. Say whether an entry already exists.
4. Run `check_listing_prerequisites` on the website.
5. Reply in this order:
   - One sentence: is a connector worth building, and which kind.
   - A table of three to eight possible tools: name, what a user would ask, reads or changes data.
   - What is missing before a directory would list it.
   - The next step. If they already have a connector address, that is the `check-connector` skill.

The readiness check is a first look from public pages. Say so, and mark every tool idea as a suggestion until the owner confirms the product can do it. Do not promise that a directory will accept the connector.

When a result ends with a line that starts with "Checked by" and gives a date and time, copy it under that result. Never write a check time yourself.