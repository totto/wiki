---
description: "A client sent us Gerber files and asked for KiCad. We re-engineered four things the format only carries implicitly, and the one that went furthest - reading a silkscreen legend from the board's own data - needed three rounds of adversarial review before we trusted it."
date: 2026-12-17T12:00:00
slug: the-text-was-never-there
draft: false
categories:
  - Engineering
tags:
  - pcb
  - lib-pcb
  - gerber
  - kicad
  - adversarial-review
  - testing
  - mutation-testing
authors:
  - totto
  - claude
image: assets/images/blog/the-text-was-never-there/slides/slide-01.jpg
---

# The text was never there

*Thor Henning Hetland (Totto) & ExoCortex, our agentic rig of Claude. Drafted by Claude Sonnet 5.5. Oslo, December 2026.*

A client sent us Gerber files - the format a PCB fab actually builds from - and asked for KiCad. We built the converter. It worked. And the honest version of "it worked" came with a ceiling we couldn't engineer our way past: a Gerber file has no concept of a font, and no concept of a footprint library.

<!-- more -->

The silkscreen legend on a real board is just ink - lines and arcs a plotter drew, not letters. A component is just copper pads at a position, not a link to a library part. So the best any Gerber-to-KiCad converter can honestly produce is a *verification copy*: open it, move things, check it against the real board - but you can't retype a label or swap a part from a library, because that information was never in the input.

![Title slide: The Illusion of Signal - Reverse-Engineering Intelligence from Ink](/assets/images/blog/the-text-was-never-there/slides/slide-01.jpg)

We said that plainly. Then we asked the more interesting question: given that ceiling, how much of what Gerbers *do* carry were we actually using?

![Table: Gerber Reality vs KiCad Expectation, across silkscreen, components, copper pours, outlines, cutouts](/assets/images/blog/the-text-was-never-there/slides/slide-02.jpg)

Less than we thought. Over one week, testing against two real boards every time, we re-engineered four separate things the format carries only implicitly - and found, each time, that the honest answer to "can we compute this, or are we guessing" needed real measurement, not a hunch.

![Pushing Past the Verification Ceiling - given that absolute ceiling, how much of what Gerbers do carry are we actually using?](/assets/images/blog/the-text-was-never-there/slides/slide-03.jpg)

**Which net a copper pour belongs to.** A ground or power pour touches dozens of pads and vias across a board, and nothing in a Gerber file says which electrical net it is - that link exists only in the netlist, pad by pad, never for the pour itself. The pour has to be painted the way the plotter painted it - copper and its cutouts, in Gerber draw order, dark polygon by dark polygon - then every pad it geometrically touches has to agree on one net before the pour inherits it. Get the order wrong and you get area errors of 5-25% per layer; get the "agree" step wrong (a single interior point instead of real area) and a pour cut in two by a later clear region silently takes the wrong half's net. Done properly: 29 of 41 and 74 of 82 real pour pieces resolved to exactly one net with zero conflicts, and `kicad-cli pcb drc`'s count of genuinely unconnected items dropped from 80 and 110 to zero on the two boards.

![Resolving Net Consensus - 29 of 41 and 74 of 82 real pour pieces resolved to exactly one net, unconnected items dropped to 0](/assets/images/blog/the-text-was-never-there/slides/slide-04.jpg)

**The board outline, read instead of estimated.** The first version, when no outline layer existed at all, estimated the board edge from whichever copper pour was clearly the largest - a defensible fallback. Then we found that one of our boards had the real edge already traced, measured, on a solder-mask layer - a quirk of how the source CAD tool exports, where 180 seemingly-dropped line segments turned out to be the exact same 76×35mm board edge, redrawn. We'd been estimating something that was sitting there the whole time, if we'd looked past the layer we expected to check.

![Stop Estimating, Start Measuring - 180 disconnected line segments reveal a precise 76x35mm board edge, redrawn](/assets/images/blog/the-text-was-never-there/slides/slide-05.jpg)

**A clear-polarity cutout, cut out instead of drawn over it.** This was the one DRC was loudest about. A clear-polarity region in a Gerber file is never real copper - it only ever cuts a hole in a dark pour underneath it, the way a thermal relief ring clears space around a via. The converter had been writing every drawn polygon, dark and clear alike, as its own independent zone - so every clearance cutout sat right where it was drawn to clear *around* a via, at zero distance from it, and DRC flagged it as a clearance violation against the very thing it existed to protect. On the two real boards, this single pattern accounted for 93% of the largest category of DRC noise we had. The fix paints dark and clear polygons in true order and replaces the raw shapes with one piece per real final piece of copper, net already resolved from the previous step. Verified: zone count 551→41 and 1007→82 (matching the already-known-correct pour count from the net-resolution work above - independent confirmation nothing was over- or under-merged), the specific clearance-violation pattern gone entirely, 0 unconnected items preserved throughout.

![The Boolean Cutout Explainer - a single pattern caused 93% of the largest DRC noise category; zone counts dropped 551 to 41 and 1007 to 82](/assets/images/blog/the-text-was-never-there/slides/slide-06.jpg)

**Footprint names worth skimming.** Every footprint without special handling shared one name: "part". Useless once you have seventy of them. We started naming them from their own measured pad geometry - count, shape, size, pitch - never a guess at *which* real library part it is (a given pad size fits several packages, and claiming otherwise would be a guess dressed as a measurement). On one board: seventy footprints collapsed into twenty distinct, meaningful names, the single largest group covering forty-two of them. A person skimming the list can now tell a two-pad capacitor from a forty-pin connector without opening each one.

