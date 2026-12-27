---
order: 5
---

# branchdiff workflow guide: Showcase video

![Showcase video: Screenshots and clips become a narrated video](../../../assets/G-6/qa-video.webp)

Drop in screenshots and short clips, and get one captioned, optionally narrated video for a demo, a client update or a pull request.

## What you need

- Screenshots, short clips, or a finished test round.
- Two free programs, ffmpeg and a browser: `branchdiff doctor --for showcase` says what is missing. No account for a plain video.
- An AI tool and a free account only when you let AI write the narration.

## The idea

> branchdiff in four minutes, a video made with Showcase from screenshots and clips of this very product. [Watch it on YouTube](https://www.youtube.com/watch?v=8GENSWWrx1Y).

> Video guide: videos of your work. [Watch it on YouTube](https://www.youtube.com/watch?v=ohDIh9qjgaA).
People approve what they can see. Showcase turns the pictures you already have into a clear, short story: a title, each step with a caption, what changed, and a closing card.

```text
  screenshots, clips, a QA round ──► storyboard ──► video (MP4) + a note for the PR
```

A **storyboard** is just the order, captions and timing of the scenes.

## How little you have to do

| You want | You do |
|---|---|
| A quick video | Name the picture files well: `03-pay-with-card.png` becomes the caption "Pay with card" |
| Your own sentences | Put a small text file beside a picture with the caption and what to say |
| Full control | Edit the storyboard file, then render it |
| The AI to write it | Ask the AI to look at the pictures and write captions and narration, then you read it before sharing |

The file name is the instruction: its number sets the order, the words become the caption, and a word like "mobile" puts it in a phone frame.

## What the video can contain

- Screens in a browser frame or a phone frame
- Before and after, side by side or one after the other
- Two windows at one moment (for example an admin and a student)
- Test results from a QA round: what passed, what is open, what was not tested
- Problems, if you choose the full length rather than the short demo length

## QA videos

A video made from a QA round pauses on each step with a caption, says what each case should show before its clip, and cuts the stretches where nothing moved.

## Voice

Add a voice and the captions are read aloud by a program on your own computer. Options range from a built-in system voice (nothing to install on macOS or Windows; Linux needs eSpeak NG) to a natural free voice you set up once. No audio leaves your machine, and every voice comes out as loud as other videos on the web. Voices you already downloaded can stay where they are: tell branchdiff the folder, or let it look for them when you ask. Check a voice's licence before using a video publicly.

## Good to know

- A plain render needs no AI and no account.
- The free plan makes a smaller video with an end card; paid plans add full size, portrait (phone-shaped) video, no end card and your own branding.
- A short note for the pull request is written beside the video. branchdiff never posts it for you.
- If the AI wants more pictures, it lists them for you with ready file names.

## More in this series

Previous: [QA](./branchdiff%20workflow%20guide%20-%20QA.md) · [All guides](./branchdiff%20workflow%20guides%20-%20start%20here.md) · Next: [Auto PR review](./branchdiff%20workflow%20guide%20-%20Auto%20PR%20review.md)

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
