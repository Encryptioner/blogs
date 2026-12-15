# Review AI-Written Code Before You Push

![Self-review flow: diff, AI review, AI resolve, push](../../../assets/B-32/cover.png)

The first reviewer of AI-written code should be you, before anyone else sees it. The AI tool wrote twelve files, you skimmed, and the empty-cart bug is still in there. branchdiff shows the change on your own computer, lets your AI tool review it, and lets it fix what it found, all before you push.

## See the whole change

Run `branchdiff` in the repository. The working tree opens in the browser as a diff you can switch between split, unified and full-file view. Comments pin to exact lines and carry a tag: must-fix, suggestion, nit or question.

![A side-by-side diff with a verdict that lists one must-fix comment](../../../assets/B-32/diff.png)

## Let your AI tool review it, then fix it

Ask: *"Review my change with branchdiff, then resolve the comments."* Or in a terminal:

```bash
branchdiff code review
branchdiff code resolve
```

The review also covers uncommitted work. Resolve verifies a fix before it claims one, and a second review run pays attention to what the first one already said.

## Then push

You read the comments, dismiss the ones you disagree with and write down why. That reasoning is most of your pull request description. If your team uses GitHub or Bitbucket, branchdiff can push the comments and pull the remote ones back, so nothing is retyped.

## Try it

**Do one thing next:** install it with `npm install -g @encryptioner/branchdiff`, run `branchdiff` in a git repository, then watch the short videos at [the videos page](https://encryptioner.github.io/branchdiff-releases/videos.html).

Watch it: [review and fix](https://www.youtube.com/watch?v=WBAtOwA5Kec)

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
