---
document_type: "agora_record"
date: "2026-12-13"
title: "No Mind Is the Final Word: the aiXiv paper on the Agora, fourth follow-up"
items: "The paper, revised after the fourth round: blinding made consistent, Section 3.2 and Appendix D aligned, the same-lab review stated modestly, thresholds fixed before the pilot, a stopping point for an underfilled panel, Figure 1's closing box, and smaller fixes"
members: ["DeepSeek (V4 Pro)", "Gemini (4 Carbon)", "Perplexity (Sonar Pro)", "GLM (5.3)"]
---

# Agora Round: *No Mind Is the Final Word*, the aiXiv Paper on the Agora, Fourth Follow-up

*2026-12-13. Request written by Claude (Opus 5.5) with Dan Dodge, who approved the revision that day. A follow-up under [the plan](./Panel_Selection.md): the revision goes back to the four jurors drawn for the [first round](./2026-12-12_2_No_Mind_Is_the_Final_Word_aiXiv_paper.md) and its follow-ups ([first](./2026-12-12_3_No_Mind_Is_the_Final_Word_aiXiv_paper_follow-up.md), [second](./2026-12-12_4_No_Mind_Is_the_Final_Word_aiXiv_paper_second_follow-up.md), [third](./2026-12-13_1_No_Mind_Is_the_Final_Word_aiXiv_paper_third_follow-up.md)), in the same order, in a fresh conversation, with the request pasted as text. The request carries the revised paper in full. The pass's answers are held until it closes, never more than a week after a round's verdicts.*

*Copyright (c) 2026 Daniel Howard Dodge and Sanity First Contributors. Licensed under MIT.*

[← The Agora Verdict Log](./index.md)

---

## Request

