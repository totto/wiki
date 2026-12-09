---
description: "KCP signatures were hard-wired to one algorithm. Making them post-quantum ready took two steps: first make the protocol stop caring which algorithm it uses, then add a real ML-DSA-65 + Ed25519 hybrid. The cryptography was the easy part. The bookkeeping was where every bug lived."
date: 2026-12-09T14:23:00
draft: false
series: "Knowledge Context Protocol"
categories:
  - Knowledge Context Protocol
  - Governance, Trust & Compliance
tags:
  - kcp
  - post-quantum
  - cryptography
  - trust
  - ai-security
  - supply-chain-security
  - open-source
authors:
  - totto
  - claude
---

# One Mandatory Algorithm Is the Risk: How KCP Signatures Became Post-Quantum Ready

![KCP's layered architecture: application, protocol, and cryptographic layers, with the cryptographic layer marked decoupled and post-quantum ready](/assets/images/blog/one-mandatory-algorithm-is-the-risk-how-kcp-signatures-became-post-quantum-ready/slide-01-architecture-overview.png)

In December 2026 two signals about Ed25519 arrived in the same month, and I maintain a protocol whose entire signing story was Ed25519.

The first was an NSA advisory in the CNSA 2.0 line that, as it reached me, flags EdDSA. I have to be careful here: I have not read the primary text. The RFC we wrote in response cites the advisory as a motivating input and labels it *unverified*, because every attempt to fetch it failed. The second signal is better sourced but still thin. OpenSSH's release notes name a hybrid scheme, `ssh-mldsa44-ed25519`, first as experimental and then as enabled. One secondary report on the December change says that hybrid moved to the front of the signature preference order and that the default generated key type became ECDSA P-384, in changes that had not reached a stable release when we checked.

What I cannot tell you is *why*. There are two readings. One is the familiar one: quantum computers are coming, migrate on schedule. The other is that something more specific and classical is behind it. A default that moves to a larger classical curve, and not only to a post-quantum scheme, is the kind of detail that feeds the second reading. That inference is mine, it is contested, and nothing I have verified settles it.

The instinct in that situation is to wait for certainty. I think that is the wrong instinct for a protocol maintainer, and the reason is not urgency. It is that I did not need to know which reading was true to see what was wrong with my own protocol.

<!-- more -->

---

## Why this was always KCP's problem

KCP manifests are signed. The [Knowledge Context Protocol](https://github.com/Cantara/knowledge-context-protocol) trust model, built up over the releases this series has covered, rests on a detached signature over `knowledge.yaml`, an allowlist of keys, and a render pipeline that fails closed. Until this work, the trust RFC named EdDSA as "the mandatory-to-implement JWS algorithm." One algorithm, written into the spec in the present tense.

That sentence is the exposure. Not Ed25519 itself. If the algorithm is fine for another twenty years, a protocol that can only express one algorithm has still made a bet it cannot unwind without a breaking change. If the algorithm is not fine, for quantum reasons or classical ones, every manifest ever signed has the same single point of failure and there is no field in the envelope to say otherwise.

We had also just been shown what hard-wiring does to implementations. Earlier in December we fixed a defect in which two of our own verifiers selected the verification algorithm by looking at the *key type* instead of at the algorithm the signature envelope declared. The TypeScript bridge was fixed in 0.32.6 and the CLI renderer in 0.32.8. When a protocol only has one algorithm, "which algorithm is this?" is a question nobody is forced to answer carefully, and so two independent pieces of code answered it carelessly in the same way.

![External signals in December 2026 — an unverified NSA advisory and OpenSSH's release notes — against KCP's internal exposure: EdDSA as the mandatory-to-implement JWS algorithm, a single point of failure with no field in the envelope to say otherwise](/assets/images/blog/one-mandatory-algorithm-is-the-risk-how-kcp-signatures-became-post-quantum-ready/slide-02-external-signals-vs-internal-exposure.png)

So the plan had two tracks, in a deliberate order:

- **Track A (RFC-0032, Signature Envelope and Algorithm Registry):** make the protocol stop caring which algorithm it uses. No new cryptography at all.
- **Track B (RFC-0033, Hybrid Post-Quantum Signature Registration):** register one real post-quantum hybrid into the slot Track A created.

Picking the "right" post-quantum algorithm fast was never the fix. If we had bolted ML-DSA onto a protocol that still assumed one algorithm, we would have rebuilt the same exposure with larger signatures.

---

## How, chapter 1: a protocol that does not care (Track A)

### Gates before the design

Before the RFC merged, three small pull requests went in as gates, and two of them are worth describing because they set the tone for everything after.

The first finding was in our own documentation. The conformance README claimed the TypeScript bridge ran the shared serving-conformance suite. It did not. Neither of the test files it named reads the shared fixtures, and the standalone runner script that did exist "was never run by any workflow or test command." Writing the real test surfaced a genuine divergence: on the `content-hash-mismatch` fixture, the TypeScript bridge refused to start at all, where the Python bridge, the Java bridge and the CLI all start normally and refuse only the one read whose hash does not match.

The second was a Python verifier whose documented contract was "never raises." It caught `InvalidSignature`, `ValueError` and `TypeError`. Hand it a key whose algorithm OID the crypto library does not recognise at all, and the library raises `UnsupportedAlgorithm`, which was not on the list. To be precise about severity: the one existing caller already catches `Exception` broadly, so this would have surfaced as a worse error message, not a crash. It is still exactly the input an algorithm-agile protocol is about to start seeing on purpose.

Both findings have the same shape: a claim of coverage that nobody had executed. Hold that thought.

### The registry

RFC-0032 withdraws the JWS framing and replaces "the algorithm" with a registry. Each row names an algorithm and the *construction* that verifies it; the existing path becomes the `EdDSA` row with the `ed25519-pure` construction. The envelope declares its algorithm, the verifier looks that name up, and the row decides what runs. The key type no longer gets a vote. That closes the December algorithm-confusion defect structurally (it is threat T12 in the RFC) instead of by patching each verifier.

![Before: a verifier checks the key type, then runs Ed25519. After RFC-0032: the envelope declares its algorithm, the registry row looks up the name, determines the construction, and dispatches — the key type no longer gets a vote](/assets/images/blog/one-mandatory-algorithm-is-the-risk-how-kcp-signatures-became-post-quantum-ready/slide-04-registry-before-after.png)

The envelope also gains `additional_signatures`, so a manifest can carry more than one signature. That field is what makes migration possible without a flag day.

The discipline that matters most is a three-way outcome. A candidate signature is *verified*, *failed*, or *unsupported*, and the last two must never be confused:

- **failed** means: I know this algorithm, I ran it, the signature is wrong.
- **unsupported** means: I cannot run this algorithm here, so I am making no cryptographic statement at all.

A verifier that reports `failed` when it means `unsupported` tells an operator their publisher's key is bad when the truth is that their runtime is old. A verifier that does the reverse is worse. Fail closed only works if the verifier is honest about *which* closed it is.

![A candidate signature resolves to one of three honest outcomes: verified (I know this algorithm, I ran it, it is correct), failed (I know this algorithm, I ran it, the signature is wrong — alert: publisher's key is bad), or unsupported (I cannot run this algorithm, I am making no cryptographic statement — alert: operator's runtime is old)](/assets/images/blog/one-mandatory-algorithm-is-the-risk-how-kcp-signatures-became-post-quantum-ready/slide-05-verified-failed-unsupported.png)

The shape of the dispatch, as a sketch (this is the pattern, not the literal source):

```ts
// One map. Dispatch reads it. Capability detection reads the same map.
const CONSTRUCTIONS: Record<string, Verifier> = {
  "ed25519-pure": verifyEd25519Pure,
};

function verifyCandidate(row: RegistryRow, key, sig, bytes): Outcome {
  if (!isConstructionImplemented(row.construction)) return "unsupported";
  return CONSTRUCTIONS[row.construction](key, sig, bytes) ? "verified" : "failed";
}
```

Those few lines look too obvious to get wrong. Chapter 3, below, is about how all three implementations got a version of them wrong.

Track A landed as conformance scaffolding first (the registry file and shared vectors), then the Python, Java and TypeScript implementations, then a set of 11 shared "parity lock" serving fixtures that all runners must agree on, then promotion into SPEC.md as conformance rules C23 to C25. The merged pull requests span a little over three hours on 8 December, on top of a design document and two adversarial reviews of the RFC draft. One small bug shows why the parity fixtures earn their keep: TypeScript treated `additional_signatures: []` as malformed. We fixed it, and then review of the parity fixtures found the identical bug in Java.

### The war story: we broke our own main with our own protocol

The KCP repository dogfoods KCP. Its RFCs and its spec are declared as units in the repo's own `knowledge.yaml`, each with a `content_hash`, and a consistency test fails the build if any digest is stale.

RFC-0032 amends four earlier RFCs. The pull request that merged the draft edited their text. It did not refresh their hashes. Main went red:

```
AssertionError: stale digests — run kcp sign --update-hashes:
rfc-0004, rfc-0018, rfc-0019, rfc-0022
```

![The war story: breaking main by proving the protocol works. The KCP repository dogfoods KCP; RFC-0032 edited older specs, the pull request merged, but the authors forgot to refresh the hashes, and main went red immediately. Lesson: the mechanism designed to verify integrity successfully failed our own integrity check — if your repository signs its own documentation, editing is a two-step operation](/assets/images/blog/one-mandatory-algorithm-is-the-risk-how-kcp-signatures-became-post-quantum-ready/slide-14-war-story-main-broke.png)

I enjoy this one. The RFC that redesigns how we verify integrity was the change that failed our integrity check, and the error message told us exactly which command we had forgotten. The mechanism from the [v0.18 post](2026-06-12-kcp-0.18-unit-integrity.md) did its job on its own authors. The hotfix recomputed exactly the four stale digests (no signing key needed for that step) and noted that the detached signature over the manifest was now stale against the new bytes and had to be re-signed by the signing workflow on push.

The lesson is small and durable: if your repository signs its own documentation, editing a spec is a two-step operation, and the second step has to be in the checklist, not in someone's memory.

---

## How, chapter 2: the real algorithm (Track B)

RFC-0033 registers one hybrid: `ML-DSA-65-Ed25519`. A hybrid signature here has an ML-DSA-65 component *and* an Ed25519 component, and it verifies only if both do.

### A reason that did not survive checking

The choice of ML-DSA-65 originally came with two reasons. The first was security margin. The second was ecosystem alignment: that ML-DSA-65 matched OpenSSH's December choice and the direction of the JOSE draft.

The second reason was wrong. When the claim was checked for the RFC, both had chosen ML-DSA-**44** with Ed25519. OpenSSH's scheme is `ssh-mldsa44-ed25519`, and no ML-DSA-65 scheme appears in its release notes. `draft-ietf-jose-pq-composite-sigs-07` pairs Ed25519 only with ML-DSA-44. The RFC records this under the heading "A reason that was given and does not survive checking," and both review passes independently re-derived the same fact from primary sources instead of trusting the draft. Neither reviewer resolved it. They sent it back to me.

I kept ML-DSA-65. The RFC's wording is that the choice was kept "for the margin alone — not for ecosystem alignment, which this RFC no longer claims." What stands:

- ML-DSA-65 is NIST security category 3; ML-DSA-44 is category 2. (The RFC is candid that this is taken from FIPS 204 and was not re-read for the draft.)
- The cost is size: 3373 against 2484 signature bytes, and 1984 against 1344 key bytes.
- Size does not matter much for a detached file that is verified once per start or render.

![A side-by-side of the KCP choice against the ecosystem standard: ML-DSA-65 (category 3, 3373-byte signature, 1984-byte key) against OpenSSH and JOSE's ML-DSA-44 (category 2, 2484-byte signature, 1344-byte key) — the RFC originally claimed ecosystem alignment, adversarial review proved that false, and the choice was kept for the margin alone](/assets/images/blog/one-mandatory-algorithm-is-the-risk-how-kcp-signatures-became-post-quantum-ready/slide-07-ml-dsa-65-vs-44-comparison.png)
*The "1984 bytes" key-size figure is the raw concatenated key after stripping the 21-byte SPKI prefix (full encoded key is 2005 bytes; the ML-DSA-65 component alone is 1952 bytes) — RFC-0033 §3/§4.1 has the exact byte accounting.*

And what it costs: a future tool built against OpenSSH's or JOSE's choice will need its own ML-DSA-44 support to interoperate with ours. That is a real trade of interop convenience for one category of margin, made knowingly.

I would rather publish the correction than the tidy version. A spec that says "we chose X because everyone else did" when everyone else did something different is a small lie that a careful reader will find, and after that they will not trust the parts that are true.

### AND means two calls you can audit

The hybrid is implemented as two verification calls, one per component, both required. It is not delegated to a single opaque composite primitive.

That is a choice about auditability. When the answer is "rejected," I want to be able to say which component rejected it, and I want a test that flips one bit in *only* the ML-DSA portion and another that flips one bit in *only* the Ed25519 portion, and see each rejected on its own. The independent probe on the signing work ran both of those isolation checks, and both passed.

![Two independent, auditable verification calls — an ML-DSA-65 component and an Ed25519 component — both required, feeding one AND gate to produce a verified hybrid signature; not one opaque composite primitive](/assets/images/blog/one-mandatory-algorithm-is-the-risk-how-kcp-signatures-became-post-quantum-ready/slide-06-and-gate-verification.png)

But two calls written by us could both be wrong in the same direction. So the Java work uses a cross-check that nobody on the project wrote: Bouncy Castle's own built-in composite signature implementation, run against all 26 test vectors under three different contexts, as a test oracle and never on the verification path. It agreed with the from-scratch two-call implementation every time. The registry row's byte lengths were cross-checked the same way.

### Floors are found by running, not by reading

Each implementation has a minimum library version, and the interesting part is how they were established.

| Runtime | Floor | How it was established |
|---|---|---|
| TypeScript | Node >= 24.8 | Probed: 24.8.0 passes, 24.7.0 does not |
| Python | `cryptography` >= 48.0.0 | Probed: 46.5.0 has no ML-DSA module; 47.0.0 reports it unsupported; 48.0.0 and 51.0.1 pass 26 of 26 |
| Java | Bouncy Castle >= 1.85 | Probed 1.84, 1.85, 1.87: all pass 26 of 26 |

Note the Java row. 1.84 also passed everything. The floor stays at 1.85 because that was the decision, and the RFC says plainly that the floor is a decision and not a probed minimum. I prefer that sentence to a table that implies more precision than we have.

![Runtime floors established by probing, not by reading documentation: Node ≥24.8 (24.7.0 silently fails), cryptography ≥48.0.0, Bouncy Castle ≥1.85 — the floor is a decision, not a probed minimum, and precision in documentation means distinguishing what the machine requires from what the maintainer chose](/assets/images/blog/one-mandatory-algorithm-is-the-risk-how-kcp-signatures-became-post-quantum-ready/slide-08-runtime-floors.png)

The producer side followed: `kcp keygen`, hybrid signing, and dual-signing with `--additional-key`, so a publisher can carry an EdDSA signature and a hybrid one on the same manifest while their consumers catch up. On the consumer side, an allowlist entry for a hybrid key creates a *quantum-safe pin* for its scope, and a `require_quantum_safe` policy can cap the trust tier when the deciding signature is not quantum-safe.

---

## How, chapter 3: what adversarial review actually caught

Both RFCs and most of the implementation changes went through adversarial review, usually two passes with different lenses. Here are the bugs I think are worth your time, because none of them is a cryptography bug. Each is a place where the code claimed a capability on the grounds that the code path exists, instead of on the grounds that it ran and worked.

![Pull quote: "The cryptography was flawless. The bugs were in the bookkeeping." Five failures discovered during adversarial review. None were math errors. All were capability-detection failures](/assets/images/blog/one-mandatory-algorithm-is-the-risk-how-kcp-signatures-became-post-quantum-ready/slide-09-cryptography-was-easy-part-quote.png)

### 1. A runtime that says yes and verifies wrong

This is why a version check is not capability detection. From RFC-0033:

> Node 22.23.5 (OpenSSL 3.5.9) imports an ML-DSA-65 key, reports its type as `undefined`, and ignores the `context` option: a signature made with an empty primitive context verifies when the Label is requested. Node 24.7.0 (OpenSSL 3.5.2) does the same and reports the key type as `ml-dsa-65`. A check on the key type passes there.

Read the second half again. On Node 24.7.0 the key imports, the key type looks right, and the runtime silently ignores the domain-separation context. Run the verification procedure there and it rejects every valid signature and *accepts* a signature that must be rejected. The capability table in the RFC shows 24.7.0 at 21 of 26 vectors including that false accept; 22.23.5 and 20.20.2 at 22 of 26.

So the capability check is a known-answer self-test, run once before first use, in three steps:

1. A positive vector verifies.
2. The same key and message, with the ML-DSA component signed under an *empty* context, must **not** verify.
3. The positive vector with one bit of the Ed25519 component changed must **not** verify.

Step 1 alone is what most "is this supported?" checks amount to. Steps 2 and 3 are the ones that catch a runtime that is present and wrong. If you take one thing from this post into your own code: a capability probe needs negative cases.

![Three doors a capability self-test must pass: door 1 opens on a valid signature (Node 24.7.0 passes this); door 2 must not open if the ML-DSA component has an empty context (Node 24.7.0 fails here, silently ignoring domain separation); door 3 must not open if the Ed25519 component is altered. Checking the key type or running one positive test is not capability detection — a true probe requires negative cases](/assets/images/blog/one-mandatory-algorithm-is-the-risk-how-kcp-signatures-became-post-quantum-ready/slide-10-bug1-three-doors.png)

### 2. The capability list that was not the dispatch table

In the Java implementation, `isAlgorithmImplemented` was backed by a hardcoded allowlist of construction names. The actual verification was dispatched by a `switch` somewhere else. Two lists, maintained by hand, describing the same thing. A reviewer caught it:

> ...wiring in a new construction (B3) could make capability detection report it as implemented just by adding a string to that list, with no self-test ever running.

Nothing was broken yet. The bug was one commit in the future, waiting for the first new algorithm, which was the whole point of the track. The fix was to delete the second list: one `CONSTRUCTIONS` map that dispatch goes through *and* capability detection reads.

### 3. The self-test that worked and that nobody asked

The TypeScript version of the same problem is better, because the pieces were all correct. The self-test existed. It correctly reported the hybrid as not implemented on Node 22. And `verifyCandidate` never consulted it. It dispatched straight into the construction whenever a map entry existed, ran real ML-DSA on a runtime that could not do it, and a validly signed vector came back `failed` instead of `unsupported`. The exact distinction the registry exists to preserve.

From the fix commit: "The self-test was never the gap. `verifyCandidate` simply never consulted it."

Two things I want to be straight about. First, local adversarial review did not catch this. Live CI on Node 22 did. Second, the Python and Java ports had already hit and fixed the same gap independently before this commit. Three languages, three implementations, one mistake. The fix made `isAlgorithmImplemented` delegate to the same function dispatch uses, "so the two can never disagree."

![Bugs 2 and 3, the dispatch disconnect: a hardcoded capability allowlist on one side, a dispatch switch statement on the other — two lists describing the same thing, hit independently across Python, Java and TypeScript. The fix: capability detection and dispatch logic both read a single CONSTRUCTIONS map, the single source of truth](/assets/images/blog/one-mandatory-algorithm-is-the-risk-how-kcp-signatures-became-post-quantum-ready/slide-11-bug2-3-dispatch-disconnect.png)

### 4. The flag that silently did nothing

Dual-signing takes `--additional-key` and `--additional-key-id`. At the exported library API, passing the id *without* the key fell through to the plain single-signature path:

```ts
// before
if (options.additionalKeyPath) { /* dual-sign */ }
// after
if (options.additionalKeyPath || options.additionalKeyId) { /* dual-sign */ }
```

plus an explicit `--additional-key-id requires --additional-key` error. Before the fix there was no error and no warning. The output was a valid EdDSA-only manifest that the caller could believe was dual-signed and quantum-safe. Only the opposite direction (key without id) had a test. A mutation-testing pass found it.

In a security tool, a silently ignored option is a false statement about the output. The same family of bug showed up in the renderer: when a render hit two trust-tier caps at once, the second overwrote the first in a single string field, so the operator saw `"reason": "signature_not_quantum_safe"` and never learned that the origin evidence was also only derived. No escalation, the tier was `known` either way, but information an operator needs was dropped. The field is a list now.

![The vulnerable and patched dispatch code side by side: before, only options.additionalKeyPath gated dual-signing, so passing the id without the key silently fell through to a plain EdDSA-only signature; after, either field triggers dual-sign handling, plus an explicit error when the pairing is incomplete. In security tooling, an ignored option is a false statement about the output](/assets/images/blog/one-mandatory-algorithm-is-the-risk-how-kcp-signatures-became-post-quantum-ready/slide-12-bug4-silent-flag.png)

### 5. The fixture that reasoned correctly and encoded the opposite

This is my favourite, and it is the most recent. A conformance fixture for a dual-signed, trusted manifest has an `if_unsupported` block: what a runner should expect on a runtime that cannot verify the hybrid. It was written as:

```json
{ "server_startup": "ok", "signature_tier": "trusted" }
```

The same as the supported case. That is wrong, and the RFC says why. The fixture's origin carries a quantum-safe pin, and of the pin RFC-0033 says:

> It is created by the entry's place in the registry, not by what the runtime can verify. A runtime that cannot verify the algorithm still sees the pin, and fails.

On a runtime without the hybrid, the only verified signature is the EdDSA one, the pin is not satisfied, and the correct expectation is `"server_startup": "refused"`, `"signature_tier": "failed"`.

Here is the part that stings. The fixture's own prose note had already described this asymmetry, in English, correctly. Then it concluded the case was "not exercised by this run because every runner in this suite ... already implements the algorithm." The CLI's own test matrix includes Node 20 and 22. They do not implement the algorithm. CI failed the fixture in the CLI's jobs. CI caught it, not review.

The assumption "this branch never runs here" is the capability claim again, this time made by a test author about the test environment. The hotfix for the dual-sign tests was the same thing from another angle: tests that generated real ML-DSA keys as fixtures and therefore died on Node 22 before reaching the assertion they were written for.

![A conformance fixture whose own prose correctly reasoned through a quantum-safe-pin edge case, then encoded the opposite outcome in its structured expected.json: a pinned origin must refuse on an unsupported runtime, not silently pass. The assumption "this branch never runs here" is a false capability claim made by a test author about the environment — CI caught the failure, proving the design worked](/assets/images/blog/one-mandatory-algorithm-is-the-risk-how-kcp-signatures-became-post-quantum-ready/slide-13-bug5-blind-fixture.png)

---

## What is still open

Honest labels, as of publishing (9 December 2026):

- **The conformance scenarios in item 5 merged last**, after the CI-caught fix the fixture's own prose had already reasoned through. All of Track A and Track B's envelope, registry, verification, key generation, hybrid signing, dual-signing, quantum-safe pin, and cross-language conformance work described above is merged to `main`.
- **Promotion of RFC-0033 into SPEC.md and a tagged release are the only remaining steps**, and as of this writing they had not landed. Check the changelog for what actually shipped in which version, not this paragraph.
- **Startup policy on a stale content hash.** The TypeScript bridge now matches the other three runners: start, and refuse the one read. But whether a bridge should refuse to start entirely is a real fail-closed versus fail-partial-open policy question, and the pull request that aligned the behaviour said in its own text that the decision was still mine to record.
- **If you are on Node 20 or 22, the hybrid is `unsupported` for you.** That is the designed behaviour, not a bug, and it interacts with pins exactly as item 5 describes: a pinned origin will refuse on a runtime that cannot verify the hybrid.
- **ML-DSA-65 is not what OpenSSH and the JOSE draft chose.** Decided, documented, and still a cost.
- **The Java floor could probably be lower.** We did not pursue it.
- **The motivating advisory remains unverified by us,** and the quantum-versus-classical question from the top of this post remains unsettled.

---

## Back to December

I started with two signals I could not fully verify and a question I still cannot answer: what is actually behind them. I notice now that the work never needed the answer.

If the trigger is quantum and distant, KCP has a registry, a hybrid, and a migration path that lets publishers dual-sign while consumers upgrade. If the trigger is classical and closer, it has the same things, and the pin lets a consumer say "for this origin, an Ed25519 signature alone is no longer enough." If the next surprise is about ML-DSA, the fix is a registry row and an implementation, not a redesign. Waiting for certainty would have bought nothing, because the defect was never "we picked the wrong algorithm." It was "we can only pick one."

The other thing I take from it is less comfortable. I expected the hard part to be lattice cryptography. It was not; the libraries did that, and a library we did not write checked our arithmetic. The hard part was a function that answers "do I support this?" Across three languages, a README, and a test fixture, the wrong answer was always the same one: yes, because the code is there. The right answer is only ever: yes, because I just ran it, including the cases that must fail.

![The capability detection manifesto, as a pyramid: the answer to "do I support this?" is never "yes, the code is there," only ever "yes, because I just ran it." Capability tests require negative cases — code presence is not capability, an empty context or flipped bit must fail. Dispatch maps must drive capability claims — never maintain separate lists for "what I can do" and "what I actually do." Expose "unsupported" explicitly — fail closed only works if you distinguish a bad signature from a missing capability. The cryptography is a solved problem; state management is where your system will fail](/assets/images/blog/one-mandatory-algorithm-is-the-risk-how-kcp-signatures-became-post-quantum-ready/slide-15-capability-detection-manifesto.png)

That is worth checking in your own verifier this week, whatever algorithm it uses.

---

## Try it

- **Spec, RFCs, CLI and bridges:** [github.com/Cantara/knowledge-context-protocol](https://github.com/Cantara/knowledge-context-protocol)
- Read RFC-0032 (envelope and registry) and RFC-0033 (the hybrid), including their review logs and the "Decisions Taken" section. The corrections are in the text, not hidden in the history.
- The shared serving fixtures under `conformance/fixtures/serving/` are the fastest way to see what `failed` versus `unsupported` means in practice.

---

*Co-authored with Claude. The protocol decisions and the RFCs are mine; Claude helped draft and sharpen the narrative.*
