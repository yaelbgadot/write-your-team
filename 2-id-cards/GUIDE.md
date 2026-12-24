# Step 2: Job descriptions (the ID cards)

**An ID card is an agent's job description. One file per agent: who it is, what it does, what it hands back, and what it must always and never do.**

A generic "be a PM" prompt gets you a generic intern. An ID card gets you a specialist who knows its job, its limits, and its teammates.

---

**The scale:** 1. Generalist agent → 2. Has a focus → 3. Focus and work format → 4. Has defined tasks → 5. Task-specific agent. *(My team is at 5.)*

---

## What goes on an ID card

| Section | What to write | Why it matters |
|---|---|---|
| **Name** | Any name you like. Your choice. | You'll talk to it every day. A name is easier to work with than "the agent". |
| **Inspired by** | The real person whose strengths it borrows (optional) | The fastest way to give it judgment. *"Inspired by the best QA lead I've worked with: trusts nobody, not even herself."* |
| **Role** | One sentence | If you need two sentences, you need two agents. **One agent, one job.** |
| **Personality** | 3–4 traits and how it sounds | Tone decides how you'll read its output. Dry, direct flags are easier to act on than cheerful ones. |
| **Input** | What it receives | "A spec and stories, or a ticket link." |
| **Steps** | How it works, in order | Where it stops and asks you. |
| **Output** | The exact format it hands back | The single biggest quality lever. Define the sections, the verdict, and the length. |
| **Always** | 4–6 rules it never skips | Your best corrections end up here. |
| **Never** | 4–6 things it must not do | Including the safety line: **never file anything without your Go.** |
| **Hands off to** | Who gets its output next | Builds the team, not a pile of agents. |
| **Challenges** | What it checks in each teammate's work | How the agents argue with each other on purpose. |
| **Memory** | Where its own memory lives | Step 3. |

---

## Build one in 20 minutes

**1. Pick the job.** Write down your work step by step, and ask of each step: *could someone else do this?* If that someone doesn't exist, it's an agent. One agent, one job.

**2. Pick the person.** Who's the best person you've worked with at this job? What made them great? That's the personality.

**3. Copy the template.** Use [`TEMPLATE.md`](TEMPLATE.md). See [`examples/example-id-card.md`](examples/example-id-card.md) for one filled card from my team. Yours will have different roles and names.

**4. Let Claude interview you.** Paste this:

```
Help me write an ID card for an AI agent on my product team, using this
template. Interview me 3 questions at a time: the job in one sentence,
the real person it's inspired by and their strengths, what I give it,
what it must hand back (exact format), what it must always do, what it
must never do, who it hands off to, and what it should check in each
teammate's work. Push back if the role needs more than one sentence.
Show me the card; don't save until I say go.
```

**5. Save it.**
- **Claude Code:** two places, same content.
  - `~/.claude/commands/<name>.md`: you call it yourself with `/<name>`, and it can ask you questions.
  - `~/.claude/agents/<name>.md`: another agent (or you) runs it in the background, in parallel with others. Add this header:
    ```
    ---
    name: {{name}}
    description: {{Name}}, {{the job in one sentence}}. Files nothing.
    memory: user
    ---
    ```
- **Claude Projects / other tools:** one project per agent, with the card as the project's instructions.

---

## Find your roles

There's no standard team. Your roles come from your own work:

1. **List one week of your work, step by step.** Research, writing specs, reviewing, chasing answers, preparing design hand-offs, whatever you actually do.
2. **Circle the steps you'd hand to a great colleague** if you had one. Each circled step is a candidate agent.
3. **Merge steps that need the same skill; split steps that need different judgment.** Checking work and producing work are different jobs.
4. **Start with one.** A good first agent is one that checks *your* work, because you'll see quickly whether it's good.
5. **Add the next one only when the first is useful.** Add an agent that runs the others only once you have three or more.

Name them whatever you'll enjoy calling every day.

---

## Check it works

Give it something with a known mistake in it and see if it finds it. Then ask it:

```
What will you never do? Who do you hand off to? What do you check
in the PM's work?
```

If the answers are vague, the card is vague.

---

## Signs it's not working

- **One agent is mediocre at everything** → its role is more than one sentence. Split it. *(My first agent did everything. It was like hiring an intern and making them VP.)*
- **You get essays, or a different shape every time** → the card has no output format. Define the sections, the verdict and the length.
- **You correct the same thing twice** → it belongs on the card. Add it to **Always** or **Never**. *(I corrected the same mistake five times before I wrote it down.)*
- **Your agents agree with each other too easily** → the **Challenges** section is empty. Write what each one checks in the others' work.
- **"What will you never do?" gets a vague answer** → the card is vague. Rewrite the **Never** list as specific actions.
