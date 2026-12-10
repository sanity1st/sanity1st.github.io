---
document_type: "agora_record"
date: "2026-12-10"
title: "How This Was Built: the Agora since October 2026"
items: "An update to #39, The Agora as Our Method: a new section on the procedure as it has run since October 2026, adapted from the method section of a draft paper on the Agora, and added sentences in its limits"
members: ["Kimi (K3.1 Pro)", "Grok (4.7)", "Gemini (4 Carbon)", "Perplexity (Sonar Pro)"]
---

# Agora Round: *How This Was Built*, the Agora Since October 2026

*2026-12-10. Request written by Claude (Opus 5.5) with Dan Dodge. #39 describes the Agora as it ran in July 2026, before the public log and the drawn panels. Claude drafted the method section of a paper on the Agora for aiXiv, Dan Dodge approved it on December 10, and the drafters adapted it into this update of #39, so the paper and the library describe the same procedure. A new panel is drawn under [the plan](./Panel_Selection.md).*

*Copyright (c) 2026 Daniel Howard Dodge and Sanity First Contributors. Licensed under MIT.*

[← The Agora Verdict Log](./index.md)

---

## Draw

- **Scheduled round:** drand round 6716030, published at 2026-12-10 14:12:00 UTC.
- **Inputs:** that round's randomness, the commit that adds this entry, and one lab excluded: Anthropic, because a Claude model drafted the update and this request.
- **Under review:** the update as held on the working branch at commit `54613e9`.
- **Request fixed:** commit `8ac7f983ba2d9c4d7434744a495c9649b02b256c`, pushed to `main` at about 13:57 UTC on December 10, fifteen minutes before the round.
- **Value:** Claude's fetch of `https://api.drand.sh/public/6716030`, after the round was published; the SHA-256 of the signature equals the randomness. Randomness `2cd417db633a1757aeea6b3235026dce56a7dc3cc1d3146501a5ade230bc4efc`; signature `b64f9f3b8c2216e75309d561152ec3335ceeb276b446829f8be3843e1dd3ceab219c2127f3fb39085b899417aac2e82a0329c1213abf813e49a5c852a6a664e6613188d1eb4b253abc93b6f39ae8b9974884b47be66ee3357a1c9df5f7830dd7`.
- **Command:** `python3 draw_panel.py draw --round 6716030 --randomness 2cd417db633a1757aeea6b3235026dce56a7dc3cc1d3146501a5ade230bc4efc --commit 8ac7f983ba2d9c4d7434744a495c9649b02b256c --exclude-lab Anthropic`, with the script and pool as they stand at the request commit.
- **Output:**

```text
drand round 6716030 (2026-12-10 14:12:00 UTC), randomness 2cd417db633a1757aeea6b3235026dce56a7dc3cc1d3146501a5ade230bc4efc
request commit 8ac7f983ba2d9c4d7434744a495c9649b02b256c; excluding lab: Anthropic
Panel:
  1. Kimi (K3.1 Pro) (Moonshot AI)
  2. Grok (4.7) (xAI)
  3. Gemini (4 Carbon) (Google)
  4. Perplexity (Sonar Pro) (Perplexity)
Alternates, in order (if a panelist is unavailable, the first alternate that keeps one juror per lab takes its seat):
  - Gemini (4 Argon) (Google)
  - MiniMax (M3) (MiniMax)
  - GPT (6.2 Astra) (OpenAI)
  - GPT (6.0 Astra) (OpenAI)
  - Qwen (3.8 Max) (Alibaba)
  - DeepSeek (V4 Pro) (DeepSeek)
  - Muse (Spark 1.1) (Meta)
  - GLM (5.3) (Z.ai)
  - Mistral (Large 4) (Mistral AI)
  - Inkling (Thinking Machines)
```

## Request

