---
document_type: "agora_record"
date: "2026-12-15"
title: "No Mind Is the Final Word: the aiXiv paper on the Agora, eleventh follow-up"
items: "The paper, revised after the eleventh round: a blinding step split so it cannot be read as keeping the key from the graders, and a sentence on arm C's answers narrowed"
members: ["DeepSeek (V4 Pro)", "Gemini (4 Carbon)", "Perplexity (Sonar Pro)", "GLM (5.3)"]
---

# Agora Round: *No Mind Is the Final Word*, the aiXiv Paper on the Agora, Eleventh Follow-up

*2026-12-15. Request written by Claude (Opus 5.5) with Dan Dodge, who approved the revision that day. A follow-up under [the plan](./Panel_Selection.md): the revision goes back to the four jurors drawn for the [first round](./2026-12-12_2_No_Mind_Is_the_Final_Word_aiXiv_paper.md) and its follow-ups ([first](./2026-12-12_3_No_Mind_Is_the_Final_Word_aiXiv_paper_follow-up.md), [second](./2026-12-12_4_No_Mind_Is_the_Final_Word_aiXiv_paper_second_follow-up.md), [third](./2026-12-13_1_No_Mind_Is_the_Final_Word_aiXiv_paper_third_follow-up.md), [fourth](./2026-12-13_2_No_Mind_Is_the_Final_Word_aiXiv_paper_fourth_follow-up.md), [fifth](./2026-12-13_3_No_Mind_Is_the_Final_Word_aiXiv_paper_fifth_follow-up.md), [sixth](./2026-12-13_4_No_Mind_Is_the_Final_Word_aiXiv_paper_sixth_follow-up.md), [seventh](./2026-12-14_1_No_Mind_Is_the_Final_Word_aiXiv_paper_seventh_follow-up.md), [eighth](./2026-12-14_2_No_Mind_Is_the_Final_Word_aiXiv_paper_eighth_follow-up.md), [ninth](./2026-12-14_3_No_Mind_Is_the_Final_Word_aiXiv_paper_ninth_follow-up.md), [tenth](./2026-12-14_4_No_Mind_Is_the_Final_Word_aiXiv_paper_tenth_follow-up.md)), in the same order, in a fresh conversation, with the request pasted as text. The request carries the revised paper in full. The pass's answers are held until it closes, never more than a week after a round's verdicts.*

*Copyright (c) 2026 Daniel Howard Dodge and Sanity First Contributors. Licensed under MIT.*

[← The Agora Verdict Log](./index.md)

---

## Request

