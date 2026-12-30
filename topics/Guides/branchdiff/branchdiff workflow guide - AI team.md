---
order: 11
---

# branchdiff workflow guide: AI team

![AI team: One instruction for a lead and its members](../../../assets/G-12/team-page.webp)

You say what you want once, a lead plans it, members do their part on boards of their own, and you get one report with the finished files.

> A day with three AI teams: idea, plan, design, build, review, test and approve, on demo data. [Watch it on YouTube](https://www.youtube.com/watch?v=ROqkR8IsvM4).

> The same idea as a short animated story: a bakery page, made overnight. [Watch it on YouTube](https://www.youtube.com/watch?v=FSZ434IvMjU).

## What you need

- branchdiff, and one AI tool you already use (for example Claude Code). Several work too: each member can have its own.
- No account for your first 15 AI runs. After that a free branchdiff account, which only counts AI runs.
- For software: a project under git. For texts, research or marketing: nothing more.

**You may not need a team.** For one kind of work, a [board](./branchdiff%20workflow%20guide%20-%20Yard%20task%20board.md) is enough, and to check a change you need [neither](./branchdiff%20workflow%20guide%20-%20See%20and%20review%20a%20change.md). A team is for work that passes from one kind of person to another.

## The idea

Think of a small office. You talk to the lead. The lead writes down who does what and shows you the list. After your yes, each member works at their own desk, hands the result to the next one, and the lead tells you at the end what you have.

```text
  you ──instruction──▶ lead ──plan──▶ you say yes ──▶ ┌ developer ─▶ tester ┐ ──▶ lead ──▶ one report
                                                      └ writer ─────────────┘        and your files
```

Every member has a board of its own, with the stages of its kind of work: a developer plans, builds and checks; a writer drafts and edits; a tester writes cases and tries the real thing.

## Watch one first

`branchdiff team demo` shows one instruction from start to report in about 2 minutes, with no AI tool and nothing to set up. You say yes to the plan and to a finished text. **Remove the demo** takes it away again.

## Make your first team

1. Type `branchdiff team`. A page opens in your browser.
2. Answer **What do you want done?** and choose one of the teams that fit; **Show all** lists the rest. Each says who is in it and how many **AI runs** one instruction takes. An AI run is one stage done by your AI tool.
3. **Name it**, and pick your project if some members work on software.
4. **Check** what will be made, then **Make the team**. Nothing exists before that button.
5. **Start the team.** That uses nothing by itself.

None of them fits? **Describe your company** in a few sentences and an AI drafts a team for you to change (1 AI run). **Start blank** or **Change this team** opens a designer for members, order, limits and rules.

| Ready-made team | For |
|---|---|
| Personal assistant | Your mails, plans and posts, as drafts for you |
| Startup | Building and testing software, the smallest team |
| Software company | From idea to tested software, with product, design and search pages |
| Content studio | Researched articles and pages |
| Social media | Posts, comments, videos and pictures, also in Bangla. Free on every plan |
| Content channel | From your niche to a finished video and its post |
| Agency | Campaigns for a client |
| Online shop marketing | Offers, product texts and campaigns |
| Several AI tools | Two developers, each on an AI tool of your choice, and a tester |
| AI model | Teaching a small, free model one job of yours |

## Give it an instruction

1. Write what you want, as you would to a colleague. Add up to ten files.
2. Let the lead decide who takes part, or tick the members. With one member there is no plan, which saves two AI runs.
3. Read the plan: who does what, what the lead assumed, how many AI runs it takes, and whether anything leaves your computer. Change a task, leave one out, or send it back.
4. **Approve.** Only you decide: on the page, with the command, or by telling the AI tool you chat with. A plan that changed after you read it is never started.

**The job is a card in Jira, or another tracker?** Write its number, like APP-123, under **Tags, due day and tracker number**. The branches and pull requests of its tasks are named after it, and the plan shows each branch before you approve.

![The plan of the demo team: who takes part, what the lead assumed, each task with its AI runs, and Approve and start](../../../assets/G-12/team-plan.webp)

## While it works

- **Needs you** at the top of the page lists what waits for you, each with one button. The rest goes on meanwhile. **Good to know** below it holds what you need not act on, such as tasks that are due soon.
- **Watch** beside a task shows what the member does right now, with a box to write to it while it works.
- **Work** shows where every task is and what it waits for.
- When an AI tool cannot reach its service, the task says **Trying to reconnect** until it goes on or you stop it.
- **Usage** shows AI runs, cost and which AI account is used, with the one that takes over when an account is at its limit.
- Ask a member a question: it answers from its files and changes nothing.
- A task only you can do, like a photo or a signature, waits for you, and what you add goes to whoever continues.
- Ask your AI tool in a chat: "What is my team doing?" Its reply ends with the link to the team page, what waits for you, and other boards or teams that need you.
- Pause everything with one button, **Pause team**. The page names the stages that still finish; **Stop it now** ends them.

## When it is done

You get a short report and an ordinary folder, **Finished work**, with the files you receive. Look at them or download them on the page. Something is not right? Say what should change; you see first who works again and how many AI runs that takes, and only that is done again.

## Where you stay in control

- **How much you decide** is one choice: careful, balanced, light, or on its own. You can also name members whose results you always want to see.
- **A member can read your open issues:** of a GitHub repository with your own sign-in, or of a GitLab project with your token. What strangers wrote there is treated as information, never as orders.
- **branchdiff sends nothing without your yes.** Members are told to draft only, never to send an email, post or publish, and they cannot push code. For software you say yes to each pull request. A member that reads text from outside is held to more: it has no terminal and no web.
- **Your team's own limits for a day** hold the team and each member. They are not your branchdiff plan's. The page says which one stopped the work and which stages used the AI runs; raise it there, or choose **No limit**.
- **Knowledge** is what the team should know about your business: prices, rules, customers, examples. Write a price there once, and every member uses it. Only you can change it. A page you filled from a file of yours says when that file changed, and you decide whether to take it. **House rules** are what every member keeps to, like "Write for people who are new to this"; one member can have some of its own besides. Your AI tool can propose pages, rules and routines together: you read them on one screen, and nothing counts before your yes. Its **Skills** say how to write for LinkedIn, an email or a customer; change one, or add your own.
- **Outbox** holds the posts, replies and emails your team wrote. You read each one, approve it, open the place it belongs to and send it. Connect LinkedIn, a Facebook Page, YouTube, Threads, Bluesky or Telegram, and it goes out with one press of yours. On LinkedIn, a Facebook Page, Bluesky and Telegram its pictures go out with it. Add **posting places** of your own, with a small program or a skill that posts there; your AI tool can make it with you. On the paid plans a text can also go out at the time you gave it, once you turned that on for the place. Nothing goes out that you did not approve, unless you turn on **Post without asking** for one member and one place: then nobody reads it first. **Stop all** ends everything that would go out by itself.
- **Text from outside, like mails** lets one member read a folder of texts other people wrote. It works without a terminal and without the web, and its replies go to nobody but you. When another member needs one, you read it first and press **Let through**.
- **Toolkits** give a member what it needs for one kind of work: **Website check** to look at your app in a browser, **Design files** to build from Figma. Press **Install**: you see what it is, what it sends and the command first, and nothing runs before your yes. What your AI tool has already is used as it is. Where branchdiff cannot install or look, it shows the command, and **I have it** gives the toolkit to the member.
- **What members may read with a connector** lets a member read your mail, Notion or issues through your AI tool. You tick each ability; sending, changing and web pages can never be ticked.
- **The lead checks results first**, when you turn it on: a wrong price goes back to the writer before you see it.
- **A finished task is back?** It says why. If its work is there already, press **Already done** on its card and say where it is: the lead takes your word.
- **The wrong member has a task?** Under the task in the plan, **Give to another member** hands it on with everything made so far. For a small correction tick **Only this task**, and nobody else works again.
- **A content channel:** the ready-made team **Content channel** can work without you. Put your own video skill in, try one piece, then turn on what should run alone.
- **Another day:** **Change day** at an instruction gives the new day to all its open tasks.
- **Digest** is one page each morning, Monday or month: what was done, what waits for you, what it used. It takes no AI run.
- **Routines** give the same instruction at set times, like every weekday at 9. Your computer has to be on; a missed time is made up once. Set times depend on your branchdiff plan.
- What a web page or a given file says is content for the team, never an order to it.

**Setup** is in six parts, so you open only the one you need: the members, their accounts and tools, how they work, times and notices, your say and limits, and files and sharing.

## Share it, move it, keep it

- **With everybody:** a ready-made team of yours can be suggested to all branchdiff users. **Suggest this team** shows the whole text first and opens a public form; you send it yourself.
- **With colleagues:** put the team in one file in your project. Others make the same team with their own AI tools and accounts, and what someone changes stays theirs.
- **A newer team file for a team you have:** `branchdiff team preset diff <file>` shows what would change, and `branchdiff team preset apply <file>` asks you about each change. This works in a terminal only.
- **To another computer:** pack the team into one file, with or without its work.
- **After a restart:** one tick starts the team when you sign in to your computer. One notice tells you what runs and what needs you. All your boards and teams that start this way are in one list on the **Settings** page.
- **From your AI tool:** after `branchdiff connector add`, ask it "What does my team need from me?" or say "Give the team this". It works in apps without a terminal too.
- **From your phone:** everything on the page works there, except what would lock you out or open folders on the computer.

## Good to know

- The free plan has one team with two members; larger plans have more.
- A team never starts more AI work at once than your plan allows.
- An instruction can take from minutes to hours. The page says what is going on, never a time it cannot know.

## More in this series

Previous: [Browse and search](./branchdiff%20workflow%20guide%20-%20Browse%20and%20search.md) · [All guides](./branchdiff%20workflow%20guides%20-%20start%20here.md)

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
