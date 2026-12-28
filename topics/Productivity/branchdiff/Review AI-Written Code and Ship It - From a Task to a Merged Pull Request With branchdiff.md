# Review AI-Written Code and Ship It — From a Task to a Merged Pull Request With branchdiff

![A task goes through three steps: hand it over, trust what you merge, show that it works](../../../assets/B-29/cover.png)

<!-- Canonical URL on dev.to and Medium: the blog site post for this file. Release version: 3.1.0 -->

AI writes code fast. Knowing what changed, and whether it works, is the slow part. branchdiff is a tool on your own computer that covers that part, from a task to a merged pull request: a ticket board your AI tool works through, review on the exact lines, recorded tests of the running app, and a short demo video for the reviewer. Your code is never sent to branchdiff. The AI tool and its token bill are yours.

This post follows one change through the whole path. Each step shows the page first, then the plain request you can give your AI tool, then the terminal command as the second way to do it.

[![Watch the 43 second story: you rest, your AI team works](../../../assets/B-29/story-you-rest.jpg)](https://www.youtube.com/watch?v=qkIMFiupXD0)

*The idea as a 43 second story. There are two longer ones: [The Night Shift](https://www.youtube.com/watch?v=FSZ434IvMjU) and [The Keeper](https://www.youtube.com/watch?v=5_2E38ReFBU).*

## The problem: the diff is bigger than your attention

You ask an AI tool for a feature. It comes back with twelve files changed. The tests it wrote pass, because it wrote them. You scroll the diff in a hosted pull request, skim, and merge. Two days later someone finds the empty-cart case.

Three things were missing. Nobody handed the task over in a way that could be repeated. Nobody checked the change line by line. Nobody ran the real app and watched it. branchdiff gives each of them a place.

![Task to pull request: board, review, QA, pull request, demo video](../../../assets/B-29/workflow.png)

![The ticket board of a made-up shop project: cards waiting for approval, asking a question, running and in chat](../../../assets/B-29/board.png)

## Step 1: hand over the task

The ticket board is a page where you add tickets. Your AI tool works each one stage by stage (spec, plan, build, audit, review, QA, pull request) in its own git checkout, so your own checkout is never touched. It stops for you where you asked it to.

Ask your AI tool: *"Start the branchdiff board and add a ticket: export the cart to CSV."* Or in a terminal:

```bash
branchdiff yard
branchdiff yard add --title "Export cart to CSV" --desc "From the cart page"
```

No AI tool to hand? `branchdiff yard demo` puts three demo tickets on the board so you can look around first. More in [Hand a ticket to the board](./Hand%20a%20Ticket%20to%20an%20AI%20Board%20and%20Come%20Back%20to%20a%20Pull%20Request.md).

## Step 2: trust what you merge

When the build stage is done, open the change in the browser. branchdiff shows the diff with comments pinned to exact lines, in split, unified or full-file view. Then let your AI tool review it and fix what it finds.

Ask: *"Review my change with branchdiff, then fix the comments."* Or:

```bash
branchdiff code review
branchdiff code resolve
```

Comments carry a tag — must-fix, suggestion, nit, question — so you decide in seconds what blocks a merge. The review reads from git, so it works on a change you have not committed yet. More in [Review AI-written code before you push](../../Guides/branchdiff/branchdiff%20workflow%20guide%20-%20AI%20review%20and%20fix.md).

![A side-by-side diff with a verdict that lists one must-fix comment](../../../assets/B-29/diff.png)

## Step 3: test it in the real app

Review reads code. It does not tell you the button works. QA mode takes the ticket's test cases, runs them against the running app in a real browser, and records each one. A failed case becomes a finding you confirm or dismiss on a page. Confirmed findings go to your AI tool to fix, and the next round replays unchanged cases without spending AI tokens.

Ask: *"Run QA for this ticket and show me the findings."* Or:

```bash
branchdiff qa plan ABC-123
branchdiff qa run ABC-123
branchdiff qa
```

More in [Test a change in a real browser and get it on video](./Test%20a%20Pull%20Request%20in%20a%20Real%20Browser%20and%20Get%20the%20Run%20on%20Video.md).

## Step 4: show that it works

A reviewer trusts a video more than a paragraph. `branchdiff showcase` turns screenshots, clips and a QA round into one captioned video, with optional narration. A plain render needs no AI and no account.

```bash
branchdiff showcase --qa ABC-123
```

Paste the video and the generated note into the pull request. branchdiff never posts them for you.

## Step 5: open the pull request, and review the next ones automatically

The board's last stage pushes the branch and opens the pull request. branchdiff does the push, not the AI worker. For the pull requests your team opens, `branchdiff auto` reviews each open one that has new commits, once or on a schedule. See [Automatic pull request review for a team](../../Guides/branchdiff/branchdiff%20workflow%20guide%20-%20Auto%20PR%20review.md).

## Check progress from your phone

`branchdiff remote on` shares every page with your own devices over Tailscale. Open the board, answer a question a worker asked, or read the Stats page from your phone. Only devices on your own tailnet can reach it.

## What it costs and where your data goes

It is free to start; the [pricing page](https://encryptioner.github.io/branchdiff-releases/pricing.html) has the current plans. Your code stays on your computer. The account service receives run counts, durations and token totals so limits can work, nothing from your repository.

## Try it

**Do one thing next:** install it with `npm install -g @encryptioner/branchdiff`, run `branchdiff` in a git repository, then watch the short videos at [the videos page](https://encryptioner.github.io/branchdiff-releases/videos.html).

Watch a whole working day in seven and a half minutes: [one person, three AI teams](https://www.youtube.com/watch?v=ROqkR8IsvM4). All videos are on the [branchdiff YouTube channel](https://www.youtube.com/@branchdiff).

---

**Want the reference version?** The [All ten workflow guides](../../Guides/branchdiff/branchdiff%20workflow%20guides%20-%20start%20here.md) covers the whole path in plain words, one short guide per step, with screenshots from a demo project.

## Let's Connect

I am always excited to hear what you are building. If this helped, or if you have questions about your own review and testing workflow:

- **Website**: [encryptioner.github.io](https://encryptioner.github.io)
- **LinkedIn**: [Mir Mursalin Ankur](https://www.linkedin.com/in/mir-mursalin-ankur)
- **GitHub**: [@Encryptioner](https://github.com/Encryptioner)
- **X (Twitter)**: [@AnkurMursalin](https://twitter.com/AnkurMursalin)
- **Technical Writing**: [Nerddevs](https://nerddevs.com/author/ankur/)

*branchdiff install guide, videos, pricing and changelog: [encryptioner.github.io/branchdiff-releases](https://encryptioner.github.io/branchdiff-releases/)*

> **Stay in touch.** Get new posts in your inbox: [subscribe to my newsletter on Substack](https://ankurmursalin.substack.com/).
>
> **Support my work.** If this helped, you can [support me on SupportKori](https://www.supportkori.com/mirmursalinankur). Thank you.
