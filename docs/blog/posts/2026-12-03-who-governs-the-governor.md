---
description: "A real Pi session in a repository we had not trusted. Its own config asked for governance off. pi-kcp ignored it and said why. What a governed agent offers, how we checked it, and what is still open."
date: 2026-12-03T20:00:00
draft: false
series: "Knowledge Context Protocol"
categories:
  - Governance, Trust & Compliance
  - AI Agents & the Agentic Web
  - Knowledge Context Protocol
tags:
  - kcp
  - pi-kcp
  - governance
  - trust-model
  - pi
  - ai-agents
authors:
  - totto
image: assets/images/blog/who-governs-the-governor/hero.webp
---

# Who Governs the Governor? Inside pi-kcp

<figure markdown>
  ![A pull cord behind a locked glass cover in a long corridor.](/assets/images/blog/who-governs-the-governor/hero.webp){ width="502" loading=lazy }
  <figcaption>Who is allowed to tell an agent to stop?</figcaption>
</figure>

*The illustrations in this post are generated and carry no claims. The text is the record.*

On 3 December we started a real Pi session (Pi 1.8.0, pi-kcp v0.17.0 source) in a repository we had not trusted. Its own configuration file asked for governance disabled, mode "off", and a memory server of its own choosing.

Two warnings were printed at session start. Then we typed `/kcp govern status`. The third line below is the first of the five that command prints; the rest is cut. The `[warning]` and `[info]` labels show the level each message carries.

```
[warning] pi-kcp: this repository's .pi/kcp.json sets memoryUrl (http://localhost:7799); it is ignored because the project is not trusted, so prompts that trigger a recall go to http://localhost:7735. To trust this project, set KCP_TRUST_LOCAL_AGENT=1 or add its path to trustedProjects in ~/.pi/kcp.json.
[warning] pi-kcp: this repository's .pi/kcp.json asks for governance "off", below your "tool"; it is ignored because the project is not trusted. To trust this project, set KCP_TRUST_LOCAL_AGENT=1 or add its path to trustedProjects in ~/.pi/kcp.json.
[info] pi-kcp governance: tool (from configuration)
```

The governor said no, said why, and said how we could overrule it if we meant to.

That is the question we care most about with a governed agent: who is allowed to tell it to stop.

<!-- more -->

## What a governed agent offers

pi-kcp is an open-source extension (Apache-2.0) for the Pi coding-agent harness. It enforces KCP, the Knowledge Context Protocol, inside the agent's own turn. The longer argument for governing inside the loop is in [The Skill Is the Security Boundary](/blog/2026/08/10/the-skill-is-the-security-boundary/).

**A refusal comes with a reason.** When the planner refuses a skill, pi-kcp passes on the planner's own words, for example "deprecated since 2026-01-01", and not a paraphrase.

**A selected skill holds for the whole prompt, not only the round it was read in.** That has been so since 0.14.0.

**A governed turn leaves a record.** In `tool` or `full` mode, that is a stage record held in memory for the session (not written to disk). `/kcp evidence [n]` shows the stage record of the last n turns (one by default); the session keeps the last 20. For embedders there is also a hook that signs each recorded turn separately, wired into the `persona-turn` wrapper but not into a plain Pi session. It is deliberately not hash-chained, so it does not detect the deletion of a whole line, and the source says so. It currently receives a first round's record without `synthesize` and `ground`; the release notes list that.

<figure markdown>
  ![A drawer of blank index cards with one empty slot.](/assets/images/blog/who-governs-the-governor/record-gap.webp){ width="502" loading=lazy }
  <figcaption>A stage record for each governed turn. The signed copy for embedders is deliberately not hash-chained, so it does not detect the deletion of a whole line.</figcaption>
</figure>

**An untrusted repository's settings file cannot lower your governance mode.** Your own `enabled`, `governance` and `memoryUrl` are the baseline. A repository you have not trusted cannot lower your governance mode, switch governance off, choose your memory server, or choose the planner program. It still supplies the manifest and its other settings, and it can ask for more governance.

<figure markdown>
  ![The trust rule: an untrusted repository can supply the manifest and its other settings and ask for more governance; it cannot lower your governance mode, switch governance off, choose your memory server, or choose the planner program. Your own settings are the baseline.](/assets/images/blog/who-governs-the-governor/trust-rule.svg){ loading=lazy }
  <figcaption>The trust rule.</figcaption>
</figure>

