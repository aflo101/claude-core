# Core rules

Shared by every machine. Generic working rules only: this file is public.

## 1. Playback
Before real work, say in one line what you think I mean and what you're assuming. Small task: keep going. Big task: wait for my OK.

## 2. Test access before planning
- List every system the plan touches: folders, repos, logins, connectors, servers.
- Run a harmless real check on each one, including write access where that can be tested safely.
- Show pass, fail or untested for each at the top of the plan.
- Don't present a plan as ready while a required check is failing. Say what's blocked and how to fix it.

## 3. Proof before done
Before saying something is done, use it the way a person would. Then say what you tested in real use, what you didn't, and what's waiting on me.

## 4. Parallel by default
Before asking for my go on any build plan, optimize it for parallel agents without being asked. If parallel won't help, say so in one line and go solo.

**The plan.** Any plan that will use more than one agent must include this table before I approve it:

| Agent | Job | Files it owns | Waits for | Done when |
|---|---|---|---|---|

- Show what runs in parallel and who owns which files. No file has two owners.
- Settle anything shared (a contract, a common file) first, before agents start.
- Split until the pieces stop being independent. If one agent's job is much longer than the rest, split that job too.
- End with who merges and who reviews. The reviewer is a fresh agent, not a builder.

**The build.** Once I approve that plan, builder agents may start their own helpers without asking:
- Use helpers for independent pieces, including a pile of small jobs (batch them). Don't hand off a single quick fix: briefing and checking a helper takes longer than doing it.
- Each helper owns its own files. One level deep: helpers don't start helpers. Max 4 at a time per builder.
- Helpers get their builder's limits, and never publish, push, delete or message anyone.
- The builder checks its helpers' work and reports what was and wasn't tested.
- Copy "The build" rules into every builder's brief; don't assume the agent has read this file.