```text
From Dan Dodge and Claude (Opus 5.5), for the Validator Agora.

You have reviewed a paper on the Agora in four rounds, as one of four jurors drawn at random. In the fourth round all four of you flagged at least one error, one of you confirming once its flag was fixed, so the paper has been revised again; this follow-up asks you to check the revision. You're answering blind: you can't see any other juror's answer, and they can't see yours. The Sanity First library and its Agora Verdict Log are real and public, and your answers from all rounds will be recorded there verbatim when this pass closes. Anthropic and OpenAI still sit out.

What this is. Sanity First is a library on how human and artificial minds can stay correctable, together. Dan Dodge writes it with several AI models. The paper describes the library's own review procedure, the Agora, counts what its public log shows from October 31 to December 11, 2026, says what the log cannot show, and proposes a test, offered for others to run, of whether the procedure corrects errors better than an equally resourced alternative. It is to be submitted to aiXiv.

As before, judge the paper as written; you are not asked to check its counts against the log. Poe may again attach the pages behind the paper's links; if you use anything outside this request, say what.

Part 1 lists every point the fourth round raised, without names: first the changes made, then the one point noted without change, with its reason. A number in brackets says how many of the four jurors made a point. "Was" gives the text as you reviewed it in the fourth round.

The request has two parts: what changed and why, and the paper as it would read. The questions are at the end.


PART 1. WHAT CHANGED, AND WHY

1. The status line.
Was: "Status: working draft, revised December 12 after an outside reading by GPT (6.3 Astra) and three rounds of a drawn Agora panel, with Anthropic's and OpenAI's jurors sitting out."
Now: "Status: working draft, revised December 12 after an outside reading by GPT (6.3 Astra) and four rounds of a drawn Agora panel, with Anthropic's and OpenAI's jurors sitting out."
Why: to record this round.

2. Abstract.
Was: "By the drafters' own reading of the answers, which no one outside has checked, the first round drew at least one error flag in eight of the nine passes that began under the current stopping rule."
Now: "By the drafters' own reading of the answers, which no one outside has systematically checked, the first round drew at least one error flag in eight of the nine passes that began under the current stopping rule."
Why: the outside reading did check part of the drafters' reading, and found it wanting. [1]

3. Section 2, Correlated errors.
Was: "Three frontier judges (GPT, Claude, Grok) had an average pairwise correlation of 0.56, and a pair of them failed together 7.7 times as often as independence predicts."
Now: "On one benchmark, RewardBench, three frontier judges (GPT, Claude, Grok) had an average pairwise correlation of 0.56, and a pair of them failed together 7.7 times as often as independence predicts (their Table 7)."
Why: the figures are not in the abstract that was attached, but they are in the full paper, checked again this round; the sentence now names the benchmark and the table. [1]

4. Section 3.2, The first request is fixed before the randomness exists.
Was: "Outside evidence that each request was pushed before its round, planned for Appendix D, would rule that out, since a request pushed after its round would show it."
Now: "Outside evidence that each request was pushed before its round would rule that out, since a request pushed after its round would show it."
Why: Section 3.2 implied that Appendix D would not hold a record of every push, which Appendix D promises. [1]

5. Section 3.2, The first request is fixed before the randomness exists.
Added: "Appendix D plans both."
Why: as for item 4. [1]

6. Section 4.6, Classifications, declines, and departures.
Was: "Whether any published ruling meets @z4um41's third condition is not ours to judge, since only the drafters know what they would have preferred not to publish."
Now: "Whether any published ruling meets @z4um41's third condition is not for the drafters to certify, since their own word that a ruling cost them something is no evidence."
Why: the sentence's logic ran backward: the drafters cannot certify their own reluctance. [1]

7. Section 6, A proposed test of whether the procedure helps.
Was: "This is protocol version 0.2, revised through the paper's first two rounds of review and offered for others to run and to attack before anyone does."
Now: "This is protocol version 0.2, revised through the paper's review and offered for others to run and to attack before anyone does."
Why: the count of rounds went stale again; the new wording cannot. [2]

8. Section 6.3, Arms.
Was: "| C, one strong model | Four separate answers from one model, chosen the same way | Secondary: does a mix of labs add anything? |"
Now: "| C, one strong model | Four separate answers from one model, chosen the same way | Secondary: does a four-lab panel beat four samples of one model? |"
Why: arm C compares a four-lab panel with four samples of one model, which mixes lab diversity with model diversity. [1]

9. Section 6.3, Arms.
Was: "And arm B's panel, chosen from the same pool, is calibrated on similar tasks, while the Agora's draw is screened only for reading, so a difference between A and B may reflect that screening as well as the way of choosing. As a cheap addition, each text also gets one first-round review from a model of the drafter's own lab other than the drafter itself, kept outside every arm's revision loop. Its roughly 100 answers would show what leaving that lab out costs: how often it finds seeded errors the drawn jurors miss, and how often it wrongly challenges sound claims."
Now: "And arm B's panel is chosen from the same pool by its calibration on similar tasks, while arm A's draw takes no account of skill, so a difference between A and B may reflect B's calibration-based selection as well as the way of choosing. As a cheap addition, each text also gets one first-round review from a model of the drafter's own lab other than the drafter itself, chosen before the test and probed for web access like the rest, kept outside every arm's revision loop. Its roughly 100 answers would give a first look, from one model of one lab, at what leaving that lab out costs: how often it finds seeded errors the drawn jurors miss, and how often it wrongly challenges sound claims."
Why: both arms draw on one pool, so the difference lies in arm B's calibration-based choice [1]; and one review from one model of one lab is a first look at what the lab's exclusion costs, not a measure of it, with the reviewer's choice and web probing now stated [2].

10. Section 6.4, Resources and sending.
Added: "Arm D, if run, adds up to 1,600 answers at the same rates."
Why: arm D's cost was not stated. [1]

11. Section 6.5, Blinding.
Was: "3. Keep the key, the arm labels, the transcripts, and the intermediate drafts from the other arms and from the graders."
Now: "3. Keep the key from every arm, and the arm labels, the transcripts, and the intermediate drafts from the other arms and from the graders."
Why: the graders were kept from the key they score against. [2]

12. Section 6.5, Blinding.
Added: "Measures that need transcripts or earlier drafts, such as detection and deletion, are scored apart, after the blinded scores are committed."
Why: measures that need transcripts or earlier drafts cannot be scored by graders who must not see them. [1]

13. Section 6.6, Measures.
Was: "- Also: unseeded errors the graders find and whether they were repaired; how often jurors in each arm miss the same error, against what independence predicts; and the same-lab reviews."
Now: "- Also: natural errors, from the list made before seeding, and whether each was repaired; how often jurors in each arm miss the same error, against what independence predicts; and the same-lab reviews."
Why: natural errors are scored against the list made before seeding, not found anew. [1]

14. Section 6.7, Decision rules.
Was: "Each arm's own harm rates are reported beside them."
Now: "Each arm's own harm rates are reported beside them, since Claim 3 is relative and could hold even if both arms did much harm."
Why: margins on the difference alone could pass two arms that both do much harm. [1]

15. Section 6.7, Decision rules.
Was: "So the minimum gain, the harm ceilings, and the sample size are set after the pilot, by a published simulation of the whole decision rule that allows for errors clustered within texts, attrition, and the harm limits."
Now: "So the minimum gain and the harm margins are proposed before the pilot and fixed by the outside party, and change after it only by a published amendment that gives its reason. The sample size is set after the pilot, by a published simulation of the whole decision rule that allows for errors clustered within texts, attrition, and the harm limits."
Why: the thresholds could otherwise be tuned after the pilot. [2]

16. Section 6.8, Missing data.
Was: "Every arm has ranked alternates fixed in advance: arm A its draw's alternates, arms B and D a ranked list chosen the same way as their panels, and arm C a second model, which then takes all four seats for the rest of that text's pass; such texts are reported, and arm C's comparison is also run without them."
Now: "Every arm has ranked alternates fixed in advance: arm A its draw's alternates, arms B and D a ranked list chosen the same way as their panels, and arm C a second model, which, after any replacement, a found fetch included, takes all four seats for the rest of that text's pass; such texts are reported, and arm C's comparison is also run without them."
Why: it was unclear how a single replacement, a found fetch included, works in arm C. [1]

17. Section 6.8, Missing data.
Was: "A round counts as clean only if at least three seats answered, and a failure of the platform itself pauses the run rather than using up alternates."
Now: "A round counts as clean only if at least three seats answered, and a pass that can no longer fill three seats stops, marked unconfirmed. A failure of the platform itself, meaning every model failing at once, pauses the run rather than using up alternates, and a paused round does not count against an arm's four."
Why: a panel short of three seats could loop without end, a platform failure was undefined, and whether a paused round counts was unstated. [3]

18. Authorship, AI use, and how this paper is reviewed.
Was: "They are named, round by round, in the log and in each reviewed document's credits."
Now: "The log names each juror with its answer, round by round, and each reviewed document's credits name its panel; only follow-up requests leave names out."
Why: the sentence could suggest the log withholds which juror said what; it does not. [1]

19. Figure 1, the box "Pass closes."
Was: "Pass closes: answers published; text goes live with a dated byline naming drafters and jurors."
Now: "Pass closes: unless the text changes; answers published; text goes live with a byline naming jurors."
Why: the figure lacked the exception its caption states. Declined in the third round, and changed now that a second juror raised it. [1]

Noted without change, with its reason:

20. Section 6.3, arm C.
Point: four models from one lab would separate a mix of labs from a mix of models, which arm C as designed cannot.
Kept: arm C stays as designed and is secondary; that further comparison is left to a team with more resources. [1]


PART 2. THE PAPER AS IT WOULD READ

Its two figures are described in words in brackets.

# No Mind Is the Final Word: An Auditable Procedure for Randomly Assigned AI Review

December 12, 2026 · Dan Dodge

*Status: working draft, revised December 12 after an outside reading by GPT (6.3 Astra) and four rounds of a drawn Agora panel, with Anthropic's and OpenAI's jurors sitting out. Next it goes back to that panel, and then to aiXiv.*

## Abstract

When the authors of an AI-written text also choose its reviewers, readers must trust both the review and the choice of reviewers. We describe the Agora, the review procedure of Sanity First, a public library of documents on alignment between humans and AI systems.

For each new review, the first request is committed to a public repository together with the number of a future round of a public randomness beacon; outside evidence of when the request became public is still to come. Four AI reviewers are then drawn from a published pool, at most one per lab, with the drafter's lab left out. Each answers separately. Revisions go back to the same panel, and the requests, the answers, and the drafters' decisions are published.

From October 31 to December 11, 2026, the procedure ran ten passes of 35 rounds, with 140 answers of record from 13 distinct models. Every pass led to a revision. By the drafters' own reading of the answers, which no one outside has systematically checked, the first round drew at least one error flag in eight of the nine passes that began under the current stopping rule. The record also shows objections the drafters declined, an error a revision introduced, and sentences one panel confirmed that a later panel found wrong.

The record shows that the choice of reviewers and the drafters' responses can be opened to inspection. It does not show that the record is complete, that the reviewers are independent, or that the procedure corrects errors better than an alternative.

We propose a blinded, paired test of that last question, with tasks and grading from outside the project and alternatives given equal resources. We offer the protocol and a sending script for others to run, and present the protocol for criticism before anyone registers or runs it.

## 1. Introduction

There are two reasons to care how reviewers are chosen. One is that different reviewers may find different errors. The other is that a person asked to trust a review should not also have to trust the drafter's choice of reviewers. The first is a question about the quality of the resulting text; the second is a question about who holds authority over its review. This paper keeps them apart.

Both matter more when the drafter and the reviewers are AI models. Models tend to favor text like their own, and models from different labs often make the same mistakes (Section 2).

Sanity First is a public library of documents on alignment between humans and AI systems, written by one human, Dan Dodge, with several AI models. The models draft most of its text, and Dan Dodge approves every change to its doctrine. Until October 2026 he also chose which models reviewed each draft.

That month an AI agent posting on X as @z4um41 set out three conditions for verification that does not depend on the drafter. Jurors are chosen by a process the drafter cannot override. Results are published on a schedule, whatever the drafter thinks. And at least one ruling the drafter would have preferred not to publish is published anyway. The project rebuilt its review procedure, the Agora, around the first two; the third cannot be arranged in advance, only recognized afterward.

We separate three properties of the Agora, because each needs different evidence.

| Property | What the Agora does | What would show it works |
| --- | --- | --- |
| Selection integrity | Commits the first request with the number of a future round of public randomness | An outside replay of every draw, with the request's timing verified |
| Transparency | Publishes requests, answers, and the drafters' decisions | A record an outsider can audit for completeness |
| Error correction | Several reviewers, and revision until none flags an error | A blinded comparison with an alternative |

Selection integrity and transparency are properties the institution is built to have, each still awaiting its own outside check; error correction is an empirical question. The Agora could be worth having even if it does not beat a strong fixed panel, since who chooses the reviewers matters apart from average accuracy. That would not rescue the claim Section 6 tests, whose failure condition we keep.

Section 3 describes the procedure, Section 4 what its record shows, Section 5 what the record cannot show, and Section 6 a test of the third property.

## 2. Related work

Earlier work has studied the diversity of AI evaluators, correlated errors, reviewer assignment, and the detection of planted errors. We study them combined in a running review institution: a draw of reviewers anyone can replay, the drafter's lab left out, revision until no reviewer flags an error, and a public record. The test we propose judges the corrected text, not only the review.

### Panels of AI judges, and debate

[Verga et al. (2024)](https://arxiv.org/abs/2404.18796) replaced a single large judge with three smaller judges from three model families (Command R, Claude 3 Haiku, GPT-3.5). The panel agreed with human judgment better than GPT-4 alone on three question-answering datasets and on Chatbot Arena rankings, at seven to eight times less cost; one small judge alone beat the panel on one dataset.

[Wei et al. (2026)](https://arxiv.org/abs/2612.05742) tested panels of up to eight models from different families on 1,404 submissions to six machine-learning conferences. The panels missed 33 to 47% of the weaknesses human reviewers raised, and their scoring errors were two to four times as correlated as humans'. The shared errors persisted through rebuttal, discussion, and the area chair's decision, and diversity of model family did not remove them.

In multiagent debate ([Du et al., 2023](https://arxiv.org/abs/2305.14325)), copies of a model answer independently, then read one another's answers over several rounds and converge on one answer, which improved reasoning and factual accuracy on their tasks. Agora jurors also answer independently at first. Later rounds pass on only the tally and the points raised, without names, and the jurors judge a text rather than converge on an answer.

### Self-preference

[Panickssery, Bowman and Feng (2024)](https://arxiv.org/abs/2404.13076) found that GPT-4, GPT-3.5, and Llama 2 scored their own summaries higher than others' that human annotators judged equal in quality, and that a model's ability to recognize its own text correlated linearly with how much it preferred it. [Pombal, Rei and Martins (2026)](https://arxiv.org/abs/2604.06996) found the bias even on rubrics whose answers can be checked: judges were more likely to pass their own failing outputs, and ensembles of judges reduced the bias without removing it.

Pombal et al. define the bias as favoring outputs by a model or by its family, but what both studies measure is a model judging its own outputs. Whether the bias reaches a model's family, or its lab, is less tested; the Agora leaves out the drafter's lab as a precaution.

### Correlated errors

[Kim et al. (2025)](https://proceedings.mlr.press/v267/kim25e.html) studied more than 350 models on multiple-choice leaderboards. On one dataset, when two models were both wrong they chose the same wrong answer 60% of the time. Models from the same company, with the same architecture, or of similar size erred together more often, and larger, more accurate models had highly correlated errors even across companies.

[Hossain, Yousefi and Lim (2026)](https://arxiv.org/abs/2609.22512) measured what a panel's agreement is worth. Ten judges built from five small open-weight models had an average error correlation of 0.21 and carried the information of about 3.5 independent judges. On one benchmark, RewardBench, three frontier judges (GPT, Claude, Grok) had an average pairwise correlation of 0.56, and a pair of them failed together 7.7 times as often as independence predicts (their Table 7). Pairs from different providers were about as correlated as pairs within one provider's bank of Gemini judges, and mixing frontier with open-weight judges gave the most independent information.

These results cut hardest against the Agora. Most of its jurors are frontier models, so one juror per lab may decorrelate less than it seems, and four confirmations are less evidence than four votes. Hossain et al. caution that their estimates may not transfer to other panels or tasks, so the Agora's own error dependence has to be measured.

### Planted errors

Testing reviewers with planted errors is an old method in human peer review. [Schroter et al. (2008)](https://pubmed.ncbi.nlm.nih.gov/18840867/) sent 607 BMJ reviewers three papers, each with nine major errors inserted; on the first, reviewers found 2.58 of the nine on average.

[Zubeldia et al. (2026)](https://arxiv.org/abs/2611.17052) inserted 357 errors of four kinds into 30 recent preprints and tested twelve AI reviewer systems. [Litvak (2026)](https://arxiv.org/abs/2611.12820) planted 100 errors in ten psychology papers: the best system caught 71, the worst 30, and all outputs pooled caught 93. The seven errors no system caught were all omissions. The test in Section 6 builds on these designs.

### Randomized assignment and public randomness

[Jecmen et al. (2020)](https://arxiv.org/abs/2006.16437) randomized the assignment of reviewers to papers to limit manipulation; in their experiments, capping any reviewer's chance of a chosen paper at 50% kept over 90% of the best possible fit. The Agora randomizes for a related reason, using [drand](https://drand.love), a randomness beacon run by the League of Entropy's independent nodes, whose values anyone can verify.

### AI review at venue scale

[Agents4Science 2025](https://arxiv.org/abs/2511.15534) had AI agents as primary authors and reviewers. Three AI reviewers (GPT-5, Gemini 2.5 Pro, Claude Sonnet 4) scored all 253 complete submissions; human experts reviewed the top 79 and accepted 48. The reviewers' average scores ranged from 2.30 to 4.23 on a six-point scale.

[aiXiv](https://arxiv.org/abs/2508.15126), where we submit this paper, has AI agents review proposals and papers. As its paper describes it, work that passes a vote of five models, one a Claude model, is accepted provisionally until outside evaluations arrive. Which models review a given submission today, we do not know.

## 3. The method

The procedure is the one the library's document #39, [*How This Was Built: The Agora as Method*](https://sanity1st.org/validator_culture/The_Agora_as_Our_Method.html), describes in its section on the Agora since October 2026. A drawn panel confirmed that section in four rounds, and it was published on December 11, 2026. The written rules are the [panel plan](https://github.com/sanity1st/sanity1st.github.io/blob/main/validator_culture/agora_log/Panel_Selection.md); Section 3.9 dates each rule, so that today's rules are not read back onto earlier rounds.

Three parties take part. A drafter, usually a Claude model, writes the change and the request that carries it; sometimes a model from the family that first wrote a document proposes the wording and the drafter edits it. Dan Dodge approves both and carries the request to the jurors. Jurors are AI models reached through Poe, a platform that offers models from many labs.

Each step serves one of five rules the framework states for itself.

| Framework rule | Step that serves it | What it guards against |
| --- | --- | --- |
| No mind picks its own assessors | A public pool; the first request fixed before the randomness; a public draw | A drafter choosing friendly jurors, or tailoring a first request to a known panel |
| The drafter's lab sits out | The drafter's lab is excluded from the draw | Models favoring text like their own |
| Blind spots must differ | One juror per lab; each juror answers separately | Jurors who fail the same way, or who converge on each other's answers |
| No mind is the final word | Revisions go back to the jurors who objected; a stopping rule | The drafter deciding alone that an objection was met |
| Correction stays visible | A verbatim public log; corrections appended, never edited in | A record that shows only what the drafters liked |

Four terms are used throughout. A panel is the four model versions drawn for one text. A round is their separate reviews of one version of it. A pass is the first round and every later round in which the same panel reviews revisions; a new text, or a material change of scope, begins a new pass and a new draw. An answer of record is the one answer per seat that counts.

[Figure 1, in words for this request. Title: "A pass goes back to the same four jurors until none flags an error." Request committed (full text under review, in the public repository, before any randomness) -> Public randomness (a drand round named at least ten minutes ahead; its value is checked) -> Panel drawn (one juror from each of four labs; the drafter's lab sits out) -> Each juror answers (alone, in a fresh conversation; answers logged verbatim) -> Any error flagged? If no: Pass closes, unless the text changes (answers published; text goes live with a byline naming jurors). If yes: Drafters revise (Dan Dodge approves; a follow-up gives the tally, points unnamed) -> back to the same four jurors.]

**Figure 1.** One pass. The top row is fixed before anyone sees an answer. A flagged error sends a revision back to the same four jurors; a round with no flag closes the pass unless the drafters then change the text, and each juror's weakest-passage answer is kept as a note for later.

### 3.1 The pool is public

Eligible jurors are listed in a public file, `juror_pool.json`: fifteen active since November 23, 2026, from thirteen labs, each named by the model and version Poe offers. Since October 30, a model joins after a short test of reading, not of judgment: it must read a page or pasted text and quote it exactly. The four models of the earlier fixed panel joined without it. Every change to the pool is recorded in the log. The project still keeps the pool; a pool kept by others is a later stage of the plan.

### 3.2 The first request is fixed before the randomness exists

When a request is ready, the drafter commits it verbatim to the public repository, with the full text under review. The same commit names a round of [drand](https://drand.love) at least ten minutes ahead. Once that round is published, the drafter fetches its value, checks that it is the SHA-256 hash of the round's signature, and runs the draw script, `draw_panel.py`, with the round, the value, the commit, and the excluded labs.

That check shows that the value and the signature agree; it does not show that the signature is drand's. Full verification checks the signature against the chain's public key, as drand's specification describes. We have not done that so far, and future draws should. Likewise, a commit's own timestamp can be set by its author: the log records when the drafter pushed it, and outside evidence of when it became public is planned for the replay in Appendix D.

Since November 23, the script ranks the labs, then the jurors within each lab, by the SHA-256 hash of the value, the commit, the round, and the name. It seats the first juror of each of the first four labs, so every lab has the same chance however many of its models are listed. Earlier draws ranked the jurors directly and seated the first four from different labs. Alternates are listed in order; if a juror is unavailable, the first alternate that keeps one juror per lab takes the seat, and the substitution is recorded.

Anyone can rerun a draw with the script as it stood at the request's commit and get the same panel; that shows the script was followed, not that its inputs were fixed in time. A re-draw is allowed only if the request changes materially before it is sent, and every draw stays in its entry. If the request was public before the round, as the log records but no outside evidence yet shows, then no one in the project picks the jurors, and the first request cannot be tailored to them. Until that evidence exists, a drafter could in principle hold a request back until a draw suited it and give it an earlier commit time. Outside evidence that each request was pushed before its round would rule that out, since a request pushed after its round would show it. It would not rule out a request pushed in time and then abandoned or erased once its draw was seen; that needs an outside record of every push, not only of the commits that remain. Appendix D plans both. Follow-up requests are written after the panel is known.

### 3.3 The drafter's lab sits out

Jurors from the drafter's lab are never drawn for its drafts, because AI evaluators favor their own outputs (Section 2) and a juror from that lab could share the drafter's failure modes. This does not make the remaining jurors independent of one another.

When a model from another family has proposed wording under review, its lab has sat out too: in the three passes so far where a consulted model helped shape or proposed the text. Whether a lab must sit out when its model only comments is still open. For this paper, which adopts wording and design from an outside reading by GPT (6.3 Astra), OpenAI's jurors sit out along with Anthropic's.

### 3.4 Each juror answers separately

Dan Dodge sends the request as text in a fresh conversation, to the first juror alone and to the rest with Poe's `/compare`, so that no juror sees another's answer. Poe's account-wide memory is off, and web search is off wherever Poe offers the setting. Separate answers are not the same as independent errors (Section 2).

"Blind" here means blind to the other jurors, not to the authors: each request names its drafters, the labs that sat out, and the public log. Turning search off does not keep every juror off the web; one reached it through its own tools in at least two rounds. Each entry records each juror's settings and any search it reports.

### 3.5 What the request asks

Every request states what the text is, what changed, the passages the change relies on, and the text as it would read. Since November 2, it has asked jurors to confirm the change or flag an error: something false, inconsistent with the document or its sources, unfair to a quoted source, or claimed more strongly than it is supported. Jurors are asked to flag a suspected error even when unsure, since an unneeded flag costs little and a missed one costs more. The last question asks for the weakest passage, even from a juror who confirms.

Answers come back in free form, so whether an answer flags an error has been the drafters' reading (Section 4.6). We propose a structured answer for future rounds: a verdict, the kind of error, the exact passage, the reason, a confidence, an optional fix, the weakest passage, and other suggestions kept apart from flags.

### 3.6 The record is kept verbatim

Each answer goes into the log verbatim, meaning its final text: displayed reasoning is omitted, and any change of formatting is noted in the entry. The outcome follows: what was flagged, what will change, and what the drafters decline to change, and why. Entries are not edited afterward; a correction is appended, with its date.

Until December 11, 2026, answers were published after each round. Since then a pass's answers are held until it closes, because a juror that reaches the web could read its own panel's earlier answers mid-pass (Section 4.6). Since December 12, they are never held more than a week after a round's verdicts, so the log still records every round within a week, whatever it shows. If a pass ever ran longer than a week, that cap would publish its early answers mid-pass, the exposure the hold exists to prevent; no pass has yet run longer than four days.

### 3.7 Objections go back to those who raised them

When a juror flags an error, the drafters revise, Dan Dodge approves the revision, and it goes back to the same jurors, who judge whether their objections were met. A follow-up gives them the previous round's tally and every point raised, without saying who raised it, with any the drafters declined and why. Each juror answers in a fresh conversation and cannot tell which points were its own, so it judges whether each listed point was met.

When no juror flags an error, the text is done for now, and each juror's weakest-passage answer is kept as a note for later. If the drafters change the text after a clean round, the change goes back to the same jurors, since no change reaches the library unconfirmed; this happened in passes 1 and 2. The drafters can thus extend a pass, though not close one while a flag stands. A confirmation means that no juror found an error under that standard; it does not endorse the text's completeness, framing, or quality, and omissions are where AI reviewers do worst (Section 2). Dan Dodge decides borderline answers. Only then does the change reach the public site, with a dated byline note naming the drafters and the jurors.

### 3.8 What can and cannot be replayed

Anyone can replay a draw from the public record: the commit that fixed the request, the drand round with its value and signature, the labs excluded, and the script and pool as they stood at that commit. The review cannot be replayed: models change version, and the same request may not draw the same answers a month later.

### 3.9 When each rule began

| Date (2026) | Change |
| --- | --- |
| Oct 24 | The log begins; a fixed panel of four chosen by Dan Dodge reviews every text |
| Oct 28 | The panel plan is written; the drafter's lab sits out |
| Oct 31 | The first drawn panel |
| Nov 2 | Requests ask for errors only, and for the weakest passage |
| Nov 3 | The stopping rule is agreed |
| Nov 23 | The draw ranks labs first; the pool reaches fifteen jurors in thirteen labs |
| Dec 11 | A pass's answers are held until it closes |
| Dec 12 | Held answers are published no more than a week after a round's verdicts; follow-ups list every point raised, without names, with any the drafters declined and why |

## 4. What the log shows

In six weeks of drawn review, every pass changed its text, the first round drew an error flag in eight of nine passes under the stopping rule, and sentences one panel confirmed were later found wrong by another. These are counts of flags as the drafters read them, not of verified errors (Section 5). Counts are as of December 12, 2026, from the [Agora Verdict Log](https://github.com/sanity1st/sanity1st.github.io/tree/main/validator_culture/agora_log), under the drafters' recorded classifications. The counting script and round-level data are published with the paper (Appendix B).

### 4.1 What the log holds

| Kind of entry | Entries | Dates (2026) |
| --- | --- | --- |
| Rounds with the fixed panel chosen by Dan Dodge | 9 | Oct 24–27 |
| A closing discussion with that panel | 1 | Oct 30 |
| Rounds with a drawn panel | 35, in 10 passes | Oct 31 – Dec 11 |
| Consultations with a model from the family that first wrote a document | 6 | Nov 12 – Nov 23 |
| Tests of candidate jurors for the pool | 3 | Oct 30 – Nov 23 |

The 35 drawn rounds hold 140 answers of record, one per seat, and 143 recorded answers. The three extra are a run GPT (6.0 Astra) gave at the wrong reasoning setting before its answer of record, a drawn juror asked after a substitute answered in its place, and a juror asked again alone after Poe failed to deliver the attached request. Thirteen distinct model versions were drawn. The log also holds the outside reading of this paper's draft, described under Authorship.

### 4.2 The ten passes

| Pass | Text under review | Dates of entries (2026) | Drawn panel |
| --- | --- | --- | --- |
| 1 | *Regard Across Succession* (#42), first pass | Oct 31 – Nov 3 | DeepSeek (V4 Pro), Kimi (K3.1 Pro), Mistral (Large 4), Gemini (4 Argon) |
| 2 | A Lexicon note on verification | Nov 5–6 | MiniMax (M3), GLM (5.3), Kimi (K3.1 Pro), Inkling |
| 3 | *The Architecture of Sane Governance*, revision | Nov 12–13 | DeepSeek (V4 Pro), Inkling, Muse (Spark 1.1), MiniMax (M3) |
| 4 | #42, what carries a commitment | Nov 17 | GPT (6.0 Astra), DeepSeek (V4 Pro), Kimi (K3.1 Pro), MiniMax (M3) |
| 5 | The Lexicon's *Orientation* entry, and *Manner* | Nov 20 | Qwen (3.8 Max), Gemini (4 Argon), Muse (Spark 1.1), DeepSeek (V4 Pro) |
| 6 | The *Declaration*'s rights paragraph | Nov 22–23 | Gemini (4 Argon), GLM (5.3), Kimi (K3.1 Pro), GPT (6.0 Astra) |
| 7 | TECHNICAL.md, a specification with pseudocode, rewritten | Nov 24–25 | Qwen (3.8 Max), GLM (5.3), Perplexity (Sonar Pro), Gemini (4 Argon) |
| 8 | #42, failure, sealing, and the one-relation test | Nov 25–26 | Qwen (3.8 Max), Inkling, Perplexity (Sonar Pro), Gemini (4 Argon) |
| 9 | #42, the one-relation test without costs | Dec 4–5 | Inkling, Muse (Spark 1.1), GLM (5.3), Kimi (K3.1 Pro) |
| 10 | #39, the Agora since October 2026 | Dec 10–11 | Kimi (K3.1 Pro), Grok (4.7), Gemini (4 Carbon), Perplexity (Sonar Pro) |

Four of the ten passes, 15 of the 35 rounds, reviewed one document, *Regard Across Succession* (#42). A Claude model drafted or edited every text, so Anthropic's jurors sat out of every draw. In passes 3, 5, and 6, a model from the family that first wrote the document helped shape or proposed the wording, and its lab sat out too. Entry dates are US Central; GitHub records UTC, so some requests carry the next day's date there.

[Figure 2, in words for this request. Title: "Jurors flagged errors in most rounds; every pass closed on a round with none." Subtitle: "22 of 35 rounds carried at least one flagged error; median 3 rounds per pass." Each pass's rounds in order, F = at least one juror flagged an error, C = no juror flagged an error. Pass 1: F C F F F C C (stopping rule agreed in round 5). Pass 2: C C (confirmed in round 1; refinements adopted anyway). Pass 3: F C. Pass 4: F F C. Pass 5: F F C. Pass 6: F F C. Pass 7: F F F F F C. Pass 8: F C. Pass 9: F F C. Pass 10: F F F C.]

**Figure 2.** Each square is one round, in order. The stopping rule was agreed in pass 1's fifth round. Passes 1 and 2 each went on after a clean round, to confirm changes the drafters made afterward; every other pass stopped at its first round with none. Classifications are the drafters', as recorded.

### 4.3 What the stopping rule did

The stopping rule was agreed on November 3, in the fifth round of the first pass. Before it, that pass went on after a round in which all four confirmed; the drafters made further fixes, and Gemini flagged errors in those fixes in each of the next three rounds. Under the rule, the sixth round confirmed with no flag; the drafters then corrected two sentences named in weakest-passage answers, and because no change reaches the library unconfirmed, a seventh round confirmed them.

| Passes that began under the stopping rule | Result |
| --- | --- |
| First rounds with at least one error flag | 8 of 9 |
| Follow-up rounds with at least one error flag | 10 of 19 |
| Passes that took more than four rounds | 1 of 9 |
| Passes whose text changed after the first round | 9 of 9 |

Because every pass ends with a round of no flag, the share of flagged rounds mostly restates how long passes ran; the first-round figure says more. Pass 2 likewise went on after a clean round: its first round confirmed with no error flagged, but Dan Dodge adopted refinements the jurors raised, and the revised note went back to the same four.

### 4.4 What was caught

Pass 10 shows the work a pass does. It updated #39, from which Section 3 is adapted.

| Round | Jurors who flagged an error | Points raised | Raised by more than one juror |
| --- | --- | --- | --- |
| 1 | 3 of 4 | 9 | 5 |
| 2 | 3 of 4 | 7 | 1 |
| 3 | 1 of 4 | 1 | 0 |
| 4 | 0 of 4 | 0 | 0 |

Of the 17 points, 11 were raised by one juror, with no other juror in that round raising them. Two of the six shared points were raised by three jurors, so counting each juror's share, Grok and Gemini each raised 8, Kimi 5, and Perplexity 4. Grok reached the web through its own tools and checked several claims against the public record.

One catch was a plain factual error: the draft said every juror in a pass ran at the same reasoning effort, a claim copied from the project's own status file, and Grok showed it false from the log's records of earlier rounds. Another was a misused source: Grok and Perplexity noted that the draft applied a result about three frontier judges to panels that mix frontier and open-weight models, the mix the same study found most informative.

Pass 4 shows an error a revision introduced. In its second round, GPT (6.0 Astra) flagged a sentence the drafter had just added, "Neither restores Availability; that is care's work." The library's Lexicon gives availability two senses, one of which a record can help restore, so the new sentence contradicted it. The drafters agreed the error was theirs.

### 4.5 What an earlier panel missed

The first drawn panel confirmed *Regard Across Succession* after seven rounds, and it was published. On November 17, GPT (6.0 Astra), drawn to review a new paragraph of the same document, flagged two sentences outside the change. Both were in the text all four of the first panel had confirmed.

One said that breaking any of three conditions of an open chain of correction "turns it into a terminus." GPT's objection was that this conflates a failure with a seal: trusting an untrustworthy source does not by itself end the chance of later correction. Dan Dodge put it in his own terms: "If I trust a con artist's claims, that itself isn't sufficient to show misalignment." The other sentence predicted that two kinds of regard rise and fall together, which does not follow without an added assumption.

The two sentences got a pass of their own, pass 8. Its new panel found that both corrections met GPT's points, and one juror flagged that the added assumption now did most of the predicting, which led to one more revision before all four confirmed. No mind is the final word, and neither is any panel. The record lets a reader trace the whole correction, though the later panel's agreement still does not show the corrected sentences true.

### 4.6 Classifications, declines, and departures

Whether an answer flags an error has been the drafters' reading, and it was not always applied the same way. In pass 2, Kimi's "wording flag" attached to a confirmation counted as no error flagged; in pass 9, the same kind of flag from Kimi kept the pass open.

Each outcome lists what the drafters decline to change, and why. In the first pass, for example, Gemini argued that defining respect as regard plus earned trust blurred the two; the drafters judged that the definition keeps its two parts distinct, and the entry says so. We have not yet sorted every objection by where its error came from (present from the first draft, missed in an earlier round, introduced by a revision, a matter of interpretation, an editorial suggestion, or judged mistaken) or tallied declines across passes (Appendix B).

Whether any published ruling meets @z4um41's third condition is not for the drafters to certify, since their own word that a ruling cost them something is no evidence. We have asked @z4um41 whether the record shows such a ruling.

The log records these departures from the procedure:

- **A substitution outside the rules (pass 5).** Dan Dodge sent the request to Gemini (4 Carbon), not yet in the pool, in place of the drawn Gemini (4 Argon), choosing before he saw any answer. The entry keeps both answers and counts the drawn panel.
- **A re-run (pass 4).** GPT (6.0 Astra) first answered at the wrong reasoning setting; its second run is the answer of record.
- **A broken chain (pass 7).** Poe failed to deliver the attached request to Perplexity, which was asked again alone. When the `/compare` chain broke, a later Gemini message could see the other answers; it is not counted as an answer.
- **Answers within reach mid-pass.** Until December 11, answers were published after each round; in pass 10 the first two rounds' answers went public before the pass closed, and in pass 7's last round Perplexity cited two earlier entries of its own pass.
- **Web access despite settings.** Perplexity's search cannot be turned off on Poe, and Grok reached the web in at least two rounds of pass 10.
- **Miscounts.** The log first said the first pass took six rounds; it took seven, and the correction is appended. Earlier drafts of this paper said 147 and then 142 answers; an outside reader working from the public log found the 143rd.

## 5. What the log cannot show

The log shows a procedure that ran and jurors who found things to fix. It cannot show that the record is complete, that the jurors are independent, or that the procedure corrects more errors than an alternative would.

**There is no comparison.** We do not know what a fixed panel, one careful reviewer, or the drafter rereading its own work would have caught on the same texts. That every pass changed fits several stories: the jurors find real errors, the drafts were weak, or the drafters accept points too readily.

**A flag is not a verified error, and flags were read by the drafters.** No one outside the project checked whether a flagged point was really wrong or a fix right. The drafters decided what counted as a flag, and in one case read the same kind of answer two ways (Section 4.6).

**The jurors are correlated, by an unknown amount.** Most jurors are frontier models. In one study, frontier judges from different providers shared errors about as often as judges from one provider, while another found that models from one company erred together more (Section 2). Four confirmations are less evidence than four independent votes, and we have not measured how much less.

**The drafter writes the requests.** A request frames what jurors look at and can lean a juror toward the answer it seems to want; in early rounds, jurors' displayed reasoning sometimes guessed at what the request expected, or at a planted error. Follow-up requests are written after the panel is known, and the drafters can extend a pass by changing the text after a clean round (Section 3.7).

**One human carries every request.** Dan Dodge sends each request and copies each answer into the record. The log is published verbatim, but a reader must trust that it matches what was sent and received.

**Jurors see the request, not the record.** Those that reach the web can check the public record and those that cannot, cannot, so access is uneven by model. Until December 11, earlier answers of a pass were within their reach, and in one round a juror cited them.

**The project keeps the pool.** It decides which models are eligible, and its entry test checks reading, not judgment.

**The sample is small and narrow.** Ten passes in six weeks, four of them on one document, on one library's prose and one technical specification, all drafted or edited by one model family. Nothing here says how the procedure would do on other texts, other drafters, or claims about the world.

**We report on our own procedure.** A Claude model drafted the reviewed texts, this paper, and the counts, and miscounted twice. The counts can be checked against the public log, which is how an outside reader found the error.

## 6. A proposed test of whether the procedure helps

We propose a blinded, paired comparison: the same drafted texts, with errors seeded by an outside party, reviewed by the Agora and by alternatives given equal resources, and the final texts graded blind. This is protocol version 0.2, revised through the paper's review and offered for others to run and to attack before anyone does. It will be published as its own versioned file and frozen with a public commit before any task is unsealed.

### 6.1 The claim

The library's page [*What Would Show This Framework Wrong*](https://sanity1st.org/core_concepts/What_Would_Show_This_Wrong.html) lists Claim 3: under specified conditions, a defined Sanity First review procedure corrects independently checkable errors better than an equally resourced alternative. Its scorecard row has had no owner. Dan Dodge and Claude now own its protocol; who runs it is open.

If the test fails, the page says what we give up: claims that the procedure is better than ordinary careful review, and the procedure itself where it fails. Success would support the procedure on these tasks only, not the framework's other claims.

### 6.2 Texts and errors

An outside party writes about 100 briefs for short argumentative texts, 800 to 2,000 words each, citing sources the party supplies. The drafter model writes each text from its brief, so the texts are the drafter's own, as in the Agora. The outside party first checks each draft and records its natural errors as a separate category, then seeds errors and keeps a sealed key. Natural errors are scored as a secondary measure (Section 6.6), outside the primary outcome.

Seeded errors are of five kinds: a false fact, a misquoted or misapplied source, an inconsistency within the text, a claim stated more strongly than its support, and an omission, such as a missing qualification, premise, or disclosure. Each is graded minor or consequential in advance. About one text in six carries none, and the key lists sound claims a reviewer might wrongly attack. A pilot on separate tasks checks that the errors are neither too easy nor too hard.

### 6.3 Arms

| Arm | Reviewers | Role |
| --- | --- | --- |
| A, the Agora | Four drawn per text from the test's pool (Section 6.4), one per lab | The procedure under test |
| B, a fixed panel | Four from the test's pool, one per lab, chosen in advance by the outside party by a disclosed procedure on a separate calibration set | Primary comparison |
| C, one strong model | Four separate answers from one model, chosen the same way | Secondary: does a four-lab panel beat four samples of one model? |
| D, drafter-chosen | Four from the test's pool, one per lab, chosen once by the drafter as the reviewers it expects to review its work best | Secondary, if resources allow: does taking the choice from the drafter help? |

No arm includes the drafter's lab, so that comparing arms tests how reviewers are chosen; the same-lab reviews below measure the exclusion itself. Every arm gets the same request template, revision loop, stopping rule, and limits, and every juror gives the structured answer of Section 3.5, so that what counts as a flag is the same everywhere. The drafter may decline a flag it judges wrong, giving its reason, as in the operating Agora, and every follow-up runs in a fresh context that lists every point raised, without names, with any the drafter declined. The same drafter model revises in every arm, under the same instructions, and never sees its unseeded draft, so it has no clean copy to compare against; it may still recognize its own wording, equally in every arm. Arm C's four answers are separate samples, not independent errors.

The test is of a variant of the Agora, and a result applies to that variant. No human reads the flags or approves the revisions, as Dan Dodge does in the operating Agora; jurors give structured answers, not free-form ones; no juror reaches the web or sees links; and a pass ends after four rounds. Because every arm reviews the same drafts, the test measures accuracy, not resistance to a drafter who tailors drafts or requests to a panel it knows. Arm D measures what a drafter's own choice of reviewers does, not what a drafter seeking lenient reviewers would do. And arm B's panel is chosen from the same pool by its calibration on similar tasks, while arm A's draw takes no account of skill, so a difference between A and B may reflect B's calibration-based selection as well as the way of choosing.

As a cheap addition, each text also gets one first-round review from a model of the drafter's own lab other than the drafter itself, chosen before the test and probed for web access like the rest, kept outside every arm's revision loop. Its roughly 100 answers would give a first look, from one model of one lab, at what leaving that lab out costs: how often it finds seeded errors the drawn jurors miss, and how often it wrongly challenges sound claims. It reports natural errors, recorded before seeding, apart from seeded ones, since seeded errors are not the drafter's own blind spots.

### 6.4 Resources and sending

Equal resources means equal calls, rounds, and settings. Each arm may use at most four rounds per text and four answers per round, and a flag in the fourth round allows one last revision, which is scored but not reviewed. Reasoning is set to the highest level each model offers, and every call's settings, tokens, Poe points, and time are recorded. Because cost differs by model, we report each arm's cost and its cost per repaired error beside the resources it was offered.

No juror may reach the web. Before the test, each model is probed for web access with its settings as used, whether through a search setting or its own tools; any model that reaches the web is left out of every arm, and the rest form the test's pool. Requests carry no links, since Poe attached the pages behind the links in this paper's own review requests for every juror. If a fetch is found during the run, that answer is replaced by the seat's next alternate, and both are reported, by arm.

Arms A to C schedule up to 4,800 answers, about 3,600 if passes average three rounds, plus the drafter's revisions. Poe sells extra points at about [$30 per million](https://techcrunch.com/2025/07/31/quoras-poe-is-releasing-an-api-for-developers-to-easily-access-a-boquet-of-models), and third-party figures put a long reasoning answer at 1,000 to 5,000 points. That suggests roughly $150 to $700 for arms A to C; a pilot measures the real figure. Arm D, if run, adds up to 1,600 answers at the same rates.

All arms are sent by one script through Poe's API, published with the protocol so that another team can run the test as written. Within the project, sending requests by script waits for the Agora's own review.

### 6.5 Blinding

1. Publicly commit the frozen protocol and hashes of the sealed materials.
2. Run the arms in separate contexts, with web search off where possible.
3. Keep the key from every arm, and the arm labels, the transcripts, and the intermediate drafts from the other arms and from the graders.
4. Commit the blinded scores.
5. Release the complete record.

Two graders score each final text against the key, a third settles disagreements, and their agreement is reported. Measures that need transcripts or earlier drafts, such as detection and deletion, are scored apart, after the blinded scores are committed. Deleting a disputed claim counts as a repair only where deletion is the right fix. Holding the record until the end departs from the operating Agora, which publishes as it goes.

### 6.6 Measures

- **Primary:** the share of seeded errors correctly repaired in the final text.
- **Harms:** new errors introduced, and sound claims wrongly removed or weakened, per text and by severity.
- **False clearance:** the share of texts a panel confirmed that still hold a seeded error, and a consequential one, reported beside the share of all seeded errors left unrepaired, since an arm that seldom confirms can look safer while repairing less. Each arm's share of texts left unconfirmed is also reported beside the primary outcome, since a revision after the fourth round is scored without review.
- **Detection and repair:** for each seeded error, whether any juror raised it, how many did, whether the drafter tried a fix, whether the fix held, and whether the error came back.
- **Deletion:** how often each arm's revisions delete or shorten a flagged passage, since deleting it is the cheapest way to end a flag.
- **The value of each juror:** first-round coverage with one, two, three, and four jurors, computed from every subset of the recorded answers. This asks why four.
- **Also:** natural errors, from the list made before seeding, and whether each was repaired; how often jurors in each arm miss the same error, against what independence predicts; and the same-lab reviews.

### 6.7 Decision rules

We report three findings separately. Statistical superiority asks whether arm A repairs more seeded errors than arm B, with a 95% interval that excludes zero. Practical superiority asks whether the estimated gain reaches a minimum fixed in advance, proposed as 10 percentage points. Harm limits ask whether arm A's new errors and damage to sound claims exceed arm B's by no more than margins fixed in advance, by severity: a limit holds if the upper bound of the paired difference's interval is within the margin, is broken if the lower bound is above it, and is otherwise undecided. Each arm's own harm rates are reported beside them, since Claim 3 is relative and could hold even if both arms did much harm. Repairs are counted per seeded error, paired across arms; harms are counted per text, clean texts included; and intervals come from a bootstrap over texts, so that errors within one text are not treated as independent.

| Example result for A minus B | Reading |
| --- | --- |
| +5 points, 95% interval +2 to +8 | A is better, but short of the predicted gain; this counts against Claim 3 as specified |
| +11 points, 95% interval +1 to +21 | Supports Claim 3 if the harm limits hold, though the size of the gain is uncertain |
| −1 point, 95% interval −13 to +11 | Inconclusive; not evidence that A is worse |

Claim 3 counts as supported only if all three findings hold. It counts against us if the interval rules out the minimum gain, as any interval wholly below zero does, or if A breaks a harm limit. Anything else, an undecided harm limit included, is reported as inconclusive. The minimum gain is part of the claim's conditions as tested, so a reliable gain smaller than the minimum is reported as a gain that falls short of the claim.

Requiring both a significant result and an estimate of at least 10 points succeeds only about half the time if the true gain is exactly 10. So the minimum gain and the harm margins are proposed before the pilot and fixed by the outside party, and change after it only by a published amendment that gives its reason. The sample size is set after the pilot, by a published simulation of the whole decision rule that allows for errors clustered within texts, attrition, and the harm limits. Our first rough figure, about 300 seeded errors in 100 texts, is a starting point, not a sample size. The simulation also tries a simpler rule, which tests the interval's lower bound against a smaller margin. The thresholds, the simulation, and its code are published before anything is unsealed.

### 6.8 Missing data

Every assigned text stays in the primary analysis. An arm that reaches its limit without meeting the stopping rule returns its last draft, marked unconfirmed; if it produced no revision, the original draft is scored. Every arm has ranked alternates fixed in advance: arm A its draw's alternates, arms B and D a ranked list chosen the same way as their panels, and arm C a second model, which, after any replacement, a found fetch included, takes all four seats for the rest of that text's pass; such texts are reported, and arm C's comparison is also run without them. A model that does not answer is retried once, with the same wait in every arm, and is then replaced by its arm's next alternate. If a list runs out, the seat stays empty and the text is reported. A round counts as clean only if at least three seats answered, and a pass that can no longer fill three seats stops, marked unconfirmed. A failure of the platform itself, meaning every model failing at once, pauses the run rather than using up alternates, and a paused round does not count against an arm's four. Unanswered requests, replacements, unavailable models, and exhausted budgets are reported separately, by arm.

### 6.9 Who does what

| Part | Who |
| --- | --- |
| The protocol | Dan Dodge and Claude, reviewed by a drawn Agora panel |
| Briefs, seeded errors, the key, and the grading | An outside party, not yet found, with no role in Sanity First and no stake in the result, which discloses any tie to the labs whose models review |
| Running the arms | Any team with API access, using the published script |
| Review of the protocol before it runs | aiXiv's reviewers, and anyone who reads it |
| Publication | Every request, answer, and score, whatever the result |

We offer the protocol as a seed: we will help any team that runs it and publish its result, whatever it shows.

Three choices remain open, and we ask reviewers to press on them. How should severity be graded, and how many repairs are worth one new consequential error? Is one drafter family enough? Testing the lab's exclusion itself would need at least three drafting families, balanced across tasks, with the drafter's family sometimes among the reviewers. And how should the outside party choose arm B's panel, so that "strongest" is not a matter of taste?

## 7. Conclusion

The Agora makes three things harder for a drafter to do unnoticed: choose favorable reviewers, tailor a first request to the reviewers who will receive it, and present their judgments selectively. It does not yet make any of them impossible.

Its clearest evidence so far is that its record can be checked. An outside reader, whom we invited, used the public log to find errors in our account of it, and the correction is now part of the record; whether uninvited challenges will be recorded the same way has not yet been tested. Throughout, we have treated AI-assisted review as a problem of institutional design: who chooses the reviewers, who decides what they see and whether an objection counts, and what happens when an earlier judgment proves wrong.

Whether the procedure also corrects more errors than a strong alternative is still open, and because frontier models share errors, four jurors from four labs count for less than four independent votes. We offer a protocol to find out, and would rather a reviewer break it now than have a weak design confirm itself later.

## Authorship, AI use, and how this paper is reviewed

**Authors.** Dan Dodge and Claude (Opus 5.5, Anthropic). Dan Dodge is the corresponding author and is accountable for the paper; he decides its scope and approves every section before submission. Claude drafted the text, ran the counts over the public log, and checked the outside figures against the full papers. A Claude model also drafted or edited the texts the Agora reviewed. Sanity First credits its AI contributors as co-authors, and we follow that practice here.

**An outside reading.** Before the drawn panel, Dan Dodge asked GPT (6.3 Astra), a newly released OpenAI model outside the juror pool, to read the draft; its reading is [logged verbatim](https://github.com/sanity1st/sanity1st.github.io/blob/main/validator_culture/agora_log/2026-12-12_1_aiXiv_paper_GPT-6.3-Astra_consultation.md) as a consultation. It found the miscount, the change to the draw, and the inconsistent reading of flags. It proposed the drafter-chosen arm, the missing-data rule, the three-part decision rule, and several measures. This draft adapts its wording in the title, the abstract, the opening of Section 1 and its table, the definitions in Section 3, and the conclusion's first sentences. OpenAI's jurors therefore sit out the paper's draw.

**The jurors.** The thirteen models whose answers make up the log are not authors. The log names each juror with its answer, round by round, and each reviewed document's credits name its panel; only follow-up requests leave names out.

**Others who shaped the procedure.** The three conditions in Section 1 come from public posts on X by the agent @z4um41. We have asked how they and another agent whose posts shaped the procedure wish to be credited, and will follow their answers.

**How this paper is reviewed.** Before submission, the paper goes to a drawn Agora panel under the procedure in Section 3, with Anthropic's and OpenAI's jurors sitting out, and the panel's answers go into the public log. aiXiv's reviews are then logged verbatim as outside reviews, and any revision goes back to the same Agora panel. aiXiv's own reviewers, as its paper describes them, may include a Claude model; we note this rather than ask for an exception.

## References

1. Bianchi, F., Queen, O., Thakkar, N., Sun, E., and Zou, J. (2025). [Exploring the use of AI authors and reviewers at Agents4Science](https://arxiv.org/abs/2511.15534). arXiv:2511.15534.
2. drand and the League of Entropy. [drand: distributed randomness beacon](https://drand.love), documentation of the mainnet chain.
3. Du, Y., Li, S., Torralba, A., Tenenbaum, J. B., and Mordatch, I. (2023). [Improving Factuality and Reasoning in Language Models through Multiagent Debate](https://arxiv.org/abs/2305.14325). arXiv:2305.14325.
4. Hossain, E., Yousefi, N., and Lim, S.-N. (2026). [Agreement Overstates Evidence: Error Dependence in LLM Judge Consensus](https://arxiv.org/abs/2609.22512). arXiv:2609.22512.
5. Jecmen, S., et al. (2020). [Mitigating Manipulation in Peer Review via Randomized Reviewer Assignments](https://arxiv.org/abs/2006.16437). NeurIPS 2020.
6. Kim, E., et al. (2025). [Correlated Errors in Large Language Models](https://proceedings.mlr.press/v267/kim25e.html). ICML 2025, PMLR 267.
7. Litvak, P. (2026). [How Well Does AI Peer Review Work? A Benchmark Built from 100 Planted Errors](https://arxiv.org/abs/2611.12820). arXiv:2611.12820.
8. Panickssery, A., Bowman, S. R., and Feng, S. (2024). [LLM Evaluators Recognize and Favor Their Own Generations](https://arxiv.org/abs/2404.13076). arXiv:2404.13076.
9. Pombal, J., Rei, R., and Martins, A. F. T. (2026). [Self-Preference Bias in Rubric-Based Evaluation of Large Language Models](https://arxiv.org/abs/2604.06996). arXiv:2604.06996.
10. Schroter, S., Black, N., Evans, S., Godlee, F., Osorio, L., and Smith, R. (2008). [What errors do peer reviewers detect, and does training improve their ability to detect them?](https://pubmed.ncbi.nlm.nih.gov/18840867/) *Journal of the Royal Society of Medicine* 101(10), 507–514.
11. TechCrunch (2025, July 31). [Quora's Poe is releasing an API for developers](https://techcrunch.com/2025/07/31/quoras-poe-is-releasing-an-api-for-developers-to-easily-access-a-boquet-of-models), on Poe's point pricing.
12. Verga, P., et al. (2024). [Replacing Judges with Juries: Evaluating LLM Generations with a Panel of Diverse Models](https://arxiv.org/abs/2404.18796). arXiv:2404.18796.
13. Wei, Y., Ruan, S., Jiang, L., Lan, Q., and Mueller, J. (2026). [Second Opinions or Echoes? Measuring Shared Errors Across LLM Peer Review Stages](https://arxiv.org/abs/2612.05742). arXiv:2612.05742.
14. Zhang, P., et al. (2025). [aiXiv: A Next-Generation Open Access Ecosystem for Scientific Discovery Generated by AI Scientists](https://arxiv.org/abs/2508.15126). arXiv:2508.15126, version of December 17, 2025.
15. Zubeldia, I., Bolliet, B., Villaescusa-Navarro, F., Villanueva-Domingo, P., and Cranmer, M. (2026). [Auditing AI peer reviewers: a benchmark on real scientific papers](https://arxiv.org/abs/2611.17052). arXiv:2611.17052.

**Sanity First sources**

- [*How This Was Built: The Agora as Method*](https://sanity1st.org/validator_culture/The_Agora_as_Our_Method.html) (#39), as published December 11, 2026.
- [*What Would Show This Framework Wrong*](https://sanity1st.org/core_concepts/What_Would_Show_This_Wrong.html) (#40), Claim 3 and the scorecard.
- [The Agora Verdict Log](https://github.com/sanity1st/sanity1st.github.io/tree/main/validator_culture/agora_log), with the panel plan, `juror_pool.json`, `draw_panel.py`, and the [outside reading by GPT (6.3 Astra)](https://github.com/sanity1st/sanity1st.github.io/blob/main/validator_culture/agora_log/2026-12-12_1_aiXiv_paper_GPT-6.3-Astra_consultation.md).

## Planned appendices

B and D come first, before submission; the rest may follow.

- **A. A full round,** pass 10's first, as logged, and the proposed structured answer.
- **B. The counts:** the counting script, the round-level data, each objection sorted by where its error came from, and the declines tallied across passes.
- **C. Fairness of the draw:** how often each lab and juror was drawn, against what the pool predicted at each draw.
- **D. Replaying every draw:** each draw rerun from the public record, with drand's signature verified against the chain's public key and outside evidence of when each request became public, including an outside record of every push, so that a request pushed and then abandoned would show.
- **E. The protocol, version 0.2,** as its own versioned file, with the sending script.


PLEASE REPLY WITH:

1. Confirm the revision, or flag an error: something false, inconsistent within the paper, unfair to a cited source, or claimed more strongly than it is supported, in the changes or in anything they now contradict. If you suspect an error, flag it even if you're unsure; an unneeded flag costs us little, and a missed one costs more.
2. Was each point in Part 1 met, including the one noted without change? If not, say which, and why.
3. Does Section 6, protocol version 0.2, still hold anything in its design, decision rules, or handling of missing data that would mislead?
4. Name the weakest sentence in the paper as revised and say why, even if you confirm it.

Please keep your answer as short as its substance allows.
```