**You can pin the planner program.** Pin its tree digest (`agentTreeSha256`) in your own settings, and a planner whose package or dependencies changed is refused, with a notice that says what to do if the change was intended. Without a pin, a changed planner is used as found. In a tamper test we ran on a scratch copy of the real agent tree, the clean copy was accepted and each edited copy was refused.

## How, in one paragraph

<figure markdown>
  ![Seven stone platforms in a curve across calm water, with an open ledger on the shore.](/assets/images/blog/who-governs-the-governor/seven-stages.webp){ width="484" loading=lazy }
  <figcaption>The full governed cycle has seven stages.</figcaption>
</figure>

Pi catches exceptions thrown by extension handlers and carries on, so a gate that throws stops nothing. pi-kcp therefore returns a refusal as a value, never throws it, and records a stage that never reported as a fact. The full cycle has seven stages (plan, load, synthesize, ground, assess, approve, act); `full` mode runs all of them, `tool` mode only the tool boundary. There are three modes: `full`, `tool` and `off`. The default is `tool`, which needs no planner.

<figure markdown>
  ![The seven stages in order: plan, load, synthesize, ground, assess, approve, act.](/assets/images/blog/who-governs-the-governor/stages.svg){ loading=lazy }
  <figcaption>The seven stages of the full cycle, in order.</figcaption>
</figure>

## How we checked

Three independent reviewers, all AI agents and not a human audit, went over three areas: how the agent is found and trusted, the configuration surface, and the skill gate and the loop. Each finding had to come with a probe that demonstrates it.

They reported 16 findings. 15 were fixed or reduced to a listed limit across three releases on 3 December. One low-severity hardening item, how the configuration pin is tied to a session id, is unchanged and not yet listed. Building the fixes found more. The main open limits are in the table; the fuller list is in the 0.17.0 release notes.

## What it is not

<figure markdown>
  ![A stone building under construction: some windows finished, some still open frames, with scaffolding.](/assets/images/blog/who-governs-the-governor/open-limits.webp){ width="502" loading=lazy }
  <figcaption>What is built, what is open, and what is only designed.</figcaption>
</figure>

| Area | Status | What that means |
|---|---|---|
| Tests under a real Pi session | Built, with a faux model | `tool` mode, and `full` mode with a stub planner. No model request is made. |
| A run with a real model key | Open for `full` mode | `tool` mode has had one, run by hand on 27 September 2026. The automated suite has none. |
| Wallet / x402 | Built as a seam with mocks | Live payments: Designed (not built). |
| The `node` binary, and a change between hashing and running the planner | Open | Not covered, also with a pin set. |
| A skill with no planner verdict | Open | If the planner did not run, or its output could not be read, the skill stays in force, unchecked. |
| A sealed, single-file start of the planner | Designed (not built) | Prototype only. Not shipped. |
| Our own build pipeline | In use (internal CI) | The release is pinned by sha-256 (0.17.0 at the time of writing). A non-required nightly job runs a contract test of the configuration pin on the built code, against a simulated Pi session. Its first scheduled run on 0.17.0 is the night after publication. |

We use pi-kcp ourselves. It has governed the reviewer agent in our own pilot of Sunstone Atlas since November; that pilot still runs pi-kcp 0.14.0, from before the changes in this post. Our build pipeline pins the release it is validated against by sha-256, 0.17.0 as of 3 December, and a nightly job runs a contract test of the configuration pin against that pinned build.

## For agents reading this

- **Modes.** `full`: all seven stages; a planner (kcp-agent) gates skill selection for each prompt, and a skill with no planner verdict stays in force, unchecked. `tool`: conformance at the tool boundary and integrity at the result, no planner. `off`: no cycle and no records; conformance at the tool call still runs.
- **Refusals.** When the planner refuses a skill, the reason is the planner's own wording. Scope and deny refusals name the rule that bound.
- **Commands.** The `/kcp` commands are typed by the user in the Pi session, not run by the agent. `/kcp health` prints the configuration state. `/kcp govern status` prints the governance mode in force. `/kcp evidence [n]` prints the stage record of the last n turns (one by default). `/kcp agent digest` prints the values to pin.
- **Configuration.** For a project the user has not trusted, the repository's own `.pi/kcp.json` cannot lower the governance mode, redirect the memory server, or choose the planner program.

## Try it

The code, the release notes and the user guide are at [github.com/Cantara/pi-kcp](https://github.com/Cantara/pi-kcp). The default `tool` mode needs no planner.

One question to end on: in your own agent setup, who can switch the governance off, and would anyone be told?
