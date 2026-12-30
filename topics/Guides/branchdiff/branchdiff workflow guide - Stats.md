---
order: 8
---

# branchdiff workflow guide: Stats

![Stats: What branchdiff did for you, across every project](../../../assets/G-9/stats-page.webp)

One dashboard that adds up the reviews, comments, QA rounds, videos, boards and AI teams across every project on your computer, in your browser or as a short text summary.

## What you need

- Any project you used branchdiff in. No account and no AI tool.

## The idea

After a few weeks you want to know: how many reviews ran, how many comments were fixed, what it cost in AI tokens, which pull requests needed the most work. Stats reads the local data branchdiff already keeps and shows it, without sending anything anywhere.

## What you can see

| Section | Answers |
|---|---|
| Overview | How many reviews, comments, threads, replies, lines and files |
| Highlights | Resolution rate, approval rate, busiest day, longest streak (shown only when meaningful) |
| Charts | Verdicts, thread status, reviews over time, who resolved what |
| Token usage | Tokens and an estimated cost, per day and per AI tool |
| Recent PRs | Per pull request: passes, verdict, comment counts by label, how many resolved |
| Sessions | One row per review, with branches, size, tool, tokens |
| QA | Rounds, cases by platform, findings by status, who decided |
| Videos | Every showcase render, with playback |
| Your boards and AI teams | Started, finished and waiting tasks, AI runs, cost and stage time for each board and team, when you have one |
| Boards of other tools | Tickets, stage time and cost from another tool's board file, when there is one |
| Account | Your plan, usage against limits, devices |

A board or AI team that is paused says so there.

**Running now** on the same page lists everything branchdiff runs on your computer at this moment, with **Pause**, **Resume** and **Stop** for one of them or for all. From your phone you can pause and resume; stopping works only on the computer.

The long parts (Repos, Recent PRs, Sessions, QA, Videos and the boards) start closed. Tap a heading to open one; your choice is remembered.

Pull requests from GitHub, Bitbucket and GitLab are counted the same way, and the platform activity report can show all three.

## Scope and time

All projects or just the current one; the last 30 days by default, or today, a custom range, or all time.

![The same numbers as a text summary in the terminal](../../../assets/G-9/stats-terminal.webp)

## Sharing

A short markdown summary can be copied (on the page: **More**, then **Copy summary**) or saved to a file for a report or a standup. **More** also saves the page as a picture and explains every number. Dollar amounts appear only as estimates in a tooltip, never as fixed text.

> Video guide: stats, phone and your data. [Watch it on YouTube](https://www.youtube.com/watch?v=IIbNg4v8df4).

## Good to know

- Phones work: filters fold behind one button.
- Token numbers only exist when branchdiff itself started the AI tool. A review run inside your own interactive chat cannot be counted.
- Stats never writes to the boards it reads.

## More in this series

Previous: [Account and plans](./branchdiff%20workflow%20guide%20-%20Account%20and%20plans.md) · [All guides](./branchdiff%20workflow%20guides%20-%20start%20here.md) · Next: [Phone and remote](./branchdiff%20workflow%20guide%20-%20Phone%20and%20remote.md)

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
