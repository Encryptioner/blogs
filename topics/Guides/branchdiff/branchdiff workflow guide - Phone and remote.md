---
order: 9
---

# branchdiff workflow guide: Phone and remote

![Phone and remote: Your board and reviews in your pocket](../../../assets/G-10/phone-board.webp)

Turn sharing on once, scan a one-time link with your phone, and the board, every diff, QA and Stats are in your pocket, even starting a review.

## What you need

- branchdiff running on your computer, and the computer on.
- The free Tailscale app on both, signed in with the same account. It joins your own devices, and nobody else gets in.

## The idea

The work runs on your computer; your phone is a window onto it over a private network (Tailscale) that only your own devices can join. Nothing goes through a public website.

```text
   your computer (branchdiff runs here)
        │  private tailnet, your devices only
        ▼
   your phone ── one-time link ── signed in for 30 days
```

> Video guide: stats, phone and your data. [Watch it on YouTube](https://www.youtube.com/watch?v=IIbNg4v8df4).

## Set up in a minute

1. On the computer: turn sharing on. It checks Tailscale and tells you in one line if something is missing.
2. Ask for a one-time sign-in link (it also shows a QR code) and open it on the phone once, within 15 minutes. The board's Remote dialog counts the minutes down.
3. That is all. The phone stays signed in for 30 days.

| What | How long |
|---|---|
| Sign-in link | 15 minutes, works once. Ran out? Ask for a new one; signed-in phones stay signed in |
| A signed-in phone | 30 days, or until you sign every device out or turn sharing off |
| Too many wrong sign-ins (30 in 10 minutes) | Sign-in pauses for 10 minutes |

**Finding a page's phone address.** You never have to type one. While sharing is on and Tailscale is connected:

- Wherever branchdiff shows a page's address on the computer, a second line under it gives the same page for your other devices, marked "from your other devices".
- On the computer, each page's ⋯ menu has **Copy remote link**, for the page you are looking at.
- An AI tool that tells you a page's address also gives the remote one under it.

![Turning sharing on](../../../assets/G-10/phone-on.webp)

## What works on a phone

| Page | On a phone |
|---|---|
| Yard board | Lanes become tabs; a floating + adds a ticket; one More menu holds the rest |
| Ticket | The next action is pinned; other actions sit under a menu |
| Diff | One pinned line; a Files drawer; tap a line to comment |
| QA, Stats, guide | The same pages, rearranged for small screens |

Everything you can see on the computer you can see on the phone. **Switch** opens any other running page, Stats included.

You can do nearly everything there too: add, approve, answer, retry, push, change limits and settings. A few things stay on the computer, because they would cut you off or give whoever holds the phone its folders, programs or sign-ins: adding a folder, setting an account folder, the notify command, opening your editor, updating branchdiff, closing the session, making a schedule, exporting or deleting your work record, and some team settings. The phone says why beside the button and, where there is one, gives you the command to copy.

 ![A ticket on a phone](../../../assets/G-10/phone-ticket.webp) ![The diff menu can start a review](../../../assets/G-10/phone-review.webp)

## Alerts on the phone

The first time you open the board on the phone, a small message offers alerts: tap **Turn on**. (Later: **Remote access**, then **Turn alerts on**.) A test notification shows at once, so you know it works. The phone then shows a notification when a ticket needs you or is done, and tapping it opens the ticket. The tab title and the Home Screen icon show how many tickets need you.

- **iPhone or iPad:** tap Share, then Add to Home Screen, and open the board from that icon first. Only then does the phone offer alerts.
- **Install as an app:** **Remote access** has an **Install as an app** row on a phone. On Android it is an **Install app** button; on iPhone it shows the Share steps. A browser that cannot install the board shows no row.
- Alerts come while the board is open, even in the background. Once it is closed, nothing comes. To hear about the board with it closed, ask whoever set up the computer for a notify command that sends to a phone app.
- Nothing needs setting up on the computer, and each device turns its own alerts on or off.
- After a restart of the computer your phone finds the same address again, once the board runs. To have it start by itself: `branchdiff at-login on` in its folder.

## Starting work from the phone

A diff's menu offers **Run review** and **Run resolve**; the QA page offers **Run QA round**; a ticket has a run button per project. Each asks once before it starts an AI pass.

## Safety

- Only devices on your own tailnet can reach it.
- Anyone can be signed out: one command signs every device out and makes a new link.
- The sign-in link is shown only in your own terminal or on the board. Never paste it into a chat.

## When it will not turn on

Each problem is one line with the fix: Tailscale missing or signed out, Serve not enabled for your network, your user not allowed to share (Linux), or the port already in use.

![The link and QR code](../../../assets/G-10/phone-link.webp)

## More in this series

Previous: [Stats](./branchdiff%20workflow%20guide%20-%20Stats.md) · [All guides](./branchdiff%20workflow%20guides%20-%20start%20here.md) · Next: [Browse and search](./branchdiff%20workflow%20guide%20-%20Browse%20and%20search.md)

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
