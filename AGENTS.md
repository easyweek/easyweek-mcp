# AGENTS.md: connecting the EasyWeek MCP server

For coding agents asked to connect EasyWeek to an AI client.

- Server URL: `https://mcp.easyweek.io/mcp` (Streamable HTTP). Sign-in is OAuth with the user's EasyWeek account; there is no API key. Never ask the user for a password or a token.
- Claude Code: `claude mcp add --transport http easyweek https://mcp.easyweek.io/mcp`, then `/mcp` in a session to sign in. Add `--scope user` to have it in every project.
- Gemini CLI: `gemini extensions install https://github.com/easyweek/easyweek-mcp`, then `/mcp auth easyweek` to sign in.
- Cursor: add `{"mcpServers": {"easyweek": {"url": "https://mcp.easyweek.io/mcp"}}}` to `~/.cursor/mcp.json` or `.cursor/mcp.json`.
- VS Code: add `{"servers": {"easyweek": {"type": "http", "url": "https://mcp.easyweek.io/mcp"}}}` to `.vscode/mcp.json`.
- claude.ai and ChatGPT are set up in their web settings by the user; give the steps from README.md.
- Do not merge an existing `mcp.json` away: add the `easyweek` entry next to the servers that are already there.
- After connecting, check with a read-only request such as "show today's bookings in EasyWeek".
- The consumer server EasyWeek Booking (find a venue, see free time) is added from the connectors directory of Claude or the plugins directory of ChatGPT, not by URL.