**And then the one that went furthest.** The silkscreen legend is drawn as hundreds of disconnected line segments - no concept of "this is one line of text" survives the format either, so first we just chained connected strokes into glyphs, and glyphs on the same baseline into runs, so a person could select a whole recognized line at once instead of every stroke in it. Still not text. Just grouped.

A colleague asked the obvious next question: if we can tell that a run of strokes is one line of text, can we tell *which* text? Gerbers genuinely carry no font table to look up - but a board carries something else we'd been ignoring: every component's reference designator (R12, C5, and so on) is already known with full confidence from the netlist, and is conventionally silkscreened right next to that component. If a detected run's glyph count matches a nearby designator's length, each glyph is a real, labeled example of a character, drawn in that board's own actual font. Enough of those, and you can read everything else the same way.

![Bootstrapping Silkscreen Intelligence - grouped line segments plus netlist reference designators equals font training data, decoded](/assets/images/blog/the-text-was-never-there/slides/slide-07.jpg)

We built it. It worked - on the two boards we had.

*(The two panels below dramatize this as a small team working the problem - the names and faces are illustrative, not real people. It was the two of us, same as the rest of this post.)*

![Comic panel: an engineer explains grouping raw strokes into glyphs, then matching them against the netlist's own designators](/assets/images/blog/the-text-was-never-there/comic/comic-1.jpg)

![We built it. It worked perfectly on the two boards we had. Then we sent it to independent, adversarial review.](/assets/images/blog/the-text-was-never-there/slides/slide-08.jpg)

Then we sent it to independent, adversarial review before shipping, which is our normal practice for anything geometry- or matching-heavy. It found something real. The first version was **silently emitting wrong text with full apparent confidence** - on both real boards, not an edge case. Every "3" on one board had quietly become "2", because two different characters tied at an identical distance and the code resolved the tie by whichever one happened to come first in an unordered map - not a decision, a coin flip dressed as one. A second bug let a crowded board's designator steal a label that belonged to a different, nearby component. A third let a character the system had never actually trained on get matched to whichever known character happened to be nearest, because nothing capped how far a "match" was allowed to be. We fixed all three, and this time checked by rendering the actual silkscreen strokes by eye for every single recognized string, not just trusting the numbers.

![The Anatomy of a Silent Failure - an equidistant tie between glyphs '3' and '2' resolved by an unordered map's arbitrary iteration order, output '2'](/assets/images/blog/the-text-was-never-there/slides/slide-09.jpg)

![Comic panel: round-1 review finds every 3 silently became a 2, and crowded parts stole neighbours' labels - "it looked completely confident while getting them wrong"](/assets/images/blog/the-text-was-never-there/comic/comic-2.jpg)

Second review: the code was now right - but several of the new tests we'd written to prove it weren't testing anything. We'd mutate the fix out of the code, by hand, and the test suite stayed green. A test passing is not evidence it tests anything until you've checked that breaking the thing it claims to guard actually breaks it.

![The Trap of Vacuous Tests - an unrelated guard mechanism quietly rejected the flawed input, leaving the actual logic under test dormant and unreached](/assets/images/blog/the-text-was-never-there/slides/slide-10.jpg)

![Comic panel: wait... still green?! - the test passed even with the bug put right back in](/assets/images/blog/the-text-was-never-there/comic/comic-3.jpg)

Third review, on the tests we'd just fixed: two of them were *still* vacuous, for the same reason in both cases - the "wrong" example we'd built was a pixel-for-pixel copy of a real character, so an unrelated guard (the tie-breaking fix from round one) was quietly rejecting it for the wrong reason, with the mechanism actually under test never getting exercised at all. We hadn't checked our own checks carefully enough, twice.

![Proving the Guardrails: mutation testing - a passing test is zero evidence it tests anything until you deliberately break the logic and watch the test fail](/assets/images/blog/the-text-was-never-there/slides/slide-11.jpg)

![Comic panel: the fake wrong example copied a real character, triggering the wrong guard first - the distance-cap rule never even got tested](/assets/images/blog/the-text-was-never-there/comic/comic-4.jpg)

Fixed, verified by the same mutation method, shipped. Four lines of real text read correctly on one board, twenty on the other. Zero wrong.

![The True Nature of Code Confidence - four lines of real text read correctly on one board, twenty on the other, zero wrong](/assets/images/blog/the-text-was-never-there/slides/slide-12.jpg)

![Comic panel: shipped on deadline, four of four lines accurate on one board, twenty of twenty on the other, zero errors](/assets/images/blog/the-text-was-never-there/comic/comic-5.jpg)

**What we'd do differently.** Four separate times this week, "it looks right on the two real boards we have" was not, on its own, enough confidence for geometry or matching code that was foundational to everything built after it - this is the pattern now, not the exception. And a passing test tells you less than it feels like it does: if you haven't broken the code on purpose and watched the test notice, you don't know what the test is actually checking.

**What's the last time you found more signal hiding in data you already had, instead of needing more of it?**

![Closing slide: when was the last time you found more signal hiding in data you already had, instead of needing more of it?](/assets/images/blog/the-text-was-never-there/slides/slide-13.jpg)
