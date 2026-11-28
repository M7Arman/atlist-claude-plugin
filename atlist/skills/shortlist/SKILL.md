---
name: shortlist
description: Build a shortlist of Armenian Instagram creators from a campaign brief with Atlist, ranked with reasons, shown as a chart, and saved as an Atlist list on request. Use for "find creators for…", "who should we work with for…", "shortlist bloggers for a brand", or a pasted brief.
---

# Shortlist creators from a brief

The person is usually an agency or brand marketer with a brief. The goal is a short, defensible
list: 5 to 10 creators, each with a reason a client would accept.

## 1. Read the brief

Pull out what matters, and ask once only if the brief has none of these: the product or brand,
the audience (age, gender, city or "provinces", diaspora), the content wanted, the size range,
the budget, and brands to avoid (competitors). If the person named their client's competitors,
remember them for step 4.

## 2. Search

Call `search_creators` with the brief in the person's own words (English, Armenian or Russian
all work). Add `filters` only for hard limits the brief states: `followersMin`/`followersMax`,
`cities` or `regions`, `basedIn`, `audienceGender`, `audienceAge`, `brandSafe`, `excludeAi`,
`activeWithinDays: 45` for a campaign that starts soon. Use `find_topics` first when the brief
names a niche topic and you are unsure it exists as written.

Read the answer's `note`, `words_not_used` and `loosened` and tell the person in one line when
Atlist dropped or loosened part of the brief. Results are capped (10 on a trial, 25 on a paid
plan) with no next page: to see others, narrow the brief or run a second search for a different
angle (for example one per city), never the same search again. On a trial, say once that a paid
plan shows up to 25.

## 3. Check the best candidates

Open the top 8 to 12 with `get_creator` (each counts toward the workspace's daily profile
views, so do not open them all). For each, look at:

- **Fit:** `ai_profile.posts_about` and `topics` (shares of posts), `audience`, `city`.
- **Performance for their size:** `engagement.percentile_among_similar_size` and
  `against_similar_size`; `avg_reel_plays` when the brief is about reels.
- **Activity:** `last_post`, `posts_per_week`.
- **Brand history:** `brands_worked_with`, `content.branded_posts_percent`, `ai_profile.ads`.
- **Risks:** `ai_profile.brand_safety` (relay as "seen in 3 of 40 posts", never as a verdict),
  `ai_generated`, `ai_profile.provisional`.

## 4. Rank and present

Rank by fit first, then engagement for their size, then reach. Drop anyone who worked with a
competitor the person named in the last six months (`brands_worked_with[].last_seen`), and say
you did. Present a table:

| # | Creator | Followers | Engagement for size | Why them | Watch out |
|---|---|---|---|---|---|

"Why them" is one concrete line from the data ("62% of posts are about parenting, audience
mostly women 25–34 in Gyumri"). "Watch out" is empty or one fact. Link each username to
`https://instagram.com/<username>`.

Then offer the visual: a `scatter` of followers against engagement percentile, the shortlist
highlighted, following the `charts` skill. Make it without asking when the person asked to
"see", "compare" or "visualize".

## 5. Save

Offer to save the shortlist as an Atlist list. On yes, `create_list` with a name from the
brief ("Spring 2026 – baby brand, Gyumri") and the usernames, or `add_to_list` for an existing
list (find it with `list_my_lists`). The app asks the person to approve each write; that is
expected. Tell them the list is now in Atlist for their whole team.

## Never

- Invent a creator, a number or a contact. If Atlist does not have someone, say so.
- Call `get_creator_contact` unless the person asks for contact details.
- Describe anyone's engagement as fake. Low engagement for their size is a comparison.
