---
name: trace-work
description: Follows a piece of work through Broccoli, from the roadmap item it supports to its tickets, pull requests, docs and decisions. Use when someone whose team works in Broccoli asks why a ticket exists, what it is part of, what a roadmap item is made of, whether something has shipped, or what was decided and where.
---

# Trace work

Answer "how does this connect?" with the chain from plan to evidence, or "what did we decide?" with the page
that says so. This is reading only.

A tool that is not offered is normal. The team and the person's role decide which ones exist.

## For a ticket or a roadmap item

1. **Find the starting point.** For a ticket key such as SVC-66, the id is `Issue:SVC-66`. For anything else,
   call `search_knowledge` with a few words and use the id it returns. If several things match, say which one
   you took.
2. **Call `explain` with that id.** It returns the plan above it, the work below it, and linked pull requests
   and docs. If it stops at a parent ticket, call `explain` on the parent too.
3. **Call `roadmap`** for the roadmap item's months and status. `explain` doesn't give dates.
4. **Call `issue_get`** for the full ticket: what it is for, who has it, and what blocks it.
5. **Look for code.** Call `pull_requests` with `key: "SVC-66"`. If none come back, call `repositories` to see
   when they were last synced. If none are synced, or not lately, you can't tell whether code exists, so say
   that.
6. **Read a linked doc** with `read_doc` when it sounds like a plan, a risk review or a decision about this
   work. If it disagrees with the ticket, say so.

## For a decision

1. Call `list_docs` with one word from the topic, and try another word if nothing fits.
2. Call `read_doc` on the likely pages. Don't answer from a title.
3. Call `explain` with the page's id, such as `Doc:abc`. It shows whether the page is still marked draft, and
   the work it is linked to.
4. Give the decision in a sentence, name the page, and say when it was updated and if it is a draft. Then add
   why it was decided, if the page says.

If no page records it, say so. A ticket that mentions the topic is not a decision.

## Show the chain

Lead with the answer in one sentence. For a ticket or roadmap item, follow it with the chain:

```
Roadmap   Northgate Dental intake automation (in progress, May to July)
  Epic    SVC-66  Intake triage automation (in progress)
    Story SVC-248 Integration and wiring (in review)
    Bug   SVC-249 Defect follow-up (in progress)
  Doc     Northgate Dental intake triage (draft)
```

Then say what is missing, if it matters: no roadmap item above it, no pull request, a finished epic with open
work. A missing link means nobody linked it in Broccoli, or this connection can't see it. It doesn't prove the
work didn't happen, so don't say it does.

If no Broccoli tools are available at all, the connector isn't signed in. Say that, and point to
https://brocco.cloud/connect-claude.
