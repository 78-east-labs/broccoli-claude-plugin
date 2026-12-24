---
name: roadmap-check
description: Reviews a team's roadmap in Broccoli and shows which items are at risk or running late, and why. Use when someone whose team works in Broccoli asks what is at risk, whether the roadmap or the quarter is on track, what is slipping, or how the plan looks before a review.
---

# Roadmap check

Show which items need attention and the evidence for it, so the person can walk into a review prepared.
This is reading only. Don't change the roadmap.

## 1. Pick the items

Call `roadmap`. If it is not offered, this connection can't see roadmaps. Say so and stop.

Leave out completed items. Compare the rest with today's date and take them in this order:

1. marked at risk;
2. past their end month;
3. ending this month, or past their start month and still planned;
4. missing dates.

If they asked about a quarter, include unfinished items carried over from earlier ones. They are usually
the real answer. Teams set their own fiscal year, so if `quarters` is offered, call it with
`current: true` for the dates and goals. If it is not offered or returns nothing, use the calendar quarter
and say so.

## 2. Find out why

For the first five items:

1. Call `explain` with the item's id, such as `RoadmapItem:abc`. It lists the tickets and docs underneath
   with their statuses. Count finished tickets yourself, and leave the epic out of the count. Tickets that
   nobody linked to the epic don't show, so call it a count of linked tickets.
2. If `issue_get` is offered, call it for the blocked tickets, then for the one open ticket that looks most
   likely to be holding each late item up. Eight in all is plenty. The reason is usually there, in the links
   and description.
3. If a linked doc sounds like a risk review, a plan or a decision, call `read_doc`. Say how old it looks,
   and whether it is a draft.

If `sprint_current` is offered, one call shows whether the late work is being worked on now. If
`team_health` is offered, use it as a cross-check. Where it disagrees with the tickets, say so and trust
the tickets.

## 3. Report

Lead with the overall picture in one or two sentences, with counts. Then a table, most serious first:

| Item | Planned | Status | Why it needs attention |
|---|---|---|---|

Below it, say in one line what is on track, or that nothing open is. End with the two or three questions
worth asking in the review. Leave out any that the tickets or docs already answer.

Keep facts and reading apart. "Planned to end in July, 2 of 4 tickets open" is a fact. "Probably waiting on
the integration" is your reading, so say it is. If you looked and nothing explains why an item is at risk,
say that. If many items are past their end month, the roadmap may simply not have been updated, which is
worth raising.

If no Broccoli tools are available at all, the connector isn't signed in. Say that, and point to
https://brocco.cloud/connect-claude.
