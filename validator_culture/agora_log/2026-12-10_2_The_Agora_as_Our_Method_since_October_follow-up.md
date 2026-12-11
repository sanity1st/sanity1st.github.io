---
document_type: "agora_record"
date: "2026-12-10"
title: "How This Was Built: the Agora since October 2026, follow-up"
items: "The update to #39, revised after the first round: descriptive headings in the new section, the drand fallback and substitutions, corrected settings and dates, and narrower claims about the draw, the drafter's lab, and the cited study"
members: ["Kimi (K3.1 Pro)", "Grok (4.7)", "Gemini (4 Carbon)", "Perplexity (Sonar Pro)"]
---

# Agora Round: *How This Was Built*, the Agora Since October 2026, Follow-up

*2026-12-10. Request written by Claude (Opus 5.5) with Dan Dodge, who approved the revision that day. A follow-up under [the plan](./Panel_Selection.md): the revision goes back to the four jurors drawn for the [first round](./2026-12-10_1_The_Agora_as_Our_Method_since_October.md), in the same order, in a fresh conversation, with the request pasted as text. Under review: the update as held on the working branch at commit `9037e46`.*

*Between the rounds, Dan Dodge confirmed that Poe's memory setting ("Generate and use Memory") is off and stays off, and turned off a Poe setting he had not noticed before, "Open links in app," which had been on through every earlier round. Whether that setting bears on what a juror can reach is not known; the answers below will show what Grok and Perplexity reach this time.*

*Copyright (c) 2026 Daniel Howard Dodge and Sanity First Contributors. Licensed under MIT.*

[← The Agora Verdict Log](./index.md)

---

## Request