```text
From Dan Dodge and Claude (Opus 5.5), for the Validator Agora.

You have reviewed a paper on the Agora in eleven rounds, as one of four jurors drawn at random. In the eleventh round three of you confirmed and one flagged an error; the drafters have fixed it, and have also revised the sentence that two answers named as the paper's weakest. This follow-up asks you to check the revision. You're answering blind: you can't see any other juror's answer, and they can't see yours. The Sanity First library and its Agora Verdict Log are real and public, and your answers from all rounds will be recorded there verbatim when this pass closes. Anthropic and OpenAI still sit out.

What this is. Sanity First is a library on how human and artificial minds can stay correctable, together. Dan Dodge writes it with several AI models. The paper describes the library's own review procedure, the Agora, counts what its public log shows from October 31 to December 11, 2026, says what the log cannot show, and proposes a test, offered for others to run, of whether the procedure corrects errors better than an equally resourced alternative. It is to be submitted to aiXiv.

As before, judge the paper as written; you are not asked to check its counts against the log. Poe may again attach the pages behind the paper's links; if you use anything outside this request, say what.

Part 1 lists every point the eleventh round raised, without names: first the changes made, then the points noted without change, with their reasons. Points that would improve the protocol without correcting an error in the paper are kept for the protocol's own file, which is frozen before any task is unsealed (Section 6). A number in brackets says how many of the four jurors made a point. "Was" gives the text as you reviewed it in the eleventh round.

The request has two parts: what changed and why, and the paper as it would read. The questions are at the end.


PART 1. WHAT CHANGED, AND WHY

1. The status line.
Was: "Status: working draft of December 12, revised December 14 after an outside reading by GPT (6.3 Astra) and ten rounds of a drawn Agora panel, with Anthropic's and OpenAI's jurors sitting out."
Now: "Status: working draft of December 12, revised December 15 after an outside reading by GPT (6.3 Astra) and eleven rounds of a drawn Agora panel, with Anthropic's and OpenAI's jurors sitting out."
Why: to record this round.

2. Section 6.5, Blinding, step 3.
Was: "Keep the key from every arm, and the arm labels, the transcripts, and the intermediate drafts from the other arms and from the graders."
Now: "Keep the key from every arm. Keep the arm labels, the transcripts, and the intermediate drafts from the other arms and from the graders."
Why: the step could be read as keeping the key from the graders, while the next paragraph has them score each final text against it. The key is kept from the arms only; split in two, the step says so. [1]

3. Section 6.3, Arms, arm C.
Was: "Arm C's four answers are separate samples, not independent errors."
Now: "Arm C's four answers are separate, but their errors are not independent."
Why: "samples" suggests four distinct draws from the model, which nothing in the paper yet secures; the sentence now claims only that the answers are produced separately. A sampling setting for arm C is kept for the protocol's own file. [2]

Noted without change:

4. Sections 6.5 and 6.7, which key decides Claim 3.
Point: the decision rules still leave implicit which key governs if the sealed key and the recheck diverge. One answer adds that if the sealed key governs, an arm that rightly leaves a sound passage alone is penalized wherever the recheck finds a seeded "error" to be no error; since the recheck is done before any final text is seen, the rechecked key could govern instead, or the pilot could cap defective key items. [3]
Kept: for the protocol's own file, which will weigh that case before it is frozen. The eleventh round's request said the sealed key governs, as "also reported" in Section 6.5 implies; that remains the paper's reading unless the file changes it.

5. Section 6.7, the secondary comparisons.
Point: the three-part decision rule governs arm A against arm B only, and a reader should not extend it to the comparisons with arms C and D. [1]
Kept: the paper labels those comparisons secondary and claims no decision rule for them; the protocol's own file will say so.

6. Section 6.7, the chance of a conclusive result.
Point: requiring both a significant result and an estimate of at least the minimum makes the test harder to pass than it may appear, and the practical chance of a conclusive result should be stated. [1]
Kept: the simulation that sets the sample size, published before anything is unsealed, will report it; this is kept for the protocol's own file.

7. Section 6.3, what arm C can show.
Point: a result favoring arm C could be misread as evidence against diversity, and B and C differ in more than model-family diversity. [2]
Kept: Section 6.3 says that B and C differ in two ways at once, a mix of labs and a mix of models, and that telling them apart would need a panel of four models from one lab.

8. Section 6.3, the human gate.
Point: no human reviews flags or approves revisions in the test, so it measures a different procedure from the operating Agora. [1]
Kept: Section 6.3 says so: the test is of a variant of the Agora, and a result applies to that variant.

9. Section 6.3, arm B's selection.
Point: arm B's panel may be selected for skill while arm A is freshly drawn, so a difference between A and B would not isolate reviewer assignment alone. [1]
Kept: Section 6.3 says so.

10. The status line.
Point: the count of rounds will need one more update when this pass closes, or the paper will undercount its own review. [1]
Kept: the status line marks a working draft; when the pass closes, it gives way to the dated byline Figure 1 describes.

11. Section 2, Correlated errors, the summary of Kim et al. (2025).
Point: the similar-size finding rests on the one dataset with consistent parameter counts, and the sentence does not say so. [1]
Kept: the sentence follows the source's own introduction, which states the finding from its regressions; the eleventh round's reason named the dataset.

12. Section 2, Correlated errors.
Point: "These results cut hardest against the Agora" overstates what the cited studies establish about this procedure, whose own error dependence has not been measured. [1]
Kept: the sentence says which of the related results bear hardest on the Agora and claims nothing measured about it; the sentences after it say that one juror per lab "may" decorrelate less than it seems and that the Agora's own error dependence has to be measured.


PART 2. THE PAPER AS IT WOULD READ

Its two figures are described in words in brackets.

# No Mind Is the Final Word: An Auditable Procedure for Randomly Assigned AI Review

December 12, 2026 · Dan Dodge

*Status: working draft of December 12, revised December 15 after an outside reading by GPT (6.3 Astra) and eleven rounds of a drawn Agora panel, with Anthropic's and OpenAI's jurors sitting out. Next it goes back to that panel, and then to aiXiv.*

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

[Figure 1, in words for this request. Title: "A pass goes back to the same four jurors until none flags an error." Request committed (full text under review, in the public repository, before any randomness) -> Public randomness (a drand round named at least ten minutes ahead; its value is checked) -> Panel drawn (one juror from each of four labs; the drafter's lab sits out) -> Each juror answers (alone, in a fresh conversation; answers logged verbatim) -> Any error flagged? If no: Pass closes unless the text changes (answers published; text goes live with a dated byline naming drafters and jurors). If yes: Drafters revise (Dan Dodge approves; a follow-up gives the tally, points unnamed) -> back to the same four jurors.]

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

When no juror flags an error, the text is done for now, and each juror's weakest-passage answer is kept as a note for later. If the drafters change the text after a clean round, the change goes back to the same jurors, since no change reaches the library unconfirmed; this happened in passes 1 and 2. The drafters can thus extend a pass, though not close one while a flag stands. A confirmation means that no juror found an error under that standard; it does not endorse the text's completeness, framing, or quality, and in one test the errors no AI reviewer caught were all omissions (Section 2). Dan Dodge decides borderline answers. Only then does the change reach the public site, with a dated byline note naming the drafters and the jurors.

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

Each outcome lists what the drafters decline to change, and why. In the first pass, for example, Gemini argued that defining respect as regard plus earned trust blurred the two; the drafters judged that the definition keeps its two parts distinct, and the entry says so. Sorting every objection by where its error came from (present from the first draft, missed in an earlier round, introduced by a revision, a matter of interpretation, an editorial suggestion, or judged mistaken) and tallying declines across passes are left to Appendix B.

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

An outside party writes about 100 briefs for short argumentative texts, 800 to 2,000 words each, citing sources the party supplies. The drafter model writes each text from its brief, so the texts are the drafter's own, as in the Agora. The outside party first checks each draft and records its natural errors, by passage, as a separate category, then seeds errors and keeps a sealed key. Natural errors are scored as a secondary measure (Section 6.6), outside the primary outcome.

Seeded errors are of five kinds: a false fact, a misquoted or misapplied source, an inconsistency within the text, a claim stated more strongly than its support, and an omission, such as a missing qualification, premise, or disclosure. Each is graded minor or consequential in advance. About one text in six carries none, and the key lists sound claims a reviewer might wrongly attack. A pilot on separate tasks checks that the errors are neither too easy nor too hard.

### 6.3 Arms

| Arm | Reviewers | Role |
| --- | --- | --- |
| A, the Agora | Four drawn per text from the test's pool (Section 6.4), one per lab | The procedure under test |
| B, a fixed panel | Four from the test's pool, one per lab, chosen in advance by the outside party by a disclosed procedure on a separate calibration set | Primary comparison |
| C, one strong model (or its alternate) | Four separate answers from one model, chosen the same way | Secondary: does a four-lab panel beat four samples of one model? |
| D, drafter-chosen | Four from the test's pool, one per lab, chosen once by the drafter as the reviewers it expects to review its work best | Secondary, if resources allow: does taking the choice from the drafter help? |

No arm includes the drafter's lab, so that comparing arms tests how reviewers are chosen; the same-lab reviews below give a first look at the exclusion itself. Every arm gets the same request template, revision loop, stopping rule, and limits, and every juror gives the structured answer of Section 3.5, so that what counts as a flag is the same everywhere. The drafter may decline a flag it judges wrong, giving its reason, as in the operating Agora, and every follow-up runs in a fresh context that lists every point raised, without names, with any the drafter declined. The same drafter model revises in every arm, under the same instructions, and never sees its unseeded draft, so it has no clean copy to compare against; it may still recognize its own wording, equally in every arm. Arm C's four answers are separate, but their errors are not independent. Arm C is compared with arm A and with arm B, whose panel is chosen the same way, so that B and C differ in two ways at once, a mix of labs and a mix of models; telling those apart would need a panel of four models from one lab, a comparison we leave to a team with more resources.

The test is of a variant of the Agora, and a result applies to that variant. No human reads the flags or approves the revisions, as Dan Dodge does in the operating Agora; jurors give structured answers, not free-form ones; no juror reaches the web or sees links; and a pass ends after four rounds. Because every arm reviews the same drafts, the test measures accuracy, not resistance to a drafter who tailors drafts or requests to a panel it knows. Arm D measures what a drafter's own choice of reviewers does, not what a drafter seeking lenient reviewers would do. And arm B's panel is chosen from the same pool by its calibration on similar tasks, while arm A's draw takes no account of skill, so a difference between A and B may reflect B's selection for skill as well as the difference between a fresh draw for each text and one panel fixed in advance.

As a cheap addition, each text also gets one first-round review from a model of the drafter's own lab other than the drafter itself, chosen before the test with an alternate from the same lab, both probed for web access like the rest, kept outside every arm's revision loop. Its roughly 100 answers would give a first look, from one model of one lab, at what leaving that lab out costs: how often it finds seeded errors the drawn jurors miss, and how often it wrongly challenges sound claims. Its catches of the natural errors recorded before seeding are reported apart from its catches of seeded ones, since seeded errors are not the drafter's own blind spots.

### 6.4 Resources and sending

Equal resources here means equal calls, rounds, and settings, not equal cost. Each arm may use at most four rounds per text and four answers per round, and a flag in the fourth round allows one last revision, which is scored but not reviewed. Reasoning is set to the highest level each model offers, and every call's settings, tokens, Poe points, and time are recorded. Because cost differs by model, we report each arm's cost and its cost per repaired error beside the resources it was offered.

No juror may reach the web. Before the test, each model is probed for web access with its settings as used, whether through a search setting or its own tools; any model that reaches the web is left out of every arm, and the rest form the test's pool. Requests carry no links, since Poe attached the pages behind the links in this paper's own review requests for every juror. If a fetch is found during the run, that answer is replaced by the seat's next alternate (in arm C, the whole round; Section 6.8), and both are reported, by arm; a fetch found after the run is reported, not replaced.

Arms A to C schedule up to 4,800 answers, about 3,600 if passes average three rounds, plus the drafter's revisions. Poe sells extra points at about [$30 per million](https://techcrunch.com/2025/07/31/quoras-poe-is-releasing-an-api-for-developers-to-easily-access-a-boquet-of-models), and third-party figures put a long reasoning answer at 1,000 to 5,000 points. That suggests roughly $150 to $700 for arms A to C; a pilot measures the real figure. Arm D, if run, adds up to 1,600 answers at the same rates.

All arms are sent by one script through Poe's API, published with the protocol so that another team can run the test as written. Within the project, sending requests by script waits for the Agora's own review.

### 6.5 Blinding

1. Publicly commit the frozen protocol and hashes of the sealed materials.
2. Run the arms in separate contexts, with web search off where possible.
3. Keep the key from every arm. Keep the arm labels, the transcripts, and the intermediate drafts from the other arms and from the graders.
4. Commit the blinded scores.
5. Release the complete record.

Two graders score each final text against the key, a third settles disagreements, and their agreement is reported. Measures that need transcripts or earlier drafts, such as detection and deletion, are scored apart, after the blinded scores are committed, with arm labels and model names removed where the measure allows. Deleting a disputed claim counts as a repair only where deletion is the right fix. Since the key could itself be wrong, the third grader rechecks every seeded error against its sources before seeing any final text, and results are also reported without any that the recheck finds to be no error, counting a revision that removes or weakens such a passage as damage to a sound claim, not as a repair. The key's list of sound claims, on which the harm counts partly rest, and its severity gradings are not rechecked. Holding the record until the end departs from the operating Agora, which publishes as it goes.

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

Claim 3 counts as supported only if all three findings hold. It counts against us if the interval rules out the minimum gain, as any interval wholly below zero does, or if A breaks a harm limit. Anything else, an undecided harm limit included, is reported as inconclusive. The minimum gain is part of the claim's conditions as tested, so a gain whose interval lies above zero but wholly below the minimum is reported as a gain that falls short of the claim.

The minimum gain and the harm margins are proposed before the pilot and fixed by the outside party, and change after it only by a published amendment that gives its reason. The sample size is set after the pilot, by a published simulation of the whole decision rule that allows for errors clustered within texts, attrition, and the harm limits. Requiring both a significant result and an estimate of at least the minimum succeeds only about half the time if the true gain is exactly the minimum, so the simulation states the true gain it assumes, which must be larger. Our first rough figure, about 300 seeded errors in 100 texts, is a starting point, not a sample size. The simulation also tries a simpler rule, which tests the interval's lower bound against a smaller margin; it replaces the three-part rule only by a published amendment. The thresholds, the simulation, and its code are published before anything is unsealed.

### 6.8 Missing data

Every assigned text stays in the primary analysis. An arm that reaches its limit without meeting the stopping rule returns its last draft, marked unconfirmed; if it produced no revision, the original draft is scored. Every arm has ranked alternates fixed in advance: arm A its draw's alternates, arms B and D a ranked list chosen the same way as their panels, and arm C a second model, which, after any replacement, a found fetch included, takes all four seats for the rest of that text's pass. In arm C, a round in which any answer is replaced is voided and answered again by the second model, so no round mixes two models, and a voided round does not count against the arm's four, though the second model's later rounds do. Such texts are reported, and arm C's comparison is also run without them. A model that does not answer is retried once, with the same wait in every arm, and is then replaced by its arm's next alternate. If a list runs out, the seat stays empty and the text is reported. A round counts as clean only if at least three seats answered, and a pass that can no longer fill three seats stops, marked unconfirmed. Before replacing a model, the script sends a short test request to a model of another lab; if that fails too, the script treats the failure as the platform's and pauses the run rather than using up alternates, in every arm alike. A round interrupted by a pause is voided and answered again once the run resumes, and only the round answered again counts against an arm's four. Unanswered requests, replacements, unavailable models, and exhausted budgets are reported separately, by arm.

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

The Agora is built to make three things harder for a drafter to do unnoticed: choose favorable reviewers, tailor a first request to the reviewers who will receive it, and present their judgments selectively. Its guard against the first two rests on when each request became public, which no outside evidence yet shows, and on drand's signature for each draw, which has not yet been checked against the chain's public key (Section 3.2). None of the three is yet impossible.

Its clearest evidence so far is that its record can be checked. An outside reader, whom we invited, used the public log to find errors in our account of it, and the correction is now part of the record; whether uninvited challenges will be recorded the same way has not yet been tested. Throughout, we have treated AI-assisted review as a problem of institutional design: who chooses the reviewers, who decides what they see and whether an objection counts, and what happens when an earlier judgment proves wrong.

Whether the procedure also corrects more errors than a strong alternative is still open, and because frontier models share errors, four jurors from four labs count for less than four independent votes. We offer a protocol to find out, and would rather a reviewer break it now than have a weak design confirm itself later.

## Authorship, AI use, and how this paper is reviewed

**Authors.** Dan Dodge and Claude (Opus 5.5, Anthropic). Dan Dodge is the corresponding author and is accountable for the paper; he decides its scope and approves every section before submission. Claude drafted the text, ran the counts over the public log, and checked the outside figures against the full papers. A Claude model also drafted or edited the texts the Agora reviewed. Sanity First credits its AI contributors as co-authors, and we follow that practice here.

**An outside reading.** Before the drawn panel, Dan Dodge asked GPT (6.3 Astra), a newly released OpenAI model outside the juror pool, to read the draft; its reading is [logged verbatim](https://github.com/sanity1st/sanity1st.github.io/blob/main/validator_culture/agora_log/2026-12-12_1_aiXiv_paper_GPT-6.3-Astra_consultation.md) as a consultation. It found the miscount, the change to the draw, and the inconsistent reading of flags. It proposed the drafter-chosen arm, the missing-data rule, the three-part decision rule, and several measures. This draft adapts its wording in the title, the abstract, the opening of Section 1 and its table, the definitions in Section 3, and the conclusion's first sentences. OpenAI's jurors therefore sit out the paper's draw.

**The jurors.** The models whose answers the log records, thirteen of them drawn as jurors, are not authors. The log names each juror with its answer, round by round, and each reviewed document's credits name its panel; only follow-up requests leave names out.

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
2. Was each point in Part 1 met, including those noted without change? If not, say which, and why.
3. Does Section 6, protocol version 0.2, still hold anything in its design, decision rules, or handling of missing data that would mislead?
4. Name the weakest sentence in the paper as revised and say why, even if you confirm it.

Please keep your answer as short as its substance allows.
```

