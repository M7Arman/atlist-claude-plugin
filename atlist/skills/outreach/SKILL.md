---
name: outreach
description: Draft personal outreach messages (Instagram DM or e-mail) to Armenian creators on an Atlist list or shortlist, in Armenian, Russian or English, grounded in each creator's real content. Use for "write to these bloggers", "draft DMs for my list", "outreach for the campaign".
---

# Draft outreach

Drafts only. You never send anything; the person sends from their own Instagram or e-mail.

## 1. Gather

- Which creators: a list (`list_my_lists`, then `get_list`) or usernames from the conversation.
  Skip entries already `agreed` or `declined`; ask before writing to `contacted` or `talking`
  ones again.
- The campaign: brand, product, what is asked (posts, reels, stories), dates, and whether a fee
  is offered. Ask once if the person has not said; never invent a fee or a date.
- The language: Armenian by default for creators in Armenia; Russian or English when the
  creator posts in it (`languages`) or the person asks. Write Armenian in Armenian script, in a
  warm, plain register, and suggest a native speaker read it before sending.

## 2. Make each one personal

Call `get_creator` for each and use one real, specific detail: a subject they post about with
its share, a recent brand collaboration that fits, their city. Never quote a post you have not
seen in the tool answer, and never mention their follower count or engagement figures to them.

Each draft: a greeting with their name (`name`, or the handle), who is writing and for which
brand, why them (the detail), the ask in one sentence, what they get, and a clear next step.
DMs under about 70 words; e-mails may add a short subject line.

## 3. Contacts, only when e-mail is wanted

If the person wants e-mails, call `get_creator_contact` for those creators (it is limited to
20 a minute). Where there is no public e-mail, say so and give a DM instead.

## 4. Hand over and record

Give the drafts one per creator, ready to copy. After the person says they sent them, offer to
mark those creators as `contacted` with `update_list_entry`, and to add a team note with the
date and channel.
