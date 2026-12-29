<img src="icon.png" width="96" alt="">

# Foremate Dev: an AI software development team on your computer

[Magyar leírás](README.hu.md)

A team of AI agents that develops your software with you, on Windows, in TypeScript, C#, Python, Java or any other language. You say what you want in your own words; the lead splits the work and hands it to developers who work at the same time, each on their own git branch, and puts the finished parts together. The members are [Claude Code](https://claude.com/claude-code) sessions.

This is an independent program, not an official Anthropic product.

A wizard sets everything up, one question at a time. It works for a new project and for one you already have.

**[Download Foremate-dev.exe](https://github.com/KallosLaszlo/foremate-dev/releases/latest/download/Foremate-dev.exe)** · [all versions](https://github.com/KallosLaszlo/foremate-dev/releases)

![The start page: a new project, or a team for a project you already have](images/en/start.png)

**On this page:** [What you need](#what-you-need) · [First start](#first-start-step-by-step) · [Talking to the team](#talking-to-the-team) · [Every day](#every-day-the-page-of-your-project) · [The map of your code](#the-map-of-your-code) · [Going back](#something-broke-go-back) · [The team](#the-team) · [For advanced users](#for-advanced-users) · [Questions](#questions)

## What you need

- Windows 10 or 11
- your own **paid Claude plan** (Pro, Max or Ultra; the free one does not work). Several agents work at the same time, so your usage runs out faster than in a chat.
- free disk space: every developer works on a copy of the project
- the tools your project is made with (Node.js, .NET, Python and so on). If you start from nothing, the lead helps you choose and tells you where to get them.

Everything else (Git, Claude Code and a few small programs) is installed by the wizard.

## First start, step by step

### 1. Download and open the exe

Windows shows a blue "Windows protected your PC" window the first time. Click **More info**, then **Run anyway**. [Why does it do that?](#why-does-windows-warn-me)

### 2. Say what you want to do

- **I am starting a new project:** press *Let's begin* and type a name; the program makes a folder for it.
- **I already have a project and want a team for it:** press *Choose the folder* and choose the top folder of the project, the one with the git repo.

Later your projects stand here on top, and you start or open them with one click.

### 3. Say what it is made with

![The page where you choose the language and the framework](images/en/engine.png)

In an existing project the program finds this by itself, from files such as `package.json`, `*.csproj` or `pyproject.toml`, and you can correct it. If you do not know yet, choose "I do not know yet": the lead asks what you want to make and helps you decide.

### 4. Choose the model

![The page where you choose the model: each one says how much it uses compared to Sonnet](images/en/model.png)

The program asks which Claude plan you have, and then which model the team should work with. A smarter model uses up your limit faster:

| Model | Usage compared to Sonnet | Good for |
|---|---|---|
| **Sonnet** | 1× | Enough for most tasks |
| **Opus** | 2× | Hard bugs, big changes |
| **Fable** | 4× | The hardest tasks. With Pro you pay for it separately; with Max and Ultra it can use up to half of the weekly limit |

The numbers are the proportions of Anthropic's price list (December 2026); the program always reads the current list. The code searcher and the web searcher always stay on Haiku, which is enough for searching and uses much less.

**If you choose Sonnet, it is still worth putting the lead on Opus.** The lead works out what you want, splits it into tasks and checks the finished work. When the lead is wrong, the others work in the wrong direction too. It is a single tick on the page, and only the lead uses more.

### 5. Choose the size of the team

![The page where you choose the size of the team](images/en/size.png)

The program suggests a size that fits your plan. A small team can do the same as a big one, it just works on fewer things at once. You can change it at any time.

### 6. Say what else you need

![The page of the extras: beginner mode, short answers, Claude app, frontend, backend, security reviewer, documentation, code map](images/en/extras.png)

Tick **I am a beginner** if you are new to this: the lead then talks without technical words, asks one thing at a time, and tells you how to try what is finished.

- **Short, concise answers from the lead:** it says what matters and leaves out the long explanations.
- **A frontend and a backend developer of their own:** worth it when both sides have a lot of work.
- **Security reviewer:** looks through the risky changes, for example sign-in, permissions and input. Runs only when it is needed.
- **The map of the code:** the team finds its way around your project faster, and you can watch the code as a galaxy, see [below](#the-map-of-your-code).

**Claude app** is ticked from the start: you reach the lead from your phone too, see [below](#from-the-claude-app-too).

### 7. Install and start

![The last page before the start: what will be installed and what will happen](images/en/summary.png)

This page tells you exactly what will happen. The setup takes a few minutes. If you are not signed in to Claude yet, a window opens for it.

## Talking to the team

![What do I do now: where to write, and sentences to copy](images/en/now.png)

The team works in the window of a program called Herdr. **Write into the upper left part**, the lead is there. The other parts show the others at work; you do not have to write to them.

Write as you would to a person. Some first sentences:

- "Let us make a simple web task list: add a task, tick it off, search."
- "I have an idea but do not know how to start. Ask me, and suggest a simple first version."
- "Look through the project and tell me in short how it is built, what is finished and what is missing."

### Show it in a video

Some things are easier to show than to describe. Record them (Windows: **Win+Alt+R**), then press *Extras → Pictures from a video → Choose a video* on the page of your project, or write the path of the file to the lead: "Somewhere in this video the list goes blank: when does it begin, and why?"

The lead looks at a few sheets of small pictures from the whole video first, and goes closer only where something happens, down to every second. That way an hour of video costs few tokens. The pictures are made by Windows itself, nothing has to be installed; videos in HEVC, AV1 or VP9 need a video extension from the Microsoft Store. The program does not download from YouTube, because its terms do not allow that; your own videos can be downloaded in YouTube Studio.

### A second opinion

For a large new topic the lead can write a finished question for another AI (Gemini, ChatGPT or whatever you use). You paste it there and bring the answer back; the lead checks it and tells you what it takes over. It asks you once whether you want this.

### Things only you can judge

How something looks or feels in use, the team cannot tell. When such work is finished, it appears under **To try** in the menu of your project, with one sentence about what to do and what to watch for. Press *OK*, or *Not right...* and write what is wrong: the lead gets it. A number in the menu shows how many things wait for you.

![The list of things to try](images/en/try.png)

### You need the computer yourself

Builds and test suites take a lot of power. The members take turns with them, so that the computer can cope. If you want the whole computer for a while, press *I need the computer now* on the page of your project. What runs is finished, and nothing new of that kind starts until you press *Go on*, or for four hours at most.

### Good requests

Good requests are small and say what you want to see: "the list should remember the last filter" works better than "make the list better".

### From the Claude app too

With Remote Control switched on (in the wizard, or beside **Claude app** on the Extras page) you can talk to the lead in the Claude app too, on your computer and on your phone, not only in the Herdr window. Open the Code part of the app, or [claude.ai/code](https://claude.ai/code) in a browser, and choose the name of your project that ends in `-lead`. The program shows the exact name.

This needs a Claude subscription; it does not work with an API key. The team works on your computer, so that has to stay on.

### Call your team

In the Claude desktop app you can also talk to the team out loud:

1. Start the team as usual.
2. In the **Code** part of the Claude desktop app, open a new session **in the folder of your project**.
3. Start a call in it and say what you want. For example: "How is the team doing?" or "Tell the lead that I want an Excel export too."

That session passes your wish on to the lead and tells you the answer. The lead still gives out the tasks, so nothing gets in each other's way. For anything that cannot be undone, the lead asks for your OK in its own window. The first time, Claude asks whether it may use the `dev-team` skill: allow it. It works the same way in writing.

Calls are a feature of the Claude app itself and still a beta, so you may not have them yet. In a project you already have, press **Update the team** first.

## Every day: the page of your project

![The overview of a project: the team at work, who does what, how much of the Claude limits is used, and the live map of the code on the right](images/en/project.png)

Open the exe and press **Open** beside your project. On the left you find its four pages:

- **Overview:** start and stop the team, see who works on what, and how much has been used. When a member needs your permission, it says so on top.
- **Team:** who works for you, with which model, see [below](#changing-the-team).
- **Saved states:** save the project or go back to an earlier state, see [below](#something-broke-go-back).
- **Extras:** the Claude app, the map of the code, and the programs that open together with the team (your editor or any other). The **detailed settings** are here too.

The work is kept when you stop the team, and you go on from there next time. The start page of the program lists all your projects and starts each of them with one click.

If you like it darker, press **Dark look** at the bottom left.

![The same page in the dark look](images/en/dark.png)

## How much has the team used?

![The limits, the tokens of every member and the usage history as a calendar of the year](images/en/usage.png)

The overview shows it:

- **5-hour limit** and **weekly limit:** how much of your Claude plan is used up, and when it starts again. Everything you use Claude for counts, not only the team. Claude has no daily limit.
- **The tokens of every member**, since the team was started and in the whole project, so you see who needs the most.
- **Usage history:** a bar for each of the last 30 days. Press **1 year** for a calendar of the whole year: one square is one day, and the stronger its color, the more tokens were used. Hold the mouse over a day to see the number. The history belongs to this project; every project has its own.

The lead, everybody who is working and everybody who waits for you are always on top. The rest of the team stands behind one line, **The others**: click it to see them. Their tokens are in the sum either way.

The program counts the tokens from the logs of Claude Code on your computer. Claude Code deletes old logs after a while; what the program has counted once, it remembers. The numbers appear after the team's first answer. Claude tells the limits only with a subscription, not with an API key.

## The map of your code

The right side of the project's page shows your project as a galaxy. Every star is a file, a class or a function, and the lines show how they belong together. When the team changes something, the picture redraws itself a little later. You can turn it and zoom in with the mouse. A click on a star shows only that part of the code; the button **Back to the whole map** (or the Esc key) leads back.

The map shows the finished, merged code. What a developer is working on right now appears after merging. Above the map you see when the finished code changed last, and whose work is not on it yet.

It is not only something to look at: the lead and the members ask the same map before they search. It tells them where a function is and what calls it, so they read fewer files and see what else a change touches.

You do not have to do anything for it. In a project you already have, the program maps the code by itself the next time you save or start the team. The first time it downloads one more program (about 47 MB). A big project can take a few minutes, and the team can work meanwhile.

If you do not want it, take out the tick **A map of the code** in the detailed settings. You switch it on again on the **Extras** page.

## Something broke? Go back

The program saves the state of your project every time the team starts, and whenever you press **Save now**. If something went wrong:

1. Close the program you are developing, and your editor.
2. Open **Saved states** and find the one you need, for example from yesterday evening.
3. Press **Go back to this** beside it.

![The saved states of a project, each with a button to go back to it](images/en/saves.png)

The present state is saved first, so you can undo this too. All saved states stay on your computer. What your tools make again by themselves (`node_modules`, builds) is not part of them.

## The team

| Member | Job | Small | Medium | Full |
|---|---|:-:|:-:|:-:|
| Lead | talks to you, plans, hands out and checks the work | ✓ | ✓ | ✓ |
| Developers | any development, in every layer; they work at the same time | 1 | 2 | 2 |
| Merger | puts the finished parts together and fixes conflicts | | ✓ | ✓ |
| Tester | looks for bugs and writes test plans, when the lead needs it | | ✓ | ✓ |
| Security reviewer | sign-in, permissions, input, secrets, dependencies; reads only, changes nothing | | ✓ | ✓ |
| Interface designer | plans new screens and flows | | ✓ | ✓ |
| Frontend | screens, forms, components | | | ✓ |
| Backend | server side, business logic, database, APIs | | | ✓ |
| Documentation | writes down how the program works | | | ✓ |

In the small team the lead puts the finished parts together. Two helpers for quick searches in the code and on the web are always there.

### Changing the team

![The Team page: a switch and a model for every member, and the number of developers](images/en/team.png)

On the **Team** page you switch on the members you need, choose their models and the number of developers, then press **Save**. With **New member** you can make up your own, for example somebody for the mobile app: give a name and one or two sentences about the job, and Claude Code writes the detailed description. Beside your own members there are buttons to edit and to delete them. Deleting works at once; the work and the branch of the member stay.

**Say once how somebody should work.** Tell the lead, for example: "the developers always write a test", or "the texts of the screens are in French". The lead writes it into the file of that member, and the member gets it at the start of every task. The files are in the `.team/members` folder of your project (`claude_dev.md` for the developers, `claude_all.md` for everybody), and you can edit them by hand.

"Newest" always means the newest model of the family: when a new one comes out, press **Save** on the Team page again.

**Every new task starts with a clean head.** Before a member gets a task that has nothing to do with its last one, its conversation is emptied, so old work does not confuse it and does not use up your plan. When the lead sends it back to the same work, it keeps what it knows.

**Some members run only while they have work.** The merger and the documentation writer start by themselves when the lead gives them a task, in a tab of their own in the Herdr window, and close two minutes after they have finished. The main tab stays clear, and they take no memory while there is nothing to do. On the Team page you can choose for each of them: *when needed* or *always runs*.

**You can change the team while it runs.** After you save, only the members the change concerns start again. A member that is working finishes its task and changes with the next one. The lead changes when nobody has a task, and your conversation is kept. If you have to wait for that, the overview shows a note and a button.

The **detailed settings** (on the Extras page) hold the rest: folders of the members, language of the team, documentation and more.

![The detailed settings](images/en/settings.png)

## For advanced users

Every developer works on their own git branch in their own worktree; the merger (or the lead) merges the finished branches into yours. Nothing is pushed unless you ask for it. All settings are in `.claude/team/team.conf` in your project.

In PowerShell, in the folder of the project:

| Command | What it does |
|---|---|
| `.\team.cmd up` | starts the team, or repairs it when a member is missing |
| `.\team.cmd down` | stops the team; branches and finished work are kept |
| `.\team.cmd status` | who works on what |
| `.\team.cmd wt` | state of the branches |
| `.\team.cmd add` | one more developer |
| `.\team.cmd restart dev1` | restarts one member (its open task is dropped) |
| `.\team.cmd save "before the big change"` | saves the state of the project |
| `.\team.cmd saves` / `.\team.cmd restore <id>` | lists the saved states / goes back to one (with the team stopped) |

Saved states are git commits under `refs/team-save/`: they do not show up in your branches. Going back makes a new commit, so no history is lost.

## Questions

### Why does Windows warn me?

Because the exe is not digitally signed. A signature that Windows knows needs a paid certificate, and this is a free program. The warning does not mean that something was found in the file.

You can check that you have the original file: every file on the [releases page](https://github.com/KallosLaszlo/foremate-dev/releases) has its SHA-256 checksum next to it. In PowerShell, in the folder of the downloaded file:

```powershell
Get-FileHash .\Foremate-dev.exe
```

The two values have to be the same. Download the exe only from this page. When the program updates itself, it does this check on its own.

### What may the team do on my computer?

The members change files and run commands in the folder of your project without asking about each one (Claude Code's auto mode). Give the project a folder of its own, and keep a copy of anything important somewhere else too. Do not keep passwords of live systems in it: what is in the folder, the team can read.

### Is my code uploaded anywhere?

The program itself uploads nothing. The agents are Claude Code sessions, so what they read of your project goes to Anthropic, as with any use of Claude Code. If the code belongs to your company, ask there first whether you may use Claude for it. A video you show stays on your computer, only the pictures the lead looks at go to Anthropic. A question for another AI goes there only when you paste it there yourself.

Nothing is pushed by itself. In a new project the first `.gitignore` keeps password and key files (`.env`, `*.pem` and so on) out of the saved states.

### Whose work is in the program?

The exe holds one part that is not ours: Microsoft Edge WebView2, which shows the map of the code. Its licence can be read in the program, under **About and licences**. The other programs are not in the exe. The setup downloads them from their makers when they are needed, and each has its own licence:

| Program | Made by | Licence |
| --- | --- | --- |
| [Git for Windows](https://gitforwindows.org) | The Git Development Community | GPL-2.0 |
| [jq](https://jqlang.org) | Stephen Dolan | MIT |
| [Claude Code](https://claude.com/product/claude-code) | Anthropic | the company's own terms |
| [Herdr](https://github.com/herdrdev/herdr) | herdrdev | Apache-2.0 |
| [codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp) | DeusData | MIT |

Claude and Claude Code are names of Anthropic; the other names belong to their owners. This program is made by an independent developer and none of them has checked or endorsed it.

### What is the program behind the code map?

It is [codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp), a free, open-source program (MIT). It runs on your computer, and the map stays there too. It is in the folder `%LOCALAPPDATA%\claude-herder-team\codemap`; if Windows does not let it keep its data there, it uses `C:\claude-herder-team`.

If the picture does not appear in the window, press the button that opens it in your browser. The team can use the map either way.

### The team uses a lot of tokens for small tasks

Look at the `CLAUDE.md` file in your project. Every member reads all of it with every task, so it should be short: about 200 lines. If it has grown very long, the lead tells you when the team starts, and the page of the project shows it with the button **Have it sorted**. The old version is kept.

### It says my usage has run out

Wait until your plan renews, or work with a smaller team. The page of your project shows [when the limit starts again](#how-much-has-the-team-used).

### How do I get the new version?

The exe looks for one when it starts, and at most once an hour while you are using it. It tells you when there is one and replaces itself at the press of a button. On the page of a project it then offers to update the files of the team too. You do not have to stop a running team for that.

**Claude Code** gets new versions too. When you start the team and there is one, the program asks whether to install it first. Close every other window of Claude Code before that: Windows does not replace a program that is running.

If your project has a script or a rule of its own for something the program can do by itself now, the lead notices it at the next start, tells you, and asks which one stays. It changes nothing before you answer.

### A team member is stuck

You do not have to stop anything. When a command hangs, the team asks the member to look at it and stop it, and if that does not help, it tells the lead. In an older project, press **Update the team** on its page first.

### Something does not work

Press **Problem or idea** in the menu on the left (on the start page it is at the bottom). Write down what happened, or choose **An idea** if you have a suggestion, and press **Send**. You need no GitHub account.

![The window for a problem or an idea: what happened, what you did before, and whether the log and a picture go along](images/en/report.png)

- **What is sent:** what you wrote, and the log with versions and settings if you leave the tick. Your Windows user name, e-mail addresses and what looks like a password are masked in it, but it tells what the team worked on. A picture of the window goes along only if you ask for it. **Show me what is sent** shows everything beforehand.
- **Who gets it:** Kallós László, the maker of this program, in a private GitHub repository, by way of a Cloudflare service. The log, the picture and your contact are deleted by themselves after 90 days; the text you wrote is kept. To have it deleted sooner, send a new report with the number of the old one.
- **Nothing is sent by itself.**

With a GitHub account you can also [open an issue](https://github.com/KallosLaszlo/foremate-dev/issues/new/choose) here; that page is public.

---

Do you make games? The same kind of team for Unreal Engine, Unity and Godot: [Game-dev-team](https://github.com/KallosLaszlo/game-dev-team).

This repo holds only the finished exe files, not the source. It is not an official Anthropic product.

Made by Kallós László · If you like it: [Ko-fi](https://ko-fi.com/laszlokallos) · [GitHub Sponsors](https://github.com/sponsors/KallosLaszlo)