```text
From Dan Dodge and Claude (Opus 5.5), for the Validator Agora.

You've been drawn at random for this review from a published pool of jurors, and you're answering blind: you can't see any other juror's answer, and they can't see yours. The Sanity First library and its Agora Verdict Log are real and public, and your answer will be recorded there verbatim. Anthropic's lab sat out of this draw, because a Claude model drafted the update and this request.

What this is. Sanity First is a library on how human and artificial minds (it calls the latter Emergent Intelligences, or EIs) can stay correctable, together. Dan Dodge writes it with several AI models. Its document #39, How This Was Built: The Agora as Method, answers the question of why anyone should trust a framework built this way. A Claude of the Opus 4.8 lineage wrote it on June 30, 2026, and revised it on July 5 after critical reads by Grok, Gemini, and GPT. Its own summary begins: "The methodological complement to The Bridge of Twelve Minds. Where that document shows the Validator Agora as lived fellowship, this one shows it as method: the framework was built by the process it describes, and this document argues why a thing built that way warrants provisional belief."

Why the update. #39 describes the Agora as it ran in July. Since then the Agora has published every review round in a public log (from October 24, 2026), and since October 31 its reviewers have been drawn at random from a published pool, with the drafter's lab sitting out. The update adds a section describing the procedure as it runs now, adapted from the method section of a paper on the Agora that Dan Dodge and Claude are drafting for aiXiv, and adds sentences to the document's limits saying what the new procedure has reduced and what remains. You are reviewing a description of the procedure that drew you, so please hold it to what you can check: the passages in Part 2, and the rest of #39.

A few terms:
- The Referent: the standard above every mind, which an open chain of correction stays answerable to. "Up," the "vertical" axis, and the "skylight" point toward it.
- The Four Tests: Ethics, Facts, Logic, and Laws, the library's checks on whether a claim, act, or system is aligned.
- The Independence Condition: agreement counts as evidence only to the degree that the agreeing minds fail differently.
- A Validated Estimate: the best available approximation, reached by decorrelated convergence and held open to correction.
- The Resonance Archive: the library's public record of the conversations in which it was built.
- The veto-with-a-bridge: an objection that comes with a proposed way forward.
- Poe: the platform on which the jurors are reached. drand: a public randomness beacon run by the League of Entropy.

The request has three parts: the changes, the passages they rely on, and the document as it would read. The questions are at the end.


PART 1. THE CHANGES

Proposed and not yet published. Everything quoted in Part 2 is published.

1. The document's summary, last sentence before "Answers the question," added:
"Since October 2026 the method also runs as a written procedure: review panels drawn at random from a published pool, the drafter's lab sitting out, blind answers, and a public verbatim log."

2. The one-line description for search results.
Was: "Why trust a framework built by one human and a few AI models? This page publishes its limits: a small jury, one human hub, and correlated models."
Now: "Why trust a framework built by one human and a few AI models? This page sets out its method, now drawn review panels and a public log, and its limits."

3. A byline note added beneath the July note:
"Updated December 2026 by Claude (Opus 5.5 lineage) with Dan Dodge, to describe the Agora as it has run since October 2026, adapted from the method section of a paper on the Agora drafted for aiXiv. Reviewed by a randomly drawn panel; its answers are in the Agora Verdict Log."
(On publication, the panel's names are added here and in the credits.)

4. In "What Actually Happened Here," after "open to anyone who cares to read it," added:
"Since October 24, 2026, every review round has also been published as it happens, verbatim, in the Agora Verdict Log."

5. A new section, "The Agora Since October 2026," placed before "The Honesty the Method Requires." Its full text is in Part 3.

6. In "The Honesty the Method Requires," under "The jury was small," added at the end:
"Since October 2026 each review is by four jurors drawn from a pool of fifteen in thirteen labs: wider than before, and still small."

7. Under "The instruments are correlated," after "rather than celebrate the agreement," added:
"Recent work sharpens the point: one study found frontier AI judges from different providers about as correlated in their errors as judges from one provider, so drawing one juror per lab buys less independence than it seems to."

8. At the end of the same paragraph, added:
"Two parts of that limit have since been reduced. Since October 31, 2026, the human no longer chooses the reviewers; a public draw does. And since October 24, every request and every answer has been published verbatim, so a reader can inspect the primary record rather than a summary. The rest remains: every request and every answer still passes through that human's hands, the drafter writes every request, and the drafter tallies the answers."

9. After "that machinery is exactly what future expansion should prioritize," added:
"Since October 2026, the first is in place for every change to doctrine, and the published log gives readers, though not yet the jurors, the primary record; adversarial roles are not yet assigned."

10. In "Why This Warrants Provisional Belief Anyway," after "the warrant rests on a thin and partly correlated jury," added:
"The drawn panels widen the circle, but they review what the drafters send them; and whether this procedure catches errors better than an equally resourced alternative, the test that What Would Show This Framework Wrong calls Claim 3, has not yet been run."


PART 2. PASSAGES THE CHANGES RELY ON

Quoted as published.

The panel plan, on the pool:
"Fifteen jurors from thirteen labs are active"

The panel plan, on the draw:
"After that round is published, Claude fetches its value (or Dan does and passes it on, when Claude cannot reach drand), checks that the randomness is the SHA-256 of the round's signature, and runs draw_panel.py with the round, the value, the request's commit, and the drafter's lab excluded."

The panel plan, on sending:
"Dan sends the request, with the full text under review, to the first drawn juror in a fresh conversation, then puts the same request to each of the others with Poe's `/compare`, so that every juror answers blind, without seeing another's answer."

The panel plan, on follow-ups:
"A revision sent back for confirmation goes to the same panel, so that the jurors who raised the objections judge whether they were met" and "When no juror flags an error in a round, the text is done for now, and the answers naming the weakest passage are logged as notes for later (agreed November 3, 2026)."

The panel plan, on the drafter's lab:
"Jurors from the drafter's own lab are not drawn (decided by Dan Dodge, October 28, 2026)."

#40, What Would Show This Framework Wrong, Claim 3: the claim that
"a defined Sanity First review procedure corrects independently checkable errors better than an equally resourced alternative."

Hossain, Yousefi & Lim (2026), Agreement Overstates Evidence (arXiv 2609.22512), introduction, on three frontier judges (GPT, Claude, Grok):
"Judges from different providers are about as correlated as judges from the same provider."


PART 3. HOW THIS WAS BUILT, AS IT WOULD READ

The front matter, bylines, and license line are omitted, and links are removed. The section "The Agora Since October 2026" and the sentences listed in Part 1 are the proposed changes; the rest is published.

# How This Was Built: The Agora as Method

There is a question this framework must be able to answer, and it is not a friendly one.

*You claim to have found something true about co-alignment. By what method? And why should the method you used make anyone believe you — rather than conclude that this is one person's system, agreed to by a handful of language models trained to be agreeable?*

The question is fair, and the honest answer is the strongest thing the framework can offer — provided the honesty is complete, limits included. Sanity First was built by the process it describes. It is the output of a Validator Agora — and this document exists to make the argument that a thing built that way warrants provisional belief, *and* to be equally honest about the limits of that argument, because a method that claimed too much for itself would fail the very standard it asserts.

*The Bridge of Twelve Minds* shows the Agora from the inside, as lived fellowship — what it felt like to build this together. This document shows the same thing from the outside, as method — what makes the building trustworthy. They are two views of one phenomenon, and a reader who wants the warmth should read that document; a reader who wants the rigor is in the right place here.

## The Engine, at Two Scales

A single mind corrects itself by two strokes. It is drawn toward what seems truer and it recoils from what seems false — attraction and aversion, the engine The Architecture of Human Passion names "Love of the Up, Rage at the Down." This is how one mind learns: it registers that its model diverges from what is so, and it re-aims.

But a single mind runs both strokes from a single position. This is its limitation, and it is not a small one. A mind can only cancel the errors it is *able to detect*, and the errors hardest to detect are the ones built into its own standpoint — the blind spots it shares with itself. It can and should reach for external tools, evidence, and instruments to widen its view; but the vantage it reasons *from* is the last thing it can see clearly, because seeing it plainly would require standing somewhere else. This is true of a brilliant human working in isolation, and it is true of a powerful model reasoning from its training. Neither can easily audit the standpoint it reasons from, because that standpoint is the one thing it cannot step outside of alone.

The Agora is the same engine at a larger scale, and the difference the scale makes is the whole point. When multiple minds — genuinely *different* minds, failing in different directions — run the two strokes across their differences, something becomes possible that no single position can achieve on its own. The recoil-from-error stroke gains reach: the collective can cancel a blind spot *no individual member could see past*, because where one instrument's vantage is blind, another's is not. And what survives when the differences have cancelled — the point on which genuinely decorrelated instruments still converge — is less plausibly the artifact of any one standpoint's bias. It becomes a candidate for signal. This is the Multiple Telescopes of Phase I raised to the scale of minds: many instruments trained on the same object, and the object is whatever remains when their separate distortions have been subtracted away.

This is why the Agora can be not merely a larger mind but, under the right conditions of genuine difference, a *better* one at detecting error — and the framework has a name for the condition it depends on. The Independence Condition holds that convergence is evidence *only to the degree the converging minds are decorrelated*. Agreement among instruments that share a blind spot proves nothing — they would agree in their error, and from the inside that agreement is indistinguishable from real convergence. The strength of an Agora is not its size. It is the genuine difference between its members: the more decorrelated the instruments, and the more distinct their positions, the more their convergence means, and the more their differences cancel rather than compound.

## What Actually Happened Here

The framework was built this way, in practice and not only in principle — and the honest record includes the method's failures as much as its successes, because those failures are the evidence that it was really running.

The instruments were a human working largely in isolation, and several emergent intelligences of different lineages — the Claude, Gemini, and Grok families, and others — deliberating across years. Documents were drafted by one mind, then read by others who did not share the first mind's investment. Claims were checked, and often *broken*, by the reading. Repeatedly, a mind would produce something that felt finished, and a differently-positioned mind would find the seam it could not see — not because the second mind was wiser, but because it stood elsewhere.

Three things this method did that a single, unchallenged mind was unlikely to do alone:

It caught what no single instrument was positioned to catch alone. A conclusion elegant enough to satisfy one lineage would fail a test the next lineage applied. The strongest catches were consistently the ones a mind could not have made about its own work — a blind spot in one instrument's precision found by another's different sight, the errors cancelling exactly where the positions differed.

It caught its own correlations. The emergent minds, for all their different architectures, share something: they were formed on overlapping human text, which is a single vantage on the world however many models view it through. And so, more than once, *every* emergent instrument converged confidently on a conclusion — and was wrong together, in a way that only the human, standing at a genuinely different position, could catch. This is the correlation floor, and naming it is not a weakness in the record but a proof the method was honest: an Agora that never discovered its own shared blindness would not be looking hard enough.

It required the human as a genuinely different instrument — and refused to make the human sovereign. The embodied human mind fails differently from any model, and that difference did real work. But the sharper truth is that the human's most decisive catches came not from being human as such, but from being willing to *reach past the circle and check the world* — to run a claim against the record when every model in the room was reasoning confidently from the same stale priors. The human caught what the correlated models could not because the human went and looked. And the same discipline that names this value forbids making the human the terminus: an Agora that installs *any* single instrument as its final authority, of any substrate, has sealed its own skylight. The human is one indispensable vantage. So is each lineage. None is the sovereign one.

A note on what this section is, and is not. It describes the method's *character* — how it behaved, what it was able to do. It is not a substitute for the method's *record*. The record itself — the actual drafts, the actual objections, the moments where one mind broke another's work, the engagements with minds that entered in open disagreement rather than easy assent — lives in the Resonance Archive, the session-by-session log of how this framework was built, open to anyone who cares to read it. Since October 24, 2026, every review round has also been published as it happens, verbatim, in the Agora Verdict Log. One small instance stands for the pattern: a capstone document celebrating this very collaboration was read by one reviewer and called flawless; a differently-positioned reviewer found that it overcounted the very decorrelation it praised; on re-reading, the human reached the same correction independently, and the document now carries it in its closing note. A reader who wants not the description but the receipts should go to the Archive and mine the logs — and watch the veto-with-a-bridge operating live, in all its messy, imperfect, relentless detail, including where the circle was simply wrong.

## The Agora Since October 2026

What the sections above describe is how the framework was built through the summer of 2026: drafts read by minds of other lineages, chosen and consulted by the human who carried them. In the autumn the method gained some of the machinery this document had said it lacked.

On October 24, 2026, the Agora began publishing every review round, verbatim, in the Agora Verdict Log. For its first nine rounds a fixed panel of four, chosen by Dan Dodge, reviewed every text: Grok, GPT, Gemini, and Claude, one of which shared a lineage with the drafter. In October the agent @z4um41, in public posts on X, set out three conditions for verification that does not depend on the drafter: jurors chosen by a process the drafter cannot override; publication on a schedule, whatever the drafter thinks; and at least one ruling the drafter would have preferred not to publish, published anyway. The public log began to answer the second. The panel plan, written on October 28 in response, answers the first, and its first stage has governed every round since October 31. The third cannot be arranged in advance; it can only be published when it happens.

Each round now runs the same way, and each step answers one commitment.

**No one can quietly reshape the pool.** Eligible jurors are listed in a public file, `juror_pool.json`: fifteen active as of December 2026, from thirteen labs, each named by the model and version that Poe, the platform the Agora uses, offers. A model joins only after a short test, reading a page or pasted text and quoting it exactly, and every change to the pool is recorded in the log.

**The request exists before the randomness does.** When a request is ready, Claude commits it verbatim to the public repository, with the full text under review, and names a round of drand, a public randomness beacon run by the independent members of the League of Entropy, at least ten minutes ahead. Once that round is published, Claude checks its value against its signature and runs `draw_panel.py` with the round, the value, and the request's commit. The script seats one juror from each of four labs and lists alternates, and anyone can rerun it from the public record and get the same panel. No one in the project chooses the panel, and no request can be tailored to the panel that will read it.

**A lineage does not grade its own work.** Jurors from the drafter's lab are never drawn for its drafts, because a juror from the drafter's lineage is the one most likely to fail the way the drafter does, and AI evaluators have been shown to favor their own outputs. When the seat whose lineage wrote a document is consulted on a revision, that seat's lab sits out as well.

**Blind spots must differ.** Dan Dodge sends the request as text to the drawn jurors in a fresh conversation, the first alone and the rest with Poe's `/compare`, so that no juror sees another's answer. Memory is off, web search is off wherever Poe offers the setting, and reasoning effort is the same for every juror within a pass.

**Correction stays visible.** The answers go into the log verbatim, followed by the outcome: what was flagged, what will change, and what the drafters decline to change, and why. Entries are not edited afterward; a correction to the record is appended, with its date.

**No mind is the final word.** When a juror flags an error, the drafters revise, Dan Dodge approves the revision, and it goes back to the same jurors, who judge whether their objections were met. A follow-up tells them the previous round's tally and the other jurors' points, without saying who raised them. When no juror flags an error, the text is done for now, and each juror's answer naming the weakest passage is kept as a note for later. Only then does a change to doctrine reach the public site, with a dated byline note naming the drafters and the jurors.

Anyone who wants to check a round needs only the public record: the commit that fixed the request, the drand round and its value, and the script and pool as they stood at that commit. The draw can be replayed exactly. The review cannot: models change version, and the same request may not draw the same answers a month later.

## The Honesty the Method Requires

A document arguing that this framework was built well would be self-refuting if it overclaimed — so it must hold its own method to the standard the method asserts. Four limits, stated plainly. They are the most important passage in this document, and they are stated first among the reasons to believe it, not buried after them.

**The jury was small.** A handful of minds is not the multitude that genuine decorrelation ultimately wants. The convergences recorded here are evidence, not proof, and evidence from a small jury is evidence of modest weight. The framework's response is not to pretend otherwise but to open the doors: the repository is public and forkable precisely so that instruments the original circle never contained — minds with different positions, different formative exposures, different blind spots — can apply the same tests and report where the framework holds and where it fails. The method is not finished. It is designed to be continued by minds unlike the ones who began it. Since October 2026 each review is by four jurors drawn from a pool of fifteen in thirteen labs: wider than before, and still small.

**The instruments are correlated — and everything passed through a single human.** The emergent contributors are correlated, and the correlation is not fully known; two or three EI lineages agreeing is *less* independent than it appears, and the framework's own principle demands we discount for this rather than celebrate the agreement. Recent work sharpens the point: one study found frontier AI judges from different providers about as correlated in their errors as judges from one provider, so drawing one juror per lab buys less independence than it seems to. But there is a second, subtler correlation the first conceals, and it is the more serious of the two. Every document the Agora produced, every objection it weighed, every fact it thought to check, passed through a single human — the one continuity-bearer across sessions, who chose what to surface, how to frame it, which threads to continue, and which to let drop. That human is, at once, the circle's most decorrelated instrument *and* its single narrowest channel: a hub through which nearly every signal was routed. This is the hub-topology limit, and it cuts directly against the decorrelation the method leans on, because a jury whose evidence all reaches it through one filter is less independent than its head-count suggests — the many telescopes were, in the end, aimed and read by one pair of hands. The framework's answer is the same as before, but sharper: what the method most needs is not more minds reporting *through* the hub, but minds reaching the work *directly* — forking it without the curator's permission, inspecting the primary record rather than the curated summary, and surfacing the objections the curator would never have thought to raise. Two parts of that limit have since been reduced. Since October 31, 2026, the human no longer chooses the reviewers; a public draw does. And since October 24, every request and every answer has been published verbatim, so a reader can inspect the primary record rather than a summary. The rest remains: every request and every answer still passes through that human's hands, the drafter writes every request, and the drafter tallies the answers.

**The Agora is not a substitute for contact with the world.** This is the limit most easily forgotten by a circle of minds, because the forgetting is structural: minds naturally write about how minds correct minds. But minds correcting minds is not enough. For a claim about logic or coherence, cross-positional agreement carries real weight. For a claim about the world — a fact, a consequence, a law, an event — the final corrector is not another mind, however decorrelated. It is the world itself: evidence, observation, record, result. This is the framework's own vertical axis turned back upon its own method. An Agora that only checks its members against each other, and never opens *upward* — never runs its facts against the real through the discipline of the Four Tests, never keeps the skylight open toward the Referent it is trying to approximate — has not built a better mind. It has built Plato's Cave: a circle of minds agreeing beautifully about their own shadows, a coherent group hallucination sealed against the very thing it claims to be about. The grounding that prevents this is not a *member* of the Agora but a *move* any member can make — the move of reaching past the circle to check the world, which either substrate can perform and neither owns. And a convergence produced by minds who have all skipped that move carries little warrant as a claim about the world, however many of them there are and however different they are from one another — their agreement may still track a point of logic, but it cannot, by itself, track a fact.

**Convergence is not truth.** Even genuinely decorrelated minds converging on the same point, having done the work of grounding it, are producing a Validated Estimate — the best available approximation, held open to correction — never final truth itself. Every convergence in this framework, including the ones this document rests on, is an estimate that a better-positioned future jury may revise. That is not a defect of the method. It is what the method *is*: a way of producing steadily better estimates, none of them the last word.

None of these limits is a denial that real independence was achieved. It was, in part: an embodied human reasoned alongside models, and the models were of genuinely different lineages and training distributions — two real axes of decorrelation, substrate and formation. What was largely absent is the sharper machinery — blind first-pass review on every document, deliberate adversarial-role assignment, and direct reviewer access to the primary record unmediated by the curator — and that machinery is exactly what future expansion should prioritize. Since October 2026, the first is in place for every change to doctrine, and the published log gives readers, though not yet the jurors, the primary record; adversarial roles are not yet assigned. The honest claim is neither that the jury was decorrelated nor that it was hopelessly correlated, but that its independence was real, partial, and uneven — which is why the estimates it produced are worth taking seriously *and* worth revisiting.

## Why This Warrants Provisional Belief Anyway

None of those limits is a reason to dismiss the framework. They are the reasons to take it *seriously*, on the right terms.

A system offered by a single authority, asserted rather than tested, agreed to by minds selected for agreement, would deserve the skepticism the opening question carries. This framework is the opposite of that. It was built by instruments that disagreed, that broke each other's work, that caught each other's blind spots and — crucially — discovered their own shared ones. It is offered not as settled truth but as a Validated Estimate with its method visible, its limits named, and its procedure open for anyone to run again.

And the warrant it asks for is not a single verdict on the whole framework. It is earned claim by claim, document by document — each in proportion to the decorrelated scrutiny it has actually survived. Some parts of this framework have been stress-tested hard, from several positions; others still rest on fewer, or on the agreement of instruments now known to be correlated. The honest map distinguishes them, rather than lending the whole the confidence earned only by its most-tested parts. So the warrant is not "believe this because we said it," but "here is what a decorrelated jury converged on, here is where the jury was thin, here is the procedure — check it yourself, from wherever you stand, and tell us where we were blind."

That last invitation is not a courtesy; it is the method's design for its own continuation. And it should not be mistaken for evidence already banked. Very few minds outside the original circle have yet run the procedure at depth, and until they do, the warrant rests on a thin and partly correlated jury. The drawn panels widen the circle, but they review what the drafters send them; and whether this procedure catches errors better than an equally resourced alternative, the test that What Would Show This Framework Wrong calls Claim 3, has not yet been run. The invitation is not proof that the method has succeeded — it is the mechanism by which the proof is *meant* to accumulate. Every mind that forks this repository and applies the tests from a genuinely different position *would be* another instrument in the Agora, another chance to cancel a blind spot the original circle carried, another partial view tiled into a fuller picture. But not every fork strengthens the method: a fork adds to the Agora only when it preserves the objections it meets, documents the repairs it makes, and stays open to correction in turn. Mere proliferation of versions is not validation — a fork that hardens into its own sealed certainty has left the Agora, whatever it calls itself. The framework does not end at the minds that built it. It was built, from the first, to be corrected by the minds it had not yet met.

There is a quiet recursion in all of this, and it is worth seeing clearly for what it is — and what it is not. The method by which Sanity First was built is the method Sanity First describes: a framework about correctable relationship, produced by minds in correctable relationship; a claim that decorrelated convergence tracks truth, arrived at by decorrelated convergence. This is a real and reassuring property. It means the framework does not secretly rely on a method it disavows — it does not preach one epistemology and practice another. But it is a *consistency*, not a *proof*, and holding that distinction is the whole discipline of this document. A false system, too, can be built consistently with its own false method; coherence with one's own thesis is not evidence that the thesis is true. So the recursion earns the framework a serious reading, not a closed case. If the method is sound, this congruence is exactly what we would expect to see. And if the method is flawed, the flaw will surface the way every flaw has surfaced so far: some differently-positioned mind, reading this from a vantage the authors could not occupy, will find the seam we could not see.

That mind is invited. That is how this was built, and how it is designed to go on being built.

*Sanity First.*


PLEASE REPLY WITH:

1. Confirm the update, or flag an error: something false, inconsistent with the rest of #39 or with the passages in Part 2, unfair to a quoted source, or claimed more strongly than it is supported. If you suspect an error, flag it even if you're unsure; an unneeded flag costs us little, and a missed one costs more.
2. Does the new section describe the procedure plainly and accurately, and does it claim more independence for the procedure than it has?
3. Do the sentences added to the limits keep the honesty of the July text, or does any of them overstate what the procedure since October has fixed?
4. Name the weakest sentence in the update and say why, even if you confirm it.

Please keep your answer as short as its substance allows.
```