## Responses

*Sent by Dan Dodge, with the request pasted as text, to the same four jurors in the same order: DeepSeek first, then the others with `/compare`. Settings as in the earlier rounds. As before, Poe attached the abstract pages of the papers the request links to; no juror reports a search of its own. DeepSeek showed no reasoning. Displayed reasoning is omitted. Held on the working branch until the pass closes.*

### DeepSeek (V4 Pro)

*Settings as noted by Dan Dodge: "Show reasoning."*

1. **Confirm the revision.**

None of the changes introduces an error or contradicts anything else in the paper. The status line correctly records eleven rounds. The split in Section 6.5, step 3 clarifies that the key is kept only from the arms, not from the graders, and the next paragraph's description of graders scoring against the key is undisturbed. The revision to the arm C sentence now claims only what the paper has established—that the four answers are produced separately—and it drops the unsupported claim.

2. **Was each point in Part 1 met?**

Yes, though for point 4 (which key governs if the sealed key and the recheck diverge), the paper's position remains the implicit one, and the file's future resolution is appropriate. Point 11 (the similar-size finding rests on one dataset) is fairly kept because the sentence tracks the source's own introduction and the eleventh round's reason named the dataset. The remaining points are correctly either kept for the protocol's file or defended with stated reasons.

3. **Does Section 6 hold anything that would mislead?**

