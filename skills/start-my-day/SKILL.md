---
name: start-my-day
description: Plans someone's working day from Broccoli, covering the issues they own, the current sprint, open pull requests and what to do first. Use when someone whose team works in Broccoli asks what to work on, what is on their plate, what is waiting on them, or for a morning brief.
---

# Start my day

Give a brief the person can read in a minute, starting with the first three things to do and why. This is
reading only. Don't claim, move or comment on anything unless they ask.

Use whichever of the tools below the Broccoli connection offers. The team and the person's role decide
which ones exist, so a tool that is not offered is normal.

## If `issues_search` is offered

The team tracks its work in Broccoli, so you can see what belongs to this person.

1. Search `assignee:me is:open -is:container sort:priority` with `limit: 50`. Each result already carries
   its status, due date, sprint, release and what blocks it, so there is no need to search again for those.
2. Search `claimed:me` for work they, or an AI teammate acting for them, have picked up.
3. If something of theirs is blocked, call `issue_get` on the ticket that blocks it, to see who has it and
   where it stands.
4. Call `sprint_current` if it is offered, to spot teammates' tickets that wait on this person's work.

Pick the first three in this order: work of theirs that blocks someone else, overdue or due this week,
already started, then highest priority. If their most urgent ticket is blocked, the first thing to do may
be a word with whoever has the blocker.

## If `issues_search` is not offered

The work is synced from another tracker, such as Jira, and `list_issues` shows only titles and statuses. It
has no owners, priorities, due dates or blockers.

1. Call `list_issues` with `status: "in progress"` and `limit: 100`. This includes tickets in review.
2. Call `roadmap` if it is offered, for the items at risk or near their end month.

Say up front that this is the team's work, not a personal list. Suggest three places to start, such as
reviews on roadmap items that are at risk, already past their end month or ending soonest, and call them
suggestions. Group the rest by epic, with
counts. Ask which tickets are theirs, and for their GitHub username if `pull_requests` is offered.

## Pull requests

Call `pull_requests` with `state: "open"`. Keep the ones that mention these tickets or that the person
wrote, and give one line to any that have been open for weeks. Then call `repositories` to see when they
were last synced. If none are synced, or the last sync is more than a day or two old, say that recent pull
requests aren't visible. Don't say there are none.

## Write the brief

- **First three things**, each with its ticket key and a one-line reason.
- **Also yours**: the rest, one line each. Leave this out if you can't tell whose work it is.
- **Waiting on others**: what is blocked or in review, and who it waits for if you can see that.

Use the team's own words for statuses and sprints, and cite a key for every ticket. If there is nothing,
say so and suggest the sprint or the backlog. Don't fill a gap with a guess.

If no Broccoli tools are available at all, the connector isn't signed in. Say that, and point to
https://brocco.cloud/connect-claude.
