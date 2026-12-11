---
sidebar_position: 5
---

# Transcript Access

SYNQ Radio transcribes all the traffic it hears, as well as every message it plays over the radio. There are several ways to get at those transcripts, depending on what you need.

| Method | Best for |
| --- | --- |
| [Transcript Viewer](#transcript-viewer) | Browsing and searching a day of radio traffic. |
| [Downloads](#downloading-transcripts) | Saving a day or week of transcripts as a spreadsheet. |
| [Transcript API](#transcript-api) | Copying transcripts into your own systems on a schedule. |
| [Webhooks](#webhooks) | Receiving each transcript entry in real time as it happens. |
| [AI tools](#ai-tools) | Asking questions about your radio traffic in plain language. |

## Transcript Viewer
The Transcript Viewer shows the transcript for one channel and day.

To open the Transcript Viewer:
1. Sign into __MyStore__ as a Location Administrator or a user with a radio permission.
2. Select __Radio__.
3. Select the desired channel and date.

To find entries:
- __Find bar__: Press `Ctrl + F` to search the transcript and jump to matches.
- __Time rail__: A histogram of activity throughout the day. Click a time to jump to it. Not shown on small screens.

## Downloading Transcripts
You can download transcripts from the Transcript Viewer as CSV files, which open in Excel or any spreadsheet application. Each file has a timestamp, sender and text column.

To download transcripts:
1. Open the [Transcript Viewer](#transcript-viewer) and select the desired channel and date.
2. Click the __⋮__ menu.
3. Select one of:
   - __Download Daily Transcript__: The transcript for the selected day.
   - __Download Weekly Transcript__: The transcripts for the week containing the selected day.

## Transcript API
The transcript API lets your own systems retrieve transcripts, for example to copy them into a data warehouse each night.

You will need:
- An [API key](./settings.md#api-keys) for the edge device with the __View transcripts__ scope.
- The __Edge ID__ of the device. To find it, select the __Settings__ tab from the sidebar, select the device, and select the __General__ tab.

Send a `GET` request with the API key in an `api-key` header:
```bash
curl -H "api-key: <api-key>" \
  "https://your-synq-radio-instance.domain.com/edge/<edge-id>/transcript?date=2026-12-01"
```

- __date__: Optional. The day to retrieve, in `YYYY-MM-DD` format. Transcripts are stored by UTC day. Defaults to today.

The response contains a link to the transcript CSV file:
```json
{ "url": "https://..." }
```

The link is valid for 24 hours. If there is no transcript for that day, the API responds with `404 Not Found`.

See the [Radio API](../apis/radio.md) reference for full details.

## Webhooks
Webhooks send each transcript entry to your application as soon as it is added. Use them when you need to react to radio traffic in real time, or keep your own copy of transcripts continuously up to date. See [Webhooks](./settings.md#webhooks) for setup, and [Radio Webhooks API](../apis/webhooks.md#radio) for the payload.

## AI Tools
SYNQ Radio provides a [Model Context Protocol (MCP)](https://modelcontextprotocol.io) server for each edge device. Connecting an AI tool like Claude, Microsoft 365 Copilot or Codex to it lets you ask questions about your radio traffic in plain language. For example:
- "Summarize yesterday's radio traffic."
- "Find any mention of a spill or injury this week."
- "Give me a briefing on last week's security, HR, inventory and vendor issues."

The MCP server is read-only. It cannot change transcripts or settings.

### Before You Begin
You will need:
- An [API key](./settings.md#api-keys) for the edge device with the __View transcripts__ scope.
- The __Edge ID__ of the device. To find it, select the __Settings__ tab from the sidebar, select the device, and select the __General__ tab.
- The MCP server URL. It has the form:
  - `https://your-synq-radio-instance.domain.com/edge/<edge-id>/mcp`
  - Where `<edge-id>` is the Edge ID of the device.

Each MCP server gives access to a single edge device. To query transcripts from several devices, add a server for each one.

### Connection Details
Most AI tools that support remote MCP servers need the following:
- __Transport__: Streamable HTTP
- __URL__: The MCP server URL above
- __Authentication__: An `Authorization` header containing `Bearer <api-key>`

### Claude and Claude Desktop
Add SYNQ Radio as a custom connector in Claude. Connectors you add to your Claude account are available in claude.ai and Claude Desktop. Claude connects to the MCP server from Anthropic's cloud, not from your computer.

To add the connector for your own account:
1. In Claude, go to [Customize > Connectors](https://claude.ai/customize/connectors).
2. Select __Add__, then __Add custom connector__.
3. Enter a __Name__, such as `SYNQ Radio`, and the MCP server __URL__.
4. Click __Continue__.
5. Choose __No sign-in__.
6. Under __Request headers__, add a header:
   - __Name__: `authorization`
   - __Value__: `Bearer <api-key>`, including the word `Bearer` and a space before the key.
7. Click __Add__.

On Team and Enterprise plans, an Owner adds the connector under __Organization settings > Connectors__ by selecting __Add__, then __Custom__.

:::warning
On Team and Enterprise plans, the API key is shared by everyone in your organization who uses the connector. All of them can read that edge device's transcripts. Add an organization connector only if that is acceptable. Otherwise, have each person add the connector to their own account with their own key.
:::

:::note
Claude doesn't show the header value again after you save it, and you can't change a connector's authentication settings. To use a new API key, remove the connector and add it again.
:::

If __Request headers__ isn't available for your account, you can connect Claude Desktop instead using the [`mcp-remote`](https://github.com/geelen/mcp-remote) bridge, which requires [Node.js](https://nodejs.org):
1. In Claude Desktop, go to __Settings > Developer__ and click __Edit Config__.
2. Add the server to `claude_desktop_config.json`:
   ```json
   {
     "mcpServers": {
       "synq-radio": {
         "command": "npx",
         "args": [
           "-y",
           "mcp-remote",
           "https://your-synq-radio-instance.domain.com/edge/<edge-id>/mcp",
           "--header",
           "Authorization:${SYNQ_RADIO_AUTH}"
         ],
         "env": {
           "SYNQ_RADIO_AUTH": "Bearer <api-key>"
         }
       }
     }
   }
   ```
3. Restart Claude Desktop.

See [Add a custom connector](https://claude.com/docs/connectors/custom) for more details.

### Microsoft 365 Copilot
Microsoft 365 Copilot uses MCP servers through agents built in [Copilot Studio](https://copilotstudio.microsoft.com). Someone in your organization who builds Copilot Studio agents creates an agent with SYNQ Radio as a tool, then publishes it to Microsoft 365 Copilot and Teams. Users then chat with that agent in the Microsoft 365 Copilot app or Teams.

To create the agent:
1. In Copilot Studio, create an agent or open an existing one.
   - The agent must have generative orchestration turned on to use MCP tools.
2. Go to the agent's __Tools__ page.
3. Select __Add a tool__, then __New tool__, then __Model Context Protocol__.
4. Configure the following settings:
   - __Server name__: `SYNQ Radio`
   - __Server description__: A description that helps the agent decide when to use the tool. For example, `Reads and searches the radio transcripts of the Main Street store.`
   - __Server URL__: The MCP server URL.
   - __Authentication__: `API key`
   - __Type__: `Header`
   - __Header name__: `Authorization`
5. Select __Create__.
6. Select __Create a new connection__. When asked for the API key, enter `Bearer <api-key>`, including the word `Bearer` and a space before the key.
7. Select __Add to agent__.
8. Test the agent, then publish it to the __Teams and Microsoft 365 Copilot__ channel.

Each user of the agent is asked for an API key the first time the agent uses the tool, so each person can have their own key. Because the server URL includes the Edge ID, add a separate tool for each edge device you want the agent to reach.

:::note
Your organization's data policies may block MCP tools or require approval before an agent is published. Check with your Microsoft 365 or Power Platform administrator.
:::

See [Connect your agent to an existing MCP server](https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent) for more details.

### Claude Code
Run the following command, replacing the URL and API key with your own:
```bash
claude mcp add --transport http synq-radio \
  https://your-synq-radio-instance.domain.com/edge/<edge-id>/mcp \
  --header "Authorization: Bearer <api-key>"
```

To make the server available in every project, not just the current one, add `--scope user`.

Run `/mcp` in Claude Code to confirm that `synq-radio` is connected.

See [Connect Claude Code to tools via MCP](https://docs.claude.com/en/docs/claude-code/mcp) for more options.

### Codex
Codex reads the API key from an environment variable, so the key isn't stored in its configuration file.

1. Set an environment variable containing your API key. For example, add the following to your shell profile:
   ```bash
   export SYNQ_RADIO_API_KEY="<api-key>"
   ```
2. Add the server to `~/.codex/config.toml`:
   ```toml
   [mcp_servers.synq-radio]
   url = "https://your-synq-radio-instance.domain.com/edge/<edge-id>/mcp"
   bearer_token_env_var = "SYNQ_RADIO_API_KEY"
   ```
3. Start Codex and run `/mcp` to confirm that `synq-radio` is connected.

See the [Codex MCP documentation](https://developers.openai.com/codex/mcp) for more options.

### Available Tools
The MCP server provides the following tools. Your AI tool chooses which to use based on your question.

| Tool | Description |
| --- | --- |
| `get_edge_info` | Returns the device's name, time zone, and today's date in that time zone. |
| `get_transcript` | Returns the transcript for one day, optionally limited to a time window. Up to 1,000 lines per call. |
| `search_transcripts` | Finds transcript lines containing any of the given words or phrases across a range of up to 31 days. Up to 200 matches per call, with surrounding lines for context. |

All times are in the device's local time zone.

### Tips
- __Ask for variations.__ Transcripts come from speech-to-text, so words may be misheard. Search matches exact text, not similar words. Asking the AI tool to "include likely misspellings and related words" improves results.
- __Narrow the time range.__ For busy channels, ask about a specific day or time window to stay within the per-call limits.
- __Check the source.__ Ask the AI tool to quote the transcript lines and times it relied on, then review them in the [Transcript Viewer](#transcript-viewer).

## Troubleshooting
- __401 Unauthorized__ from the MCP server, or __403 Forbidden__ from the transcript API: The API key is wrong, has been revoked, does not have the __View transcripts__ scope, or belongs to a different edge device than the one in the URL.
- __404 Not Found__ from the transcript API: There is no transcript for that edge device on that UTC day.
- __405 Method Not Allowed__ from the MCP server: The MCP server only accepts `POST` requests from MCP clients. Opening the URL in a web browser will not work.
- __No results__ from an AI tool: Check that the edge device has transcripts for the dates you asked about in the [Transcript Viewer](#transcript-viewer).

## Data and Privacy
Transcripts are retained for 1 year by default. Anything you download, copy through the API or webhooks, or read with an AI tool is then also held by those systems and handled under your own policies and agreements. Transcript text that an AI tool reads is sent to that tool's AI provider, so use an AI tool your organization has approved for this data. See [AI and Data Flows](./ai-data-flows.md) for how SYNQ Radio handles your data.