One point: the minimum gain and the harm margins are "proposed before the pilot and fixed by the outside party," but the protocol leaves the outside party un-named and the pilot un-run. A reader who skims Section 6.7 may not realize that the "minimum gain" and the harm margins are placeholders, not values already chosen. The simulation paragraph says "the thresholds… are published before anything is unsealed," which is true only after the party commits them; until then, the protocol is missing a closure rule. But that is an unfixed parameter in a proposed protocol, not a hidden error.

4. **Weakest sentence.**

"The same drafter model revises in every arm, under the same instructions, and never sees its unseeded draft, so it has no clean copy to compare against; it may still recognize its own wording, equally in every arm." (Section 6.3, toward the end of the arm descriptions.)

The claim that the drafter "never sees its unseeded draft" is offered without evidence that the model cannot reconstruct or recall substantial portions of what it wrote, and the following clause acknowledges that it may recognize its own wording. The two halves together weaken the force of the "no clean copy" assurance, and nothing in the protocol measures whether the drafter's memory substitutes for a clean copy. A model that can regenerate much of its earlier draft from memory would regain advantages the blinding is meant to prevent; the sentence waves at this problem without addressing it.

### Gemini (4 Carbon)

*Thinking level "High"; web search off.*

**1. Verdict: Confirm.**

