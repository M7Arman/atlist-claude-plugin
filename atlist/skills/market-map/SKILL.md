---
name: market-map
description: Map a segment of Armenian Instagram creators visually with Atlist, such as food creators in Yerevan or beauty creators in the regions, showing who is big, who engages for their size, where they are and who already works with brands. Use for "show me the landscape of…", "map the market for…", "who are the main players in…", or a client pitch that needs a visual.
---

# Map a creator segment

For pitches and planning: one page that shows a segment at a glance, with a few sentences of
reading.

## 1. Gather

- Run `search_creators` for the segment, sorted by `followers` to see the big names, and again
  by `engagement` to see who performs for their size (two searches, not one). Merge by
  username. Add `filters` the person stated (city, region, size, diaspora).
- `get_rankings` for the matching ranking when one fits (regions outside Yerevan, the diaspora,
  most brand partners, best engagement for size, most reel plays), to name the leaders Atlist
  already ranks.
- Open only the 3 to 6 creators you will name in the reading, with `get_creator`, to get their
  brands and what they post about.

## 2. Draw

With the `charts` skill, one page:

- **Tiles:** creators in the segment (`total_matches`), the median engagement percentile of
  those shown, how many show brand work.
- **Scatter:** followers (log) against engagement percentile, grouped by `city` (or by `niche`
  when the segment spans categories), the named creators highlighted.
- **Bar:** the top 10 by the figure that matters most for the person's goal (reach, reel
  plays, or brands worked with).
- **Table:** everyone shown, with Instagram links.

Say in the subtitle that it shows Atlist's best matches for the search, not every creator in
the segment, when the search was capped.

## 3. Read it

Three to five sentences under the page: where the big accounts sit, who over-performs for their
size (above percentile 75), which cities or niches are crowded or empty, and which names already
work with brands like the person's. Offer to save the standouts to a list.
