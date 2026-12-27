---
order: 6
---

# branchdiff workflow guide: Auto PR review

![Auto PR review: Review every open pull request on a schedule](../../../assets/G-7/review-pr-sync.webp)

Branchdiff checks your open pull requests, finds the ones with new work, and has an AI review them, on a schedule if you like, keeping the comments private until you decide to share them.

> Video guide: automatic review. [Watch it on YouTube](https://www.youtube.com/watch?v=7wsPZZ1kuik).

## What you need

- Projects on GitHub, Bitbucket or GitLab, and a sign-in or access token there.
- An AI tool you already use, like Claude Code, Codex or Antigravity. Your first 15 AI runs need no account; after that a free one, which only counts AI runs.
- For a schedule: a Mac or Linux that is on at that time.

## The idea

Pull requests pile up. Auto is a reviewer that looks at the queue for you, so when you sit down the first pass is already done.

```text
  open pull requests ──► any new commits? ──► AI review ──► comments stay on your machine
                                                  │                    │
                                                  └─ fix them locally  └─ pushed only if you ask
```

## What happens, step by step

1. It lists your open pull requests (GitHub, Bitbucket and GitLab), across one repository or many.
2. It works out which ones have new commits since the last review.
3. It shows you the list and you pick which to review. (Unattended runs skip the question.)
4. An AI reviews each one and writes comments and a verdict.
5. Optionally it fixes the comments in a separate copy of the project.
6. Optionally it posts the comments, and approves or asks for changes, on the pull request.
7. You get a desktop notice with a link.

Each repository can use its own AI level (high, medium or low) and the run says which model each pull request used.

## Staying in control

![You read the AI comments before anything is shared](../../../assets/G-7/ai-comments.webp)
- Nothing leaves your machine unless you ask for it to be pushed.
- Skip your own pull requests, or ones that are too big or too small for a useful AI review.
- It never reviews the same version twice.
- Only one copy runs per repository, so two never fight over the same pull requests.
- It can run on a timer or keep watching every few minutes.

## Where it fits

```text
  Auto ──► finds PRs ──► [AI review and fix workflow] ──► you read comments ──► merge
```

It is the same review you could start by hand, just started for you.

## More in this series

Previous: [Showcase video](./branchdiff%20workflow%20guide%20-%20Showcase%20video.md) · [All guides](./branchdiff%20workflow%20guides%20-%20start%20here.md) · Next: [Account and plans](./branchdiff%20workflow%20guide%20-%20Account%20and%20plans.md)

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
