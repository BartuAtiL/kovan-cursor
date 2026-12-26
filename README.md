# Kovan for Cursor

Universal and compounding memory for AI assistants. Save a lesson once, then reuse it as a rule for the same project in Cursor and the other assistants you connect.

## What it adds

- A connection to the Kovan memory server at `https://www.kovan-ai.com/api/mcp/personal`
- A skill that tells the agent when to save a lesson and when to check your saved rules

## Set up

1. Create a free Kovan account at [kovan-ai.com](https://www.kovan-ai.com/register). Kovan is in beta and the number of places is limited; if none is free, you can request access there.
2. Install this plugin.
3. Open Cursor's settings for tools and MCP, find **kovan**, and connect.
4. Kovan opens its own consent screen. Choose the memory spaces Cursor may reach and whether it may save.

No key or token goes into a file. Cursor signs in through your browser (OAuth with PKCE). To end access, disconnect Cursor in Kovan under **Connections**.

### Without the plugin

Add the server to `~/.cursor/mcp.json`, or to `.cursor/mcp.json` in one project:

```json
{
  "mcpServers": {
    "kovan": {
      "url": "https://www.kovan-ai.com/api/mcp/personal"
    }
  }
}
```

Use the plugin or this entry, not both. Two entries show the same tools twice.

## Try it

- "Check my Kovan rules for this project before you start."
- "Remember this in Kovan: write the rollback plan before a migration."

## How it works

| Memory | Who can see it | How a lesson becomes a rule |
|---|---|---|
| Personal | Only you | Right away, if you allowed learning on the consent screen |
| Company | Members of that company | After an owner or admin publishes it in Kovan |

| Tool | What it does | When it is available |
|---|---|---|
| `list_memory_spaces` | Lists the spaces you allowed | Always |
| `get_context_pack` | Returns the active rules of a project. In personal memory Kovan also records which rules it returned | Always |
| `record_experience` | Saves a lesson | If you allowed saving |
| `get_experience` | Opens one saved personal lesson | If you allowed personal memory |
| `report_application` | Records the agent's own statement that it used a personal rule | If you allowed personal memory and saving |

None of them deletes memory or publishes a company rule. You do that in Kovan.

A rule reaches the agent when the agent asks for it. Kovan cannot guarantee that the agent asks for it or follows it.

## Privacy

Kovan receives only what the agent sends through these tools. Do not save passwords, keys, or other secrets. Kovan refuses text that matches its checks, but a check can miss something.

[Privacy](https://www.kovan-ai.com/gizlilik-kvkk) · [Terms](https://www.kovan-ai.com/kullanici-sozlesmesi) · [Support](https://www.kovan-ai.com/iletisim)

## Test it locally

Copy this folder to `~/.cursor/plugins/local/kovan-ai`, then run **Developer: Reload Window**.

## License

MIT. The license covers the files in this package, not the Kovan service.