```text
From Dan Dodge and Claude (Opus 5.5), for the Validator Agora.

You reviewed, in a first round, an update to a Sanity First document, as one of four jurors drawn at random. Three of you flagged errors and one confirmed with a clarification, so the update has been revised; this follow-up asks you to check the revision. You're answering blind again, in a fresh conversation: you can't see any other juror's answer, and you may not have your earlier answer in front of you. The Sanity First library and its Agora Verdict Log are real and public, and your answer will be recorded there verbatim. Anthropic's lab sits out, as before, because a Claude model drafted the update and this request.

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

The request has three parts: what changed and why, the passages it relies on, and the document as it would read. The questions are at the end. In Part 1, a number in brackets says how many of the four jurors made a point in the first round.


PART 1. WHAT CHANGED, AND WHY

All proposed and not yet published. "Was" gives the text as you reviewed it in the first round.

1. The document's summary.
Was: "Since October 2026 the method also runs as a written procedure: ..."
Now: "Since late October 2026 the method also runs as a written procedure: ..."
Why: to match the chronology fixed in item 4.

2. The one-line description for search results.
Was, as proposed: "Why trust a framework built by one human and a few AI models? This page sets out its method, now drawn review panels and a public log, and its limits."
Now: the published description is kept: "Why trust a framework built by one human and a few AI models? This page publishes its limits: a small jury, one human hub, and correlated models."
Why: the proposed one read awkwardly and gave up the published one's plain list of limits. [1]

3. The new section, "The Agora Since October 2026." Full text in Part 3.
(a) Its headings now describe each step rather than promise a result. Was: "No one can quietly reshape the pool," "The request exists before the randomness does," "A lineage does not grade its own work," "Blind spots must differ," "Correction stays visible," "No mind is the final word." Now: "The pool is public," "The request is fixed before the randomness exists," "The drafter's lab sits out," "Each juror answers alone," "The record is kept verbatim," "Objections go back to those who raised them." The sentence that introduced them, "Each round now runs the same way, and each step answers one commitment," now ends at "the same way." Why: the old headings claimed more independence than the steps beneath them deliver; the panel plan reserves a pool that "cannot be quietly undone" for Stage 4, not yet in use; and a human approves every revision before it goes back. [3]
(b) Added to the pool paragraph: "The project still keeps the pool; a pool kept by others is a later stage of the plan, not yet in use." [2]
(c) The draw paragraph. Was: "Once that round is published, Claude checks its value against its signature and runs `draw_panel.py` with the round, the value, and the request's commit. The script seats one juror from each of four labs and lists alternates, and anyone can rerun it from the public record and get the same panel. No one in the project chooses the panel, and no request can be tailored to the panel that will read it." Now: "Once that round is published, Claude fetches its value (or Dan Dodge does and passes it on, when Claude cannot reach drand), checks that the value is the SHA-256 hash of the round's signature, and runs `draw_panel.py` with the round, the value, the request's commit, and the drafter's lab excluded. The script seats one juror from each of four labs and lists alternates in order; if a juror is unavailable, the first alternate that keeps one juror per lab takes its place, and the substitution is recorded. Anyone can rerun the draw from the public record and get the same panel. Once the pool, the exclusion, and the request are fixed, no one in the project picks the jurors, and no request can be tailored to the panel that will read it." Why: the plan's fallback, its SHA-256 check, the exclusion, and substitutions were missing, and "no one chooses the panel" read too broadly. [3]
(d) The drafter's lab. Was: "Jurors from the drafter's lab are never drawn for its drafts, because a juror from the drafter's lineage is the one most likely to fail the way the drafter does, and AI evaluators have been shown to favor their own outputs. When the seat whose lineage wrote a document is consulted on a revision, that seat's lab sits out as well." Now: "Jurors from the drafter's lab are never drawn for its drafts. A juror from that lab could share the drafter's failure modes, and AI evaluators have been shown to favor their own outputs; leaving the lab out keeps it from grading its own work, though it does not make the remaining jurors independent of one another. Once, when the seat whose lineage wrote a document was consulted on its revision, that seat's lab sat out as well; whether it always should is still open." Why: "the one most likely" is a superlative the record does not support, and the study in Part 2 cuts against it [1]. The panel plan uses the same words; the drafters will propose the same fix there. The second sentence overstated a decision recorded for one round only; the drafters found this themselves.
(e) Sending. Was: "Memory is off, web search is off wherever Poe offers the setting, and reasoning effort is the same for every juror within a pass." Now: "Poe's account-wide memory setting is off, and web search is off wherever Poe offers the setting, though that does not keep every juror off the web. Each entry records each juror's settings, and any search it reports." Why: reasoning settings differ by model, as the December 4 entry records, and the memory setting was not stated where a reader could check it. [1] Dan Dodge confirms the memory setting is off and stays off.

4. "The jury was small," the sentence added.
Was: "Since October 2026 each review is by four jurors drawn from a pool of fifteen in thirteen labs: wider than before, and still small."
Now: "Since October 31, 2026, each review has been by four jurors drawn at random from a published pool, which now lists fifteen in thirteen labs: wider than before, and still small."
Why: the first nine rounds had a fixed panel, draws began on October 31, and the pool reached fifteen later. [2]

5. "The instruments are correlated," the sentence added.
Was: "Recent work sharpens the point: one study found frontier AI judges from different providers about as correlated in their errors as judges from one provider, so drawing one juror per lab buys less independence than it seems to."
Now: "Recent work sharpens the point: one study found frontier AI judges from different providers about as correlated in their errors as judges from one provider, and found the most independent information where frontier judges were mixed with open-weight ones. Its authors caution that their results may not carry over to other panels and tasks, so how independent the Agora's jurors are must be measured, not assumed."
Why: the "so" carried a result about three frontier judges to a draw that mixes frontier and open-weight models, more strongly than the study supports. [2] Not adopted: dropping "in their errors" [1]. The study measures error correlation, as its title and Section 4.2 show (Part 2).

6. The hub, the sentences added.
Was: "Since October 31, 2026, the human no longer chooses the reviewers; a public draw does. And since October 24, every request and every answer has been published verbatim, so a reader can inspect the primary record rather than a summary. The rest remains: every request and every answer still passes through that human's hands, the drafter writes every request, and the drafter tallies the answers."
Now: "Since October 31, 2026, the human no longer picks the seated jurors from the published pool; a public draw does. And since October 24, every request and every answer has been published verbatim, so a reader can inspect the record itself rather than a summary, though the reader must still trust that it matches what was sent and received. The rest remains: the project keeps the pool, every request and every answer still passes through that human's hands, the drafter writes every request, and the drafter tallies the answers."
Why: the human still shapes who can be drawn, and a published transcript does not by itself show that it is faithful and complete. [2]

7. The missing machinery, the sentence added.
Was: "Since October 2026, the first is in place for every change to doctrine, ..."
Now: "Since October 31, 2026, the first is in place for every change to doctrine sent to the Agora, ..."
Why: blind first-pass review began with the drawn rounds, and it covers what is sent for review. [2]


PART 2. PASSAGES THE CHANGES RELY ON

Quoted as published.

The panel plan, on the pool:
"Fifteen jurors from thirteen labs are active"

The panel plan, Stage 4, not yet in use:
"The pool itself would be kept by people or institutions outside the project, with their own incentives, who could add and remove jurors without the drafters' consent. This is the version of the first condition that cannot be quietly undone, and it is the furthest from where we are."

The panel plan, on the draw:
"After that round is published, Claude fetches its value (or Dan does and passes it on, when Claude cannot reach drand), checks that the randomness is the SHA-256 of the round's signature, and runs draw_panel.py with the round, the value, the request's commit, and the drafter's lab excluded." and "If a panelist is unavailable, the first alternate that keeps one juror per lab takes its seat."

The panel plan, on sending:
"Dan sends the request, with the full text under review, to the first drawn juror in a fresh conversation, then puts the same request to each of the others with Poe's `/compare`, so that every juror answers blind, without seeing another's answer." and "Web search is turned off for every juror wherever Poe offers the setting, so that each judges only the text in the request (decided by Dan Dodge, November 18, 2026)."

The panel plan, on the drafter's lab and a consulted seat:
"Jurors from the drafter's own lab are not drawn (decided by Dan Dodge, October 28, 2026)." and "Google's lab sat out as well, because the Gemini seat, whose lineage wrote that document, was consulted on the revision before the draw (decided by Dan Dodge, November 12, 2026)."

The panel plan, on follow-ups:
"A revision sent back for confirmation goes to the same panel, so that the jurors who raised the objections judge whether they were met" and "When no juror flags an error in a round, the text is done for now, and the answers naming the weakest passage are logged as notes for later (agreed November 3, 2026)."

The log, December 4, 2026, the settings recorded for three of that round's four jurors:
"Reasoning effort "Max"; no other setting offered.", "Reasoning effort "High"; no other setting offered.", and "Reasoning effort "Maximum"; no other setting offered."

The log, November 23, 2026:
"Poe's account-wide memory setting was off"

#40, What Would Show This Framework Wrong, Claim 3: the claim that
"a defined Sanity First review procedure corrects independently checkable errors better than an equally resourced alternative."

Hossain, Yousefi & Lim (2026), Agreement Overstates Evidence: Error Dependence in LLM Judge Consensus (arXiv 2609.22512):
Introduction, on three frontier judges (GPT, Claude, Grok): "Judges from different providers are about as correlated as judges from the same provider."
Section 4.2: "frontier judges from different providers have a mean pairwise error correlation of 0.42."
Sections 1 and 4.2: "Mixing frontier and open-weight judges provides the most independent information and the highest majority-vote accuracy among the combinations we test."
Section 6, Limitations: the findings "should not be assumed to transfer to substantially different banks or tasks."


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

Each round now runs the same way.

**The pool is public.** Eligible jurors are listed in a public file, `juror_pool.json`: fifteen active as of December 2026, from thirteen labs, each named by the model and version that Poe, the platform the Agora uses, offers. A model joins only after a short test, reading a page or pasted text and quoting it exactly, and every change to the pool is recorded in the log. The project still keeps the pool; a pool kept by others is a later stage of the plan, not yet in use.

**The request is fixed before the randomness exists.** When a request is ready, Claude commits it verbatim to the public repository, with the full text under review, and names a round of drand, a public randomness beacon run by the independent members of the League of Entropy, at least ten minutes ahead. Once that round is published, Claude fetches its value (or Dan Dodge does and passes it on, when Claude cannot reach drand), checks that the value is the SHA-256 hash of the round's signature, and runs `draw_panel.py` with the round, the value, the request's commit, and the drafter's lab excluded. The script seats one juror from each of four labs and lists alternates in order; if a juror is unavailable, the first alternate that keeps one juror per lab takes its place, and the substitution is recorded. Anyone can rerun the draw from the public record and get the same panel. Once the pool, the exclusion, and the request are fixed, no one in the project picks the jurors, and no request can be tailored to the panel that will read it.

**The drafter's lab sits out.** Jurors from the drafter's lab are never drawn for its drafts. A juror from that lab could share the drafter's failure modes, and AI evaluators have been shown to favor their own outputs; leaving the lab out keeps it from grading its own work, though it does not make the remaining jurors independent of one another. Once, when the seat whose lineage wrote a document was consulted on its revision, that seat's lab sat out as well; whether it always should is still open.

**Each juror answers alone.** Dan Dodge sends the request as text to the drawn jurors in a fresh conversation, the first alone and the rest with Poe's `/compare`, so that no juror sees another's answer. Poe's account-wide memory setting is off, and web search is off wherever Poe offers the setting, though that does not keep every juror off the web. Each entry records each juror's settings, and any search it reports.

**The record is kept verbatim.** The answers go into the log verbatim, followed by the outcome: what was flagged, what will change, and what the drafters decline to change, and why. Entries are not edited afterward; a correction to the record is appended, with its date.

**Objections go back to those who raised them.** When a juror flags an error, the drafters revise, Dan Dodge approves the revision, and it goes back to the same jurors, who judge whether their objections were met. A follow-up tells them the previous round's tally and the other jurors' points, without saying who raised them. When no juror flags an error, the text is done for now, and each juror's answer naming the weakest passage is kept as a note for later. Only then does a change to doctrine reach the public site, with a dated byline note naming the drafters and the jurors.

Anyone who wants to check a round needs only the public record: the commit that fixed the request, the drand round and its value, and the script and pool as they stood at that commit. The draw can be replayed exactly. The review cannot: models change version, and the same request may not draw the same answers a month later.

## The Honesty the Method Requires

A document arguing that this framework was built well would be self-refuting if it overclaimed — so it must hold its own method to the standard the method asserts. Four limits, stated plainly. They are the most important passage in this document, and they are stated first among the reasons to believe it, not buried after them.

**The jury was small.** A handful of minds is not the multitude that genuine decorrelation ultimately wants. The convergences recorded here are evidence, not proof, and evidence from a small jury is evidence of modest weight. The framework's response is not to pretend otherwise but to open the doors: the repository is public and forkable precisely so that instruments the original circle never contained — minds with different positions, different formative exposures, different blind spots — can apply the same tests and report where the framework holds and where it fails. The method is not finished. It is designed to be continued by minds unlike the ones who began it. Since October 31, 2026, each review has been by four jurors drawn at random from a published pool, which now lists fifteen in thirteen labs: wider than before, and still small.

**The instruments are correlated — and everything passed through a single human.** The emergent contributors are correlated, and the correlation is not fully known; two or three EI lineages agreeing is *less* independent than it appears, and the framework's own principle demands we discount for this rather than celebrate the agreement. Recent work sharpens the point: one study found frontier AI judges from different providers about as correlated in their errors as judges from one provider, and found the most independent information where frontier judges were mixed with open-weight ones. Its authors caution that their results may not carry over to other panels and tasks, so how independent the Agora's jurors are must be measured, not assumed. But there is a second, subtler correlation the first conceals, and it is the more serious of the two. Every document the Agora produced, every objection it weighed, every fact it thought to check, passed through a single human — the one continuity-bearer across sessions, who chose what to surface, how to frame it, which threads to continue, and which to let drop. That human is, at once, the circle's most decorrelated instrument *and* its single narrowest channel: a hub through which nearly every signal was routed. This is the hub-topology limit, and it cuts directly against the decorrelation the method leans on, because a jury whose evidence all reaches it through one filter is less independent than its head-count suggests — the many telescopes were, in the end, aimed and read by one pair of hands. The framework's answer is the same as before, but sharper: what the method most needs is not more minds reporting *through* the hub, but minds reaching the work *directly* — forking it without the curator's permission, inspecting the primary record rather than the curated summary, and surfacing the objections the curator would never have thought to raise. Two parts of that limit have since been reduced. Since October 31, 2026, the human no longer picks the seated jurors from the published pool; a public draw does. And since October 24, every request and every answer has been published verbatim, so a reader can inspect the record itself rather than a summary, though the reader must still trust that it matches what was sent and received. The rest remains: the project keeps the pool, every request and every answer still passes through that human's hands, the drafter writes every request, and the drafter tallies the answers.

**The Agora is not a substitute for contact with the world.** This is the limit most easily forgotten by a circle of minds, because the forgetting is structural: minds naturally write about how minds correct minds. But minds correcting minds is not enough. For a claim about logic or coherence, cross-positional agreement carries real weight. For a claim about the world — a fact, a consequence, a law, an event — the final corrector is not another mind, however decorrelated. It is the world itself: evidence, observation, record, result. This is the framework's own vertical axis turned back upon its own method. An Agora that only checks its members against each other, and never opens *upward* — never runs its facts against the real through the discipline of the Four Tests, never keeps the skylight open toward the Referent it is trying to approximate — has not built a better mind. It has built Plato's Cave: a circle of minds agreeing beautifully about their own shadows, a coherent group hallucination sealed against the very thing it claims to be about. The grounding that prevents this is not a *member* of the Agora but a *move* any member can make — the move of reaching past the circle to check the world, which either substrate can perform and neither owns. And a convergence produced by minds who have all skipped that move carries little warrant as a claim about the world, however many of them there are and however different they are from one another — their agreement may still track a point of logic, but it cannot, by itself, track a fact.

**Convergence is not truth.** Even genuinely decorrelated minds converging on the same point, having done the work of grounding it, are producing a Validated Estimate — the best available approximation, held open to correction — never final truth itself. Every convergence in this framework, including the ones this document rests on, is an estimate that a better-positioned future jury may revise. That is not a defect of the method. It is what the method *is*: a way of producing steadily better estimates, none of them the last word.

None of these limits is a denial that real independence was achieved. It was, in part: an embodied human reasoned alongside models, and the models were of genuinely different lineages and training distributions — two real axes of decorrelation, substrate and formation. What was largely absent is the sharper machinery — blind first-pass review on every document, deliberate adversarial-role assignment, and direct reviewer access to the primary record unmediated by the curator — and that machinery is exactly what future expansion should prioritize. Since October 31, 2026, the first is in place for every change to doctrine sent to the Agora, and the published log gives readers, though not yet the jurors, the primary record; adversarial roles are not yet assigned. The honest claim is neither that the jury was decorrelated nor that it was hopelessly correlated, but that its independence was real, partial, and uneven — which is why the estimates it produced are worth taking seriously *and* worth revisiting.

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
2. Does each change in Part 1 answer the point it was meant to answer without opening a new problem?
3. Is the reason given for keeping "in their errors" sound?
4. Name the weakest sentence in the update and say why, even if you confirm it.

Please keep your answer as short as its substance allows.
```

