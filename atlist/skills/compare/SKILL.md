---
name: compare
description: Compare two to eight Armenian Instagram creators side by side with Atlist's data, with a recommendation and a chart. Use for "compare @a and @b", "which of these is better for…", "X or Y for our campaign", or a pasted set of Instagram handles.
---

# Compare creators

## 1. Get each profile

Call `get_creator` for each username (strip `@` and Instagram URLs to the handle). If Atlist
does not have one, say so and continue with the rest. Ask what the campaign is for only if the
person has not said and the answer would change the pick; otherwise compare on the general
figures and say so.

## 2. Compare like with like

Creators of different sizes are compared by **engagement for their size**
(`percentile_among_similar_size`, 50 is typical), not by raw rate: small accounts always have
higher raw rates. Put these in one table, one column per creator:

- Followers and 30-day growth
- Engagement rate, and percentile among similar-size accounts
- Average reel plays and average likes
- Posts per week and last post
- What they post about (top three `posts_about`, with shares)
- Audience (gender, age groups, top countries)
- Branded posts share and brands worked with (latest three)
- Brand-safety flags with counts, AI-generated, provisional profile
- Which of the workspace's lists they are already in (`in_your_lists`)

Bold the best value in each row only where "best" is unambiguous (more reel plays is better;
more branded posts is not).

## 3. Recommend

Give a pick in two or three sentences, tied to the campaign if known: who wins on fit, who on
reach, who on engagement for their size, and the one risk that might change the pick. If the
data is close, say it is close.

## 4. Show it

Make a page with the `charts` skill: a `scatter` of followers against engagement percentile
with these creators labelled, and a `bar` of average reel plays (or the figure that matters for
the campaign). For two creators, a table and a bar are enough.

Offer to add the pick to a list (`add_to_list`).
