---
name: charts
description: Draw Atlist data as charts or diagrams, such as creators by size and engagement, a list's campaign funnel, a content mix or a brand map. Use when someone asks to see, chart, plot, visualize or compare creators visually, or when another Atlist skill offers a visual.
---

# Atlist charts

Turn numbers that Atlist's tools returned in this conversation into one clear page. The page is
the HTML document in `chart-kit.md`: self-contained, with no libraries and no network, light and
dark, with tooltips and a table view. You fill in its data block and nothing else.

## Rules that are never bent

- **Only Atlist's numbers.** Every figure on the page comes from a tool answer in this
  conversation (`search_creators`, `get_creator`, `get_list`, `get_rankings`, `list_my_lists`).
  Never estimate, fill a gap or round a missing value to zero: leave the field out and the kit
  shows "–".
- **Say when it was measured.** Put the `measured_on` dates from `get_creator` (or "from a
  search on <date>") in `source`.
- **Engagement is a comparison, not a verdict.** Prefer `percentile` (engagement among accounts
  of a similar size, 50 is typical) over the raw rate when creators differ in size. Never label
  anyone "fake" or "bad"; low engagement can also mean a niche audience.
- **No contact details on a chart.** E-mails stay in the conversation.
- Keep the page in the language the person writes in. Usernames stay as they are.

## How to make one

1. Pick the form for the question:

   | Question | Chart `type` | Fields |
   |---|---|---|
   | Who is big, who engages, who is worth it for their size? | `scatter` | `x: "followers"`, `y: "percentile"`, `group: "city"` or `"niche"` |
   | Rank by one figure (followers, reel plays, brand posts, fee) | `bar` | `value: "<field>"` |
   | Where is a list in the campaign? | `funnel` | `stages`: candidate, contacted, talking, agreed; declined with `muted: true` |
   | What does one creator post about? | `bar` with its own `rows` | `rows: [{ "label": "Parenting", "share": 40 }]`, `value: "share"`, `format: "pct"` |
   | Parts of a whole across creators (post formats, audience gender) | `stack` | `rows: [{ label, parts: { name: share } }]` |
   | A headline number (total reach, median engagement, budget) | `tiles` | `{ label, value }`, value already formatted |

   One question, one chart. Two or three charts on a page is plenty; never a second y-axis.

2. Copy the HTML document from the code block in `chart-kit.md` (read it from this skill's
   folder) and replace **only** the JSON
   inside `<script type="application/json" id="atlist-data">`.

3. Deliver it the way this app shows pages: an HTML artifact in Claude, or an `.html` file in
   Claude Code and Cowork. Then say in one or two sentences what the chart shows, for example
   "Three of the twelve are well above typical engagement for their size; the two biggest are
   below it."

## The data block

```json
{
  "title": "Mom bloggers in Gyumri",
  "subtitle": "12 creators from a search on 2026-11-28",
  "source": "Atlist, measured 2026-11-20 to 2026-11-27",
  "tiles": [{ "label": "Combined followers", "value": "412k" }],
  "rows": [
    { "username": "example", "followers": 48000, "engagement_rate": 4.1, "percentile": 82,
      "city": "Gyumri", "niche": "Parenting", "growth_30d": 1.2, "avg_reel_plays": 15000,
      "branded_percent": 12, "status": "contacted", "fee_amd": 150000 }
  ],
  "charts": [
    { "type": "scatter", "title": "Size and engagement", "x": "followers", "y": "percentile",
      "group": "city", "highlight": ["example"] },
    { "type": "bar", "title": "Average reel plays", "value": "avg_reel_plays", "limit": 15 },
    { "type": "funnel", "title": "Spring campaign",
      "stages": [{ "label": "Candidate", "value": 18 }, { "label": "Declined", "value": 4, "muted": true }] },
    { "type": "stack", "title": "What they post about",
      "rows": [{ "label": "@example", "parts": { "Parenting": 50, "Food": 20, "Lifestyle": 30 } }] }
  ],
  "table": ["username", "followers", "engagement_rate", "percentile", "city"],
  "labels": { "percentile": "Engagement for their size" }
}
```

Where the fields come from:

- `followers`: `followers` (a search row) or `numbers.followers` (a profile).
- `engagement_rate`: `engagement.rate`, already a percentage.
- `percentile`: `engagement.percentile_among_similar_size`.
- `growth_30d`: `follower_growth_30d`. `avg_reel_plays`: `numbers.avg_reel_plays`.
- `branded_percent`: `content.branded_posts_percent`. `niche`: the first of `niches`.
- `status`, `fee_amd`: from `get_list` entries. Funnel stages: `by_status` from `list_my_lists`
  or counted from `get_list`.
- What they post about: `ai_profile.posts_about` and `ai_profile.topics`, each written as
  "Parenting (40% · 8 of 20 posts)"; plot the percentage. A post can carry several topics, so
  these shares overlap and never go in a `stack`: use bars.
- Post formats: `content.latest_posts`, which does add up to the whole.

The kit colours at most three groups and folds the rest into "Other", labels the top six points,
puts an ink ring on `highlight`ed creators, and links every username in the table to Instagram.
Add any other field to `rows` and to `table` to show it in the table and the tooltips.

## Diagrams

For relationships rather than numbers (which creators worked with which brands, who overlaps
with a competitor), draw a Mermaid `graph LR` diagram: creators on the left, brands on the right,
an edge for each brand in `brands_worked_with`, the brand under review styled in a distinct
class. Keep it under about 30 edges; past that, a table says it better.
