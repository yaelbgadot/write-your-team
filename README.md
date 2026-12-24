# Write Your Team

**Your team is already there. You just need to write it.**

This is how one product manager writing requirements for five engineering teams built a team of AI agents, each with one job she chose. They work with each other and with her, directly in Jira, Confluence, Slack and Figma, and nothing goes out before she says **Go**.

No magic. Mostly very well-written text.

---

## Start here

1. **Take the check (2 minutes):** https://yaelbgadot.github.io/write-your-team/check/
   It shows where you are on each step, what to build, and what to skip, and gives you a prompt for Claude.
2. **Get this kit:** click the green **Code** button above, then **Download ZIP**. Unzip it.
3. **Open the folder in Claude Code** (or upload the files to a Claude project) and paste the prompt from the check.

Claude walks you through the kit in your order and shows you every file before saving anything.

---

## It's a scale

Five dimensions, five levels each. The check places you on every one.

| | 1 | 2 | 3 | 4 | 5 | My team |
|---|---|---|---|---|---|---|
| **The shared brain** | No bias, neutral | Company and product basics | Knows your people | Strategy and goals | Knows what you know, and more | **5** |
| **Job descriptions** | Generalist agent | Has a focus | Focus and work format | Has defined tasks | Task-specific agent | **5** |
| **Memory** | Holds and carries any preset data from the model | Chat memory | A memory file for a specific task | Learns and keeps notes | Confirms what it learned, then saves it | **5** |
| **Access to real work** | Restricted access | You upload files | Connected to your tools | Works inside your tools | Works end to end in your system | **4** |
| **You in the loop** | Approve everything | Approve the output | Approve risky parts | Spot-check | AI runs alone | **2** |

**5 isn't always the goal.** On the first three, higher is better. On the last two, I stop on purpose: my agents work inside my tools, and I approve the output.

---

## The whole thing on one page

| Step | What you build | One sentence | Who writes it | When it changes |
|---|---|---|---|---|
| **1** | [The shared brain](1-shared-brain/GUIDE.md) | One file every agent reads: who we are, our people, strategy and goals, the rules | **You** | When the company changes |
| **2** | [Job descriptions](2-id-cards/GUIDE.md) (the ID cards) | One file per agent: name, role, output, Always and Never | **You** | When you change the role, or a correction becomes a rule |
| **3** | [Memory](3-memory/GUIDE.md) | One file per agent: what *it* learned doing the job | **The agent**, once you confirm | After every correction |
| **4** | [Access to real work](4-connectors/GUIDE.md) (connectors) | Access to your real tools | **You** | When the agent needs a new source |

Plus one rule that holds it all together:

> **Nothing goes out before you say Go.**
> You're the bottleneck anyway. The only question is whether you're an overloaded bottleneck or a planned gate.

---

## Where does this go? (the rule that keeps it clean)

When you learn something, it belongs in **exactly one** place:

| If it's… | It goes in… | Example |
|---|---|---|
| A fact **every** agent needs | **Shared brain** | "Every change to user access is written to the audit log." |
| How **one** agent should always work | **That agent's ID card** (Always / Never) | "Never pass a story without testable acceptance criteria." |
| Something **one** agent learned on the job | **That agent's memory** | "Re-check every cited ticket before the first draft. A renamed ticket broke my last spec." |
| Personal to you (to-dos, preferences) | **Your own notes**, not the team's | "Remind me Thursdays." |

**Moving things up:** when the same lesson shows up in an agent's memory three times, make it a rule on its ID card. When an agent learns a fact the whole team needs, it *proposes* it for the shared brain, and you approve it.

---

## Build order

Do the steps in order. Each one takes 15–30 minutes. Start with **one** agent, not seven.

1. **Shared brain** first, because without it every agent is a smart employee who doesn't know why it came to work.
2. **One job description (ID card).** You decide which roles your team needs and what to call them. A good first one is an agent that checks *your* work: you'll trust it fast.
3. **Its memory.**
4. **Connect one tool**, read-only.
5. Use it for a week. Correct it. Then add the next agent.

---

## The two mistakes to skip

**Mistake 1: "Do my whole job."**
One generic assistant doing everything produces a generic PRD, shallow stories, and opinions about things it has never seen. It's like hiring one intern and telling them: congratulations, you're now VP.
→ **Fix:** define *who* it is, *what* you expect to get back, and *what good looks like*. That's an ID card.

**Mistake 2: "Just let it run."**
One week of magic: tickets opening like confetti. Then a developer asks, politely, "What is this?" You read your own ticket and have no idea. You didn't save time; you paid interest.
→ **Fix:** nothing goes out before you say **Go**.

---

## What's in this folder

```
README.md                  ← you are here
check/                     ← the self-check page (index.html): where are you on each step?
1-shared-brain/            ← GUIDE.md + CLAUDE.md template
2-id-cards/                ← job descriptions: GUIDE.md + ID card template + one example
3-memory/                  ← GUIDE.md + memory template + one example
4-connectors/              ← access to real work, GUIDE.md: what to connect, read vs write, how to lock it
LICENSE.md                 ← free to use and adapt, with credit (CC BY 4.0)
```

Built for **Claude Code**. Every guide also says how to do the same step in Claude Projects or any other AI tool.

---

Made by Yael Gadot · [LinkedIn](https://www.linkedin.com/in/yael-gadot/) · ProductX 2026
