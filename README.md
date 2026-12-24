# Broccoli for Claude

Broccoli keeps a team's roadmap, issues and docs in one place. This plugin connects Claude to it, so
you can ask what is at risk, trace a ticket back to the roadmap item it supports, or file an issue
without leaving the conversation.

## Before you start

- **A Broccoli account.** Broccoli is in early access, by invitation. You can join the waitlist at
  [brocco.cloud](https://brocco.cloud).
- **An AI teammate on your team.** This is the identity Claude works as, and it sets what Claude can
  see and change. A team owner or architect creates one under AI Teammates in Broccoli.

Then add the plugin, choose Connect on the Broccoli connector, sign in, and pick the AI teammate.
There is no key to copy. The [setup guide](https://brocco.cloud/connect-claude) has every step.

## Try asking

- "What should I work on today?"
- "Write a status update for the last two weeks."
- "File a bug: the login page times out after a password reset."
- "Which roadmap item does SVC-66 support, and is there a pull request for it?"
- "Which roadmap items are at risk this quarter, and why?"

## What's included

| Skill | What it does | Changes anything? |
|---|---|---|
| `start-my-day` | Shows what you own, what is in the sprint and what to do first | No |
| `status-update` | Sums up what is done, in progress, blocked and next | No |
| `file-issue` | Checks for duplicates, shows you a draft, then creates the issue | Yes, once you agree |
| `trace-work` | Follows a ticket to its roadmap item, pull requests and docs | No |
| `roadmap-check` | Shows which roadmap items are at risk, and why | No |

The Broccoli connector also gives Claude tools to comment on and update issues, write docs, record
decisions, and propose or change roadmap items, where your team allows it.

What works depends on your team's setup. A team that tracks issues in Broccoli gets everything above.
For a team that syncs issues from Jira, Claude can read ticket titles and statuses but can't create or
change tickets.

## Your data

- The plugin talks to one service, `https://brocco.cloud`, through the Broccoli connector. It contains
  only text instructions and settings: no scripts, no hooks and no other servers.
- Each AI teammate has its own access to issues, roadmaps, docs, team information and engineering
  metrics, and your own role in Broccoli limits it too. A teammate set up by someone who runs several
  teams can cover all of them, so Claude may show you work from teams beyond your own.
- 1:1 notes and personal goals are never included.
- Broccoli records each request under your name, and your team's managers can review it. The
  [privacy policy](https://brocco.cloud/privacy) says what is kept.

To disconnect, open AI Teammates in Broccoli and choose Disconnect on the teammate.

## Help

Write to [hello@78eastlabs.com](mailto:hello@78eastlabs.com). To report a security problem, write to
[security@78eastlabs.com](mailto:security@78eastlabs.com).

The files in this plugin are under the MIT licence. Broccoli itself is a separate service.
