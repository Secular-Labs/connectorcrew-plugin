---
name: fix-connector
description: Fix an MCP connector's tool names, titles, descriptions, read-only and destructive markings, input schemas and error messages in its source code so it meets directory rules. Use after a connector check, or when someone asks to fix a rejected or failing MCP server.
---

# Fix a connector in its source code

This skill needs the connector's source code in the session. Without it, give the exact replacement text for the owner to paste.

1. Start from a check result. If there is none and the connector is live, use the `check-connector` skill first.
2. Find where the tools are defined. Read each tool's code before you change its description or markings, because both must match what the code does.
3. Make the smallest change for each finding:
   - Add a `title`, and set `readOnlyHint`, `destructiveHint` and `openWorldHint` to true or false from what the code does, never from the tool's name. Compare every tool with its code, also where the check says Pass, because the check reads words and not code.
   - Split a tool that both reads and changes data.
   - Rewrite a description to say what the tool does and when to use it. Remove sales wording and any instruction to the assistant.
   - Describe every input. Return error messages that say what to correct.
4. Show the full list of changes and any tool that was renamed or split, because existing users may rely on the old name.
5. Run `check_tool_definitions` on the new definitions, sent as JSON. Send definitions only, never source code, keys or customer data.
6. Run the project's own tests if it has them.

Do not deploy, publish or push. Tell the user what to deploy, and to ask for a new check once it is live. Sign-in and server changes that need a design decision go back to the owner as a question.