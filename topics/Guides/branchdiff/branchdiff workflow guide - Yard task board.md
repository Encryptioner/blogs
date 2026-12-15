---
order: 1
---

# branchdiff workflow guide: Yard task board

![Yard task board: Queue tickets and let AI workers do them stage by stage](../../../assets/G-2/yard-board.webp)

You write down what you want, an AI works through it step by step in its own safe copy of the project, and you only step in when it asks or when you chose to approve.

## The idea

> Recording: The yard board with three demo tickets working in parallel. Watch it on the [branchdiff videos page](https://encryptioner.github.io/branchdiff-releases/videos.html).
Think of a workshop with a task board on the wall. You pin a card ("add a refund button"). A worker picks it up, writes down what to build, makes a plan, builds it, checks it, and moves the card along the board. Several cards can be worked on at once, each on its own bench, so nothing gets mixed up.

```text
   Backlog     Spec      Plan      Build      Test      Review     Done
  ┌───────┐  ┌──────┐  ┌──────┐  ┌───────┐  ┌──────┐  ┌───────┐  ┌──────┐
  │ card  │─►│ card │─►│      │─►│       │─►│      │─►│       │─►│ card │
  │ card  │  └──────┘  └──────┘  └───────┘  └──────┘  └───────┘  └──────┘
  └───────┘      AI works on one card per bench, left to right
```text

Each column is one or more **stages**. A card in a column is being worked on by an AI tool you already use (for example Claude Code).

## What each stage does

| Stage | In plain words |
|---|---|
| Spec | Write down exactly what should be built |
| Plan | Break it into steps and list what will change |
| Grill | Challenge the plan before any work starts |
| Test plan | Decide how to check it works, before it is built |
| Build | Make the change |
| Verify | Run the automatic checks the project already has |
| Test cases | Write the checks a person would do by hand |
| Audit | Compare what was built to what was asked (looks only, changes nothing) |
| Fix | Repair what the audit found |
| Review | An AI reviews the change, then fixes its own comments |
| QA | Try the real running app and record what happens |
| Deploy | Prepare a release checklist (looks only) |
| PR | Open the pull request so the team can merge it |

You do not need all of them. Pick a **size** for the card and it gets the right set:

| Size | Stages it goes through |
|---|---|
| Full | Everything except deploy |
| Feature | Spec, plan, build, verify, review |
| Minor | Plan, build, verify, review |
| Bug | Spec, build, verify, review |
| Hotfix or task | Build, verify |

## Where you stay in control

- **Approvals.** By default cards run without stopping. You can make the board stop after the spec and plan ("gated"), or after every stage ("step"), for the whole board or one card.
- **Questions.** When the worker is unsure it asks on the card instead of guessing. Cards that need you are highlighted ("Needs you").

![The Needs you filter collects every card that waits on a person](../../../assets/G-2/yard-needs-you.webp)
- **Notes and chat.** You can leave a note on a card or chat with the worker at any time.
- **Looping.** If an audit or a test finds problems, the card goes back to the fix stage and then is checked again, a limited number of times, then moves on and tells you what is still open.
- **Nothing is pushed on its own.** Workers cannot push to the shared repository. Only the final PR stage can, and branchdiff does that, not the AI.
- **Money and limits.** The board respects your AI tool's usage limits, can switch to a backup account when one runs out, and has optional cost caps per card and per stage.

## Cards that depend on each other

![The Plan tab shows the order tickets will run in](../../../assets/G-2/yard-plan.webp)
A card can say "needs card A first". The board will wait, and when it starts it brings A's work in, so the two fit together. If A fails, the dependent card is held and you are told why in one line.

## Ways to use it

![Opening a card shows its documents, chat, live view and history](../../../assets/G-2/yard-ticket.webp) ![The same board on a phone](../../../assets/G-2/yard-board-phone.webp)
- **The board page:** a browser page with columns, cards, a plan view and a usage view. Works on a phone.
- **Talking to your AI tool:** after a one-time setup, say "put these three tasks on the board" or "what needs me on the board?".
- **Dropping a file:** a markdown file put in the board's inbox folder becomes a card.
- **Just looking:** a demo shows three dummy cards moving across the board with no AI at all.

## What you get at the end

A branch (and a pull request if the PR stage ran) for each card, plus the notes, test cases and findings the stages wrote along the way. From there you can look at the change, test it and make a video of it: see the other workflows.

## More in this series

[All ten guides](./branchdiff%20workflow%20guides%20-%20start%20here.md) · Next: [See and review a change](./branchdiff%20workflow%20guide%20-%20See%20and%20review%20a%20change.md)

The full reference for every command is the [branchdiff guide](https://encryptioner.github.io/branchdiff-releases/guideline.html).

## Let's Connect

Check more on

- [Website](https://encryptioner.github.io)
- [Blogs](https://encryptioner.github.io/blogs/)
- [Linkedin](https://www.linkedin.com/in/mir-mursalin-ankur)
- [Github](https://github.com/Encryptioner)
- [X (Twitter)](https://twitter.com/AnkurMursalin)
- [Nerddevs](https://nerddevs.com/author/ankur/)

> **Stay in touch.** Get new posts in your inbox: [subscribe to my newsletter on Substack](https://ankurmursalin.substack.com/).
>
> **Support my work.** If this helped, you can [support me on SupportKori](https://www.supportkori.com/mirmursalinankur). Thank you.
