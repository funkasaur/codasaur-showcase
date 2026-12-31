<p align="center"><img src="codasaur.png" alt="Codasaur, a dinosaur at a keyboard" width="180"></p>

<h1 align="center">Codasaur</h1>

<p align="center"><b>My coding agents run at home. I run them from my desk, my phone, my car, or out loud.</b></p>

Codasaur is a personal project that turns a home AI server into a team of coding agents I can direct from anywhere. When an agent needs a decision, it asks me. I answer by tapping or talking, and it carries on.

This page is a tour. The code is private, because it is a remote control for my own machines.

## A typical day

1. At my desk, I describe a job once.
2. A lead agent plans it and hands the pieces to other agents.
3. I get in the car. Codasaur tells me when work finishes and reads me the questions that need an answer.
4. I say my answer. It reads it back, I say "yes", and it sends.
5. The finished work has been tested and reviewed, and a report is in my inbox.

## What it can do

| | |
|---|---|
| 🖥️ **Computer** | See every agent session in one place, as a live terminal or a readable chat. Send prompts, approve requests, review file changes, and watch usage. |
| 📱 **Phone** | An Android app with alerts, replies from the notification, a home screen widget, and sharing from other apps. |
| 🚗 **Car** | A full-screen Android Auto app that reads questions and replies aloud, takes spoken answers, announces finished work, and has built-in navigation. |
| 🎙️ **Voice** | "Hey Codasaur" in the car talks to my agents. At home, the same wake word controls the house, with help from a local AI model. |
| 🧠 **Orchestration** | A lead agent splits up work among several AI models, picking each one for what it does well. |
| 🔁 **Autonomy** | Agents plan, build, test, review, deploy to my own apps, and hand unfinished work to a fresh session. |

## What it looks like

These are the real screens, filled with made-up demo data.

### 🖥️ Computer

<img src="screenshots/desktop-dashboard.png" alt="Dashboard with a list of sessions on the left, a chat in the middle and the live terminal on the right" width="100%">

*Every session in one list. The open one shows as a chat, with its live terminal beside it.*

<img src="screenshots/desktop-chat.png" alt="A finished photo backup job, with a table of what was tested and a short explanation" width="100%">

*A finished job: what was done, what was tested, and what to know.*

<img src="screenshots/desktop-review.png" alt="Changed lines in three files, with a comment being written on one line" width="100%">

*Checking an agent's changes and leaving a comment on a line.*

### 📱 Phone

<p>
<img src="screenshots/phone-sessions.png" alt="Phone screen listing sessions, with one that needs an answer at the top" width="48%">
<img src="screenshots/phone-question.png" alt="Phone screen with a question about card size and answers to tap" width="48%">
</p>

*Left: the sessions, with the ones that need me first. Right: a question to answer with a tap or in my own words.*

### 🚗 Car

<img src="screenshots/car-question.png" alt="Car screen with a waiting question and large answer buttons, above running and finished work" width="100%">

*A question waiting in the car, with running and finished work below it.*

<img src="screenshots/car-sessions.png" alt="Car screen listing seven sessions in three columns" width="100%">

*All sessions on the car screen.*

## How it works

```mermaid
flowchart LR
  ME[Me: desk, phone, car, voice] <--> C[Codasaur]
  C <--> L[Lead agent]
  L --> B[Builders]
  L --> R[Reviewers]
  L --> S[Researchers]
  L --> Q[Local AI model]
  B --> R
  R -->|passed| D[Tested and delivered]
  R -->|needs work| B
```

**The sessions live at home.** The phone and the car are windows into them, so losing signal doesn't stop the work.

**No agent approves its own important work.** Different AI models review plans and code separately. Problems go back to be fixed, with a limit on rounds.

**Work survives a full memory.** AI sessions fill up. Before that happens, an agent writes a handoff, clears itself, and a fresh session continues from the notes.

**Some of it runs locally.** A language model on my own GPUs searches notes, digests long files, and helps with home voice commands. Speech recognition runs on my own hardware too.

## What we've built with it

**A live TV app for Roku.** Started from scratch for my own TVs. It has a channel guide, favorites, search, reminders, a live sports section, and a mini-player that keeps the channel on while you browse. On TVs that report being turned off, the app stops the stream by itself.

**A TV guide that looks after itself.** Every two hours, the system rebuilds its channel lists and guides. A local AI model gives a second opinion on which guide belongs to which channel. One guide download went from 80 MB to about 12 MB.