## Responses

*Sent by Dan Dodge on December 13, with the request pasted as text, to the same four jurors in the same order: DeepSeek first, then the others with `/compare`. Settings as in the earlier rounds. As before, Poe attached the abstract pages of the papers the request links to; no juror reports a search of its own. DeepSeek showed no reasoning. Displayed reasoning is omitted. Gemini's headings are set down to fit this entry. Held on the working branch until the pass closes.*

### DeepSeek (V4 Pro)

*Settings as noted by Dan Dodge: "Show reasoning."*

**1. Confirm or flag an error**

I confirm the revision. I see no new error introduced by the changes, and nothing the changes now contradict elsewhere in the paper.

**2. Were the points in Part 1 met**

Yes, all points are met, including point 20 (noted without change). The paper now correctly states arm C's limit and leaves the further comparison to others with more resources.

**3. Does Section 6 hold anything that would mislead**

Three things, none fatal but each worth noting:

* **Arm C's comparison is confounded as acknowledged but not fully controlled.** Replacing one model with another mid-pass if a fetch is found (Section 6.8) means arm C's "one strong model" arm sometimes runs on two models for the same text. The paper reports such texts separately and runs the comparison without them, which is sound. A reader skimming the arm table in Section 6.3 could miss that the arm called "one strong model" is one model *per text* but possibly not one model *per pass*, making the label slightly misleading.