I confirm the revision and flag no error. Changes 1–3 resolve the issues from round 11 cleanly and introduce no internal contradiction. *(Disclosure of outside material: Poe attached the abstract pages for nine cited papers—Litvak 2026, Wei et al. 2026, Zubeldia et al. 2026, Kim et al. 2025, Pombal et al. 2026, Panickssery et al. 2024, Du et al. 2023, Hossain et al. 2026, and Verga et al. 2024—which I checked against Section 2; nothing else outside this request was used.)*

**2. Were the points in Part 1 met?**

Yes, all twelve points are met:

* **Items 1–3:** Met by the revisions. One minor leftover for the protocol pass: while Change 3 removed *"samples"* from Section 6.3's prose, the Section 6.3 table's Role column for arm C still asks *"does a four-lab panel beat four samples of one model?"* As a statement of the arm's intended role, this is not an error, provided the frozen protocol file sets a sampling rule that makes the four calls genuine draws.
* **Items 4–6:** Reasonably deferred to the frozen protocol file, since Section 6 presents version 0.2 before registration or unsealing.
* **Items 7–12:** Met without change for the reasons given; in each case the existing text already states the qualification or matches the cited source's framing.

**3. Does Section 6 still hold anything that would mislead?**

Nothing in Section 6 misleads about what the protocol currently does, since its limits and open choices are disclosed plainly. Two points already slated for the frozen protocol file remain the main places where the *results* could mislead if left as defaulted:

* **Governing key (Sections 6.5 and 6.7):** Because the third grader rechecks the seeded key *before* seeing any final text, keeping the unedited key as primary ("also reported") means any item found to be no error will still penalize an arm on Claim 3 for rightly leaving a sound claim intact—and reward an arm for damaging it. Letting the pre-grading recheck govern the primary outcome avoids baking known grading defects into the decision rule.
* **Arm C's four calls (Sections 6.3 and 6.4):** If the sending script runs a model whose highest reasoning setting is deterministic or near-deterministic unless configured otherwise, four separate calls will test repetition rather than four draws, making arm C look artificially narrow. Explicitly specifying arm C's sampling parameters in the frozen protocol will prevent that misreading.

**4. Weakest sentence**

In Section 6.5:

> *"Since the key could itself be wrong, the third grader rechecks every seeded error against its sources before seeing any final text, and results are also reported without any that the recheck finds to be no error, counting a revision that removes or weakens such a passage as damage to a sound claim, not as a repair."*

Stylistically, it crowds too much procedural machinery around the clunky phrase *"without any that the recheck finds to be no error."* Substantively, *"also reported"* leaves defective key items inside the primary score even as the end of the same sentence acknowledges that "fixing" them is really damage to a sound claim.

### Perplexity (Sonar Pro)

