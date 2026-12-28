# Hand a Ticket to an AI Board and Come Back to a Pull Request

![Flow of a ticket on the board: worker runs stages, asks you when needed, then opens a pull request](../../../assets/B-30/cover.png)

You describe a task to your AI tool, then sit and watch it work. That is the pain: the tool is fast, but you are tied to the chat. The branchdiff ticket board fixes it. Add a ticket, let your AI tool work it through its stages in its own git checkout, and come back when it needs you or when the pull request is open.

## Add a ticket and start the board

Ask your AI tool: *"Start the branchdiff board and add a ticket called Export cart to CSV."* Or in a terminal:

```bash
branchdiff yard
branchdiff yard add --title "Export cart to CSV" --desc "From the cart page"
branchdiff yard status
```

Not sure yet? `branchdiff yard demo` adds three demo tickets and needs no AI tool.

## What the worker does

A ticket moves through stages. On a new board it goes the whole way: spec, plan, build, checks, an audit against what you asked, review, a recorded test of the running app, a short video, and the pull request. When the test finds something, the ticket goes back to be fixed, reviewed and tested again. If a problem is still open after that, it stops and asks you instead of sending the code.

That takes about 13 AI runs for one ticket, and more when work is sent back. A small bug does not need all of it, so each ticket has a kind of work: `full`, `feature`, `minor`, `bug`, `hotfix`, `task`, or a set of stages you ticked yourself. Different kinds live on one board, and a label on each card says which one it is. To make another one your usual, press **Make it my usual** under **Stages and skills**, or run `branchdiff yard scale usual feature`.

Each ticket runs in its own git checkout, so your working folder is never touched, and several tickets can run at once, up to what your plan allows.

![A ticket panel where the worker asks whether a gift card can be combined with a discount code](../../../assets/B-30/ticket.png)

## Many repositories, many projects

One board can hold many repositories and many projects. A project is an optional group of tickets with its own prefix, base branch and approvals, and it picks which of the board's repositories it uses. A single ticket can change several repositories at once. The worker is one AI run on one ticket's stage; the AI account, tool and model it runs on is its worker profile, which you can set per board, project or ticket.

A single stage can have an account of its own too, so one AI builds and another reviews. If that account hits its limit, is signed out or is gone, the board goes on with your backup accounts, then with the ticket's usual one. You get a notice, and the ticket shows which account did each stage.

## What stops for you

A card's edge tells you its state: amber for an approval or a held ticket, rose for a question, red for blocked or failed, blue for running. `branchdiff yard status` lists what needs you with the command to run. The AI worker never pushes. By default only the pull request stage pushes, and branchdiff does it; a project can also turn on **Allow push** so branchdiff pushes the ticket's branch after each finished stage.

## Check it from your phone

`branchdiff remote on` shares the board with your own devices over Tailscale, so you can answer a question from the sofa.

## Try it

**Do one thing next:** install it with `npm install -g @encryptioner/branchdiff`, run `branchdiff` in a git repository, then watch the short videos at [the videos page](https://encryptioner.github.io/branchdiff-releases/videos.html).

Watch it: [the ticket board](https://www.youtube.com/watch?v=pnrKOWU1v3k)

Work that passes from one kind of person to another, like a developer, a tester and a writer, can go to a [team of boards](../../Guides/branchdiff/branchdiff%20workflow%20guide%20-%20AI%20team.md) with one instruction.

This is one part of a longer story: [from a task to a merged pull request](./Review%20AI-Written%20Code%20and%20Ship%20It%20-%20From%20a%20Task%20to%20a%20Merged%20Pull%20Request%20With%20branchdiff.md). The [videos page](https://encryptioner.github.io/branchdiff-releases/videos.html) has every part.

---

**Want the reference version?** The [Yard task board guide](../../Guides/branchdiff/branchdiff%20workflow%20guide%20-%20Yard%20task%20board.md) covers every stage and approval of the board, with screenshots from a demo project.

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
