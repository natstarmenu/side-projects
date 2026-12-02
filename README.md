# Side projects

Projects I'm making while babysitting my AI agents, and the bots that babysit me.

They started as curiosities from running SievePage. I build it with AI agents every day, so I made tools to watch them, then bots to keep my own day on schedule, and now I'm studying how agents look from the other side.

They're one system, not four projects: agents do the work on a schedule, two dashboards show me what's happening, and I decide what ships and what runs next.

The dashboards are built with Charm's Bubble Tea. All data shown is mock data.

## How it fits together

```mermaid
flowchart LR
  plans[Plans] --> queue[Queued runs]
  queue --> agents[Scheduled agents]
  agents --> mochi[mochi]
  agents --> obento[obento]
  mochi --> me((Me))
  obento --> me
  me -->|merge, plan next| plans
  sched[Same schedule] --> bots[curb-nudge and tabi]
  bots --> me
```

- **Plans become queued runs.** Each project is split into small steps, and agents pick up one step per run.
- **mochi is the close-up.** The run in progress, and everything scheduled to fire next.
- **obento is the wide view.** Every project: what's cooking, what's done, and which ones have nothing queued.
- **I'm the gate.** Agents open pull requests. Merging and starting the next step are my call.
- **The bots run on the same pattern.** Scheduled jobs that send one message, and they talk to each other: tabi pauses curb-nudge while I'm away.
- **Whose Fetch looks from the other side.** The server sees an agent arrive and asks who sent it.

## mochi

What my agents are working on, what's scheduled, and what just finished.

Night mode included. My dogs Tony (Norwich Terrier) and Pediee (chihuahua) hang out at the bottom with a snowman.

![mochi](media/mochi.gif)

## obento

Every project is a dish: on the stove, prepped, served, or sitting in the pantry.

![obento](media/obento.gif)

## curb-nudge and tabi

Telegram bots on mochi's schedule (example messages below):

- **curb-nudge** tells me when to move the car for street sweeping.
- **tabi** sends tomorrow's plan on trips and pauses curb-nudge while I'm away.

![curb-nudge and tabi](media/bots.png)

## Whose Fetch Is It Anyway?

Telling live, scheduled, and hijacked AI agents apart from the server. Research in progress, extending the AI crawler controls I built for SievePage.

This is where the projects are heading next: hackathons and research on agents, security, and ML.

![whose fetch](media/whose-bot.png)

---

More about me at [natalieminyu.com](https://natalieminyu.com).

© 2026 natstarmenu. All rights reserved.