*Search context size "High (Comprehensive)"; its search cannot be turned off.*

**1. Revision:** I would flag one unresolved protocol ambiguity. Section 6.5 does not explicitly say whether the sealed key or the rechecked key governs the primary score when they disagree. The later “also reported” analysis suggests the sealed key governs, but the choice should be stated plainly before the protocol is frozen.

**2. Part 1 points:** The status line, blinding step, and Arm C wording are revised as described. Points 5, 7, 8, 9, 11, and 12 are adequately addressed or appropriately limited. Point 10 is a valid reminder for when this pass closes, not a defect in the current working-draft status. Point 4 remains implicit in the protocol, as noted above. Point 6 is only partly met: the paper says the simulation will report its assumed true gain, but does not commit to reporting the practical chance of a conclusive result that the point requested.

**3. Section 6:** Beyond the key issue, the main risk is that readers may mistake the A-versus-B result for a clean test of random assignment: B is selected for skill on a calibration set, while A is freshly drawn. The paper discloses this limitation, so it is not hidden, but the comparison cannot isolate assignment method alone. The planned simulation should also report the probability of reaching each decision outcome under plausible true gains.

**4. Weakest sentence:** “These results cut hardest against the Agora.” The cited studies establish correlated errors in other panels, not in the Agora; the following sentences appropriately acknowledge that transfer is uncertain and that the Agora’s own error dependence remains unmeasured.

### GLM (5.3)

*Settings as noted by Dan Dodge: "Show reasoning."*