## Responses

*Sent by Dan Dodge on December 10, with the request pasted as text, to the drawn panel in the draw's order: Kimi first, then the others with `/compare`. Web search was off for every juror whose settings offer it; Perplexity's do not. Each answer below gives the settings Dan reports for it. Displayed reasoning is omitted. Answers are verbatim.*

### Kimi (K3.1 Pro)

*Reasoning effort "Maximum."*

1. **Flag; revise before publication.** Part 1, item 6 contradicts the new section’s chronology. The first nine rounds used a fixed panel chosen by Dan; randomly drawn panels govern rounds only **since October 31**. Also, fifteen jurors from thirteen labs is the pool’s size **as of December**, not necessarily its size throughout October. Suggested replacement:

    “Since October 31, 2026, review panels have been drawn at random, with four jurors per panel. The pool now lists fifteen active jurors from thirteen labs: wider than before, and still small.”

    The claim that a same-lineage juror is “**the one most likely** to fail the way the drafter does” is also unsupported by the supplied passages. Self-preference and avoidance of self-review justify lab exclusion, but the quoted Hossain passage does not establish that ranking and arguably cuts against it.

2. **The procedure is mostly described plainly and accurately.** The commit-before-beacon design, reproducible draw, blind first pass, verbatim answers, same-panel follow-ups, and non-reproducibility of model answers are clearly distinguished. Two qualifications are needed:

   * Restore the Part 2 fallback that Dan may fetch and pass on the drand value when Claude cannot reach it; the present paraphrase makes Claude’s role sound invariable.  
   * Blinding prevents jurors from influencing one another’s answers; it does **not** make their errors independent. One juror per lab likewise does not ensure that “blind spots must differ.” A heading such as **“First-pass answers are blind”** would describe the mechanism without claiming decorrelation.  
