---
name: list-report
description: Turn an Atlist list into a client-ready report page with campaign progress, combined reach, fees and a profile of each creator, as charts and a table. Use for "report on my list", "make a page for the client", "campaign status", "how is the <name> list going".
---

# Report on a list

## 1. Gather

`list_my_lists` to find the list (ask if two fit), then `get_list`. For a client report, call
`get_creator` for the creators who are `talking` or `agreed` (at most 15) to add what they post
about and their audience; the rest can stay at the figures `get_list` gives.

Ask whether the page is for the client or for the team when it is not clear: the client's
version leaves out team notes (`team_note`) and fees unless the person says to include them.

## 2. Build the page

With the `charts` skill:

- **Tiles:** creators on the list, agreed so far, combined followers of the agreed (or of all,
  labelled), and the total agreed fee in AMD when fees are included and known. Say "fees known
  for 4 of 6" when some are missing; never add up a guess.
- **Funnel:** candidate, contacted, talking, agreed, with declined muted.
- **Scatter:** followers against engagement percentile, the agreed creators highlighted.
- **Table:** creator, status, followers, engagement for size, what they post about, deliverables,
  and the client note (`note_for_client`); fee only when included.

## 3. Write it up

Above the page, three lines: where the campaign stands, what changed since the person last
asked (if you know), and the next step. Below, one short paragraph per agreed creator: why
they fit, in the client's terms.

Never change list entries while reporting. If the person asks to update statuses afterwards,
use `update_list_entry`, one approved write per creator.
