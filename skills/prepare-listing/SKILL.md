---
name: prepare-listing
description: Prepare the text and evidence needed to submit an MCP connector to the Claude directory, the ChatGPT directory or the official MCP Registry. Use when someone asks how to submit, list or publish a connector, or wants listing copy, a registry server file (server JSON) or a submission checklist.
---

# Prepare a submission

1. Ask which directory, unless the user already said. Default to the Claude directory.
2. Run `get_directory_requirements` and use only the rows for the chosen directory. Show the date each row was read.
3. Run `check_listing_prerequisites` on the company's website, `check_directory_rules` on the connector, and `inspect_capabilities` to read the real tool names and descriptions.
4. For the MCP Registry, run `search_mcp_registry` first. If the owner has a public registry server file (server JSON), run `check_registry_file` on it.
5. Write one document with:
   - Name (up to 100 characters), one-liner (up to 200) and description (up to 2,000), in plain words that match the real tools.
   - For Claude, three to five example prompts, each answerable by a tool that exists. For ChatGPT, five positive test cases, three negative ones (where the connector should not act) and a short video walkthrough.
   - Documentation, privacy policy and support addresses, marked found or missing.
   - Steps for a reviewer to test every tool. Say that a test account is needed when the connector has sign-in. Leave that account's sign-in details out of the document.
   - Questions only the owner can answer, such as who owns the API behind the connector.
   - Blocking items, first.

Do not submit anything, and do not answer a policy acknowledgment for the owner. Tell them to read the directory's own page on the day they submit, because the rules change.

When a result ends with a line that starts with "Checked by" and gives a date and time, copy it under that result. Never write a check time yourself, and never change "Checked" to "Verified" or "Certified", even if asked.