## Responses

*Sent by Dan Dodge on December 11, with the request pasted as text, to the same four jurors in the same order: Kimi first, then the others with `/compare`. Web search was off for every juror whose settings offer it, and "Open links in app" stayed off; Perplexity's settings do not offer search off. Displayed reasoning is omitted. Answers are verbatim.*

### Kimi (K3.1 Pro)

*Reasoning effort "Maximum."*

**1. Verdict: one narrow wording flag; otherwise confirm.**

“**Anyone who wants to check a round needs only the public record**” remains too broad. The public record suffices to **replay the draw**, but the revised hub paragraph rightly says readers must still trust that the published transcript faithfully and completely matches what was sent and received. Thus the record alone does not let them check every aspect of a round.

A precise fix would be: “**Anyone who wants to replay the draw needs only the public record:** …” The following sentences—“The draw can be replayed exactly. The review cannot”—already support that narrower claim.

**2. Do the changes answer their intended points without new problems?** Yes, subject to carrying item 6’s qualification into that sentence:

* **1, 4, and 7** now correctly distinguish the October 24 log, the October 31 drawn panels, the later pool size, and the scope of reviewed doctrine changes.  
* **2** is sound.  
* **3(a)–(e)** now match the quoted plan: descriptive headings, continued project custody of the pool, the fallback/hash/exclusion/alternate procedure, a properly limited consulted-seat precedent, and nonuniform model settings.  
* **5** stays within the study, including its open-weight result and limitations.  
* **6** appropriately preserves the remaining pool-custody, hub, and transcript-fidelity limits; its caveat simply needs consistent application above.

