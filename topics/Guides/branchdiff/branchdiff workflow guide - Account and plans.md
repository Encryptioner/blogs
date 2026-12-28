---
order: 7
---

# branchdiff workflow guide: Account and plans

![Account and plans: Runs, free trial, sign-in, devices and prices](../../../assets/G-8/account-panel.webp)

Looking at code needs no account; the AI features count "runs", the first 15 are free with no sign-in, and after that a free sign-in keeps going, with paid plans for more.

## What you need

- Nothing to begin with. After the first 15 AI runs: a GitHub or Google account to sign in with.

## The idea

branchdiff runs on your machine. Only the AI features talk to the branchdiff account service, and only to count runs. The AI tool you use and whatever you pay it stay entirely yours.

```text
  NO ACCOUNT NEEDED                     COUNTED ON YOUR ACCOUNT
  view diffs, comments, history,        AI review, AI fix, QA runs,
  search, stats, the board page,        auto review, showcase with AI
  videos without AI                     (one "run" each)
```

## What counts as an AI run

An AI run is one stage done by your AI tool, like writing a plan, building a task or testing it. A long stage is still one run, even when the tool is started several times for it.

Looking, approving, editing, writing to a worker that is already running and replaying saved tests count nothing. This is branchdiff's own count, not what your AI tool charges you.

## The path from first use

1. **First 15 runs: no account.** That is about one whole ticket on a board, or more smaller ones. After each one a quiet line says how many are left.
2. **Then a free sign-in, once.** Sign in with GitHub or Google. This login belongs to branchdiff only and has nothing to do with the accounts your repositories use.
3. **Limits.** Each kind of run, and the total, has a daily and a monthly limit. Days reset at 00:00 UTC, months on the 1st. The message tells you which limit and when it comes back.
4. **Paid plans** raise limits and unlock extras such as bigger videos, more board workers, and the more careful built-in steps for each board stage (the Free plan follows shorter, one-pass steps).

![When the free runs are used up in a terminal, sign-in starts right there](../../../assets/G-8/account-signin.webp)
![A limit message says which limit was reached and when it resets](../../../assets/G-8/account-limit.webp)

Want to know what your runs became? `branchdiff account`, the Account card on Stats and the header of a board (under **More**) say how many tasks were started and finished this month.

## Signing in

| Where you are | What happens |
|---|---|
| A laptop with a browser | The sign-in page opens and the terminal carries on by itself |
| A remote server | You get a link and a short match code; open the link on any device, check the codes match, approve |
| Nowhere that can reach the page | Open the link anywhere, copy the code it shows, paste it back |

## Several computers, one account

Sign in on each computer and usage adds up. You can see your computers and sign one out remotely. A plan covers a set number of computers; a computer not used for 30 days frees its place.

## Plans and prices

Prices live on one public page, so they are the same whatever version you run. You can open it from the terminal, from the browser's menu ("Plans and pricing") or from the Account panel.

![The plans page inside the app](../../../assets/G-8/account-plans.webp)

## When something is off

- **No connection:** your last known limits keep working for 24 hours.
- **Just upgraded but the board still follows the shorter steps:** run `branchdiff account` once so this computer saves the new plan.
- **Plan ended or a newer major version:** the free plan applies and branchdiff says so once a day, with the one thing to do.
- **Paused account:** the message says why and how to reply.
- **One quiet notice:** at most one short line, never inside a limit message and never in a pull request comment.

## Good to know

Reinstalling branchdiff does not restart the free trial. Automatic jobs (cron, CI) never ask you to sign in: they stop with a clear code instead.

## More in this series

Previous: [Auto PR review](./branchdiff%20workflow%20guide%20-%20Auto%20PR%20review.md) · [All guides](./branchdiff%20workflow%20guides%20-%20start%20here.md) · Next: [Stats](./branchdiff%20workflow%20guide%20-%20Stats.md)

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