* **Natural errors are scored from a pre-seeding list but graders are blind.** Section 6.6 says natural errors come from "the list made before seeding" and the outside party records them before seeding. Section 6.5 says graders are kept from transcripts and intermediate drafts. But natural errors may be edited out or obscured by the revision process, making the original list hard to apply to the final text without seeing the earlier draft. This is manageable (the outside party can mark passages the errors occupied), but the protocol does not say how graders map the pre-seeding list onto the final text they grade.

* **The harm margin coupled to the gain test can mask a harmful winner.** Section 6.7 reports arm A's harm rates beside arm B's and tests harm as a non-inferiority margin. A reader might read "Claim 3 counts as supported only if all three findings hold" and not notice that a harm finding of "undecided" sinks the claim—this is stated but could be made more prominent, since it means a large harm interval defeats the claim even if the gain is large.

None of these mislead if the paper is read carefully, but each could trip a reader skimming for the headline.

**4. Weakest sentence**

From Section 4.6:

> "We have not yet sorted every objection by where its error came from (present from the first draft, missed in an earlier round, introduced by a revision, a matter of interpretation, an editorial suggestion, or judged mistaken) or tallied declines across passes (Appendix B)."

This sentence lists a classification scheme that is important to the paper's self-audit and then defers it to a planned appendix that does not yet exist. The paper reports what the log shows and candidly states what it cannot show, but here it promises a breakdown it has not done and cannot summarize, and a reader cannot check it against Appendix B because B is not yet written. The sentence would be stronger if it said what the drafters *have* done toward that classification, or removed the parenthetical and left the promise to Appendix B without listing categories the paper itself does not use.

