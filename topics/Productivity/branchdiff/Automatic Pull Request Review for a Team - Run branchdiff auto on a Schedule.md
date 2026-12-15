# Automatic Pull Request Review for a Team

![Auto flow: check open pull requests, review those with new commits, post comments and verdict](../../../assets/B-33/cover.png)

A team opens pull requests faster than anyone can read them. Reviews wait, then pile up. `branchdiff auto` looks at every open pull request on GitHub or Bitbucket, reviews the ones with new commits since the last pass, and posts the comments and a verdict, once or on a schedule. It runs on your own machine with your own AI tool.

## Run it once

Ask your AI tool: *"Review the open pull requests in this repository with branchdiff auto."* Or in a terminal:

```bash
branchdiff auto
```

Point it at a folder to cover several repositories. It skips pull requests it already reviewed, and size limits let you skip ones that are too small or too big to be worth a pass.

## Run it on a schedule

Use branchdiff's cron support (cron on Linux, launchd on macOS) so reviews happen while you sleep. A severity gate decides the verdict, so an approval is never left to the model's mood.

## What the team gets

Each author gets line comments before a human opens the pull request. Humans spend their attention on design, not on the missing null check. Nothing is sent to branchdiff: your code goes to the AI tool you chose, and the bill is yours.

## Try it

**Do one thing next:** install it with `npm install -g @encryptioner/branchdiff`, run `branchdiff` in a git repository, then watch the short videos at [the videos page](https://encryptioner.github.io/branchdiff-releases/videos.html).

Watch it: [automatic review](https://www.youtube.com/watch?v=7wsPZZ1kuik)

This is one part of a longer story: [from a task to a merged pull request](./Review%20AI-Written%20Code%20and%20Ship%20It%20-%20From%20a%20Task%20to%20a%20Merged%20Pull%20Request%20With%20branchdiff.md). The [videos page](https://encryptioner.github.io/branchdiff-releases/videos.html) has every part.

---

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
