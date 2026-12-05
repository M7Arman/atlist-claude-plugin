# Atlist for Claude

Atlist's directory of Armenian Instagram creators inside Claude: search from a brief, open
profiles, compare, check lists for brand conflicts, draft outreach, and see it all as charts.

The plugin is the Atlist connector (`https://www.atlist.am/api/app/mcp`) plus skills that know
how agencies work with it. Each person signs in with their own Atlist account the first time
Claude uses it, and sees only their own workspace.

## Skills

| Skill | Ask for example |
|---|---|
| `shortlist` | "Find 8 mom bloggers in Gyumri for a baby-food launch, 10k–80k followers" |
| `compare` | "Compare these three creators for a kitchenware campaign" |
| `campaign-check` | "Check my Spring list for conflicts with Coca-Cola and Pepsi" |
| `outreach` | "Draft Armenian DMs for everyone still a candidate on the Spring list" |
| `market-map` | "Map beauty creators outside Yerevan for a pitch" |
| `list-report` | "Make a client page for the Spring list" |
| `charts` | "Show these as a chart" (used by the others for every visual) |

## Install

- **Claude (desktop or web) and Cowork:** download `atlist.zip` from the
  [latest release](https://github.com/M7Arman/atlist-claude-plugin/releases/latest) and upload
  it under Customize → Plugins. Or add only the connector under Settings → Connectors with the
  address above (the data without the skills).
- **Claude Code:** `/plugin marketplace add M7Arman/atlist-claude-plugin`, then
  `/plugin install atlist-am@atlist`.

You need an Atlist account. A trial shows up to 10 creators per search, a paid plan up to 25.

## What it connects to

The plugin has no code of its own to run: no hooks, scripts or packages. Its one connection is
the Atlist connector at `https://www.atlist.am/api/app/mcp`, signed in with OAuth on first use.
Through it Claude sends your search briefs and list changes to Atlist and reads creators' public
profile data back. Claude asks for your approval before each list change. Charts are drawn from
Atlist's answers in your conversation, in a page with no outside scripts, fonts or images.
Nothing is sent anywhere else. Atlist's privacy policy: https://www.atlist.am/privacy

## Support

hello@atlist.am · https://atlist.am

## License

MIT
