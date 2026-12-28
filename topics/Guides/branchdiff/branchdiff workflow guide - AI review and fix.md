---
order: 3
---

# branchdiff workflow guide: AI review and fix

![AI review and fix: An AI reviews, then fixes, and you read everything](../../../assets/G-4/ai-comments.webp)

An AI reads the change and leaves comments on the lines it worries about; you read them; then the AI can fix them in your project, and you check the fixes before anything is saved.

## What you need

- A project under git with a change in it.
- An AI tool you already use, like Claude Code, Codex or Antigravity. Your first 15 AI runs need no account; after that a free one, which only counts AI runs.

## The idea

> Video guide: review and fix. [Watch it on YouTube](https://www.youtube.com/watch?v=WBAtOwA5Kec).
A second pair of eyes that never gets tired, working inside the same comment view you already use. The AI is your own tool, already on your computer, so there is nothing new to install and your code is not sent to branchdiff.

```text
   your change
       │
       ▼
   ┌─────────┐   comments on exact lines   ┌───────────┐
   │ AI      │ ───────────────────────────►│ You read  │
   │ review  │   + an overall verdict      │ and decide│
   └─────────┘                             └─────┬─────┘
                                                 │ "fix these"
   ┌─────────┐   changes in your project         ▼
   │ You     │◄──────────────────────────── ┌─────────┐
   │ check   │   each comment marked fixed  │ AI fix  │
   └─────────┘                              └─────────┘
```

## Step by step

![Run your AI tool on the change](../../../assets/G-4/ai-run.webp)
1. **Review.** The AI reads the whole change and posts comments, each with a label (must-fix, suggestion, nit, question) and a short reason. It can be told to focus on security, speed, error handling, types or logic.
2. **Verdict.** A clear recommendation (approve or request changes) comes from the comments, not from the AI's mood: any "must-fix", or any thread a person started, means changes are requested. Two reviewers cannot disagree about it.
3. **You read.**

  Comments appear in the browser view. You can reply, resolve or dismiss any of them.
4. **Fix.** The AI works through the open comments, changes the code, and marks each one resolved with a one-line summary, or explains why not.
5. **You check.** Nothing is saved to the shared history and nothing is posted to the pull request. You look at the changes yourself and keep what you like.

## Safe by design

 ![A fix pass marks resolved threads](../../../assets/G-4/ai-resolve.webp)
- Fixes can be made in a separate copy of the project so your own work is untouched.
- Posting to a pull request only happens when you ask.
- Your AI tool's own safety settings still apply, and branchdiff can write the permission file for you.

## Choosing how hard the AI thinks

Instead of naming a model you can pick a level: **high** for the hardest work, **medium** for most things, **low** for quick checks. Each level means a model (and, on tools that support it, how hard it thinks and a faster mode) for the AI tool you use. branchdiff fills them in, and one command shows the table and lets you change a level. Anything you set yourself wins over the default.

## Choosing how to run it

| You want | Use |
|---|---|
| One command in a terminal | review and resolve commands |
| To stay in your AI chat | The review and resolve skills inside Claude Code, opencode or any skill-reading agent |
| Review while you open the change | The inline option when starting branchdiff |
| Every open pull request, on a schedule | [Auto PR review](./branchdiff%20workflow%20guide%20-%20Auto%20PR%20review.md) |

Other ideas the same system supports: a security-only pass, a "what could break for users" pass, a check for missing tests, and a dependency review.

## More in this series

Previous: [See and review a change](./branchdiff%20workflow%20guide%20-%20See%20and%20review%20a%20change.md) · [All guides](./branchdiff%20workflow%20guides%20-%20start%20here.md) · Next: [QA](./branchdiff%20workflow%20guide%20-%20QA.md)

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