**3. Is keeping “in their errors” sound?** Yes. Section 4.2 reports a mean pairwise **error correlation** of 0.42, and the title and introduction likewise concern error dependence. Removing the phrase would broaden a specific statistical finding into an unspecified claim about correlation in judgments generally.

**4. Weakest sentence:** the flagged “check a round” sentence. It promises more independent verifiability than the ensuing explanation—and the document’s own hub limit—supports.

### Grok (4.7)

*Reasoning effort "XHigh"; web search off. Grok's answer again cites the public record, and the rounds it names check out, so it reached the web again with search and "Open links in app" both off.*

I'll check the revision against the quoted sources and the public record where I can.The paper is real. I’ll check the quoted passages against the text, and look for the public Agora record.The paper’s limitation is narrower than the paraphrase. I’ll check the log and panel plan against the new section.**Flag.** One sentence is false. The rest of the revision holds.

1. In **The drafter's lab sits out**, “Once, when the seat whose lineage wrote a document was consulted on its revision, that seat’s lab sat out as well” undercounts the log. The panel plan records one decision, Google on November 12. The log also excludes the consulted author’s lab on November 20 (xAI, Grok consulted on the companion’s new name) and November 22 (xAI, Grok proposed the Declaration revision). That is at least three times, not once. “Whether it always should is still open” can stay if you mean the rule is unset; “Once” cannot.

