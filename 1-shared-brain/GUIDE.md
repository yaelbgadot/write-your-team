# Step 1: The shared brain

**One file that every agent reads before it does anything.**

Without it, every agent is a smart employee who doesn't know why it came to work. It writes a generic PRD because it doesn't know your product, your customers, or your rules.

---

**The scale:** 1. No bias, neutral → 2. Company and product basics → 3. Knows your people → 4. Strategy and goals → 5. Knows what you know, and more. *(My team is at 5.)*

---

## What goes in it

Only things **every** agent needs. If only one agent needs it, it goes on that agent's ID card instead (step 2).

| Section | What to write | Example |
|---|---|---|
| **Who we are** | Company, what you sell, who pays | "B2B SaaS for clinics; clinic managers pay, nurses use it daily." |
| **Business goals** | What matters this quarter, and why | "Win 3 new enterprise customers; cut onboarding from 6 weeks to 2." |
| **Strategy and horizons** | What's Now, Next, Later, and what's parked | "Now: smart alerts. Later: integrations. Parked: mobile app." |
| **Products and users** | Each product, who uses it | "Admin console: web app for team leads." |
| **People** | Who's who: teams, roles, who decides what | "Engineering lead: approves estimates. Head of design: signs off on every new screen." |
| **Hard rules** | What every spec must respect, no matter what | "Permissions are checked on the server." "The mobile screen must work one-handed." |
| **Key terms** | The words people mix up, and the one you use | "Say *workspace*, never *site* or *tenant*." |
| **How we write** | Plain language, level of detail, house formats | "Recommend a decision; don't leave a list of open questions." |
| **Brand voice** | For anything a customer or user reads | "Every claim carries a number. Never 'seamless'." |
| **Decisions log** | What was decided, when, and why | "2026-08: 'Admin' is a role, not a yes/no flag." |
| **Open questions** | What's still undecided, and who owns it | "Which churn number do we quote, 30-day or 90-day? Owner: Marketing." |

**Keep it short enough to read in 10 minutes.** If it's longer, the agents still read it, but you'll stop maintaining it.

---

## Build it in 20 minutes

**1. Copy the template.** Use [`CLAUDE.md`](CLAUDE.md) from this folder.

**2. Let Claude interview you.** Paste this:

```
Interview me to fill in this shared-brain file for my AI product team.
Ask 3–4 questions at a time, in this order: company and who pays,
business goals, strategy horizons, products and users, people and who
decides what, hard rules, key terms, how we write, brand voice. Give examples when I'm stuck.
Accept "skip". Then show me the filled file. Don't save anything
until I say go.
```

**3. Feed it what you already have.** The fastest shared brain comes from documents that already exist: your MRD, strategy deck, brand guide, roadmap, SOP. Paste or attach them and say: *"Pull the facts every agent needs into the template. Mark anything you're unsure of with ⚠️."*

**4. Save it where every agent will read it.**
- **Claude Code:** `~/.claude/CLAUDE.md` is loaded into every session and every subagent automatically. To keep it tidy, put the brain in its own file and import it with one line in `CLAUDE.md`:
  ```
  @~/.claude/team-knowledge.md
  ```
- **Claude Projects / other tools:** paste it into the project's instructions, or add it as a project file every chat can see.

---

## Who changes it, and how

- **You own it.** Agents never edit it on their own.
- **Agents propose.** When an agent learns something the whole team needs, it ends its answer with *"Proposed for the shared brain: [section] → [exact line]"*. You say go or no.
- **Decisions only get added, never rewritten.** When a decision changes, add a new row saying what it replaces. That history is how you stop the team reopening settled questions.

---

## Check it works

Start a fresh session and ask:

```
Without reading any files: what does our company sell, what's our
Now priority, and which word do we never use for a customer's environment?
```

If it can't answer, the file isn't loading. Check the path and the import line.

---

## Signs it's not working

- **Agents give generic answers, or ask you the same basic questions** → the brain is missing facts, or isn't loading. Run the check above. *(My first PRD from AI could have been for any company.)*
- **Specs get rewritten as soon as someone mentions a limit** → hard rules are missing. Add every limit engineers always catch late. *(My stories were rewritten ~10 times before anyone mentioned the screen size.)*
- **Two agents use different words for the same thing** → the key terms aren't locked. Add the word you use and the words you never use.
- **Agents reopen questions you already settled** → the decision isn't in the log. Add it, with what it replaces. *(Two "approved" specs defined the same role two different ways, and both were wrong.)*
- **The file is long and nobody updates it** → you're copying documents instead of linking them. Keep facts and links only.
