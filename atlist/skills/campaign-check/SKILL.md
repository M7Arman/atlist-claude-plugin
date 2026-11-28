---
name: campaign-check
description: Check an Atlist list before a campaign goes out, for competitor brand conflicts, inactive accounts, weak engagement for their size, brand-safety flags and audience mismatch, with a brand map diagram. Use for "check my list", "any conflicts with <brand>", "is this shortlist safe for the client", or before sending a list to a client.
---

# Check a campaign list

## 1. Find the list and the brand

Call `list_my_lists` and pick the list the person named (ask if two fit). Ask for the client's
brand and its competitors if not given; the conflict check needs them. Then `get_list` for
the entries, and `get_creator` for each creator in it whose status is not `declined` (for
lists over 25, check the 25 most advanced in the campaign first and say so).

## 2. Check each creator

| Check | From | Flag when |
|---|---|---|
| Competitor conflict | `brands_worked_with` (brand, handle, `last_seen`), `ai_profile.ads.brands` | a named competitor appears; say how recently |
| Already working with the client | same | the client's own brand appears: a plus, note it |
| Heavy advertising | `content.branded_posts_percent` | above about 40%: audience may tire of ads |
| Inactive | `numbers.last_post` | no post in 30 days; 45+ days is serious |
| Engagement for their size | `percentile_among_similar_size` | below 25: relay as a comparison, not a verdict |
| Brand safety | `ai_profile.brand_safety` | any flag: give it with its count ("3 of 40 posts") |
| AI-generated account | `ai_generated` | always mention |
| Audience mismatch | `audience`, `ai_profile.audience` | clearly off the brief's audience |
| Stale data | `measured_on`, `ai_profile.provisional` | older than a month, or provisional |

Do not call `get_creator_contact` for this check.

## 3. Report

Lead with a one-line verdict ("2 conflicts, 1 inactive, the rest are clear"). Then a table of
only the creators with something to say, worst first: creator, what was found, the evidence,
and a suggestion (replace, ask the creator, or keep). Then list the clear ones in one line.

Offer two visuals with the `charts` skill, and make them without asking if the person asked to
see the list:

- **Brand map:** a Mermaid `graph LR` from creators to the brands they worked with, the client's
  competitors in a red-styled class and the client in a green-styled class, so conflicts stand
  out. Only brands seen in the last 12 months.
- **The list at a glance:** a `funnel` of the list's statuses and a `scatter` of followers
  against engagement percentile with flagged creators highlighted.

## 4. Act, only when asked

On request, write the finding into the entry's team note with `update_list_entry`
(`team_note`). A note replaces the current one, so keep the existing `team_note` from `get_list`
and add the finding after it. Or move a creator with `remove_from_list`. Each write is approved by the person
in the app. Never change a status on your own judgement.