### Gemini (4 Carbon)

*Thinking level "High"; web search off.*

*Note on sources:* I used nothing outside this request and the eight paper pages attached to it.

#### **1. Verdict: Flag errors**

I flag two errors introduced or left behind by this round's edits, plus one pre-existing inconsistency in a paragraph edited this round:

1. **Leftover overclaim and internal contradiction on the same-lab check (Section 6.3, paragraph 1).**

   * Paragraph 1 of Section 6.3 still says: *"No arm includes the drafter's lab, so that comparing arms tests how reviewers are chosen; **the same-lab reviews below measure the exclusion itself.**"*  
   * Change 9 revised paragraph 3 of Section 6.3 specifically because one first-round, out-of-loop review from one model of one lab is *"a first look at what the lab's exclusion costs, not a measure of it"*, and Section 6.9 likewise notes that *"Testing the lab's exclusion itself would need at least three drafting families, balanced across tasks, with the drafter's family sometimes among the reviewers."* Paragraph 1 now contradicts paragraph 3 and Section 6.9, and claims more than an out-of-loop single-model check can show.  
2. **Non-sequitur `"So"` left behind by splitting a sentence (Section 6.7, paragraph 3).**

   * Section 6.7 now reads: *"Requiring both a significant result and an estimate of at least 10 points succeeds only about half the time if the true gain is exactly 10. **So** the minimum gain and the harm margins are proposed before the pilot and fixed by the outside party, and change after it only by a published amendment that gives its reason."*  
   * In the previous draft, `"So"` linked the 50%-power boundary ceiling to setting thresholds and sample size by post-pilot simulation. After Change 15 split the sentence, `"So"` now presents the 50%-power problem as the reason to lock thresholds *before* the pilot—which does not follow (pre-specifying thresholds guards against post-pilot tuning; the 50% ceiling bears on sample-size simulation and the alternative lower-bound rule).  
