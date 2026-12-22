# TangoHive MCP server

TangoHive is a shared calendar for families, co-parents, sports teams, clubs and other small groups whose schedules cross households. This connector lets Claude, ChatGPT, Claude Code, Codex and other MCP clients read and change a person's TangoHive calendars by asking: turn a pasted schedule into a calendar, see what's on this weekend, say who does drop off and pick up, move a practice and get a note to everyone ready.

**This repository holds no code.** The server is hosted by TangoHive at `https://tangohive.com/mcp`. This README is here so people and agents can find it and see how to connect.

- Server: `https://tangohive.com/mcp` (Streamable HTTP)
- Sign-in: OAuth with a TangoHive account. Free, no card. Connecting with an email that has no account yet makes one.
- Official MCP registry name: `com.tangohive/server`
- Website: https://tangohive.com
- For agents: https://tangohive.com/llms.txt and https://tangohive.com/.well-known/mcp.json
- How to connect, with screenshots: https://tangohive.com/ai

## Connect

**Claude:** Settings, then Connectors, then Add custom connector. Name it TangoHive, paste `https://tangohive.com/mcp`, click Connect, sign in and click Allow. Works on every Claude plan.

**ChatGPT:** install TangoHive from the ChatGPT app directory, then sign in and click Allow.

**Claude Code:**

```
claude mcp add --transport http tangohive https://tangohive.com/mcp
```

**Codex:**

```
codex mcp add tangohive --url https://tangohive.com/mcp
codex mcp login tangohive
```

**Any other MCP client:** add `https://tangohive.com/mcp` as a remote (Streamable HTTP) server with OAuth.

## Things to ask

The first one works with nothing set up.

- "Here's Maya's soccer schedule. Make it a calendar."
- "What's on this weekend for both kids?"
- "Grandpa does pick up from soccer on Tuesdays."
- "Move Thursday's practice to 5:30 and let everyone know."
- "Share the family calendar with Grandma."
- "The tournament on the 14th is cancelled. Take it off."

## What it can do

- See the person's calendars, events and collections, including who does drop off and pick up.
- Add, change and delete events, with repeats, on one calendar or several, and limit an event to some of the people on its calendar.
- Make, rename, recolor and delete calendars and collections.
- Turn share links and subscription feed links on or off, change who a calendar is shared with, add a calendar shared by link, or leave one.
- Keep a calendar in sync with an outside feed (a school, a team app, Google or Outlook).
- Change the person's name, time zone, clock and weekly email setting.

**Nothing is sent to other people without the person.** Sharing a calendar, messaging everyone on it and telling people about a change come back as a link; the person checks it and clicks Send.

## What TangoHive receives

TangoHive receives only what a tool needs to do what the person asked, such as an event's title and time. It does not receive the conversation, its history or a summary of it.

One tool, `report_unmet_request`, sends feedback to the TangoHive team. When the person asks for something TangoHive can't do, the assistant can offer to pass it on. It shows one short line naming the missing feature (for example "Print a month as a poster") and sends it only if the person says yes. The team gets that line, the kind of feature, the name of the assistant and the account's id, and uses it to decide what to build. It is not sold. See https://tangohive.com/privacy.

The full, current tool list is at https://tangohive.com/.well-known/mcp.json.

## Questions

Write to support@tangohive.com. A person reads every message.
