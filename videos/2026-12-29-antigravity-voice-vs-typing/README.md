# Voice vs. typing in Google Antigravity: which builds better AI agents?

<a href="https://www.youtube.com/watch?v=Tt2XiVTu9G4"><img src="thumbnail.jpg" alt="Watch the video" width="420"></a>

**What it's about:** I built a team of AI agents in Google Antigravity by talking instead of typing. One main agent and five helpers get the onboarding ready for 20 new hires: the welcome emails, first-week plans, accounts and work buddies.

**Who it's for:** anyone who gives AI long instructions and leaves half of them out when typing.

*Typeless and Anker sponsored this video. All opinions are my own.*

## How to set it up

1. Open Google Antigravity and make a new project in an empty folder.
2. Put your list of new hires in that folder as `newhires.csv`. Give each person a name, a start date and a manager. Use made-up people for your first try.
3. Install Agents CLI, Google's free tool that sets up an agent project for you. You need [uv](https://docs.astral.sh/uv/getting-started/installation/) first, then run this in your terminal:

```
uvx google-agents-cli setup
```

4. Send the four prompts below, one at a time. Read what comes back before you send the next one.

I spoke all four with Typeless. You can speak them, type them or paste them.

## The prompts I used

### 1. Ask for the plan first

```
I want an HR onboarding agent for Shanaya, who has around 20 people starting in January.

The people are listed in newhires.csv. Each new hire needs:
- A welcome email
- A first-week plan
- An accounts list
- A work buddy (a buddy cannot be the person's own manager)

Architecture and workflow:
- One main agent with a helper for each task
- Use the agents CLI scaffold (do not build from scratch)
- It should only write draft emails; Shanaya has to approve them before they are sent

Just give me the plan first, no code yet. I want to look at the plan and approve it before you do anything.
```

### 2. Change the plan

```
I like the plan, but I want you to make a few changes over here:

1. The first week plan has to skip public holidays. For example, if someone starts on January 18th, their first day is the 19th.
2. For the accounts, let's do four for everyone: email, chat, payroll, and add the building badge as well.
3. Put a check at the end so nothing gets to Shanaya with a missing date.

Now update the plan and show me the plan again. Do not start building; I want to see the plan first. No coding right now.
```

### 3. Build it

Type `/swarm` in the Antigravity chat box and pick it from the list, so several agents share the work.

```
I like the plan. Use /swarm and start building.
```

### 4. One more change, from my phone

```
One more change. The welcome email should come from the person's own manager, and copy Shanaya on it.
```

To do this from your phone, turn on **Enable Remote Control** in Antigravity under **Settings → Environments**, then pair your phone with the QR code.

### The short version, to compare

This is the same request the way I'd normally type it. Send it in a separate empty project and put the two plans side by side.

```
Build an HR onboarding agent with ADK for our new hires. Give me the plan first, no code yet.
```

## Why the long one works better

You can use this for any agent, spoken or typed. The first prompt says:

- **Who it's for,** and how many people
- **Where the data is**
- **What each person should get**
- **What it must not do:** send emails by itself, or pick the manager as a buddy
- **How to build it:** one main agent, with a helper for each job
- **When to stop:** plan first, no code until I say yes

## What I found

- **Talking brought out the details I skip when I type,** like the buddy rule and drafts only.
- **All 20 people were done,** with 20 welcome emails, all drafts. Nothing was sent.
- **The holiday rule worked.** One person's start date, January 18, moved to January 19.
- **The change from my phone was in the result too.** The email came from the person's own manager, with Shanaya copied.
- **All 10 of the agent's own tests passed.**
- **Check the names.** Voice typing can get a name wrong, so read it once before you send.
- **For short, exact prompts,** you can skip the voice part.

## What it costs

- `/swarm` is in preview and uses up your limit much faster than a normal chat, because every agent counts. Check **Settings → Usage** before a big build.
- Typeless has a free plan for basic use. You don't need any special hardware.

## Official links

- [Google Antigravity download](https://antigravity.google/download)
- [Swarm in Antigravity](https://antigravity.google/docs/swarm/)
- [Remote Control in Antigravity](https://antigravity.google/docs/remote-control/)
- [Agents CLI: getting started](https://google.github.io/agents-cli/guide/getting-started/)
- [Typeless](https://www.typeless.com/?via=1214) (sponsor link)

**Related video:** [7 ways to run AI agents in Antigravity](../2026-11-21-antigravity-7-ways-to-run-agents/)
