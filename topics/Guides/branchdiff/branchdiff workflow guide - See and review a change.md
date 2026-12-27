---
order: 2
---

# branchdiff workflow guide: See and review a change

![See and review a change: Any change in a browser, with comments that last](../../../assets/G-3/review-split.webp)

Open any change in your browser, read it side by side, and write comments on the exact lines, comments that stay put even when the code keeps changing.

## What you need

- A project under git. No account and no AI tool.
- For a pull request on GitHub: the free GitHub program, signed in once.
- For a pull request on Bitbucket: your Bitbucket credentials.
- For a pull request on GitLab: your GitLab access token, and the host's name if your company runs its own GitLab.

## The idea

A change is hard to judge from a list of file names. branchdiff shows what was added and removed, line by line, and lets you attach a note to any line, the way you would write in the margin of a printed document.

```text
   your project
       │   "what changed between these two versions?"
       ▼
   ┌───────────────────────────────────────────────┐
   │ Left: before        │ Right: after            │
   │  total = a + b      │  total = a + b + tax    │ ◄── click +
   │                     │   ┌──────────────────┐  │     write a comment
   │                     │   │ [must-fix] tax   │  │
   │                     │   │ should be rounded│  │
   │                     │   └──────────────────┘  │
   └───────────────────────────────────────────────┘
```

## What you can look at

> Video guide: view and explore a change. [Watch it on YouTube](https://www.youtube.com/watch?v=gUBYBF0OXvY).
- Your unfinished work
- A single commit
- One branch compared with another
- A tag
- A pull request from GitHub, Bitbucket or GitLab

## Making it readable

 ![The file tree and unified view](../../../assets/G-3/review-unified.webp)
- **Side by side or one column**, or the whole file with changes marked.
- **Three ways to compare.** The normal way follows history. "File mode" compares the actual content, so two branches that end up with identical files show no difference. "Delta" shows what is only in one view and what is shared.
- Light and dark themes, search, a file browser, and guided "code tours" that walk a reader through a change.

## Comments that last

Comments carry a label so people can scan them:

| Label | Means |
|---|---|
| must-fix | A bug or risk; fix before merging |
| suggestion | An improvement, not required |
| nit | A small style point |
| question | Something unclear |

Each comment thread is **open**, **resolved** (fixed) or **dismissed** (a deliberate "no"). Comparing two named branches keeps your comments even as new commits arrive, like a pull-request discussion. Looking at unfinished work or one commit does not: new commits start fresh.

## Sharing with the team

![Pull and push comments with a pull request](../../../assets/G-3/review-pr-sync.webp)
If the comparison matches a pull request on GitHub, Bitbucket or GitLab, branchdiff can pull the team's comments in, and push yours out. It remembers which are which, so the same comment is never posted twice, one that somebody deleted there does not come back, and a comment written by a teammate stays theirs. On GitHub, a merged or closed pull request still shows, and you can fetch its comments from it.

```text
  your notes  ◄──────── pull ────────  pull request (GitHub / Bitbucket / GitLab)
              ───────── push ───────►
```

## Where you can use it

![The file list becomes a drawer on a phone](../../../assets/G-3/review-phone.webp)
On a computer's browser, inside VS Code, from a terminal picker, or on your phone (the page rearranges itself for small screens).

## More in this series

Previous: [Yard task board](./branchdiff%20workflow%20guide%20-%20Yard%20task%20board.md) · [All guides](./branchdiff%20workflow%20guides%20-%20start%20here.md) · Next: [AI review and fix](./branchdiff%20workflow%20guide%20-%20AI%20review%20and%20fix.md)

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
