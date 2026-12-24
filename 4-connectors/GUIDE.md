# Step 4: Access to real work (connectors)

**Connect your agents to where the work happens: Jira, Confluence, Slack, Figma, Drive, you name it.**

Without connectors, you copy and paste everything in, and the agents work from whatever you remembered to paste. With them, an agent can read every engineering comment on a ticket, check that a cited ticket still exists, or start from the real screen.

---

**The scale:** 1. Restricted access → 2. You upload files → 3. Connected to your tools → 4. Works inside your tools → 5. Works end to end in your system. *(My team is at 4.)* Level 5 isn't the goal unless you still approve what goes out.

---

## Decide three things per tool

| Question | Why it matters |
|---|---|
| **Which agents need it?** | An agent that researches may need everything. An agent that checks work may only need to read tickets. Nobody needs everything *to write*. |
| **Read, or read and write?** | Reading is safe. Writing is where the "What is this ticket?" moment comes from. |
| **Who presses Go?** | Writing always happens after your explicit Go, in your own session, never in the background. |

### Fill in your map

One row per agent on your team. Start with **Read** everywhere, and add **write after Go** only where the agent's job is to produce something you'll file.

| Agent | Tracker (Jira / Linear) | Docs (Confluence / Notion) | Chat (Slack / Teams) | Design (Figma) | Web |
|---|---|---|---|---|---|
| {{agent 1}} | Read | Read | – | – | ✅ |
| {{agent 2}} | Read · write after Go | Read | – | Read | – |
| {{…}} | | | | | |

**Rule of thumb:** agents that check or research only read. Only the agents that produce something you'll file get write access, and only in your own session, after your Go.

---

## Connect them

**Claude Code**
1. Add each tool as a connector (MCP server). Many tools have an official one: Atlassian, Slack, Figma, Notion, Linear, Google Drive. Use the connector settings in Claude, or `/mcp` in Claude Code.
2. Sign in once with **your own account**. The agents act as you, so they can only see what you can see.
3. **Lock the background agents.** Agents that run in the background should *not* be able to write at all, even by mistake. Remove the create, edit and send tools from their ID card header:
   ```
   ---
   name: {{name}}
   description: …
   memory: user
   disallowedTools: <your tracker's create/edit tools>, <your chat's send tools>
   ---
   ```
   Writing then happens only in your own session, after your Go. This isn't just a rule the agents follow; they *can't* do it.

**Claude Projects / other tools:** turn on the connectors your project needs, and keep **"ask before acting"** switched on for anything that writes.

---

## Check it works

Ask each agent one question that needs each tool:

```
List the 5 newest bugs in project {{KEY}}, with their status.
Does ticket {{KEY-123}} still exist, and which epic is it under?
```

Then test the lock. Ask a background agent to create a ticket. **It should be unable to.**

---

## Signs it's not working

- **You paste the same context into every request** → connect that tool.
- **You find tickets or pages you don't recognise** → something wrote without your Go. Remove write access from background agents. *(Tickets opened like confetti, until a developer asked me what one of my own tickets meant.)*
- **An agent's spec contradicts what engineering already said** → it's reading descriptions, not comments. Tell it to read every comment before rewriting a ticket. *(The real spec often lives in the latest engineering comment.)*
- **An agent quotes an outdated document** → it found a stale copy. Ask it to confirm the source and its date before quoting.
- **A background agent managed to create something** → the lock is missing. Add `disallowedTools` to its header and test again.

---

## You in the loop: the rule that holds it all together

**The scale:** 1. Approve everything → 2. Approve the output → 3. Approve risky parts → 4. Spot-check → 5. AI runs alone. *(My team is at 2.)*

> **Nothing goes out before you say Go.**

Connectors are what make that rule matter. They're the difference between an assistant that suggests and a team that acts. Keep the Go.
