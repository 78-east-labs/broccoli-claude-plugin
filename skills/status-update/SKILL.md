---
name: status-update
description: Writes a short status update for a team from what changed in Broccoli, grouped into done, in progress, blocked and next. Use when someone whose team works in Broccoli asks for a status update, a weekly summary, a sprint summary, standup notes, or what the team shipped since a date.
---

# Status update

Write something the person can paste into a message to their manager or team. Under 200 words unless they
ask for more, so group small tickets under the epic or outcome they serve. This is reading only.

Work out the start date from today: 7 days ago, unless they name a period. Put the dates you covered at the
top. In the searches below, replace YYYY-MM-DD with that start date.

Use whichever of these tools the Broccoli connection offers. A tool that is not offered is normal.

## If `issues_search` is offered

The team tracks its work in Broccoli. Pass `limit: 100`.

1. **Done:** search `is:done -is:container updated:>=YYYY-MM-DD`. Keep tickets whose `resolvedAt` falls in the
   period, because an older one may only have been edited. Leave out cancelled work.
2. **In progress:** search `is:open -is:container -is:blocked updated:>=YYYY-MM-DD`, and leave out tickets
   nobody has started.
3. **Blocked:** search `is:blocked is:open`, whatever the date. Name what each one waits for.
4. **Next:** call `sprint_current` if it is offered and take what hasn't started. If there is no sprint, or
   everything in it has started, search `is:open -is:container is:unclaimed -sprint:current sort:priority` with
   a small limit, and call the result the top of the backlog, not a commitment.

## If `issues_search` is not offered

The work is synced from another tracker, such as Jira, and `list_issues` shows where tickets stand now, with
no dates and no blockers.

1. Call `list_issues` with `status: "in progress"`, then `status: "to do"`, each with `limit: 100`. For Next,
   take the ones under epics already in progress, and tell the person that is your pick.
2. Tell the person this is a snapshot of where things stand. Under Done, list only what a merged pull request
   dates to the period, and ask them what else finished.
3. Under Blocked, say blockers aren't visible from here, and ask.

## Either way

- Call `pull_requests` with `state: "merged"` and `limit: 100`, and keep those merged in the period. Then call
  `repositories` to see when they were last synced. If none are synced, or the last sync was before the period
  ended, tell the person recent merges may be missing. Don't write that nothing was merged.
- Call `roadmap`. If this work belongs to an item that is at risk or past its end month, say so in one line.
  The reader should not be surprised by it later.

## Write it

Use the headings Done, In progress, Blocked and Next, or the team's own words for them. One line per item
with what it means for the reader, then the ticket key. Say "Nothing blocked" only if you could check. Leave
out Next if it is empty, but never drop Done or Blocked without saying why.

Report what the data shows. Don't add progress, dates or reasons that aren't there. Anything the person
should check before sending goes after the update, not inside it.

If no Broccoli tools are available at all, the connector isn't signed in. Say that, and point to
https://brocco.cloud/connect-claude.
