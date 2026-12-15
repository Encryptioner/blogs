# Test a Pull Request in a Real Browser and Get the Run on Video

![QA flow: plan cases, run in a real browser, confirm findings, fix, replay](../../../assets/B-31/cover.png)

Green unit tests do not mean the checkout page works. To test a pull request you need someone to click through the running app, write down what broke and prove it. branchdiff QA does the clicking with your AI tool, records every case, and leaves you the final say on what counts as a bug.

## Write the cases, run them

Test cases come from the ticket and the diff. Ask your AI tool: *"Plan QA for ticket ABC-123, run it, and show me the findings."* Or in a terminal:

```bash
branchdiff qa plan ABC-123 --tool claude
branchdiff qa run ABC-123 --tool claude
branchdiff qa
```

Web cases run in a real Chromium browser. Command-line and API cases are recorded as a transcript. The app must be running; if it is down, cases are marked blocked and no AI tokens are spent. Use a dedicated test account, never a real one.

![The QA page with one failing case, its recording and the finding to confirm or dismiss](../../../assets/B-31/qa.png)

## You decide what is a bug

Each failed case becomes a suspected finding on the QA page. You confirm or dismiss it. An agent may confirm lower severities if you allow it, but a must-fix finding always waits for a person. Confirmed findings go to your AI tool with `branchdiff qa resolve`, which fixes and commits.

## Replay costs nothing

After the fix, run the round again. Cases that did not change replay from their saved scripts at 0 AI tokens, so only a failure moves things forward.

## Get it on video

```bash
branchdiff showcase --qa ABC-123
```

This builds one captioned video from the recordings and the round, plus a note you can paste on the pull request. A plain render needs no AI and no account; it needs `ffmpeg` and a browser (`branchdiff doctor` checks both). branchdiff never posts the note or video for you.

## Try it

**Do one thing next:** install it with `npm install -g @encryptioner/branchdiff`, run `branchdiff` in a git repository, then watch the short videos at [the videos page](https://encryptioner.github.io/branchdiff-releases/videos.html).

Watch it: [test the running app](https://www.youtube.com/watch?v=Yv7PW5ukoP8)

This is one part of a longer story: [from a task to a merged pull request](./Review%20AI-Written%20Code%20and%20Ship%20It%20-%20From%20a%20Task%20to%20a%20Merged%20Pull%20Request%20With%20branchdiff.md). The [videos page](https://encryptioner.github.io/branchdiff-releases/videos.html) has every part.

---

**Want the reference version?** The [QA guide](../../Guides/branchdiff/branchdiff%20workflow%20guide%20-%20QA.md) covers how a QA round, its findings and its video fit together, with screenshots from a demo project.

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