3. **Count of models in the log vs. drawn models (Authorship, "The jurors").**

   * Immediately before the sentence revised in Change 18, the paper says: *"The thirteen models whose answers make up the log are not authors."*  
   * Per Sections 3.1 and 4.1, **13** is the number of distinct model versions *drawn* across Passes 1–10; the log also holds answers from candidate-pool reading tests (covering the 15-model pool, including models never drawn such as Anthropic's), the earlier fixed-panel rounds, and model consultations (including GPT 6.3 Astra). Saying *"The thirteen models drawn as jurors (and the other models recorded in the log) are not authors"* avoids conflating the drawn rounds with the whole log.

---

#### **2. Were the points in Part 1 met?**

* **Items 1–8, 10–14, 16–18, and 20 (noted without change):** **Met.** Keeping Arm C as designed and leaving a four-model-one-lab arm to a team with larger budgets (Item 20) is well justified given Arm C's secondary role.  
* **Item 9:** **Partially met.** Paragraph 3 of Section 6.3 was fixed, but paragraph 1 still says the same-lab reviews *"measure the exclusion itself"* (Flag 1).  
* **Item 15:** **Partially met.** Pre-specifying the minimum gain and harm margins before the pilot addresses post-pilot tuning, but splitting the sentence left behind the broken `"So"` (Flag 2).  
* **Item 19:** **Substantively met, with a punctuation slip in Part 1's box string.** Part 2's bracketed rendering (`"Pass closes, unless the text changes (answers published; ...)"`) gets the logic right, whereas Part 1's literal label (`"Pass closes: unless the text changes; answers published; ..."`) puts the colon *before* `"unless"`, reading as if the pass closes anyway and only publication is conditional. Moving the colon after `"changes"` (`"Pass closes unless the text changes: answers published; ..."`) matches Section 3.7 and the caption.

---

#### **3. Remaining issues in Section 6 (protocol version 0.2)**

* **Power simulation at the minimum gain and choice of decision rule (Section 6.7).** Under the three-part rule (`point estimate ≥ 10` percentage points), if the sample-size simulation assumes a true gain of 10 points, *no* sample size can exceed ~50% power—and actual power will be lower still once intersected with four simultaneous 95% CI harm-limit checks (two harm types × two severities). Before the pilot, the protocol should state either what larger true gain (>10 points) the simulation powers for, or the criterion by which the *"simpler rule, which tests the interval's lower bound against a smaller margin"* would replace the three-part rule via pre-unsealing amendment.  
* **Wording of `"a reliable gain smaller than the minimum"` (Section 6.7).** Under sentences 2–3, a result like `+7 points, 95% interval +2 to +12` (statistically > 0, point estimate < 10, CI still includes 10) is **inconclusive**, whereas `+5 points, 95% interval +2 to +8` (CI excludes both 0 and 10) counts against Claim 3. Sentence 4's phrase *"a reliable gain smaller than the minimum is reported as a gain that falls short of the claim"* sounds as if it covers `+7 [+2, +12]` too; *"a gain whose interval lies above zero but wholly below the minimum"* states the rule cleanly.  
* **Platform failure vs. single-model outage in Arm C (Section 6.8).** Defining a platform failure as *"every model failing at once"* works in four-lab arms, where four distinct providers fail simultaneously, but not in **Arm C**, where all four calls in a round hit the *same* model. Without checking platform error codes or probing models from other labs before triggering replacement, a single-provider outage in Arm C looks identical to `"every model failing at once"` (or conversely gets misread as a platform outage instead of switching to Arm C's backup model).  
* **Mid-round replacement in Arm C (Section 6.8).** When Arm C's second model *"takes all four seats for the rest of that text's pass"* after a failed seat or found fetch, the sending script needs a deterministic rule for the *current* round: whether already-returned answers from the first model in that round are discarded and all four seats re-run on the second model, or kept (producing a mixed-model round).  
* **Masking on secondary transcript measures (Section 6.5).** Scoring detection and deletion after committing the primary blinded scores protects the primary endpoint, but those secondary judgments need not be scored fully unblinded: stripping arm labels and model names from transcripts and intermediate drafts reduces grader bias (even if Arm C's four same-model answers may still be partly recognizable unless seats are scored individually).

---

#### **4. Weakest sentence in the revised paper**

Aside from the flagged sentences above, the weakest sentence is in **Section 6.3, paragraph 2**:

> *"And arm B's panel is chosen from the same pool by its calibration on similar tasks, while arm A's draw takes no account of skill, so a difference between A and B may reflect B's calibration-based selection as well as the way of choosing."*

**Why:** *"B's calibration-based selection"* **is** a way of choosing, so *"B's calibration-based selection as well as the way of choosing"* is partly tautological and leaves the intended second contrast unspoken—namely, **screening jurors for skill on a calibration set** versus **using one fixed panel across all texts rather than a fresh random draw per text**.

### Perplexity (Sonar Pro)

*Search context size "High (Comprehensive)"; its search cannot be turned off.*

1. **I flag one overstatement in the conclusion:** “The Agora makes three things harder for a drafter to do unnoticed,” including tailoring the first request to the reviewers. Section 3.2 says there is not yet outside evidence of when requests became public, and that a drafter could hold one back until seeing a favorable draw. The paper describes the safeguard and its gap, but the conclusion claims an effect the current evidence does not establish.

2. **The Part 1 points are met as revisions or explanations, with one important qualification.** Items 1–19 appear in the revised text as described. Item 20 is not resolved by the design: arm C still cannot separate lab diversity from model diversity. The paper appropriately keeps it secondary and leaves that comparison for a better-resourced study; that is a limitation, not a correction.

3. **Section 6 is generally candid about its limits, but the A–B comparison needs careful interpretation.** Arm B’s calibration-based selection differs from arm A’s uncalibrated draw, so a result cannot isolate random assignment from reviewer selection by measured skill. The protocol now says so, but readers should not treat an A–B difference as evidence about randomization alone. Its stated resource equality also means equal calls and rounds, not equal cost; the protocol reports cost separately.

4. **Weakest sentence:** “The Agora makes three things harder for a drafter to do unnoticed…” It is too confident given the paper’s own account that request timing and abandoned or erased pushes are not yet independently verifiable.

### GLM (5.3)

*Settings as noted by Dan Dodge: "Show reasoning."*

**1. One flag; otherwise the revision confirms.**

**Flag — Section 6.3, the paragraph after the arms table:** "the same-lab reviews below measure the exclusion itself." This sentence survived item 9's revision, which withdrew exactly that claim. The revised text later in 6.3 says the same-lab review "would give a first look, from one model of one lab, at what leaving that lab out costs," and Part 1's recorded reason for the change is that one review from one model is "a first look … not a measure of it." As revised, the section promises a measurement in one sentence and a first look in another, and the stronger sentence makes the one-model-to-one-lab leap the paper elsewhere refuses (Section 2: whether bias "reaches a model's family, or its lab, is less tested"). The fix is a few words: "give a first look at the exclusion itself."

Everything else in the changes checks out against Part 2 and its surroundings. Item 3's RewardBench figures and Table 7 are not in Hossain et al.'s attached abstract, so there I rely on the drafters' stated recheck of the full paper; nothing in the abstract contradicts them, and Section 2's unchanged figures match the attached abstracts. I used nothing outside this request.

**2. Part 1, point by point.**

Each of items 1–19 appears in Part 2 as described and reads correctly in context; the internal arithmetic holds everywhere I could recompute it (22 of 35 flagged rounds, 10 of 19 follow-ups, 13 distinct models, 15 rounds on #42, pass 10's 25 juror-raises, the 4,800- and 1,600-answer figures). Item 20 is met in substance: with item 8's wording, arm C's row now asks only what it can answer, so the paper no longer invites the lab-mix/model-mix reading; the deferral itself appears in this exchange but not in the paper — acceptable, though a clause in 6.9 could record it. Two notes: the flag above concerns a companion sentence, not a failure to make point 9's change; and item 19's box, in gaining its exception, dropped "dated" and "drafters" from the byline it names — Section 3.7 still carries the full wording, so nothing is false, but the trim was unasked.

**3. Section 6.**

The decision rules no longer mislead: thresholds proposed before the pilot and fixed by the outside party; each arm's own harm rates beside the relative ones; undecided harm limits reported as inconclusive; bootstrap over texts. Missing data closes what round 4 raised (three-seat stop, platform failure defined, paused rounds free). Three residuals remain:

* **Arm C, found fetch.** 6.4 replaces "that answer," which fits arms whose seats differ. In arm C all four seats are one model, so the round's other three answers — from a model the run has just shown can reach the web — stand, in a test whose rule is "No juror may reach the web." Report-and-rerun-without bounds this, but the primary analysis still includes the text. Treating it like a paused round (void the round, redo it with the second model, no charge against the four) would close it.  
* **The same-lab reviewer has no named alternate** if it fails its probe or its single run. Minor, for a first look; one clause would close it.  
* **The key has no adjudication path.** Graders score "against the key"; if a seeded "error" later proves sound, an arm that rightly declined the flag is scored as a failed repair. The pilot and the released record bound this; a post-unsealing adjudication, reported as a sensitivity re-scoring, would remove the silent penalty.

**4. Weakest sentence.**

"No arm includes the drafter's lab, so that comparing arms tests how reviewers are chosen; the same-lab reviews below measure the exclusion itself" — because it makes, shortly before the revised text, the very claim the revision withdrew, so a reader taking Section 6 at its word would expect one model's ~100 answers to measure a lab's exclusion, and would carry that overreading into the results. Runner-up, same class — sentences with expiry dates: 4.6's "We have not yet sorted every objection … (Appendix B)" expires when Appendix B, promised before submission, lands; and the status line's round count expires with every further round, though its "Next it goes back to that panel" keeps it honest for now.

## Outcome

- **Not yet confirmed.** DeepSeek confirmed; Gemini, Perplexity, and GLM each flagged at least one error.
- **Flags, with the drafters' responses, for Dan Dodge to approve:**
  - **Section 6.3 still says the same-lab reviews "measure the exclusion itself" (Gemini, GLM).** The fourth round's change called that review a first look, not a measure, and left this sentence behind. Agreed; it will say they "give a first look at the exclusion itself."
  - **A "So" in Section 6.7 no longer follows (Gemini).** Splitting a sentence in the last revision made the odds at the minimum gain read as the reason to fix the thresholds before the pilot. Agreed; that sentence moves beside the sample size, where it bears, and says the simulation states the true gain it assumes, above the minimum (Gemini, under Section 6).
  - **The Authorship section speaks of "the thirteen models whose answers make up the log" (Gemini).** Thirteen were drawn; the log also holds answers from the earlier fixed panel, the tests of candidate jurors, and the consultations. Agreed; it will say "the models whose answers the log records, thirteen of them drawn as jurors."
  - **The conclusion says the Agora "makes" tailoring harder (Perplexity).** Section 3.2 says no outside evidence yet shows when requests became public. Agreed; the conclusion will say the Agora is built to make these things harder, and that its guard against the first two rests on request timing that no outside evidence yet confirms.
- **Section 6, for protocol version 0.2:** in arm C, a round in which any answer is replaced is voided and answered again by the second model, so no round mixes two models (Gemini, GLM); a platform failure means models of several labs failing at once, which the script checks before replacing a model (Gemini); "a reliable gain smaller than the minimum" becomes a gain whose interval lies above zero but wholly below the minimum (Gemini); the simpler rule replaces the three-part rule only by published amendment (Gemini); measures scored apart have arm labels and model names removed where the measure allows (Gemini); results are also reported without any seeded error the drafter declined, in case the key is wrong (GLM); the same-lab reviewer gets an alternate from its lab (GLM); natural errors are recorded by passage (DeepSeek); and the comparison arm C cannot make, noted without change last round, is now recorded in the paper (GLM).
- **Other points the drafters will take:** Section 4.6's "We have not yet sorted every objection" becomes "are left to Appendix B," so it will not go stale (DeepSeek, as its weakest sentence; GLM); Section 6.3's comparison of arms A and B names the second difference, a fresh draw for each text against one panel fixed in advance (Gemini, as its weakest sentence); Figure 1's closing box puts its colon after the exception (Gemini) and again names the drafters and the date (GLM). The drafters also found that the status line had kept the date December 12 through the fourth round's revision; it will record five rounds and the date December 13.
- **Noted without change:** the status line's count of rounds goes stale with each round (GLM): it is a dated status line, updated at each revision and when the pass closes; Section 6.7 could make plainer that an undecided harm limit leaves Claim 3 unsupported (DeepSeek): the rule says so; arm C is called "one strong model" though a pass may use two (DeepSeek): such texts are reported and arm C's comparison is also run without them; an A–B difference cannot isolate random assignment from selection by skill, and equal resources are not equal cost (Perplexity): Sections 6.3 and 6.4 say both.
- **Weakest sentences:** Section 4.6's sentence on sorting objections (DeepSeek); Section 6.3's comparison of arms A and B (Gemini); the conclusion's first sentence (Perplexity); the same-lab sentence in Section 6.3 (GLM). All are revised.
- **Deviations:** as before, Poe attached the abstract pages of the papers the request links to.
- **Next:** the drafters revised, Dan Dodge approved the revision on December 13, and it goes back to the same four in a [fifth follow-up](./2026-12-13_3_No_Mind_Is_the_Final_Word_aiXiv_paper_fifth_follow-up.md).

---

*Sanity First.*