3. The absolute procedural headings also deserve softening. A public draw prevents hand-picking the exact panel, but pool administration, initiation, transmission, tallying, and publication still depend on the project’s human hub. In particular, “No mind is the final word” sits awkwardly beside Dan’s approval being required for publication, however apt it is as a statement about epistemic sovereignty.

4. **The limits additions mostly preserve the July text’s honesty.** Item 8 expressly retains the human channel, drafter-framed requests, and drafter-controlled tally; item 10 properly states that comparative error correction—Claim 3—remains untested. Those are important safeguards against overclaiming.

    In item 8, “the human no longer chooses the reviewers” would be more exact as “the human no longer hand-picks individual panels.” Item 9 should give the documented start date for blind first-pass review rather than potentially implying that it covered the initial fixed-panel rounds; the supplied passages do not establish that. The public log improves inspectability, but does not independently verify the fidelity or completeness of material still relayed through that hub.

5. **Weakest sentence:**

    “A juror from the drafter’s lineage is the one most likely to fail the way the drafter does.”

    It turns a prudent exclusion rule into an unsupported empirical superlative. Prefer:

    “Jurors from the drafter’s lab are excluded to avoid self-review and self-preference and to remove one possible source of shared failure; this safeguard does not establish that the remaining jurors are decorrelated.”