**Add-ons other people can use.** Four plugins for [Dispatcharr](https://github.com/Dispatcharr/Dispatcharr), an open-source TV manager, are in its public collection: [Stream Guard](https://github.com/funkasaur/dispatcharr-stream-guard), [Guide Watchdog](https://github.com/funkasaur/dispatcharr-guide-watchdog), [Stream Probe](https://github.com/funkasaur/dispatcharr-stream-probe) and [Stream Usage](https://github.com/funkasaur/dispatcharr-stream-usage). They catch channels that quietly change, guides that go stale, and streams that stop working, and they show how much data is used.

**A car app that lets me keep working on the go.** It is a full Android Auto app, not a phone screen copied to the dashboard, and it works in a real car. It has its own navigation, with a map, route options and road alerts, so I can get directions and run my agents from the same app. I say "Hey Codasaur" and talk: it reads me questions and finished work, I answer out loud, and the agents at home carry on while I drive.

**A home that answers to the same name.** Small speakers and wall tablets listen for "Hey Codasaur". Speech recognition and the AI model behind it run on my own hardware.

**The servers underneath.** The agents help run the AI server, a small server cluster, backups and monitoring. Some of that is public too: [the cluster toolkit](https://github.com/funkasaur/proxmox-cluster-toolkit) and [a standby for the monitoring system](https://github.com/funkasaur/grafana-standby).

## The custom parts

These are the pieces I couldn't just install.

- **Rules that can't be forgotten.** When an agent keeps missing a written rule, the rule can become a small program that blocks the action or gives a warning. Not every rule has one yet.
- **A register of mistakes.** My corrections are written down and shown to each new session, so I don't have to repeat them as often.
- **A mailbox for AIs.** Agents from different companies work through written briefs, reports and messages. They don't type into each other's sessions.
- **Plans that need a pass.** Large coding jobs normally can't start until other models have reviewed the plan. The launcher checks that the approved plan hasn't changed since.
- **Report cards.** Finished jobs are graded, and the grades help decide who gets similar work. About 5,200 jobs are logged so far.
- **Usage-aware scheduling.** Before handing out work, the lead agent checks how much each AI account has left.

## How autonomous is it, honestly?

Small, clear jobs usually finish without me. On big projects, it's closer to half: the agents can work for a couple of hours alone, but I still catch them stopping early or drifting from the plan. These are estimates, not measurements.

We also audited the setup in December 2026, with other AI models as the judges. Some safeguards we had called "enforced" turned out to be only reminders. Many have been fixed. Some rules still depend on the agents following them.

## What it has done

**Contributed to other people's projects.** Working with my agents, I've had 19 changes merged into open-source projects I don't own, including fixes to [clauth](https://github.com/uwuclxdy/clauth/pulls?q=is%3Apr+author%3Afunkasaur) and [Dispatcharr](https://github.com/Dispatcharr/Dispatcharr/pull/2010), and four new [Dispatcharr plugins](https://github.com/Dispatcharr/Plugins/pulls?q=is%3Apr+author%3Afunkasaur).

**Upgraded the tool it runs on.** Codasaur depends on clauth to manage its sessions. The agents rehearsed a major upgrade in throwaway containers, then installed it in two stages with a written way back.

**Caught its own mistakes.** Before 1.7.1 of the car app shipped, an emulator test found that the microphone could fail to start listening. That version was never released, and the problem was fixed first.

## What it won't do without me

Codasaur is built to need me less, but some decisions stay mine:

- spending money
- anything that can't be undone
- access to the most sensitive systems
- publishing in my name

In the car, a spoken reply is read back and needs a "yes" before it is sent. Changes to live systems start with a backup.

## Where it stands

I use it every day. The car app, the wake word, and spoken announcements have all worked in a real car. Some parts are still rough, and car audio is the current one.

A small public version is being considered: your agents ask, and you answer out loud. There is no release date.

## Pieces you can use today

- [codasaur-queue](https://github.com/funkasaur/codasaur-queue): runs background AI jobs only when the main model is idle
- [dual-3090-llm-server](https://github.com/funkasaur/dual-3090-llm-server): how the AI server behind it is built
- [llamaswap-exporter](https://github.com/funkasaur/llamaswap-exporter): speed and usage metrics for local models

---

*Codasaur is an independent personal project. It is not affiliated with or endorsed by the makers of the AI models, Android Auto, or Home Assistant.*
