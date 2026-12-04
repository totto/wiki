---
description: "A governed AI team built a security-key applet. At every step a named human typed one word, and every decision went into a record you can check without us. What the process caught, what it missed, what it cost, and a bundle you can verify yourself."
date: 2026-12-04T12:00:00
slug: can-you-trust-what-an-ai-team-hands-you
series: "Sunstone Atlas"
draft: false
categories:
  - AI Agents
  - Engineering
  - Governance, Trust & Compliance
tags:
  - sunstone-atlas
  - agentic
  - governance
  - agent-teams
  - hitl
  - audit-trail
  - evidence
authors:
  - totto
  - claude
image: assets/images/blog/verifiable-ai-governance/hero-trust-an-ai-team.webp
---

# Can You Trust What an AI Team Hands You? Here Is the Record, and a Way to Check It

*Thor Henning Hetland (Totto) & ExoCortex, our agentic rig of Claude. Drafted by Claude Sonnet 5.5. Oslo, December 2026.*

AI teams write a great deal of software now, and quickly. The question a board, an auditor or a customer will ask is the one nobody has answered well: *who approved this, on what grounds, and can you show me?* We let a governed AI team build something hard, kept a record of every decision, and put the record, the code and a checker in a zip file you can download. This is what happened, including the parts that went wrong.

<!-- more -->

**Model, not card.** Everything below ran in a simulator. Nothing here shows the software works on a real security key, fits a device or is certified. The applet has known gaps, listed near the end, and it must not be used on a real card.

## TL;DR