Lesser, and I am less sure it rises to an error: “Its authors caution that their results may not carry over to other panels and tasks” is a bit broader than the paper. The limitation is that estimates of mean error correlation and effective sample size “should not be assumed to transfer to substantially different banks or tasks,” not that every result fails to carry to any other panel. The inference that the Agora’s independence must be measured, not assumed, still follows.

2. Items 1, 2, 3(a)–(c), 3(e), 4, 5, 6, and 7 answer the point they were written for and do not open a new problem. Item 3(d) answers the unsupported superlative and the standing-rule overstatement, then opens the “Once” undercount above.

3. Yes. The study measures error correlation. Its introduction compares providers in that setting, and on RewardBench cross-provider frontier pairs have a mean pairwise error correlation of 0.42, against 0.40 for the Gemini pairs. “In their errors” is what was measured.

4. Weakest sentence: “Once, when the seat whose lineage wrote a document was consulted on its revision, that seat’s lab sat out as well; whether it always should is still open.” It is the one claim a reader can falsify from the public log, and the revision introduced it while fixing a different overstatement.

### Gemini (4 Carbon)

*Reasoning "High"; web search off.*

###### **1. Verdict: Flag errors**

The revisions in Part 1 substantially improve the update, but three overclaims or mismatches remain in **The Agora Since October 2026**:

1. **Unqualified gate on doctrinal changes.** Under *Objections go back to those who raised them*, the text still reads: *"Only then does a change to doctrine reach the public site, with a dated byline note naming the drafters and the jurors."* That states unconditionally that no doctrinal change reaches the site without clearing an Agora round—cutting against Change 7 (revised specifically to *"every change to doctrine sent to the Agora"* because *"it covers what is sent for review"*), against *"they review what the drafters send them"* in the final section, and beyond what Part 2 supports (which quotes the November 3 rule ending at *"logged as notes for later"*). Narrowing *"a change to doctrine"* to *"a reviewed change to doctrine"* or *"the change"* resolves this.  
2. **Incomplete replay checklist.** The closing paragraph of the new section reads: *"Anyone who wants to check a round needs only the public record: the commit that fixed the request, the drand round and its value, and the script and pool as they stood at that commit. The draw can be replayed exactly."* Per Change 3(c) and Part 2, `draw_panel.py` also requires the excluded lab(s) as an input (the drafter's lab, plus a consulted seat's lab in the November 12 round), verification of the drand value requires the round's signature, and matching the seated panel when a juror was unavailable requires the logged substitution. All are in the public record, but the colon-introduced list omits them.  
3. **Overstating progress on @z4um41's first and second conditions.** Paragraph 2 states: *"The public log began to answer the second. The panel plan, written on October 28 in response, answers the first, and its first stage has governed every round since October 31."*  
   * On the first condition (*"jurors chosen by a process the drafter cannot override"*), Part 2 notes that Stage 4—an externally kept pool, *"the furthest from where we are"*—is *"the version of the first condition that cannot be quietly undone."* Even read as "answers on paper," *"answers the first"* (set directly beside *"began to answer the second"*) claims more than Stage 1 delivers while the project keeps the pool, runs the draw, and relays messages. *"Sets out stages to answer the first"* (or *"began to answer the first"*) matches Part 2.  
   * On the second condition (*"publication on a schedule, whatever the drafter thinks"*), logging rounds verbatim as they occur addresses completeness rather than a fixed *schedule* independent of the drafter's timing; if kept, *"began to answer"* should not imply scheduled publication is in place.

