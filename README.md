# ConnectorCrew.com

Get your MCP connector ready for the Claude, ChatGPT and Microsoft Copilot directories in one run.

Say "Do a complete run on my connector". You see what will be checked and changed, and you approve once. The plugin then:

1. checks the connector against the directory rules, sign-in, protocol, tool descriptions and security basics
2. fixes tool titles, descriptions, markings and error messages in your own code
3. checks the new definitions
4. writes the listing text and reviewer steps

You get one report. Nothing is committed, deployed or submitted, and no tool is renamed or removed. Without your source code open, you get text to paste instead. Claude Code may still show its own permission prompts.

## Skills

- **get-connector-ready**: all four steps above in one run.
- **plan-connector**: is a connector worth building for this website, and what could it offer?
- **check-connector**: test a live connector in one run: directory rules, sign-in, protocol, tool descriptions and security basics. You get one report with what to fix first and the time of the check. Ask again after a change to see before and after.
- **fix-connector**: correct tool names, descriptions, markings and error messages in the connector's source code.
- **prepare-listing**: write the listing text, example prompts and reviewer steps for a submission.

## How to add it

- In Claude: open the plugins page, find ConnectorCrew.com in the plugin directory and add it.
- In Claude Code: add ConnectorCrew.com from the plugin directory in the same way.

The plugin uses the ConnectorCrew.com connector, which is added with it.

## Try it

- "Do a complete run on my connector, https://mcp.example.com/mcp."
- "Get this MCP server ready for the Claude directory."
- "Run a full check on https://mcp.example.com/mcp."
- "Check only the sign-in on https://mcp.example.com/mcp."
- "Should example.com have an MCP connector, and what would it do?"
- "Prepare my Claude directory listing."

## Data

The plugin connects to one server, connectorcrew.com. It sends the website or connector addresses you give it, company names you search for, and tool definitions you ask it to check. The server reads public pages and lists a connector's tools. It never calls those tools. A full check also sends the connector a few deliberately wrong requests, to see how it refuses them. Your source code is not sent to connectorcrew.com. A complete run also runs your project's own tests and writes one file, connector-submission.md. The skills never ask for passwords, keys or tokens, and never submit, deploy or publish anything. See https://connectorcrew.com/privacy.

A pass means the published items that a script can test are met. It is not a certification. Each directory makes its own decision. Not affiliated with Anthropic, OpenAI or Microsoft.

Built by Secular Labs, India. Support: https://connectorcrew.com/contact