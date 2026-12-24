# Step 3: Memory, one for each agent

**One file per agent, holding what *that agent* learned doing its job. It's separate from the shared brain, and the agent writes it itself, once you confirm.**

The shared brain makes every agent know the company. Its memory makes each agent good at *its own* job, and better every week.

---

**The scale:** 1. Holds and carries any preset data from the model → 2. Chat memory → 3. A memory file for a specific task → 4. Learns and keeps notes → 5. Confirms what it learned, then saves it. *(My team is at 5.)*

The step from 4 to 5 is one question: *"Here's what I learned. Did I get it right?"* A wrong lesson, once saved, gets repeated on every run.

---

## Three files, three owners

The most common mistake is mixing these up. Keep them apart:

| | Shared brain | ID card | Agent's memory |
|---|---|---|---|
| **Holds** | Facts the whole team needs | Who the agent is and its rules | What *this* agent learned on the job |
| **Written by** | You | You | **The agent**, once you confirm |
| **Read by** | Every agent | That agent | **Only that agent** |
| **Changes** | When the company changes | When you redefine the role | After every correction |
| **Example** | "Every change to access is audit-logged." | "Never file without a Go." | "Re-check every cited ticket before the first draft; a renamed ticket broke my last spec." |

**Why keep memory separate from the shared brain?**
- **Each agent stays focused.** An agent that checks specs doesn't need another agent's notes about which websites block downloads.
- **Mistakes stay small.** A wrong line in one agent's memory affects one agent. A wrong line in the shared brain affects all of them. So you confirm a lesson with a quick yes, while the shared brain is yours to edit.
- **You can see who's learning what.** One file per agent shows you exactly how each one is improving, and where.

---

## What goes in a memory file

| Section | What it holds | Who writes it |
|---|---|---|
| **My mission** | What this agent is for, in *your* company | You, once |
| **What "productive" means for me** | How it knows it did a good job | You, once |
| **What I've learned** | Lessons that keep coming up | Starts with your past corrections; the agent adds to it |
| **What my teammates should challenge me on** | Its known blind spots | You, then the agent |
| **Learnings log** | One dated line per lesson, newest at the bottom | **The agent**, after a correction, once you confirm |

---

## Build it in 15 minutes

**1. Create the file** at `~/.claude/agent-memory/<name>/MEMORY.md`, from [`TEMPLATE.md`](TEMPLATE.md). See [`examples/example-memory.md`](examples/example-memory.md) for one example from my team.

**2. Seed it with your past corrections.** You've already corrected AI on this job many times. Paste this:

```
I'm creating a memory file for my [agent name] agent. Here are corrections
I've given AI on this kind of work: [paste or list them]. Turn them into
the "What I've learned" section: one line per lesson, each with the
mistake that caused it. Then suggest 3 blind spots for "What my
teammates should challenge me on". Show me; don't save until I say go.
```

**3. Connect it to the agent.**
- **Claude Code, background agents:** add `memory: user` to the agent's header (step 2). Claude Code then loads the memory automatically every time the agent runs, and lets it write to its own folder. That makes the confirm step a rule on the ID card, not a lock.
- **Claude Code, agents you call with `/name`:** add a first step to the ID card: *"Read your memory at `~/.claude/agent-memory/<name>/MEMORY.md`."*
- **Claude Projects / other tools:** keep the memory as a file in the agent's project. At the end of a session, ask: *"What did you learn? Give me the line to add."* Then paste it into the file yourself.

**4. Tell it when to write.** The ID card's **After the work** section says: when you learn something lasting about doing your job, show the line, and save it with a date only after a yes. A background agent can't ask, so it returns the line in its answer, and you confirm it there.

---

## Keep it healthy

- **Under 150 lines.** When it grows, ask the agent to merge similar lessons.
- **Lessons, not task details.** "Check engineering comments before rewriting a ticket" is a lesson. "Ticket 123 is about file uploads" is not.
- **Promote what repeats.** If a lesson shows up three times, move it to the ID card's **Always** or **Never**.
- **Read it once a month.** It's the best report you'll get on how your team is improving.

---

## Check it works

Run the agent and ask, before it reads anything:

```
Quote the last line of your learnings log.
```

Then correct it on something. It should show you the line first, and the file should have a new dated line only after you confirm.

---

## Signs it's not working

- **An agent repeats a mistake you already corrected** → its memory isn't loading, or isn't being written. Run the check above, and confirm `memory: user` is in its header. *(Background agents don't see your conversation. Without memory, they start from zero every time.)*
- **The memory fills with ticket numbers and task details** → it's logging tasks, not lessons. Ask the agent to merge entries into lessons.
- **The shared brain keeps growing with one agent's notes** → those notes belong in that agent's memory. *(My shared brain grew to hundreds of lines before I split memory out.)*
- **An agent builds confidently on its own guess** → add that blind spot to its memory. *(One of my agents answered its own "why?" questions and found the wrong problem. Its memory now says: test my reframe against the PM's own words first.)*
- **It remembers something you never agreed with** → it's saving without asking. Add the confirm step to the ID card's **After the work** section.
- **The same lesson appears three times in the log** → it's a rule now. Move it to the ID card's **Always** or **Never**.