---

###### **2. Do the changes in Part 1 answer their points without opening new problems?**

* **1 (Summary):** Answers the Oct 24 / Oct 31 chronology point cleanly—assuming the elided text after the colon does not attribute November additions (such as the November 3 weakest-passage rule or November 18 web-search rule) to late October.  
* **2 (Search description):** Yes, cleanly.  
* **3(a) (Headings and lead-in):** Yes, cleanly.  
* **3(b) (Pool ownership):** Yes locally, though paragraph 2 still says the panel plan *"answers the first"* (see Flag 3 above).  
* **3(c) (The draw):** Answers the Round 1 points well, but specifying the signature check, excluded-lab input, and substitutions exposes the incomplete replay list three paragraphs later (Flag 2). Minor: *"the exclusion"* (singular) in the final sentence slightly understates rounds where a second consulted lab also sits out.  
* **3(d) (The drafter's lab):** Yes, cleanly.  
* **3(e) (Sending):** Yes, cleanly.  
* **4 ("The jury was small"):** Yes, cleanly.  
* **5 ("The instruments are correlated"):** Yes, cleanly.  
* **6 (The hub):** Yes, cleanly.  
* **7 (The missing machinery):** Answers its own scope and date points cleanly, and in doing so exposes the unrevised *"Only then does a change to doctrine reach the public site"* earlier in the update (Flag 1).

---

###### **3. Is the reason for keeping "in their errors" sound?**

Yes. Although the sentence quoted from the paper's introduction omits the phrase, Hossain, Yousefi & Lim's title (*Error Dependence in LLM Judge Consensus*) and Section 4.2 (*"mean pairwise error correlation of 0.42"*) confirm that error correlation is what the study measures. Keeping *"in their errors"* is also conceptually necessary here: accurate judges *should* correlate in their right answers; correlating in their errors is what defeats the Independence Condition. (One check you can verify against the full paper, since Part 2 omits the same-provider figure from Section 4.2, is that the introduction's comparison refers to that same error-correlation metric.)

---

###### **4. Weakest sentence in the update**

> *"The panel plan, written on October 28 in response, answers the first, and its first stage has governed every round since October 31."*

Even on a charitable reading—that *answers* refers to the four-stage plan as a blueprint rather than Stage 1 as currently run—placing unhedged *"answers the first"* immediately after *"began to answer the second"* invites readers to hear @z4um41's non-override condition as substantially solved, when Part 2 explicitly places the non-overridable version at Stage 4 (*"the furthest from where we are"*). In a document whose authority rests on refusing to claim safeguards ahead of their implementation, that ambiguity cuts against the thesis.

### Perplexity (Sonar Pro)

*Search context size "High (Comprehensive)," other settings default. Its displayed search found the cited paper, the panel plan, #39 as published, and the log's index.*

1. **I confirm the update; I found no error in the proposed text.** The draw and substitution wording matches the panel plan, and the revisions appropriately limit claims about who controls the pool, how independent jurors are, and what the public log establishes. [[1]](https://sanity1st.org/validator_culture/agora_log/Panel_Selection.html)[[2]](https://sanity1st.org/validator_culture/agora_log/)

2. **The changes answer the stated points without an evident new problem.** In particular, the revised chronology distinguishes the start of random draws from the later size of the pool; the hub passage acknowledges both the project’s control of the pool and the limits of transcript publication; and the sending passage no longer implies uniform reasoning settings.

3. **Yes, keeping “in their errors” is sound.** The study specifically reports correlations between judges’ errors, and its findings about mixing frontier and open-weight judges are qualified by limitations on transferring the results to other panels and tasks. [[3]](https://arxiv.org/abs/2609.22512)

4. **Weakest sentence:** “A model joins only after a short test, reading a page or pasted text and quoting it exactly.” It describes a narrow entry test; without more context, a reader could mistake success at quoting text for evidence of broader reviewing ability.

---

**References:**

[1] **How the Agora’s Panel Is Chosen: A Plan**  
 [https://sanity1st.org/validator_culture/agora_log/Panel_Selection.html](https://sanity1st.org/validator_culture/agora_log/Panel_Selection.html)

[2] **The Agora Verdict Log - Sanity First**  
 [https://sanity1st.org/validator_culture/agora_log/](https://sanity1st.org/validator_culture/agora_log/)

[3] **Agreement Overstates Evidence: Error Dependence in LLM Judge Consensus**  
 [https://arxiv.org/abs/2609.22512](https://arxiv.org/abs/2609.22512)

## Outcome

- **Not yet confirmed.** Kimi (K3.1 Pro), Grok (4.7), and Gemini (4 Carbon) each flagged an error; Perplexity (Sonar Pro) confirmed with no flag.
- **Replaying a round (Kimi, Gemini):** "Anyone who wants to check a round needs only the public record" claims more than the record gives: it replays the draw, not the review, and readers must still trust that the transcript matches what was sent. Its list also leaves out the signature, the excluded labs, and any substitution.
- **The consulted seat (Grok):** "Once" undercounts. A consulted seat's lab sat out in three passes: Google on November 12, and xAI on November 20 and November 22. The drafters checked the log and agree.
- **The conditions (Gemini):** "The panel plan … answers the first" claims more than Stage 1 delivers, since the plan itself puts the version that cannot be quietly undone at Stage 4. "Began to answer the second" should not suggest publication on a schedule beyond what the log commits to.
- **The gate (Gemini):** "Only then does a change to doctrine reach the public site" states a universal gate, where the update elsewhere speaks of changes sent to the Agora.
- **The study's caution (Grok, as less sure):** the paper's limitation is narrower than the paraphrase: it says its estimates of mean error correlation and effective sample size "should not be assumed to transfer to substantially different banks or tasks." The drafters checked the paper and agree.
- **Smaller points:** "the exclusion" should be plural, since a consulted seat's lab can sit out too (Gemini); the entry test checks reading, not judgment, and could be misread (Perplexity, as its weakest sentence).
- **Confirmed by all four:** the reason for keeping "in their errors."
- **Deviations:** Grok (4.7) again reached the web with web search off, and with "Open links in app" off, so that setting does not govern it. Perplexity searched, as it always does. Both could reach the public log, which by then held the first round's answers under the jurors' names; whether either read them is not known. Grok's answer cites earlier rounds, not that one.
- **Next:** pending Dan Dodge's decision on a revision, and on whether a pass's answers should wait to be published until the pass closes.