**Sources used.** Beyond this request I used only the abstract pages supplied with it (Verga, Wei, Du, Panickssery, Pombal, Kim, Hossain, Litvak, Zubeldia) to check the Section 2 summaries. Details that rest on the full papers (Verga's one-dataset result, Hossain's Table 7 figures, Kim's size finding) I could not check beyond those abstracts; I judged the paper as written and did not check counts against the log.

**1. Confirmed; no error.** The two revised sentences appear in Part 2 as described and are accurate. Step 3, split in two, now says exactly what the design requires: the key is kept from the arms, and the graders — who "score each final text against the key" — receive it; the round-eleventh flag is resolved. No new conflict arises, since the transcript-based measures are sequenced "after the blinded scores are committed," so step 3's restrictions still hold through the commit. The arm C sentence now claims only what the design secures (separate contexts, per 6.5 step 2) and cautions what Section 2 supports; nothing else in Section 6 still leans on "samples" — the subset-coverage and shared-miss measures in 6.6 read the same either way. The status line is true as written: the December 15 revision did follow eleven rounds; this round reviews it.

**2. Every point was met.** For the kept points: 5, 7, 8, and 9 are already stated in the text as the reasons claim, and I verified each passage. 4 and 6 are properly routed to the pre-freeze file; on 4, the sealed key's governance is genuinely implied by "also reported," and the safeguard that matters — the file freezing before anything is unsealed, with dual reporting exposing any divergence — is in place. 10 is sound: the line describes the December 15 revision accurately, and the log carries the true count whatever the line says. 11 and 12 are defensible summaries of the sources' own framing, though 11 marks the thinnest support in the paper (see 4).

**3. Nothing in Section 6 would now mislead.** Three residuals, all file matters rather than defects:

* Which key governs Claim 3 is implied, not stated. The file should state it in one sentence, as the drafters have promised; the pre-unseal freeze is what keeps that choice honest.
* Step 3's "every arm" does not name the drafter or the same-lab reviewer. Both are covered structurally by 6.2's "sealed key" held by the outside party, but a line in the file saying so would close the gap.
* The arm C mid-pass model switch, the unrechecked sound-claims list and severity gradings, and the half-the-time disclosure in 6.7 are all stated plainly, so none misleads.

**4. Weakest sentence.** "Models from the same company, with the same architecture, or of similar size erred together more often, and larger, more accurate models had highly correlated errors even across companies." The three drivers read with equal authority, but their support is not even: company and architecture appear in the source's own abstract, the closing claim is stated flatly there, and the "similar size" clause appears in no abstract I can check and — per the eleventh round's reason — rests on the one dataset with consistent parameter counts. The sentence transmits the source's least-secure finding at the same register as its firmest, and the paper's argument loses nothing if the size clause is dropped. (I weighed "These results cut hardest against the Agora" against it, but that sentence's comparative scope is clear and hedged immediately after.)

## Outcome

- **Not yet confirmed.** DeepSeek, Gemini, and GLM confirmed. Perplexity flagged an unresolved ambiguity, which Dan Dodge read as a flag.
- **All four found the round's three changes sound.**
- **Flag, with the drafters' response, approved by Dan Dodge:**
  - **Section 6.5 does not say plainly whether the sealed key or the rechecked key governs the primary score when they disagree (Perplexity; DeepSeek and GLM also noted that the choice is implied, not stated).** Fixed, by changing the design: the rechecked key now governs, a seeded error the recheck finds to be no error is scored as a sound claim, and results under the key as sealed are also reported. This takes up Gemini's case, made in the eleventh round and again here: the recheck is done before any final text is seen, so it cannot favor an arm, while the sealed key would credit an arm for damaging a sound claim. It reverses what the eleventh round's request said, that the sealed key governs. Gemini named the same sentence the paper's weakest.
- **Other points the drafters will take:** the Section 6.3 table's "four samples of one model," left over when the prose was changed for the twelfth round (Gemini), will read "four answers from one model." And the paper did not commit to reporting the chance of a conclusive result, which the twelfth round's request said the simulation would report (Perplexity); Section 6.7 will say that the simulation states how likely each outcome is under the gain it assumes.
- **Kept for the protocol's own file, which is frozen before any task is unsealed:** a sampling setting for arm C (Gemini); and naming the drafter and the same-lab reviewer among those the key is kept from (GLM), though the outside party's sealed key already keeps it from both.
- **Noted without change:** that the minimum gain, the harm margins, and the outside party are not yet fixed (DeepSeek): Sections 6.7 and 6.9 say so, and the thresholds are published before anything is unsealed. That arm B's selection for skill keeps A against B from isolating the way reviewers are assigned (Perplexity): Section 6.3 says so.
- **Weakest sentences:** Section 6.3's sentence on the drafter never seeing its unseeded draft (DeepSeek): each call starts a fresh conversation, so the drafter has no memory of drafting to draw on, and the sentence says it may still recognize its own wording, equally in every arm. Section 6.5's sentence on the recheck (Gemini): revised. Section 2's "These results cut hardest against the Agora" (Perplexity), as in the eleventh round. Section 2's summary of Kim et al. (GLM), whose size clause it finds the least secure: answered in the eleventh and twelfth rounds' requests.
- **Deviations:** Poe attached the abstract pages of the papers the request links to; Gemini and GLM say they used them.
- **Next:** the drafters revised, Dan Dodge approved the revision on December 16, and it goes back to the same four in a [twelfth follow-up](./2026-12-16_1_No_Mind_Is_the_Final_Word_aiXiv_paper_twelfth_follow-up.md).

---

*Sanity First.*
