---
order: 1
---

# branchdiff workflow guide: Yard task board

![Yard task board: Queue tickets and let AI workers do them stage by stage](../../../assets/G-2/yard-board.webp)

You write down what you want, an AI works through it step by step in its own safe copy of the project, and you only step in when it asks or when you chose to approve.

## The idea

> Video guide: the ticket board. [Watch it on YouTube](https://www.youtube.com/watch?v=pnrKOWU1v3k).
Think of a workshop with a task board on the wall. You pin a card ("add a refund button"). A worker picks it up, writes down what to build, makes a plan, builds it, checks it, and moves the card along the board. Several cards can be worked on at once, each on its own bench, so nothing gets mixed up.

```text
   Backlog     Spec      Plan      Build      Test      Review     Done
  ┌───────┐  ┌──────┐  ┌──────┐  ┌───────┐  ┌──────┐  ┌───────┐  ┌──────┐
  │ card  │─►│ card │─►│      │─►│       │─►│      │─►│       │─►│ card │
  │ card  │  └──────┘  └──────┘  └───────┘  └──────┘  └───────┘  └──────┘
  └───────┘      AI works on one card per bench, left to right
```

Each column is one or more **stages**. A card in a column is being worked on by an AI tool you already use (for example Claude Code).

## What each stage does

| Stage | In plain words |
|---|---|
| Spec | Write down exactly what should be built, answer the open questions, then check it hard |
| Plan | Break it into steps and small pieces of work, then check the plan |
| Grill | One last hard look at the plan before any work starts |
| Test plan | Decide how to check it works, before it is built |
| Build | Make the change in small steps, checking each one |
| Verify | Run the automatic checks the project already has |
| Test cases | Write the checks a person would do by hand |
| Audit | Compare what was built to what was asked (looks only, changes nothing) |
| Fix | Repair what the audit found |
| Review | An AI reviews the change, then fixes its own comments |
| QA | Try the real running app and record what happens, with a video you can follow: each step is captioned and paused on, and stretches where nothing moved are cut |
| Showcase | Turn the card's pictures and the QA round into a short captioned video, with optional AI-written narration, subtitles or a voice |
| Deploy | Prepare a release checklist (looks only) |
| PR | Open the pull request so the team can merge it (or push the branch and give you the link, on hosts it cannot open requests on) |

The stages come with instructions built in, so they work with no setup. On the free plan the built-in steps are basic: one careful pass per stage. Paid plans get the thoughtful steps, where a critic reviews the spec and the plan before any work starts and each stage checks its own work more closely. The same goes for product, design, research and writing boards: paid plans get expert-level steps there, such as a product requirements template with exact rules and testable acceptance criteria. The stage editor says which set your board runs. Each run reads a few thousand words of instructions first; a short instruction of your own on a stage makes it lighter.

**How strong the AI is for each stage.** Each stage runs on a tier: high for the hardest thinking (spec, plan and the check of the plan), medium for everything else, low for quick steps. You can change the tier for the whole board in **Setup** (one project from the command line), or for one stage of one card in its settings, and fine-tune effort and speed where your AI tool offers them. Helpers a stage calls on run on medium at most, and never above the stage itself. What each tier means for your tool is set once for the whole computer, and anything you leave alone follows branchdiff's newer defaults.

**Using your own skills.** If you already have AI skills for some of these steps, attach them to a stage: in **Stages and skills**, open a stage and choose **Choose from installed skills**. The list shows the skills on your computer for every AI tool the board knows, each with a one-line description, and warns you when the AI tool your board uses would not pick one up. Your skills replace the built-in instructions, but the board still asks each stage for the same files (for example the written spec), so the card keeps moving. Your skills keep their own way of saving work: if your planning skill writes one overview plus a file per piece of work, the board's plan file just becomes a short list pointing at them, and each piece is built from its own file. The same goes for a spec kept as several versioned files.

You do not need all of them. Pick a **size** for the card and it gets the right set:

| Size | Stages it goes through |
|---|---|
| Full | Everything except deploy |
| Feature | Spec, plan, build, verify, review |
| Minor | Plan, build, verify, review |
| Bug | Spec, build, verify, review |
| Hotfix or task | Build, verify |

## When QA cannot test something

A case QA could not test says nothing about your change, so the board looks at why and does the sensible thing. If an AI account ran out part way, the card moves to your next account and carries on. If a test script broke, QA tries that case again by itself. If the app simply has no test data (no students, no exam), the card stops and tells you the one step: add a `setup:` line for the test data, or test on a copy of the database, then press **Retry**. Running QA by hand, outside the board, works exactly as before.

## Where you stay in control

- **Approvals.** By default cards run without stopping. You can make the board stop after the spec and plan ("gated"), or after every stage ("step"), for the whole board or one card.
- **Questions.** When the worker is unsure it asks on the card instead of guessing. Cards that need you are highlighted ("Needs you").

![The Needs you filter collects every card that waits on a person](../../../assets/G-2/yard-needs-you.webp)
- **Notes and chat.** You can leave a note on a card or chat with the worker at any time. The chat also shows what the worker says as it works. To steer a worker in the middle of a stage, turn on `branchdiff yard config --live-chat` (Claude Code); otherwise your message waits for its next run. **Compact now** in the chat restarts a running worker with a fresh memory instead of waiting for it to fill: Claude Code writes down where it is first, other tools carry on from the files they saved. Review, testing and video steps run a fixed program, not a worker, so they have no Compact now.
- **Looping.** If an audit or a test finds problems, the card goes back to the fix stage and then is checked again, a limited number of times, then moves on and tells you what is still open.
- **Nothing is pushed on its own.** Workers cannot push to the shared repository. Only the final PR stage can, and branchdiff does that, not the AI. The one exception is yours to switch on: a project set to push saves its branch to the shared repository after every stage.
- **Money and limits.** The board respects your AI tool's usage limits, can switch to a backup account when one runs out, and has optional cost caps per card and per stage. Setup is in tabs, with its own button in the header. To use another login of an AI tool (Claude Code, Codex, Gemini, opencode, Cursor, Copilot, pi), sign it in once in its own folder, then add it in Setup → AI accounts (tool, name, folder); the page lists the login folders it finds on your computer and shows the exact sign-in command. Antigravity and Grok are set from the terminal. An AI chat can do it for you. Setup → AI accounts says which AI tools are installed on this computer, gives the install command for the others, and says what each one cannot do on the board.

## Boards for other kinds of work

The board is not only for code. When you start one you pick a **role**, the kind of work it is for. It sets the stages, the columns and the words the board uses.

| Role | You hand over | You get back |
|---|---|---|
| Developer (the default) | a ticket | a reviewed, tested branch and a pull request |
| Product manager | an initiative | the work taken from discovery to launch and measurement |
| Researcher | a study | a report that cites every claim |
| Designer | a design task | mockups you can open safely in the card's files |
| Writer | a piece (article, post or doc) | brief, research, outline, draft and edit, then the posts that share it |

Boards other than Developer talk about folders and saved versions instead of repositories and commits, and show no code, changes or pull request parts. Each role stops for you at the points that matter for that work, for example a writer's outline or a researcher's report.

**Your own kind of board.** Shape a board the way your team works (add a stage, change the columns, attach skills), then save it as a role of your own in **Setup** and start new boards from it. You can send the saved file to a colleague; it holds stages, columns, sizes, words and skill names only, never a path on your computer, a command or an account, and it is checked before it is used.

## When the folder has no git

The board keeps each card's work as saved versions, using git, a free program that stores every saved change so an earlier one can come back. The board never sets git up on its own: in a folder without it, it explains and stops. If you want versions of that folder, **Setup** offers **Keep versions of this folder**. It first shows what would be saved (how many files, the biggest ones, what is left out), then sets it up on your yes. Files that look secret, and files over 50 MB, are never saved.

Every card then has **Saved versions**: what its workers saved, newest first, each with **Restore**. Restoring brings that version's files back as a new version on top, so nothing later is lost and you can go forward again. It is refused while the card is running or has changes not yet saved.

## Cards that depend on each other

![The Plan tab shows the order tickets will run in](../../../assets/G-2/yard-plan.webp)
A card can say "needs card A first". The board will wait, and when it starts it brings A's work in, so the two fit together. If A fails, the dependent card is held and you are told why in one line.

## One card, several projects

Some work touches more than one project at once: a website and the service behind it, say. One card can name all of them. Each project gets its own safe copy of the work, kept inside that project's folder (hidden from your normal changes), and the AI sees all of them together. Its tests run in each project that has some, and each finished pull request lists the others under "Related pull requests".

- A project of yours can say which of its folders a new card usually needs, and each folder can keep its own way of naming changes.
- You can add a folder to a card later, or take one off while nothing has been done in it yet. Work is never thrown away.
- **Card templates:** save the shape of a card you make often (which folders, how big, an outline for the description) and start a new card from it in one click. Anything you type still wins.
- **Moving to another computer:** save the board's setup (projects, folders, steps, templates, without the cards) to a file and start a board from it elsewhere. Folders are recognised by what they are, not where they sit; one it cannot find waits until you point to it.
- **One setup for the whole team:** one file, kept in a project the team shares, holds the board's setup: projects, folders, steps, templates, approvals, spending limits and the team's conventions for the AI. Each teammate's board follows it, and their own folders, AI tool and accounts stay theirs. Their copies of each project are found wherever they keep them. A setting a person changes stays theirs, and the board shows it next to the team's value with a button to take the team's. The team's spending limit is the most anyone can set. The board picks up changes to the file when it starts.
- **Looking around a project:** the board's ⋯ menu has the history, branches, code search, files and QA pages. With several projects it first asks which one, then opens that project's own page in a new tab.

## Where the work happens

- **A copy of its own.** By default each card works in its own copy of the project, so you and the workers never get in each other's way.
- **In your own folder.** A card can instead work right in your project's folder. The worker switches that folder to the card's branch while a stage runs, so do not edit there then. It starts only when your folder has no unsaved changes, and it never throws any of yours away. Only one card per project can do this at a time; the project's setup page shows which one holds the folder and lets you release it once it is not running.
- **Files the copy needs.** A fresh copy has only what git tracks, so no `.env` file and no installed packages. In **Setup**, each project lists what it found that git ignores and lets you pick files to copy and folders to link into every new copy, so the worker can run the app without installing everything again.
- **Where things are.** A card shows where its documents and its copies live, each one tap to copy.

## Pull requests

The last stage opens the pull request on GitHub and on Bitbucket; on GitLab or any other host it pushes the branch and gives you the link to open the request yourself. A missing tool or sign-in never stops the card: the branch is pushed and the stage says what to install. In **Setup**, for the whole board or one project, you can set the title pattern, a different branch to open the request into, "only push, my team opens requests", and, on GitHub, draft mode, reviewers and labels.

## Ways to use it

![Opening a card shows its documents, chat, live view and history](../../../assets/G-2/yard-ticket.webp) ![The same board on a phone](../../../assets/G-2/yard-board-phone.webp)
- **The board page:** a browser page with columns, cards, a plan view and a usage view. Works on a phone.
- **Opening a card:** what needs you comes first, then four tabs: **Watch** (the worker and chat), **Set up** (what was asked and how it runs), **Results** (files, reviews, history, cost) and **All**. **Files** lists the code the card changed, per project, with a filter and a preview of each change. A **Commits** chip beside **Code** (and a switch inside it) shows the card's **Commits** instead: each save the work made, newest first, across all its projects; open one to see the files it changed. You need no review for either. Every card and its window show how far it is: "stage 2 of 5", how much work is left (only when earlier runs give a basis) and when the worker last wrote. The tab you pick stays picked for every card. A dot or number on a tab shows where to look, and the part that matters now is marked in blue. The button the card waits for, such as **Approve**, comes first; the rest sit in the **⋮** menu.
- **Talking to your AI tool:** after a one-time setup, say "put these three tasks on the board" or "what needs me on the board?".
- **Putting cards in order:** the card that stands first in a column starts first. Move a card up or down with its arrow buttons (always shown on a phone or tablet), drag it with a mouse, or use First and Last in its window. Your AI tool can do the same.
- **A spending limit for the day:** set a daily cap in Setup and the board stops starting new work once the day's workers have cost that much; it tells you, and carries on after midnight.
- **Stopping the board:** `branchdiff yard down` stops the board page, not a worker already busy; it names the ones still working, so wait for them before you update branchdiff.
- **Dropping a file:** a markdown file put in the board's inbox folder becomes a card.
- **Checking your setup:** the board's **Setup** lists the free programs it relies on (git, the pull request tool, your AI tool, a video program) and, for any that is missing, the install line for your system.
- **Just looking:** a demo shows three dummy cards moving across the board with no AI at all.

## What you get at the end

A branch (and a pull request if the PR stage ran) for each card, plus the notes, test cases and findings the stages wrote along the way. Specs, plans, test cases and bug reports are worth keeping in your project; screen recordings and run output are not (the Guideline lists what to tell git to ignore). From there you can look at the change, test it and make a video of it: see the other workflows.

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