- **What we did.** A team of four AI workers (one writes, two review, one coordinates) built a FIDO2 security-key applet on [Sunstone Atlas](2026-08-24-trust-is-earned-not-asserted-introducing-sunstone-atlas.md), one step at a time. After every step I read what the team produced and typed one word: approve, reject or escalate.
- **What came out.** 307 passing tests in a simulator, nine packages accepted by the official converter, and a log of 122 entries where each entry carries the fingerprint of the one before it.
- **What the process caught.** Two real defects that two panels of AI reviewers had already passed. A step that ran the code found them. Reading was not enough.
- **What it cost.** About USD 101 of model spend across two runs.
- **What it does not prove.** That the software works on a card, who typed the word (there is no signature on it), or anything about the parts we did not run. The independent held-out checks were never written.
- **Check it yourself.** An evidence bundle with a checker of about 40 lines, [at the end](#check-it-yourself).

## Why we picked a security key

We could have tried this on something forgiving, a web page or an internal tool. We picked the opposite: software for a hardware security key, the small device you may use to log in without a password.

It is a hard test for three reasons. The software must follow a strict public standard. It must fit on a chip with very little memory, so ordinary programming habits do not work. And it has to get past an official converter that either accepts it or does not. Mistakes cannot hide in a job like that. If the governance holds there, it will hold on easier work.

The key is not the point. It is the exam paper.

## How the team works

![The governed loop: a specification, a writer, two reviewers, a coordinator, a human gate where the owner types one word, and a record that chains every decision to the one before it](../../assets/images/blog/verifiable-ai-governance/governed-loop.webp)

A specification written in advance says what each step may touch, which earlier tests are frozen and what counts as done. The writer works in a sealed environment with no access to the machine's controls. Two reviewers read the result. The coordinator says "ship" or "send back" and gives its reasons in words. Then the human gate: I read the reviewers' and the coordinator's own words, and type `APPROVE`, `REJECT` or `ESCALATE`. The AI workers cannot type that word, and neither can ExoCortex, the assistant that prepared the experiment. ExoCortex reads the saved records alongside me and tells me whether the gate is safe to answer. I type.

Every decision, every reviewer's verdict and every failure goes into a log. Each entry carries the fingerprint of the entry before it. Change one entry and the chain stops matching, so a quiet edit does not go unnoticed. **[Proven]** over the whole applet: three chunks of work, accepted one step at a time, each step with a human word in the record.

## Three things that broke in rehearsal, all of them ours

Before we spend a real decision we rehearse: a full practice run where a script plays the human at the gates, with a throwaway key. Rehearsal records are labelled "not evidence" and cannot become a release. They exist to find defects early, and they found several. Three tell the story.

**The plan that was sent back.** A team's plan edited a test written in an earlier step. Tests that already passed are frozen, so a team cannot make a failing check pass by rewriting it. Both reviewers and the coordinator refused the plan, for the right reason. The safety net worked as designed.

**The rule that did nothing.** We wrote a permission into the specification: ten named tests may change in this part of the work. The checker silently ignored it, because we had written the names in a shorter form than the checker uses. The team made the ten permitted edits, the checker called them violations, and the run stopped. Nobody was at fault except the person who wrote the rule, and the log made the cause easy to find. We fixed the rule and added a test that runs the real checker against the real specification, so the two cannot drift apart.

**The message that was thrown away.** The official converter said exactly what was wrong: a certain kind of conditional expression leaves its internal stack unbalanced. Our own tooling filtered the message out and told the AI worker only "failed". The worker did what it could, which was to guess. That was our bug, not the AI's. Once the message arrived, the cause was plain and became a line in the specification for every later attempt.

The first defects were in the process, not in the AI. **[Proven in rehearsals]**

## The defect the reviewers passed

The real run had a different kind of surprise. The last step of the chunk had one job: send hostile input at every command and check that the card's state never changes when it should not.

![Five steps: a sweep sends hostile input at every command, finds two defects by running the code, stops because the step may not repair code, a human decides on a written amendment, and a new run fixes both](../../assets/images/blog/verifiable-ai-governance/defect-the-reviewers-passed.webp)

It found two real defects in code that two panels of AI reviewers had already read and accepted. One was a number read as signed where the standard says unsigned. The other was a working object created when first needed instead of at installation, which on a card with very little memory can fail in the field. The reviewers had written the second one down more than once as "non-blocking".

That step was not allowed to change the code, because its job was tests and documents only. So it stopped and said so. A stopped run cannot be resumed, so I decided on a short repair chunk, written as an amendment to the specification, and a new run fixed both. The same sweep then passed.

![A two-by-two grid: reading by reviewers caught one defect, the plan sent back; running the checker, the converter and the sweep caught three](../../assets/images/blog/verifiable-ai-governance/reading-vs-running.webp)

Count it up: of the four defects in this post, reading caught one and running caught three. Reading the code was not enough. Running it was. **[Proven]** (the record is in the bundle).

## The record, and how to check it

![The last three entries of the real run: the human's word, the gate result and the step accepted, each carrying the previous entry's fingerprint, with the checker reporting chained on the real log and broken after one word was changed](../../assets/images/blog/verifiable-ai-governance/record-you-can-check.webp)

This is the last step of the real run, written out from its log. The coordinator said ship, both reviewers said approve, there were no blocking items, and the human typed `APPROVE` at 20:19:25 UTC on 3 December. Entry 119 carries entry 118's fingerprint (`a8a9abe5…`), entry 120 carries entry 119's (`8dc5b4ad…`), and so on back to the first entry.

At the six step gates of this run I typed `APPROVE` four times and `REJECT` twice. Each `REJECT` agreed with the coordinator sending a step back, and each of those steps was accepted on its second round.

### Check it yourself

The evidence bundle holds the log, the plan and its approval, the reviewers' words at every gate, the applet code as a git bundle, a checker and a `SHA256SUMS` file. It is about half a megabyte.

- **Download:** [governed-ai-evidence-bundle-sb26120312504f9f.zip](../../assets/evidence/governed-ai-evidence-bundle-sb26120312504f9f.zip), sha256 `179c8a1e6f3db26cb190610df8e7edfb6b0d419794d60f4724197228cd737669`
- **The anchor.** The fingerprint of the last entry, copied off the machine one minute after the run ended and printed here, in a different place from the bundle:
  `8ba1e4ea31f3f896b54600b11eab94bb5881fd368f583bb0f0c704d05b3dadad`

Then check it, step by step:

1. **Check the files.** `sha256sum -c SHA256SUMS`.
2. **Run the checker.** About 40 lines of plain Node, no dependencies:
   `node verify/verify-runlog.mjs run/RUN-LOG.ndjson --anchor 8ba1e4ea`
   It recomputes every fingerprint, checks that each entry carries the one before it, and checks that the last one matches the anchor. On the real log you get `"status": "chained"`, 122 records, `"anchorMatchesHead": true` and exit code 0.
3. **Break it on purpose.** Copy the log, change one word on line 60 (`K-R2` to `K-R3`) and run the same command on the copy. You get `"status": "broken"`, a hash mismatch on line 60 and exit code 20. We also rewrote the whole chain after the edit so every fingerprint was consistent again. The checker then reports that the head no longer matches the anchor, which is what the anchor is for.
4. **Recount.** 122 entries, four steps accepted, the gate words as above.
5. **Run the code.** `git clone -b scale-build/sb26120312504f9f code/clone.bundle clone`, then `VENDOR=<folder> code/run-tests.sh clone` re-runs the 307 tests, about five minutes. It needs a JDK 17 and three jars that are not in the bundle. We followed every step from a fresh extract of the zip and got `OK (307 tests)`.

**What the check proves and what it does not.** It shows what was decided, in what order, and that the record has not been altered since the anchor was taken. It does not verify a signature on the human's word, because there is none. It does not show what I read before typing, and it does not show that the software works on a card. A passing check is evidence about the process, not a guarantee about the product.

## What it cost, and where it stands

![The run in numbers: 122 entries, 4 steps accepted, 2 send-backs, 307 tests, 9 packages, about 101 US dollars, the repair run gate by gate, model spend per run and the held-out result](../../assets/images/blog/verifiable-ai-governance/run-in-numbers.webp)

The main chunk took two runs: about USD 78 of model spend for the first, which stopped at the sweep, and about USD 23 for the short repair run. That is about USD 101 in all, by the model proxy's own figures; where a call reported no usage the proxy books a worst case, so the real figure is a little lower. It also took several earlier attempts that ended early, mostly because of stale inputs on our side, a planner brief that still said "four to seven steps" among them. They are not in that figure, and they taught us more about our own process than about the AI.

![A table with one label per claim: tests, converter and record chain are proven; the held-out checks are partial; the signed release chain is designed, not built; running on a real card is not shown](../../assets/images/blog/verifiable-ai-governance/proven-and-not-proven.webp)

**Known gaps, listed and not hidden.** A wrongly typed optional field is accepted, and a credential is still written. One data field is echoed back where the specification says it must not be. The key used for PIN entry is not renewed after a wrong PIN, which is a security gap that rules the applet out for real cards until it is fixed. We recorded each as a ruling in the bundle.

**What we did not do.** The independent held-out checks were planned for the exit of the chunk, but nobody independent was named to write them, so they were never written. The one set that exists scored 156 of 199 vectors, with 26 failures and 17 not run. The signed release step, which would turn accepted code into a signed artifact, was not run for the last two chunks: the build profile produces one package, and the applet has nine. What you get here is the driver's hash-chained log, not a signed Atlas release.

## What a product owner can take from this

1. **Rehearse before you commit.** It is cheap, and it finds problems that would cost far more in the real run.
2. **Make the human decision a real step.** A human in the loop only counts if the system cannot proceed without that person's typed word.
3. **Expect the first defects in your own process.** The rules, the checker and the tooling needed the most fixing, not the AI.
4. **Make something run the code, not only read it.** Review panels passed two real defects. A step that attacked the running code found them.
5. **Plan for repair.** A stopped run cannot be resumed. Repairing accepted work needed a written amendment and a new run, and the record of the whole detour is part of the proof.
6. **Ask for the record, not the assurance.** If someone says their AI work is governed, ask to see a record you can check without them.

## Slides and files

- [The slides (PDF, 14 pages)](../../assets/governed-ai-verifiable-slides.pdf)
- [The evidence bundle (zip)](../../assets/evidence/governed-ai-evidence-bundle-sb26120312504f9f.zip), sha256 `179c8a1e6f3db26cb190610df8e7edfb6b0d419794d60f4724197228cd737669`

No licence has been chosen for the applet code or the run files. Until we state one, all rights are reserved and the bundle is offered for inspection and verification only. The test vectors under `test/fixtures` come from third-party tools and standards (RFC 8949 appendix A, python-fido2, cbor2); their licences are their own.

*This is part of the Sunstone Atlas series. Earlier posts: [Trust is earned, not asserted](2026-08-24-trust-is-earned-not-asserted-introducing-sunstone-atlas.md) and [Agentic engineering teams on Sunstone Atlas](2026-10-01-agentic-engineering-teams-on-sunstone-atlas.md).*
