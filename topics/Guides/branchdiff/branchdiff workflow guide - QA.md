---
order: 4
---

# branchdiff workflow guide: QA

![QA: Test cases run against the real app, recorded](../../../assets/G-5/qa-page.webp)

Write down what a user should be able to do, let an AI try it in the real app while the screen is recorded, and get a short list of what is broken for you to confirm.

## What you need

- Your app, running, and its address. For a command-line tool or an API: how to start it.
- An AI tool you already use, like Claude Code, Codex or Antigravity. Your first 15 AI runs need no account; after that a free one, which only counts AI runs.
- A free browser for the tests and, for videos, ffmpeg. `branchdiff doctor --for qa-web` says whether the browser is there, `--for qa-video` the same for videos, each with how to get it.

## The idea

> Video guide: test the running app. [Watch it on YouTube](https://www.youtube.com/watch?v=Yv7PW5ukoP8).
Reading code does not prove an app works. QA mode does what a tester does: opens the app, clicks through each test case, and records what happened. The clever part is cost: the AI figures out each test **once**. After that the test is replayed automatically, with no AI and no cost, every time you check again.

```text
  test cases ──► run ──► passed ──► done (next time: replayed free)
                  │
                  └──► something broke ──► you confirm ──► AI fixes ──► run again
```

## What a test case is

A few plain sentences: where to go, what to do, what should happen. If you have no cases, branchdiff can write them from your ticket and the change. For a change that deletes, resets or suspends something, it also writes a case for what each other kind of user sees while it runs and after it ends.

## The loop

![Step 1: write the cases](../../../assets/G-5/qa-plan.webp) ![Step 2: run a round](../../../assets/G-5/qa-run.webp)
```text
  1 Write cases     from the ticket and the change
  2 Run them        the app opens, each case is tried and recorded
  3 You decide      a page lists each problem: confirm it or dismiss it
  4 Fix             an AI fixes the problems you confirmed
  5 Run again       unchanged cases replay free; the fixes are checked
```

Before the first round, run `branchdiff qa doctor`. It checks the app, the test account, the browser and the AI tool, costs nothing, and gives the fix for whatever is missing.

When the cases are written, branchdiff also names those with no test data yet, so you can add it before paying for a round.

Step 3 is always a person's call for serious problems. An AI may confirm minor ones only if you allowed it up front.

 ![Filter to what needs you](../../../assets/G-5/qa-filter.webp)

## Who does the testing

![Confirm or dismiss a finding](../../../assets/G-5/qa-confirm.webp) ![An agent fixes what you confirmed](../../../assets/G-5/qa-fix.webp)
| Choice | Best when | Cost |
|---|---|---|
| Saved script (default) | Checks you repeat | AI the first round, then nothing |
| AI tester, no script | Screens that keep changing | AI every round |
| Your own AI chat | You want to steer it | Your chat's usage |
| You, recorded | You want to test it yourself | Nothing |

## What you get

![Unchanged cases replay at zero AI cost](../../../assets/G-5/qa-replay.webp)
- A **video** of each web case, or a **transcript** for command-line and API cases.
- A **findings list** with what was expected, what happened, how serious, and the AI's best guess at the cause.
- A **round history**, so you can compare this check with the last one.
- Optionally a single **video of the whole round** (with a contents page and narration). When the video is made for you to watch, each step is captioned and held for a moment, the narration says what each case should show before its clip, and the stretches where nothing moved are cut. Captions can be burned into the picture or kept as a separate subtitle track.
- **Why cases could not run**, grouped: in your app's setup, in the test script, in the AI tool or in the case, each with the one next step and what it cost. Often the AI tool has found the exact line to add, ready to copy. These cases say nothing about your change.
- A plain count of how the round went. A case that was never tried yet (new or changed, waiting to be worked out) shows as "not yet run", not as "blocked"; "blocked" means it was tried and something stood in the way.

## Safety

![One video of the whole round](../../../assets/G-5/qa-video.webp) ![If the app is down, cases are blocked and nothing is spent](../../../assets/G-5/qa-down.webp)
- Use a **test account**, never a real one. Passwords are hidden wherever they could show.
- Tests can run against a **copy of your database** so real data is never touched.
- If the app is not running, the cases are marked "blocked" and nothing is spent. You can also let rounds start the app themselves; a round then waits its turn when a round of another copy of the project uses the same address, so it always tests the right code.
- The first cases run alone. If they show that something in the setup is broken, the round stops there, so a broken setup costs cents and not a whole round. You can set the most a round may cost.
- A welcome tour or cookie notice over the page can be listed once, and every round closes it.
- An AI tester needs about 1 GB of free memory for the browser and the AI; with less it says so instead of starting.
- Nothing ever stops to ask a yes/no question, so it also works in automatic pipelines.

## Choosing how strong the AI is

Planning, running, fixing and AI testing each let you pick a level for the AI (high, medium or low), how hard it thinks, and a fast mode where your AI tool has one. Pick nothing and your own defaults apply.

## What it can test

Web apps in a real browser, plus command-line tools and web APIs.

## More in this series

Previous: [AI review and fix](./branchdiff%20workflow%20guide%20-%20AI%20review%20and%20fix.md) · [All guides](./branchdiff%20workflow%20guides%20-%20start%20here.md) · Next: [Showcase video](./branchdiff%20workflow%20guide%20-%20Showcase%20video.md)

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
