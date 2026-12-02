# EasyWeek MCP server: run your booking business from Claude, ChatGPT and Cursor

[![EasyWeek Business MCP connector](https://glama.ai/mcp/connectors/io.easyweek/business/badges/score.svg)](https://glama.ai/mcp/connectors/io.easyweek/business)

[EasyWeek](https://easyweek.io/business) is online booking and business management software for service businesses. Its MCP server connects your EasyWeek account to AI assistants, so you can ask in plain words: "show today's bookings", "book Anna for a haircut tomorrow at 14:00", "when is the next free slot for colouring?".

```
https://mcp.easyweek.io/mcp
```

- **Works with:** Claude (claude.ai, Claude Desktop, Claude Code), ChatGPT, Cursor, VS Code and any client of the Model Context Protocol
- **Sign-in:** your EasyWeek account, OAuth 2.1. No API keys.
- **Full list of tools:** [mcp.easyweek.io/en/docs](https://mcp.easyweek.io/en/docs)
- **Product page:** [easyweek.io/business/mcp](https://easyweek.io/business/mcp)
- **Official MCP Registry:** `io.easyweek/business`
- **In ChatGPT:** [EasyWeek in the ChatGPT plugins directory](https://chatgpt.com/plugins/plugin_asdk_app_6ad88fc0daac8191a04583b8fe8c3063)

There are two EasyWeek servers:

| Server | For whom | What it does |
| --- | --- | --- |
| **EasyWeek Business** `https://mcp.easyweek.io/mcp` | Business owners and staff | Manages bookings, clients, services, staff, schedules, sales and reminders of your business |
| **EasyWeek Booking** | People who want to book | Finds a salon, barber or studio, shows its free time and gives the booking link. Add it from the [Claude connectors directory](https://claude.ai/directory/easyweek-booking) or the [ChatGPT plugins directory](https://chatgpt.com/plugins/plugin_asdk_app_6ac798b2e89c819196f906c5e35cd66c). Registry: `io.easyweek/booking` |

## Connect EasyWeek Business

### Claude (claude.ai and Claude Desktop)

1. Open [claude.ai](https://claude.ai), click the menu icon at the bottom left, then **Customize**.
2. Go to **Connectors** and click **+**.
3. Enter a name, for example "EasyWeek", and the URL `https://mcp.easyweek.io/mcp`.
4. Sign in with your EasyWeek account and allow access.
5. Ask Claude about your bookings, clients and schedule.

On Team and Enterprise plans an owner adds the connector for the organization first. Details: [Claude help](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp).

### Claude Code

```bash
claude mcp add --transport http easyweek https://mcp.easyweek.io/mcp
```

Then run `/mcp` in a session and sign in with your EasyWeek account.

### Gemini CLI

```bash
gemini extensions install https://github.com/easyweek/easyweek-mcp
```

Then run `/mcp auth easyweek` and sign in with your EasyWeek account.

### ChatGPT

Open [EasyWeek in the ChatGPT plugins directory](https://chatgpt.com/plugins/plugin_asdk_app_6ad88fc0daac8191a04583b8fe8c3063), install it and sign in with your EasyWeek account.

You can also add a custom MCP server with the URL `https://mcp.easyweek.io/mcp` and OAuth sign-in. Where the setting lives depends on your plan: [OpenAI help](https://help.openai.com/en/articles/12584461-developer-mode-and-mcp-apps-in-chatgpt).

### Cursor

`~/.cursor/mcp.json` for every project, or `.cursor/mcp.json` for one:

```json
{
  "mcpServers": {
    "easyweek": {
      "url": "https://mcp.easyweek.io/mcp"
    }
  }
}
```

### VS Code

`.vscode/mcp.json`:

```json
{
  "servers": {
    "easyweek": {
      "type": "http",
      "url": "https://mcp.easyweek.io/mcp"
    }
  }
}
```

A browser window opens for the EasyWeek sign-in on the first connection.

## What you can ask

**Schedule and bookings**
- "Show me all bookings for today."
- "When is the next free slot for hair colouring?"
- "Book a haircut for Anna Mueller, +49 123 456789, tomorrow at 14:00."
- "Move Maria's Friday appointment to 16:00."
- "Block Kate's calendar on Thursday from 12 to 13."

**Clients**
- "Find the client with phone +49 123 456789 and show her last visits."
- "Create a client card for Tom Becker, +49 170 1234567."

**Team and services**
- "Set Kate's working hours: Monday to Friday, 9:00 to 18:00."
- "Invite anna@example.com as staff to the Berlin location."
- "Add a service 'Gel manicure', 60 minutes, 35 euros."

**Sales, reviews and reminders**
- "How much did we sell at the point of sale today?"
- "Reply to the latest review and thank the client."
- "Which reminders are on, and which channel do they use?"

**Setup**
- "What is still missing in my business setup?"

Every time in a request is the local time of your location. Tools that change or delete data carry MCP safety hints, so assistants such as Claude can ask you before they run them.

## Tool groups

| Group | Read | Change |
| --- | --- | --- |
| Workspace | Company profile, your businesses, setup status | Profile, languages, legal texts |
| Locations | Locations and their options | Contacts, address, hours, visibility |
| Staff | Staff, schedules, invitations | Add or change staff, working hours, invite |
| Services | Services and categories | Create or change services and categories |
| Availability | Free slots, the earliest free slot | |
| Bookings | Bookings by day, location, staff, client, status | Create, reschedule, cancel, complete, block time |
| Customers | Find by phone or email, client cards | Create or change client cards |
| Orders | Point-of-sale orders | Create, pay, refund |
| Goods, vouchers | Products, gift voucher templates | Create voucher templates |
| Reviews | Reviews with answers | Answer a review |
| Messaging, reminders | Balances, message history, reminder templates | Turn reminders on or off, change their texts |
| Images | | Logo, photos, an upload link for the phone |

Every tool and its description: [mcp.easyweek.io/en/docs](https://mcp.easyweek.io/en/docs).

## Coming soon

- **Website builder 2.0 from your assistant:** build and edit your EasyWeek booking website from Claude or ChatGPT.
- More of the [new EasyWeek features](https://github.com/easyweek/.github/blob/main/profile/README.md#coming-soon): loyalty program, memberships, group booking and a waitlist.

## Privacy and security

- The server sees only the EasyWeek business you allowed when you signed in. You can work in several of your businesses under one connection.
- Tokens go to the EasyWeek API; the MCP server does not store them.
- EasyWeek GmbH is a German company with servers in Germany. Privacy: [easyweek.io/business/privacy](https://easyweek.io/business/privacy).

## Find EasyWeek in AI directories

| Directory | EasyWeek Business | EasyWeek Booking |
| --- | --- | --- |
| ChatGPT plugins | [EasyWeek](https://chatgpt.com/plugins/plugin_asdk_app_6ad88fc0daac8191a04583b8fe8c3063) | [EasyWeek Booking](https://chatgpt.com/plugins/plugin_asdk_app_6ac798b2e89c819196f906c5e35cd66c) |
| Claude connectors | | [EasyWeek Booking](https://claude.ai/directory/easyweek-booking) |
| Official MCP Registry | [`io.easyweek/business`](https://registry.modelcontextprotocol.io/v0/servers?search=io.easyweek/business) | [`io.easyweek/booking`](https://registry.modelcontextprotocol.io/v0/servers?search=io.easyweek/booking) |
| Glama | [EasyWeek Business](https://glama.ai/mcp/connectors/io.easyweek/business) | [EasyWeek Booking](https://glama.ai/mcp/connectors/io.easyweek/booking) |
| MCP.so | [EasyWeek Business](https://mcp.so/servers/easyweek-mcp) | |
| mcpservers.org | [EasyWeek Business](https://mcpservers.org/servers/easyweek/easyweek-mcp) | |

## About EasyWeek

EasyWeek is online booking and business management software for beauty salons, barbershops, nail and lash studios, massage and spa, clinics, fitness and yoga studios, schools and rentals. More than 50,000 users run their bookings, clients, payments and reminders in it. Online booking is part of every plan, the [free one](https://easyweek.io/business/free) included.

## More from EasyWeek on GitHub

- [easyweek/agent-skills](https://github.com/easyweek/agent-skills): a skill that connects this MCP server for you in Claude Code
- [easyweek/widget-example-integration](https://github.com/easyweek/widget-example-integration): add online booking to any website
- [easyweek/booking-widget-react](https://github.com/easyweek/booking-widget-react): React and Next.js
- [easyweek/wordpress-booking-plugin](https://github.com/easyweek/wordpress-booking-plugin): WordPress plugin

## License

Documentation and examples in this repository: [MIT](LICENSE). EasyWeek is a registered trademark of EasyWeek GmbH.