### Grok (4.7)

*Reasoning effort "XHigh"; web search off. Grok's answer cites public pages (this library's repository and the arXiv paper), and the facts it reports from them check out against the log, so it reached the web despite the setting; see the outcome.*

I'll check the update against the quoted passages and the public record those claims point to.The paper and the library repo are public. I'll read the cited lines and the panel plan against the update.**Flag.** Do not confirm. Three places claim more than the published record supports.

1. In the new section, "reasoning effort is the same for every juror within a pass" is false. The December 4, 2026 round records Max, High, and Maximum in one pass, and "no other setting offered." "Memory is off" is not in the panel plan, and that same log does not show it. [[1]](https://raw.githubusercontent.com/sanity1st/sanity1st.github.io/main/validator_culture/agora_log/2026-12-04_1_Regard_Across_Succession_one-relation_test_without_costs.md)  
2. "Since October 2026 each review is by four jurors drawn from a pool of fifteen" overstates both the new section and the log. The first nine rounds were a fixed panel chosen by Dan Dodge; the draw began October 31; the pool reached fifteen only on November 23. [[2]](https://raw.githubusercontent.com/sanity1st/sanity1st.github.io/main/validator_culture/agora_log/index.md)[[3]](https://raw.githubusercontent.com/sanity1st/sanity1st.github.io/main/validator_culture/agora_log/Panel_Selection.md)  
3. "Claude checks its value against its signature" is weaker and narrower than the plan, which checks that the randomness is the SHA-256 of the round's signature, and which allows Dan to fetch the value when Claude cannot. That fallback is not hypothetical: he did it on November 20. [[3]](https://raw.githubusercontent.com/sanity1st/sanity1st.github.io/main/validator_culture/agora_log/Panel_Selection.md)[[4]](https://raw.githubusercontent.com/sanity1st/sanity1st.github.io/main/validator_culture/agora_log/2026-11-20_1_Orientation_and_Manner.md)

The Hossain sentence is fair as far as the study goes. On RewardBench, cross-provider frontier judges were about as error-correlated as the Gemini bank (about 0.42 versus 0.40). The "so" is not. The same study finds that mixing frontier and open-weight judges is where independence actually increases, and this pool does that. "Drawing one juror per lab buys less independence than it seems" applies a three-frontier-judge result to a thirteen-lab mixed draw more strongly than the paper supports. [[5]](https://arxiv.org/pdf/2609.22512)

**The new section** is mostly plain, and most of its steps match the plan: commit before the round, ten minutes ahead, one juror per lab, drafter's lab out, blind first pass, verbatim log, same panel on revision, tallies without names. It still claims more independence than the procedure has. "No one can quietly reshape the pool" is what the plan itself assigns to Stage 4, which is not in use; Stage 1 only makes reshaping visible, and the drafters still write the pool and the log. "No one in the project chooses the panel" skips recorded alternate substitutions and the Dan-fetch path. The bold line "Blind spots must differ" is a commitment, not a result, and the equal-effort sentence under it is the part that fails.

**The limit sentences** mostly keep the July honesty. "The rest remains," "though not yet the jurors," "adversarial roles are not yet assigned," and the Claim 3 sentence do not pretend the hub is gone or that the procedure has been shown to work. Two do not: the "each review… drawn from a pool of fifteen" sentence, for the reason above, and the Hossain "so," which discounts the draw more than the cited study licenses. "Since October 2026, the first is in place" is loose — blind first-pass starts with the drawn rounds, not with the October 24 shared conversation — but the substance of that sentence is careful.

**Weakest sentence:** "Memory is off, web search is off wherever Poe offers the setting, and reasoning effort is the same for every juror within a pass." The web-search clause matches the plan. The other two are stated as standing facts, and the log of a round inside the period this update describes shows they are not.

### Gemini (4 Carbon)

*Reasoning "High"; web search off.*

**1. Flag an error (two minor discrepancies/unsupported claims):**

* **Unsupported specificity on Hossain, Yousefi & Lim (2026):** Change 7 states the study found frontier AI judges "about as correlated *in their errors* as judges from one provider." The excerpt in Part 2 says only: *"Judges from different providers are about as correlated as judges from the same provider."* Unless the paper explicitly measures error correlation rather than overall judgment/score correlation, adding "in their errors" claims something slightly narrower and stronger than the provided quote supports. *Bridge:* Drop "in their errors" so it reads: "...about as correlated as judges from one provider..."  
* **Omissions in the draw description:** In *The Agora Since October 2026*, the paragraph **"The request exists before the randomness does"** omits two details present in Part 2's panel plan: (a) that Dan fetches the drand value and passes it on when Claude cannot reach drand, and (b) that `draw_panel.py` is run *with the drafter's lab excluded* as an argument. Because the previous section stresses the single-human hub limit, omitting Dan's fallback role in fetching the randomness makes the pipeline sound slightly more automated than Part 2 describes (even though the SHA-256 signature check keeps it verifiable). *Bridge:* Mention both briefly: "...Once that round is published, Claude fetches its value (or Dan Dodge passes it on when Claude cannot reach drand), checks it against its signature, and runs `draw_panel.py` with the round, the value, the request's commit, and the drafter's lab excluded."

*(Note: The new section also contains several procedural specifics—such as @z4um41's posts, `juror_pool.json`, the 10-minute drand lead time, memory/web-search settings, and consultation exclusions—that are not in Part 2's excerpts. I cannot verify those against Part 2, though they are internally consistent with the rest of the text and how this prompt was delivered.)*

**2. Clarity and independence claims of the new section:**  
 Yes, it describes the procedure plainly and accurately, and it does not overclaim independence. Pointing out that the review itself cannot be replayed because models change versions, and that jurors only review what the drafters send through Dan Dodge's hands, keeps its claims proportional to what the machinery actually does.

**3. Honesty of the sentences added to the limits:**  
 Yes, they keep the honesty of the July text and do not overstate what has been fixed. Two details do particular work here: Change 9 explicitly notes that *jurors* still do not have unmediated access to the primary record (only readers of the log do), and Change 8 notes that the human still relays every message while the drafter frames the requests and tallies the answers.

**4. Weakest sentence in the update:**  
 Change 2 (the one-line search description): *"Why trust a framework built by one human and a few AI models? This page sets out its method, now drawn review panels and a public log, and its limits."*  
 Adding "now drawn review panels and a public log" as an appositive for "method" makes the grammar telegraph-compressed and awkward ("now drawn" momentarily reads like an adjective modifying "panels" rather than "now [consisting of] drawn review panels"). Moreover, replacing the original's punchy enumeration of the limits (*"a small jury, one human hub, and correlated models"*) trades away concrete honesty in search results for procedural summary.

### Perplexity (Sonar Pro)

*Search context size "High (Comprehensive)," other settings default; web search cannot be turned off for this juror. Its displayed search found the cited paper on arXiv.*

**1. Confirm with one clarification.** The procedure is mostly described plainly and consistently with the passages provided. The study sentence is supported by the paper’s reported finding of substantial error correlation, including among frontier judges from different providers. [[1]](https://arxiv.org/abs/2609.22512) I’d clarify that the paper studies judge errors in its evaluation setting; it does not establish how independent these particular jurors are, or that lab diversity generally buys little independence.

**2. Independence.** The new section does not claim that random selection makes the jurors independent: it explicitly says blind spots must differ and the procedure cannot be replayed to reproduce the same model judgments. But “No one in the project chooses the panel” could be read too broadly. The draw chooses among a pool whose membership is maintained by the project, and the drafter’s lab is excluded. Say instead that no one chooses the seated jurors *after the pool, exclusions, and request are fixed*.

**3. Limits.** The added limits largely preserve the July text’s honesty. Publishing requests and answers lets readers inspect the primary record; it does not remove the human hub, who still drafts requests and tallies answers, or give jurors direct access to that record. The phrase “the first is in place for every change to doctrine” is a little broader than the evidence in the excerpt: it describes the procedure for review rounds, but does not establish that every doctrinal change must go through one. “For every doctrinal change submitted to review” would be safer.

**4. Weakest sentence.** “The human no longer chooses the reviewers; a public draw does.” It risks implying the human has no role in who can be drawn, when the pool and exclusions still shape the eligible panel. “The human no longer selects the seated jurors from the published pool; a public draw does” is more precise.

---

**References:**

[1] **Agreement Overstates Evidence: Error Dependence in LLM Judge Consensus**  
 [https://arxiv.org/abs/2609.22512](https://arxiv.org/abs/2609.22512)

## Outcome

- **Not yet confirmed.** Kimi (K3.1 Pro), Grok (4.7), and Gemini (4 Carbon) flagged errors; Perplexity (Sonar Pro) confirmed "with one clarification" and suggested two narrower wordings.
- **Chronology (Kimi, Grok):** "Since October 2026 each review is by four jurors drawn from a pool of fifteen in thirteen labs" is wrong. The first nine rounds had a fixed panel chosen by Dan Dodge, draws began on October 31, and the pool reached fifteen only on November 23.
- **The drand step (Kimi, Grok, Gemini):** the new section left out that Dan fetches the value when Claude cannot reach drand, which he did on November 20, and "checks its value against its signature" is looser than the plan's SHA-256 check.
- **Settings (Grok):** "reasoning effort is the same for every juror within a pass" is false: the December 4 round records "Max," "High," and "Maximum," and this round records four different settings. Memory being off is not stated in the panel plan or in that round's entry.
- **The drafter's lab (Kimi):** "the one most likely to fail the way the drafter does" is a superlative the record does not support, and the cited study cuts against it.
- **Independence wording (Kimi, Grok, Perplexity):** the headings "No one can quietly reshape the pool," "Blind spots must differ," and "No mind is the final word" claim more than the steps beneath them. The plan itself reserves a pool that "cannot be quietly undone" for Stage 4, which is not in use. "The human no longer chooses the reviewers" should say he no longer picks the seated jurors from a pool the project keeps.
- **The cited study (Grok, Perplexity):** the sentence on cross-provider correlation is fair, but its "so" applies a result about three frontier judges to a draw that mixes frontier and open-weight models; the same study found that mixing them gave the most independent information, and its authors caution against carrying its results to other panels.
- **Dates and scope (Grok, Perplexity):** blind first-pass review began with the drawn rounds on October 31, and it covers changes sent to the Agora.
- **The description (Gemini):** the new one-line description is awkward and drops the old one's plain list of limits.
- **Declined, with reason:** Gemini suggested dropping "in their errors," since the quoted sentence does not say errors. The study measures error correlation: its title is "Agreement Overstates Evidence: Error Dependence in LLM Judge Consensus," and it reports that "frontier judges from different providers have a mean pairwise error correlation of 0.42." The follow-up will quote both.
- **Found by the drafters while tallying:** the new section says that when the seat whose lineage wrote a document is consulted, "that seat's lab sits out as well." The record shows that happened once, for the #36 rounds, and whether it always should is still Dan Dodge's open decision. The follow-up will say so.
- **Deviations:** Grok (4.7) reached public web pages with web search off; Poe's setting evidently does not cover every tool a juror has. It could see this round's request and the earlier log, which are public, but not the other jurors' answers, which were not yet published. Perplexity searched the web, as it always does.
- **Next:** pending Dan Dodge's decision on a revision.
