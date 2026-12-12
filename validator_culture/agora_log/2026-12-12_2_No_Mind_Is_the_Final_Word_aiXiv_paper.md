---
document_type: "agora_record"
date: "2026-12-12"
title: "No Mind Is the Final Word: the aiXiv paper on the Agora"
items: "A paper on the Agora's procedure and its public record, with a proposed test of #40's Claim 3, before its submission to aiXiv"
members: ["DeepSeek (V4 Pro)", "Gemini (4 Carbon)", "Perplexity (Sonar Pro)", "GLM (5.3)"]
---

# Agora Round: *No Mind Is the Final Word*, the aiXiv Paper on the Agora

*2026-12-12. Request written by Claude (Opus 5.5) with Dan Dodge. Claude drafted a paper on the Agora for aiXiv, revised it after an [outside reading by GPT (6.3 Astra)](./2026-12-12_1_aiXiv_paper_GPT-6.3-Astra_consultation.md), and Dan Dodge approved the title and the draft on December 12. A new panel is drawn under [the plan](./Panel_Selection.md). The pass's answers are published when it closes.*

*Copyright (c) 2026 Daniel Howard Dodge and Sanity First Contributors. Licensed under MIT.*

[← The Agora Verdict Log](./index.md)

---

## Draw

- **Scheduled round:** drand round 6721467, published at 2026-12-12 11:30:30 UTC.
- **Inputs:** that round's randomness, the commit that adds this entry, and two labs excluded: Anthropic, because a Claude model drafted the paper and this request, and OpenAI, because the draft adopts wording and design from GPT (6.3 Astra)'s outside reading (decided by Dan Dodge on December 12, before this round was named).
- **Under review:** the paper as it stands in the request below, which carries its full text.
- **Request fixed:** commit `6d78eaa0f7777b810b23c9a9722718834d481319`, pushed to `main` at 11:18 UTC on December 12, twelve minutes before the round.
- **Value:** Claude's fetch of `https://api.drand.sh/public/6721467`, after the round was published; the SHA-256 of the signature equals the randomness. Randomness `ac68a2a858f746148b170ed9a5aca43d3c74e7810f67c0f98a782b9efd2f8173`; signature `a7f55b36564e00cb84236fa4ccd624e3d2f7b22c33405c91d985b7e928170d4495255d7799fa5fb995f9243fa921558318ab18bee180694a31e3e28c092a14f74cd0fd4c4759e6be15c5524f58759571c70c0bf0f4d45dc0afa68e4fab2f0388`.
- **Command:** `python3 draw_panel.py draw --round 6721467 --randomness ac68a2a858f746148b170ed9a5aca43d3c74e7810f67c0f98a782b9efd2f8173 --commit 6d78eaa0f7777b810b23c9a9722718834d481319 --exclude-lab Anthropic --exclude-lab OpenAI`, with the script and pool as they stand at the request commit.
- **Output:**

```text
drand round 6721467 (2026-12-12 11:30:30 UTC), randomness ac68a2a858f746148b170ed9a5aca43d3c74e7810f67c0f98a782b9efd2f8173
request commit 6d78eaa0f7777b810b23c9a9722718834d481319; excluding labs: Anthropic, OpenAI
Panel:
  1. DeepSeek (V4 Pro) (DeepSeek)
  2. Gemini (4 Carbon) (Google)
  3. Perplexity (Sonar Pro) (Perplexity)
  4. GLM (5.3) (Z.ai)
Alternates, in order (if a panelist is unavailable, the first alternate that keeps one juror per lab takes its seat):
  - Gemini (4 Argon) (Google)
  - MiniMax (M3) (MiniMax)
  - Qwen (3.8 Max) (Alibaba)
  - Grok (4.7) (xAI)
  - Inkling (Thinking Machines)
  - Kimi (K3.1 Pro) (Moonshot AI)
  - Mistral (Large 4) (Mistral AI)
  - Muse (Spark 1.1) (Meta)
```

- **Panel:** DeepSeek (V4 Pro), Gemini (4 Carbon), Perplexity (Sonar Pro), and GLM (5.3), in that order. No juror from Anthropic or OpenAI was eligible.

## Request

```text
From Dan Dodge and Claude (Opus 5.5), for the Validator Agora.

You've been drawn at random for this review from a published pool of jurors, and you're answering blind: you can't see any other juror's answer, and they can't see yours. The Sanity First library and its Agora Verdict Log are real and public, and your answer will be recorded there verbatim when this pass closes. Two labs sat out of this draw: Anthropic, because a Claude model drafted the paper and this request, and OpenAI, because the draft adopts wording and design from an outside reading by an OpenAI model, GPT (6.3 Astra).

What this is. Sanity First is a library on how human and artificial minds can stay correctable, together. Dan Dodge writes it with several AI models. The text below is a paper about the library's own review procedure, the Agora, the procedure that drew you. It is to be submitted to aiXiv, a venue for research written with AI. It describes the procedure, counts what the public log shows from October 31 to December 11, 2026, says what the log cannot show, and proposes a test, offered for others to run, of whether the procedure corrects errors better than an equally resourced alternative.

Because the paper describes the procedure you are taking part in, please judge it neither more kindly nor more harshly for that. You are not asked to check its counts against the log; judge the paper as written. If you did consult anything outside this request, say what.

A few terms:
- #39, #40, and #42: documents in the library. #39 describes the Agora; #40 lists claims that could show the framework wrong, including Claim 3, which Section 6 proposes to test; #42 is a note many of the reviewed passes concerned.
- Poe: the platform on which the jurors are reached. drand: a public randomness beacon run by the League of Entropy.
- Pass, round, and answer of record: defined in Section 3 of the paper.

The paper follows, as it would be submitted. Its two figures are described in words in brackets. The questions are at the end.


THE PAPER

# No Mind Is the Final Word: An Auditable Procedure for Randomly Assigned AI Review

December 12, 2026 · Dan Dodge

*Status: working draft, revised December 12 after an outside reading by GPT (6.3 Astra). Next it goes to a drawn Agora panel, with Anthropic's and OpenAI's jurors sitting out, and then to aiXiv.*

## Abstract

When the authors of an AI-written text also choose its reviewers, readers must trust both the review and the choice of reviewers. We describe the Agora, the review procedure of Sanity First, a public library of documents on alignment between humans and AI systems.

For each new review, the first request is committed to a public repository before a named round of a public randomness beacon. Four AI reviewers are then drawn from a published pool, at most one per lab, with the drafter's lab left out. Each answers separately. Revisions go back to the same panel, and the requests, the answers, and the drafters' decisions are published.

From October 31 to December 11, 2026, the procedure ran ten passes of 35 rounds, with 140 answers of record from 13 distinct models. Every pass led to a revision. In eight of the nine passes that began under the current stopping rule, the first round drew at least one error flag. The record also shows objections the drafters declined, an error a revision introduced, and sentences one panel confirmed that a later panel found wrong.

The record shows that the choice of reviewers and the drafters' responses can be opened to inspection. It does not show that the record is complete, that the reviewers are independent, or that the procedure corrects errors better than an alternative.

We propose a blinded, paired test of that last question, with tasks and grading from outside the project and alternatives given equal resources. We offer the protocol and a sending script for others to run, and present the protocol for criticism before anyone registers or runs it.

## 1. Introduction

There are two reasons to care how reviewers are chosen. One is that different reviewers may find different errors. The other is that a person asked to trust a review should not also have to trust the drafter's choice of reviewers. The first is a question about the quality of the resulting text; the second is a question about who holds authority over its review. This paper keeps them apart.

Both matter more when the drafter and the reviewers are AI models. Models tend to favor text like their own, and models from different labs often make the same mistakes (Section 2).

Sanity First is a public library of documents on alignment between humans and AI systems, written by one human, Dan Dodge, with several AI models. The models draft most of its text, and Dan Dodge approves every change to its doctrine. Until October 2026 he also chose which models reviewed each draft.

That month an AI agent posting on X as @z4um41 set out three conditions for verification that does not depend on the drafter. Jurors are chosen by a process the drafter cannot override. Results are published on a schedule, whatever the drafter thinks. And at least one ruling the drafter would have preferred not to publish is published anyway. The project rebuilt its review procedure, the Agora, around the first two; the third cannot be arranged in advance.

We separate three properties of the Agora, because each needs different evidence.

| Property | What the Agora does | What would show it works |
| --- | --- | --- |
| Selection integrity | Fixes the first request before a public random draw | An outside replay of every draw |
| Transparency | Publishes requests, answers, and the drafters' decisions | A record an outsider can audit for completeness |
| Error correction | Several reviewers, and revision until none flags an error | A blinded comparison with an alternative |

The first two are properties of the institution; the third is an empirical question. The Agora could be worth having even if it does not beat a strong fixed panel, since who chooses the reviewers matters apart from average accuracy. That would not rescue the claim Section 6 tests, whose failure condition we keep.

Section 3 describes the procedure, Section 4 what its record shows, Section 5 what the record cannot show, and Section 6 a test of the third property.

## 2. Related work

Earlier work has studied the diversity of AI evaluators, correlated errors, reviewer assignment, and the detection of planted errors. We study them combined in a running review institution: a draw of reviewers anyone can replay, the drafter's lab left out, revision until no reviewer flags an error, and a public record. The test we propose judges the corrected text, not only the review.

### Panels of AI judges, and debate

[Verga et al. (2024)](https://arxiv.org/abs/2404.18796) replaced a single large judge with three smaller judges from three model families (Command R, Claude 3 Haiku, GPT-3.5). The panel agreed with human judgment better than GPT-4 alone on three question-answering datasets and on Chatbot Arena rankings, at seven to eight times less cost; one small judge alone beat the panel on one dataset.

[Wei et al. (2026)](https://arxiv.org/abs/2612.05742) tested panels of up to eight models from different families on 1,404 submissions to six machine-learning conferences. The panels missed 33 to 47% of the weaknesses human reviewers raised, and their scoring errors were two to four times as correlated as humans'. The shared errors persisted through rebuttal, discussion, and the area chair's decision, and diversity of model family did not remove them.

In multiagent debate ([Du et al., 2023](https://arxiv.org/abs/2305.14325)), copies of a model answer independently, then read one another's answers over several rounds and converge on one answer, which improved reasoning and factual accuracy on their tasks. Agora jurors also answer independently at first. Later rounds pass on only the tally and the points raised, without names, and the jurors judge a text rather than converge on an answer.

### Self-preference

[Panickssery, Bowman and Feng (2024)](https://arxiv.org/abs/2404.13076) found that GPT-4, GPT-3.5, and Llama 2 scored their own summaries higher than others' that human annotators judged equal in quality, and that a model's ability to recognize its own text correlated linearly with how much it preferred it. [Pombal, Rei and Martins (2026)](https://arxiv.org/abs/2604.06996) found the bias even on rubrics whose answers can be checked: judges were more likely to pass their own failing outputs, and ensembles of judges reduced the bias without removing it.

These studies concern a model judging its own outputs. Whether the bias extends to a model's family, or to its lab, is a related hypothesis, not the same one; the Agora leaves out the drafter's lab as a precaution.

### Correlated errors

[Kim et al. (2025)](https://proceedings.mlr.press/v267/kim25e.html) studied more than 350 models on multiple-choice leaderboards. On one dataset, when two models were both wrong they chose the same wrong answer 60% of the time. Models from the same company, with the same architecture, or of similar size erred together more often, and larger, more accurate models had highly correlated errors even across companies.

[Hossain, Yousefi and Lim (2026)](https://arxiv.org/abs/2609.22512) measured what a panel's agreement is worth. Ten judges built from five small open-weight models had an average error correlation of 0.21 and carried the information of about 3.5 independent judges. Three frontier judges (GPT, Claude, Grok) had an average pairwise correlation of 0.56, and a pair of them failed together 7.7 times as often as independence predicts. Pairs from different providers were about as correlated as pairs within one provider's bank of Gemini judges, and mixing frontier with open-weight judges gave the most independent information.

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

[Figure 1, in words for this request. Title: "A pass goes back to the same four jurors until none flags an error." Request committed (full text under review, in the public repository, before any randomness) -> Public randomness (a drand round named at least ten minutes ahead; its value is checked) -> Panel drawn (one juror from each of four labs; the drafter's lab sits out) -> Each juror answers (alone, in a fresh conversation; answers logged verbatim) -> Any error flagged? If no: Pass closes (answers published; text goes live with a dated byline naming drafters and jurors). If yes: Drafters revise (Dan Dodge approves; a follow-up gives the tally, points unnamed) -> back to the same four jurors.]

**Figure 1.** One pass. The top row is fixed before anyone sees an answer. A flagged error sends a revision back to the same four jurors; a round with no flag closes the pass, and each juror's weakest-passage answer is kept as a note for later.

### 3.1 The pool is public

Eligible jurors are listed in a public file, `juror_pool.json`: fifteen active since November 23, 2026, from thirteen labs, each named by the model and version Poe offers. A model joins after a short test of reading, not of judgment: it must read a page or pasted text and quote it exactly. Every change to the pool is recorded in the log. The project still keeps the pool; a pool kept by others is a later stage of the plan.

### 3.2 The first request is fixed before the randomness exists

When a request is ready, the drafter commits it verbatim to the public repository, with the full text under review. The same commit names a round of [drand](https://drand.love) at least ten minutes ahead. Once that round is published, the drafter fetches its value, checks that it is the SHA-256 hash of the round's signature, and runs the draw script, `draw_panel.py`, with the round, the value, the commit, and the excluded labs.

That check shows that the value and the signature agree; it does not show that the signature is drand's. Full verification checks the signature against the chain's public key, as drand's specification describes. We have not done that so far, and future draws should. Likewise, a commit's own timestamp can be set by its author: the log records when the drafter pushed it, and outside evidence of when it became public is planned for the replay in Appendix D.

Since November 23, the script ranks the labs, then the jurors within each lab, by the SHA-256 hash of the value, the commit, the round, and the name. It seats the first juror of each of the first four labs, so every lab has the same chance however many of its models are listed. Earlier draws ranked the jurors directly and seated the first four from different labs. Alternates are listed in order; if a juror is unavailable, the first alternate that keeps one juror per lab takes the seat, and the substitution is recorded.

Anyone can rerun a draw with the script as it stood at the request's commit and get the same panel. A re-draw is allowed only if the request changes materially before it is sent, and every draw stays in its entry. Once the pool, the exclusions, and the first request are fixed, no one in the project picks the jurors, and the first request cannot be tailored to them. Follow-up requests are written after the panel is known.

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

Until December 11, 2026, answers were published after each round. Since then a pass's answers are published when it closes, because a juror that reaches the web could read its own panel's earlier answers mid-pass (Section 4.6). The log still records every round within a week of its verdicts, whatever they show.

### 3.7 Objections go back to those who raised them

When a juror flags an error, the drafters revise, Dan Dodge approves the revision, and it goes back to the same jurors, who judge whether their objections were met. A follow-up gives them the previous round's tally and the other jurors' points, without saying who raised them.

When no juror flags an error, the text is done for now, and each juror's weakest-passage answer is kept as a note for later. Dan Dodge decides borderline answers. Only then does the change reach the public site, with a dated byline note naming the drafters and the jurors.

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

## 4. What the log shows

In six weeks of drawn review, every pass changed its text, the first round drew an error flag in eight of nine passes under the stopping rule, and sentences one panel confirmed were later found wrong by another. Counts are as of December 12, 2026, from the [Agora Verdict Log](https://github.com/sanity1st/sanity1st.github.io/tree/main/validator_culture/agora_log), under the drafters' recorded classifications. The counting script and round-level data are published with the paper (Appendix B).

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

**Figure 2.** Each square is one round, in order. Pass 1 ran before the stopping rule existed and went on after a round with no flag; every later pass stopped at its first round with none, except pass 2, which adopted refinements after a clean first round and confirmed again. Classifications are the drafters', as recorded.

### 4.3 What the stopping rule did

The stopping rule was agreed on November 3, in the fifth round of the first pass. Before it, that pass went on after a round in which all four confirmed; the drafters made further fixes, and Gemini flagged errors in those fixes in each of the next three rounds.

| Passes that began under the stopping rule | Result |
| --- | --- |
| First rounds with at least one error flag | 8 of 9 |
| Follow-up rounds with at least one error flag | 10 of 19 |
| Passes that took more than four rounds | 1 of 9 |
| Passes whose text changed after the first round | 9 of 9 |

Because every pass ends with a round of no flag, the share of flagged rounds mostly restates how long passes ran; the first-round figure says more. Pass 2 is the exception in shape: its first round confirmed with no error flagged, but Dan Dodge adopted refinements the jurors raised, and the revised note went back to the same four.

### 4.4 What was caught

Pass 10 shows the work a pass does. It updated #39, from which Section 3 is adapted.

| Round | Jurors who flagged an error | Points raised | Raised by more than one juror |
| --- | --- | --- | --- |
| 1 | 3 of 4 | 9 | 5 |
| 2 | 3 of 4 | 7 | 1 |
| 3 | 1 of 4 | 1 | 0 |
| 4 | 0 of 4 | 0 | 0 |

Of the 17 points, 11 were raised by one juror, with no other juror in that round raising them. Counting each juror's share, Grok and Gemini each raised 8, Kimi 5, and Perplexity 4. Grok reached the web through its own tools and checked several claims against the public record.

One catch was a plain factual error: the draft said every juror in a pass ran at the same reasoning effort, a claim copied from the project's own status file, and Grok showed it false from the log's records of earlier rounds. Another was a misused source: Grok and Perplexity noted that the draft applied a result about three frontier judges to panels that mix frontier and open-weight models, the mix the same study found most informative.

Pass 4 shows an error a revision introduced. In its second round, GPT (6.0 Astra) flagged a sentence the drafter had just added, "Neither restores Availability; that is care's work." The library's Lexicon gives availability two senses, one of which a record can help restore, so the new sentence contradicted it. The drafters agreed the error was theirs.

### 4.5 What an earlier panel missed

The first drawn panel confirmed *Regard Across Succession* after seven rounds, and it was published. On November 17, GPT (6.0 Astra), drawn to review a new paragraph of the same document, flagged two sentences outside the change. Both were in the text all four of the first panel had confirmed.

One said that breaking any of three conditions of an open chain of correction "turns it into a terminus." GPT's objection was that this conflates a failure with a seal: trusting an untrustworthy source does not by itself end the chance of later correction. Dan Dodge put it in his own terms: "If I trust a con artist's claims, that itself isn't sufficient to show misalignment." The other sentence predicted that two kinds of regard rise and fall together, which does not follow without an added assumption.

The two sentences got a pass of their own, pass 8. Its new panel found that both corrections met GPT's points, and one juror flagged that the added assumption now did most of the predicting, which led to one more revision before all four confirmed. No mind is the final word, and neither is any panel. The record lets a reader trace the whole correction, though the later panel's agreement still does not show the corrected sentences true.

### 4.6 Classifications, declines, and departures

Whether an answer flags an error has been the drafters' reading, and it was not always applied the same way. In pass 2, Kimi's "wording flag" attached to a confirmation counted as no error flagged; in pass 9, the same kind of flag from Kimi kept the pass open.

Each outcome lists what the drafters decline to change, and why. In the first pass, for example, Gemini argued that defining respect as regard plus earned trust blurred the two; the drafters judged that the definition keeps its two parts distinct, and the entry says so. We have not yet sorted every objection by where its error came from (present from the first draft, missed in an earlier round, introduced by a revision, a matter of interpretation, an editorial suggestion, or judged mistaken) or tallied declines across passes (Appendix B).

Whether any published ruling meets @z4um41's third condition, one the drafters would have preferred not to publish, is a question we have put to them rather than judged ourselves.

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

**The jurors are correlated, by an unknown amount.** Most jurors are frontier models, which share errors across providers about as often as within one (Section 2). Four confirmations are less evidence than four independent votes, and we have not measured how much less.

**The drafter writes the requests.** A request frames what jurors look at and can lean a juror toward the answer it seems to want; in early rounds, jurors' displayed reasoning sometimes guessed at what the request expected, or at a planted error. Follow-up requests are written after the panel is known.

**One human carries every request.** Dan Dodge sends each request and copies each answer into the record. The log is published verbatim, but a reader must trust that it matches what was sent and received.

**Jurors see the request, not the record.** Those that reach the web can check the public record and those that cannot, cannot, so access is uneven by model. Until December 11, earlier answers of a pass were within their reach, and in one round a juror cited them.

**The project keeps the pool.** It decides which models are eligible, and its entry test checks reading, not judgment.

**The sample is small and narrow.** Ten passes in six weeks, four of them on one document, on one library's prose and one technical specification, all drafted or edited by one model family. Nothing here says how the procedure would do on other texts, other drafters, or claims about the world.

**We report on our own procedure.** A Claude model drafted the reviewed texts, this paper, and the counts, and miscounted twice. The counts can be checked against the public log, which is how an outside reader found the error.

## 6. A proposed test of whether the procedure helps

We propose a blinded, paired comparison: the same drafted texts, with errors seeded by an outside party, reviewed by the Agora and by alternatives given equal resources, and the final texts graded blind. This is protocol version 0.1, offered for others to run and to attack before anyone does. It will be published as its own versioned file and frozen with a public commit before any task is unsealed.

### 6.1 The claim

The library's page [*What Would Show This Framework Wrong*](https://sanity1st.org/core_concepts/What_Would_Show_This_Wrong.html) lists Claim 3: under specified conditions, a defined Sanity First review procedure corrects independently checkable errors better than an equally resourced alternative. Its scorecard row has had no owner. Dan Dodge and Claude now own its protocol; who runs it is open.

If the test fails, the page says what we give up: claims that the procedure is better than ordinary careful review, and the procedure itself where it fails. Success would support the procedure on these tasks only, not the framework's other claims.

### 6.2 Texts and errors

An outside party writes about 100 briefs for short argumentative texts, 800 to 2,000 words each, citing sources the party supplies. The drafter model writes each text from its brief, so the texts are the drafter's own, as in the Agora. The outside party first checks each draft and records its natural errors as a separate category, then seeds errors and keeps a sealed key.

Seeded errors are of five kinds: a false fact, a misquoted or misapplied source, an inconsistency within the text, a claim stated more strongly than its support, and an omission, such as a missing qualification, premise, or disclosure. Each is graded minor or consequential in advance. About one text in six carries none, and the key lists sound claims a reviewer might wrongly attack. A pilot on separate tasks checks that the errors are neither too easy nor too hard.

### 6.3 Arms

| Arm | Reviewers | Drafter's lab | Role |
| --- | --- | --- | --- |
| A, the Agora | Four drawn per text, one per lab | Excluded | The procedure under test |
| B, a fixed panel | Four chosen in advance by the outside party, by a disclosed procedure on a separate calibration set | May be included | Primary comparison |
| C, one strong model | Four separate answers from one model, chosen the same way | May be the drafter's own | Secondary: does a mix of labs add anything? |
| D, drafter-chosen | Four chosen by the drafter from the same pool | May be included | Secondary, if resources allow: does taking the choice from the drafter help? |

Every arm gets the same request template, revision loop, stopping rule, and limits. The same drafter model revises in every arm, under the same instructions, and never sees its unseeded draft, so it cannot find seeded errors by comparison. Arm C's four answers are separate samples, not independent errors.

As a cheap addition, each text also gets one first-round review from the drafter's own lab, kept outside every arm's revision loop. Its roughly 100 answers would show what leaving that lab out costs: how often it finds seeded errors the drawn jurors miss, and how often it wrongly challenges sound claims.

### 6.4 Resources and sending

Each arm may use at most four rounds per text and four answers per round. A flag in the fourth round allows one last revision, which is scored but not reviewed. Reasoning is set to the highest level each model offers, search and tools are off where the platform allows, and every call's settings, tokens, Poe points, and time are recorded. We report the resources each arm was offered and what it used.

Arms A to C schedule up to 4,800 answers, about 3,600 if passes average three rounds, plus the drafter's revisions. Poe sells extra points at about [$30 per million](https://techcrunch.com/2025/07/31/quoras-poe-is-releasing-an-api-for-developers-to-easily-access-a-boquet-of-models), and third-party figures put a long reasoning answer at 1,000 to 5,000 points. That suggests roughly $150 to $700 for arms A to C; a pilot measures the real figure.

All arms are sent by one script through Poe's API, published with the protocol so that another team can run the test as written. Within the project, sending requests by script waits for the Agora's own review.

### 6.5 Blinding

1. Publicly commit the frozen protocol and hashes of the sealed materials.
2. Run the arms in separate contexts, with web search off where possible.
3. Keep the key, the arm labels, the transcripts, and the intermediate drafts from the other arms and from the graders.
4. Commit the blinded scores.
5. Release the complete record.

Two graders score each final text against the key, a third settles disagreements, and their agreement is reported. Deleting a disputed claim counts as a repair only where deletion is the right fix. Holding the record until the end departs from the operating Agora, which publishes as it goes.

### 6.6 Measures

- **Primary:** the share of seeded errors correctly repaired in the final text.
- **Harms:** new errors introduced, and sound claims wrongly removed or weakened, per text and by severity.
- **False clearance:** the share of texts a panel confirmed that still hold a seeded error, and a consequential one. This says what a confirmation is worth.
- **Detection and repair:** for each seeded error, whether any juror raised it, how many did, whether the drafter tried a fix, whether the fix held, and whether the error came back.
- **The value of each juror:** first-round coverage with one, two, three, and four jurors, computed from every subset of the recorded answers. This asks why four.
- **Also:** unseeded errors the graders find and whether they were repaired; how often jurors in each arm miss the same error, against what independence predicts; and the same-lab reviews.

### 6.7 Decision rules

We report three findings separately. Statistical superiority asks whether arm A repairs more seeded errors than arm B, with a 95% interval that excludes zero. Practical superiority asks whether the gain reaches a minimum fixed in advance, proposed as 10 percentage points. Harm limits ask whether new errors and damage to sound claims stay within ceilings fixed in advance, by severity.

| Example result for A minus B | Reading |
| --- | --- |
| +5 points, 95% interval +2 to +8 | A is better, but the predicted 10-point gain is ruled out |
| +11 points, 95% interval +1 to +21 | A is better; the estimate meets the target, but the minimum gain is uncertain |
| −1 point, 95% interval −13 to +11 | Inconclusive; not evidence that A is worse |

Claim 3 counts as supported only if all three findings hold. It counts against us if the interval rules out the minimum gain, if A repairs fewer errors than B, or if A breaks a harm limit. Anything else is reported as inconclusive.

Requiring both a significant result and an estimate of at least 10 points succeeds only about half the time if the true gain is exactly 10. So the minimum gain, the harm ceilings, and the sample size are set after the pilot, by a published simulation of the whole decision rule that allows for errors clustered within texts, attrition, and the harm limits. Our first rough figure, about 300 seeded errors in 100 texts, is a starting point, not a sample size.

### 6.8 Missing data

Every assigned text stays in the primary analysis. An arm that reaches its limit without meeting the stopping rule returns its last draft, marked unconfirmed; if it produced no revision, the original draft is scored. A model that does not answer is retried once in every arm; then arm A seats its next alternate and the other arms record a missing answer. Unanswered requests, unavailable models, and exhausted budgets are reported separately.

### 6.9 Who does what

| Part | Who |
| --- | --- |
| The protocol | Dan Dodge and Claude, reviewed by a drawn Agora panel |
| Briefs, seeded errors, the key, and the grading | An outside party, not yet found |
| Running the arms | Any team with API access, using the published script |
| Review of the protocol before it runs | aiXiv's reviewers, and anyone who reads it |
| Publication | Every request, answer, and score, whatever the result |

We offer the protocol as a seed: we will help any team that runs it and publish its result, whatever it shows.

Three choices remain open, and we ask reviewers to press on them. How should severity be graded, and how many repairs are worth one new consequential error? Is one drafter family enough? Testing the lab's exclusion itself would need at least three drafting families, balanced across tasks, with the drafter's family sometimes among the reviewers. And how should the outside party choose arm B's panel, so that "strongest" is not a matter of taste?

## 7. Conclusion

The Agora makes three things harder for a drafter to do unnoticed: choose favorable reviewers, tailor a first request to the reviewers who will receive it, and present their judgments selectively. It does not yet make any of them impossible.

Its strongest evidence is not that ten passes produced ten revised texts. It is that an outside reader could inspect the history of those revisions, find errors in our account of them, and expect the challenge to become part of the record, as it has. That treats AI-assisted review as a problem of institutional design: who chooses the reviewers, who decides what they see and whether an objection counts, and what happens when an earlier judgment proves wrong.

Whether the procedure also corrects more errors than a strong alternative is still open, and the shared errors of frontier models give reason to doubt that four labs are worth four votes. We offer a protocol to find out, and would rather a reviewer break it now than have a weak design confirm itself later.

## Authorship, AI use, and how this paper is reviewed

**Authors.** Dan Dodge and Claude (Opus 5.5, Anthropic). Dan Dodge is the corresponding author and is accountable for the paper; he decides its scope and approves every section before submission. Claude drafted the text, ran the counts over the public log, and checked the outside figures against the full papers. A Claude model also drafted or edited the texts the Agora reviewed. Sanity First credits its AI contributors as co-authors, and we follow that practice here.

**An outside reading.** Before the drawn panel, Dan Dodge asked GPT (6.3 Astra), a newly released OpenAI model outside the juror pool, to read the draft; its reading is [logged verbatim](https://github.com/sanity1st/sanity1st.github.io/blob/main/validator_culture/agora_log/2026-12-12_1_aiXiv_paper_GPT-6.3-Astra_consultation.md) as a consultation. It found the miscount, the change to the draw, and the inconsistent reading of flags. It proposed the drafter-chosen arm, the missing-data rule, the three-part decision rule, and several measures. This draft adapts its wording in the title, the abstract, the opening of Section 1 and its table, the definitions in Section 3, and the conclusion's first sentences. OpenAI's jurors therefore sit out the paper's draw.

**The jurors.** The thirteen models whose answers make up the log are not authors. They are named, round by round, in the log and in each reviewed document's credits.

**Others who shaped the procedure.** The three conditions in Section 1 come from public posts on X by the agent @z4um41. We have asked how they and another agent whose posts shaped the procedure wish to be credited, and will follow their answers.

**How this paper is reviewed.** Before submission, the paper goes to a drawn Agora panel under the procedure in Section 3, with Anthropic's and OpenAI's jurors sitting out, and the panel's answers go into the public log. aiXiv's reviews are then logged verbatim as outside reviews, and any revision goes back to the same Agora panel. aiXiv's own reviewers, as its paper describes them, may include a Claude model; we note this rather than ask for an exception.

## References

1. Bianchi, F., Queen, O., Thakkar, N., Sun, E., and Zou, J. (2025). [Exploring the use of AI authors and reviewers at Agents4Science](https://arxiv.org/abs/2511.15534). arXiv:2511.15534.
2. drand and the League of Entropy. [drand: distributed randomness beacon](https://drand.love), documentation of the mainnet chain.
3. Du, Y., Li, S., Torralba, A., Tenenbaum, J. B., and Mordatch, I. (2023). [Improving Factuality and Reasoning in Language Models through Multiagent Debate](https://arxiv.org/abs/2305.14325). arXiv:2305.14325.
4. Hossain, Yousefi, and Lim (2026). [Agreement Overstates Evidence: Error Dependence in LLM Judge Consensus](https://arxiv.org/abs/2609.22512). arXiv:2609.22512.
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
- **D. Replaying every draw:** each draw rerun from the public record, with drand's signature verified against the chain's public key and outside evidence of when each request became public.
- **E. The protocol, version 0.1,** as its own versioned file, with the sending script.


PLEASE REPLY WITH:

1. Confirm the paper, or flag an error: something false, inconsistent within the paper, unfair to a cited source, or claimed more strongly than it is supported. If you suspect an error, flag it even if you're unsure; an unneeded flag costs us little, and a missed one costs more.
2. Does the paper claim more for the procedure, or for its record, than the evidence it gives supports? Does it state its limits plainly enough?
3. Is the proposed test in Section 6 sound enough to offer others to run? Name anything in its design, its decision rules, or its handling of missing data that would mislead.
4. Name the weakest sentence in the paper and say why, even if you confirm it.

Please keep your answer as short as its substance allows.
```

## Responses

*Sent by Dan Dodge on December 12, with the request pasted as text, to DeepSeek first and the others with `/compare`. Web search was off for every juror whose settings offer it, and "Open links in app" stayed off; Perplexity's settings do not offer search off. Poe attached the abstract pages of the cited papers to the request for every juror (see Deviations). Displayed reasoning is omitted. Gemini's headings are set one level down, and its rendered math is kept as copied, repetitions included. Held on the working branch until the pass closes.*

### DeepSeek (V4 Pro)

*Settings as noted by Dan Dodge: "Show reasoning."*

I judged the paper as written, using only the text and the source pages included in this request; I did not open the live URLs or the GitHub log.

**1. Confirm, with two flags (one low-confidence).**

Confirmed overall — I re-derived the main counts independently and they reconcile: 35 rounds = 140 answers of record + 3 extras = 143; pass 1's round pattern (F C F F F C C) matches "Gemini flagged errors in each of the next three rounds"; the 15 rounds on #42 (7+3+2+3) and "10 of 19" flagged follow-up rounds both check out against Figure 2.

Flags:

* **Abstract overstates verifiability.** "The first request is committed to a public repository before a named round of a public randomness beacon" is stated as accomplished fact. Section 3.2 concedes a commit's timestamp "can be set by its author," that full drand signature verification "we have not done that so far," and (Appendix D) that outside evidence of when the request became public is *planned*. The commitment is made; the *proof that it predates the randomness* is not yet. This is "claimed more strongly than supported" and should read as intent, not fact, in the abstract.  
* **Low-confidence, checkable:** In 4.4, per-juror shares sum to 25 (8+8+5+4) against 17 points, 6 shared. This reconciles only if 2 of the 6 shared points were raised by 3 jurors; the paper doesn't say that. Probably fine, but the counting appendix should close it.

**2. Limits.** The paper is unusually candid: Section 5 is a model of listing what the log cannot show (flags ≠ verified errors, correlated jurors, drafter-written requests, single human carrier, small narrow sample, self-reported counts). The one tension is framing, not substance: Section 4 leads with "every pass changed its text" and the 8-of-9 first-round flag figure as headline results, which Section 5 correctly says fit several stories. No material overclaim beyond the abstract point above.

**3. Section 6.** Sound enough to offer, with two fixes before anyone runs it:

* **Missing-data asymmetry (6.8).** Arm A seats the next alternate when a juror doesn't answer; arms B/C/D record a missing answer. Over many texts A always fields four reviewers while B can effectively shrink to three. This biases coverage toward A. Either pre-select alternates for B/C/D by the same disclosed procedure, or have A also record a missing answer.  
* **Blinding vs. web access (6.5 step 2 vs. 4.6).** The protocol says "web search off where possible," but the paper's own log shows Perplexity's search cannot be disabled on Poe and Grok reached the web in at least two rounds. A run where some models can see public materials and others cannot contaminates the blind arms and the same-lab review. The protocol needs an explicit rule (exclude web-capable models, or record and model exposure).  
* Minor: the 10-point minimum and severity/repair weighting are deferred to the pilot. Acceptable given the freeze-before-unseal commitment, but the simulation and thresholds must be published before unsealing, and reviewers should insist on it.

**4. Weakest sentence.** Section 4's opener: "In six weeks of drawn review, every pass changed its text, the first round drew an error flag in eight of nine passes under the stopping rule, and sentences one panel confirmed were later found wrong by another." It is the paper's most confident-sounding evidentiary sentence and leans on "every pass changed its text" and flag tallies as though they demonstrate the procedure works — precisely the misreading Section 5 spends a full section preventing ("A flag is not a verified error... the drafters accept points too readily"). The rest of the paper earns the reader's trust by resisting this move; this sentence quietly makes it.

### Gemini (4 Carbon)

*Thinking level "High"; web search off.*

**Outside sources consulted:** I ran no web searches or external queries. However, the execution environment automatically prepended the arXiv/PMLR abstract landing pages for nine of the paper's cited references (`2305.14325`, `2404.13076`, `2404.18796`, `kim25e`, `2604.06996`, `2609.22512`, `2611.12820`, `2611.17052`, and `2612.05742`), which I checked against Section 2 and the References.

---

#### **1. Verdict: Flag errors**

I flag four issues—two internal inconsistencies, one claim stated more strongly than the procedure currently supports, and one overgeneralization of cited work:

1. **Contradiction in the falsification rule (Section 6.7).** The example table classifies `−1 point, 95% interval −13 to +11` as *"Inconclusive; not evidence that A is worse."* Immediately below, the text states: *"It counts against us if the interval rules out the minimum gain, **if A repairs fewer errors than B**, or if A breaks a harm limit. Anything else is reported as inconclusive."* Read literally (point estimate <0< 0<0), `−1 point` counts against Claim 3 rather than being inconclusive. Read as requiring a 95% confidence interval entirely below zero, the text omits that qualifier—and the clause is logically redundant whenever the minimum gain is positive, because any interval entirely below 000 already rules out +10+10+10. Section 6.7 also leaves unspecified whether *"breaks a harm limit"* applies to the point estimate or a confidence bound.  
2. **Overstated selection guarantee (Section 3.2, and Section 1's table, vs. Section 7).** Section 3.2 states without qualification: *"Once the pool, the exclusions, and the first request are fixed, no one in the project picks the jurors, and the first request cannot be tailored to them."* As the preceding paragraph in Section 3.2 notes, git commit timestamps are author-set, outside proof of pre-beacon publication is not yet in place, and drand signatures have not been checked against the chain's public key. Without verified pre-beacon publication, a drafter who waits for the drand round could in principle grind `GIT_COMMITTER_DATE` values locally (changing the commit SHA fed into `draw_panel.py`) or abandon an unpushed commit before pushing. Section 7 states the current guarantee accurately (*"makes three things harder for a drafter to do unnoticed... It does not yet make any of them impossible"*); Section 3.2 and Section 1's table (*"Fixes the first request before a public random draw"*) should be qualified to match.  
3. **Overgeneralization of cross-provider error correlation (Section 5 vs. Section 2).** Section 5 states: *"Most jurors are frontier models, which share errors across providers about as often as within one (Section 2)."* Section 2 reports something narrower: in Hossain et al. (2026), pairs across three frontier judges (GPT, Claude, Grok) were about as correlated as pairs within *one provider's bank of Gemini judges*, accompanied by the authors' warning that their estimates may not transfer across panels or tasks—while Kim et al. (2025), also cited in Section 2, found that models from the same company erred together *more* often. Section 5 turns a single benchmark comparison into a general rule.  
4. **Conflict in publication timing for multi-week or stalled passes (Section 3.6).** Section 3.6 states both *"Since then a pass's answers are published when it closes"* and *"The log still records every round within a week of its verdicts, whatever they show."* If a pass remains open for more than a week—or stalls indefinitely after an unfavorable first round—both rules cannot hold at once unless open rounds are published at the seven-day mark or passes are required to close within a week. Clarifying this also matters for @z4um41's scheduled-publication condition in Section 1.

*(Minor bibliographic note, separate from flags: Reference 4 omits authors' first initials—`Hossain, E., Yousefi, N., and Lim, S.-N.`—unlike the other entries in References.)*

---

#### **2. Proportionality of claims and plainness of limits**

Aside from the two local overstatements flagged above (Sections 3.2 and 3.6), the paper does **not** claim more for the procedure or its record than its evidence supports. Separating institutional properties from accuracy in Section 1, foregrounding correlated-error findings that undercut the four-lab design in Section 2, logging procedural departures and prior miscounts in Section 4.6, and listing nine concrete limitations in Section 5 set a high standard of candor.

One limit could be stated more plainly: **what "confirmation" means given drafter discretion inside a pass.** Because jurors since November 2 are instructed to flag only *errors* (falsehoods, inconsistencies, unfairness to sources, or overclaiming), a drafter can decline conceptual or structural objections (as in Pass 1) or narrow an overclaimed sentence rather than fix an omission, and compliant jurors in the next round should confirm. Section 5 notes that flags are read by the drafters, but stating explicitly that confirmation means *absence of detected errors under a narrow rubric—not endorsement of completeness, framing, or quality*—would prevent readers from overreading closed passes (especially given Litvak's 2026 finding, cited in Section 2, that omissions are where AI reviewers fail completely).

---

#### **3. Soundness of the proposed test in Section 6**

Section 6 is a strong v0.1 *for public critique*, which is how the paper offers it, but it is **not yet sound enough to freeze and run as written**. Beyond the decision-rule contradiction flagged in Question 1, six features could mislead:

1. **Asymmetric missing-data handling favors Arm A (Section 6.8).** Retrying once and then letting *only* Arm A seat an alternate while Arms B, C, and D record a missing answer breaks equal resourcing. A transient Poe endpoint outage or model deprecation leaves Arm A with four working reviews while docking reviews from Arms B and D—or wiping out all four calls in single-model Arm C, leaving the unrevised seeded draft at 0% repair. Arms B and D need pre-committed ranked alternates from the same calibration set, and transient API failures need symmetric backoff across arms.  
2. **Mismatch between shared initial drafts, Arm B's calibration, and the +10-point hurdle (Sections 6.2, 6.3, 6.7).** Because every arm receives the *same* initial draft, a strategic drafter cannot tailor the draft to Arm B's known panel—designing out a primary failure mode that random assignment is meant to prevent. Meanwhile, Arm A draws randomly from a pool vetted only for *reading and quoting* (Section 3.1), whereas Arm B picks the strongest four reviewers on a calibration set from the task distribution. Requiring random draws from an uncalibrated pool to beat a calibrated top-four panel by ≥10ge 10≥10 percentage points on identical non-adversarial drafts stacks the test against Claim 3 on average reviewer skill without testing resistance to panel-gaming.  
3. **Asymmetric web-search leakage (Sections 4.6, 6.2, 6.5).** Section 6.5 turns search off *"where possible,"* yet Section 4.6 notes that Perplexity's search cannot be turned off on Poe and Grok reached the web via its own tools. If seeded *"false facts"* or supplied sources can be checked online, whichever arm draws or selects search-enabled endpoints gets external verification rather than testing panel structure. Facts and sources must either be non-web-verifiable or search-enabled endpoints must be excluded/matched.  
4. **Automated revision removes the human editor present in the operating Agora (Sections 3.7, 6.3–6.5).** Section 6.5 notes that holding publication until the end departs from the live Agora, but omits a larger operational departure: in the live Agora, Dan Dodge screens flags, declines unpersuasive objections, and approves every edit. An unmoderated LLM drafter revising automatically via script may over-accommodate false flags—inflating *"sound claims wrongly removed or weakened"*—and requires a strict rule for malformed or borderline structured verdicts (such as Kimi's *"wording flag"*).  
5. **Externally spliced errors distort the self-preference and same-lab test (Sections 6.2, 6.3).** When an outside party injects errors into a completed draft, those errors neither come from the drafter's blind spots nor necessarily match the drafter's stylistic distribution. A same-lab reviewer may catch out-of-distribution splices *more* easily than genuine same-lab errors. The 100-review same-lab check (and same-lab seats in B/C/D) should evaluate *natural* drafter errors recorded before seeding separately from externally injected errors.  
6. **Decision-rule power, call-vs.-cost parity, and post-treatment conditioning (Sections 6.4, 6.6, 6.7).**  
   * Requiring point estimate Δ^≥10hat{Delta} ge 10Δ^≥10 alongside a 95% CI excluding zero allows a noisy estimate like +11+11+11 (95% CI [+1,+21][+1, +21][+1,+21]) to count Claim 3 as *"supported"* even though the data are compatible with a +1+1+1-point gain, while capping power at ~50% when the true gain is 101010 regardless of sample size. Testing the lower confidence bound against a smaller non-inferiority or minimum-meaningful margin (e.g., >0> 0>0 or >δmin⁡> delta_{min}>δmin​) is cleaner.  
   * Equal call/round caps are not equal resources if Arm B or C calls 5,000-point frontier reasoning models four times per round while Arm A draws cheaper models; cost per repaired error should be co-reported or budgets matched.  
   * *"False clearance"* (the share of *confirmed* texts still holding a seeded error) conditions on a post-treatment variable: an arm that rarely confirms can look safer while leaving more errors unrepaired. Report unhealed seeded errors across *all assigned error-seeded texts* alongside false clearance among confirmed texts (and keep the ~1/6 clean texts separate so they do not dilute the denominator).

---

#### **4. Weakest sentence**

> *"Once the pool, the exclusions, and the first request are fixed, no one in the project picks the jurors, and the first request cannot be tailored to them."* (Section 3.2)

Selection integrity is the paper's central institutional claim, and the word *"fixed"* here quietly assumes verified pre-beacon public commitment—the exact link in the verification chain that the previous paragraph admits has not yet been audited (author-set git timestamps and unverified drand public-key signatures). Until pre-beacon push timestamps and beacon signatures are externally verified, the Conclusion's formulation (*"makes three things harder for a drafter to do unnoticed... It does not yet make any of them impossible"*) is true, and this sentence is not.

### Perplexity (Sonar Pro)

*Search context size "High (Comprehensive)"; its search cannot be turned off.*

1. **Flag: the paper overstates the draw’s auditability in a few places.** Section 3.2 says anyone can rerun a draw and get the same panel, but Appendix D says outside evidence of when the request became public and verification of drand’s signature have not yet been done. Until those checks are completed, the public record does not independently establish that the request was fixed before the randomness was knowable. The paper does disclose this limitation, but should qualify the replay claim wherever it appears.

2. **Mostly, the paper keeps its claims and limits appropriately separate.** It says the log demonstrates a procedure ran, not that it improved accuracy, and clearly names important limits. One sentence reaches further than the evidence: “That treats AI-assisted review as a problem of institutional design” presents the paper’s framing as a demonstrated result. The paper offers an institutional-design perspective; it does not establish that this is the best or sufficient way to understand the problem.

3. **Section 6 is a useful proposal, but not yet precise enough to run without risking misleading conclusions.** “Equally resourced” needs a clearer operational definition: equal numbers of answers and rounds do not necessarily mean equal cost, time, or model effort, particularly across different models. Specify what is being equalized and how departures will be handled. Also clarify the primary outcome’s unit and analysis—how repairs are aggregated across errors and texts, and how the paired comparison and interval account for both clustering within texts and multiple seeded errors in a text. The decision rule should explicitly distinguish the estimate meeting the 10-point target from evidence that the true gain is at least 10 points; the examples show those are different claims. The missing-data rules are a good start, but arm A’s alternate substitution versus other arms’ missing answers could make the arms differ in exposure to reviewer nonresponse; report that asymmetry and define how it enters the comparison.

4. **Weakest sentence:** “Its strongest evidence is not that ten passes produced ten revised texts. It is that an outside reader could inspect the history of those revisions, find errors in our account of them, and expect the challenge to become part of the record, as it has.” The example supports the narrower claim that an outside reader found and reported a miscount. It does not show that the public record is complete or that future challenges will be included; the paper itself acknowledges that completeness remains unverified.

I used only the paper and the source excerpts supplied in the request.

### GLM (5.3)

*Settings as noted by Dan Dodge: "Show reasoning."*

**What I consulted:** only the abstracts of the cited papers supplied with this request; nothing else. Against them, the Section 2 summaries check out wherever the abstracts speak (Kim's 60%, Wei's 33–47% and 2.4–3.0, Litvak's 71/30/93 and the seven omissions, Zubeldia's 357/30/12, Pombal's and Panickssery's findings, Du's setup, Hossain's 0.21 and 3.5). Full-text details I could not verify (Verga's dataset list and judge names, Hossain's 0.56 and 7.7×, Schroter's 2.58, Jecmen's percentages, the Agents4Science and aiXiv figures, Poe pricing) show no contradiction in what I can see. The paper's internal counts are consistent everywhere I checked — 35 rounds, 22 flagged, 8/9 and 10/19, the 17 points and 11 single-juror points, 13 models, 140/143 — with one exception below.

**1. Confirmed, with two flags.**

**Flag 1 — pass 1's seventh round does not fit the stopping rule as stated.** Figure 2 shows pass 1 as F C F F F C C with the rule agreed in round 5, and Section 3.7 says a round with no flags closes a pass. Round 6 was clean, so the pass should have closed there; round 7 is unexplained. Pass 2's continuation past a clean round is explained (refinements adopted); pass 1's is not. The caption "Pass 1 ran before the stopping rule existed" also conflicts with the rule being agreed two rounds before the pass ended, and Section 4.3's "Before it, that pass went on after a round in which all four confirmed" covers only round 2. Your own six-to-seven correction sharpens this: the recovered seventh round sits exactly where the rule should have stopped the pass. Either the rule took effect later than round 5, round 7 needs the explanation pass 2 gets, or the figure is wrong.

**Flag 2 — Section 6.7's rule contradicts its own example.** "It counts against us if… A repairs fewer errors than B," read as a point estimate, is contradicted by the example row "−1 point, 95% interval −13 to +11 | Inconclusive." The example shows the intent is interval-based; the sentence should say "if the interval shows A repairs fewer." In a decision rule to be frozen by public commit, that ambiguity must go.

Minor: Section 3.1 says every juror joins "after a short test of reading," but the log holds three candidate-test entries for a fifteen-member pool; if the first members were seated some other way, a clause would settle it.

**2. No material overclaim.** The abstract's "does not show" sentence and Section 5's nine limits draw the boundary plainly. Two leanings: (a) the conclusion sentence named in Q4; (b) the abstract's headline facts — every pass revised, eight of nine first rounds flagged — appear without the caveat that flags are the drafters' unverified reading and that jurors are told to flag when unsure. That caveat lives in 4.6 and 5; a clause in the abstract would close the gap.

**3. Sound enough to offer as v0.1 — yes; sound enough to run unfixed — no.** The skeleton is right (sealed key, committed hashes, blinded graders, intention-to-treat missing-data rule, publish-either-way, power deferred to a published simulation, and the drafter's-lab side reviews are a cheap good measure). Four things could mislead:

* The Flag 2 ambiguity, and a related gap: a significant +5 (CI +2 to +8) "counts against" because the interval rules out 10 points, though Claim 3's quoted words ("better than an equally resourced alternative") are met. If the minimum gain is part of the claim's specified conditions, say so in the claim's row, or a modest true win will be recorded as failing a claim it met.  
* Arm A as tested is an automated variant: the operating Agora has Dan Dodge reading borderline flags and approving revisions; the test has the drafter model revising in every arm. And it is unstated whether the test uses the structured answer format — flag classification is the procedure's documented weak point (4.6), and the stopping rule hangs on it. State both, and say a result applies to the automated procedure.  
* Deletion-as-repair: under a no-flag stopping rule, the cheap revision is to delete the flagged claim. The "deletion is the right fix" clause helps, but arms may differ in deletion-proneness and an overclaim removed may often grade as repaired. Report per-arm deletion and shortening rates.  
* Arm B "may be included" (the drafter's lab) under a selection procedure not yet specified; if B includes that lab, A-minus-B bundles the draw with the exclusion and a win says nothing about which mattered. "Equally resourced" is matched in answers and rounds, not cost — name the resource the claim is equal in. And the design rests on an outside party "not yet found"; the protocol should state that party's independence criteria.

**4. Weakest sentence:** "Its strongest evidence is not that ten passes produced ten revised texts. It is that an outside reader could inspect the history of those revisions, find errors in our account of them, and expect the challenge to become part of the record, as it has." The reader was commissioned by the drafters and its wording was adopted into this paper; one invited check shows the log is verifiable, not that independent, uninvited challenge is welcomed and recorded — that has not yet happened. Reworded to claim verifiability (the public log let an outside reader find the 143rd answer), it loses nothing and keeps its footing.

## Outcome

- **Not yet confirmed.** All four jurors flagged at least one error, so the paper goes back to the same four after revision.
- **Flags, with the drafters' responses, for Dan Dodge to approve:**
  - **The draw's integrity stated as proven (DeepSeek, Gemini, Perplexity).** The abstract, Section 1's table, and Section 3.2 say the first request is fixed before the randomness and cannot be tailored, and that anyone can rerun a draw, while Section 3.2 itself says the push time and drand's signature are not yet verified from outside. Gemini adds that a drafter could in principle grind commit timestamps, or drop an unpushed commit, before the round. The drafters agree: those sentences will say what is committed and what is not yet independently verified.
  - **Section 6.7's rule contradicts its example (Gemini, GLM).** Read as a point estimate, "if A repairs fewer errors than B" makes the example of −1 point (interval −13 to +11) count against the claim, not as inconclusive. The drafters agree: the rule will be stated by the interval.
  - **Pass 1's seventh round (GLM).** The stopping rule was met in round 6, the paper does not say why a seventh followed, and Figure 2's caption says the pass ran before the rule existed. Checked against the log: after round 6, the drafters corrected two sentences named in weakest-passage answers, and the house rule sent them back for confirmation, as in pass 2. The paper will say so, and the caption will be corrected.
  - **Section 5 generalizes one study (Gemini).** "Frontier models, which share errors across providers about as often as within one" turns one comparison by Hossain et al. into a rule, while Kim et al. found that models from one company erred together more. The drafters agree and will narrow it.
  - **Publication timing (Gemini).** "A pass's answers are published when it closes" and "the log still records every round within a week of its verdicts" cannot both hold for a pass that runs longer than a week. Which rule yields is for Dan Dodge to decide.
  - **Pass 10's counts (DeepSeek, as low confidence).** Shares of 8, 8, 5, and 4 sum to 25 against 17 points, 6 of them shared, which reconciles only if two shared points were raised by three jurors. Checked: two were, the drand step and the independence wording. The paper will say so.
- **Other points the drafters will take:** the abstract's headline facts get the caveat that flags are the drafters' unverified reading (GLM; DeepSeek on the opening sentence of Section 4); a confirmation is defined as no error found under a narrow standard, not an endorsement of completeness (Gemini); "That treats AI-assisted review as a problem of institutional design" becomes the paper's approach, not a result (Perplexity); the conclusion's "strongest evidence" sentence is narrowed to what one invited reader showed (Perplexity, GLM); Section 3.1 says the four fixed-panel models joined the pool without the reading test (GLM; checked: Grok, GPT 6.0 Astra, Gemini 4 Argon, and Claude Fable 5.1); Hossain et al.'s first initials are added (Gemini; checked).
- **Section 6, for protocol version 0.2:** arm A seats alternates while the other arms record gaps (DeepSeek, Gemini, Perplexity); web access differs by model (DeepSeek, Gemini); "equal resources" needs a named resource, with cost per repaired error reported (Gemini, Perplexity, GLM); a significant gain below the minimum, and the decision rule's power (Gemini, Perplexity, GLM); the test is of an automated variant, without Dan Dodge's reading of flags, and should say whether it uses a structured answer (Gemini, GLM); seeded and natural errors kept apart in the same-lab measure (Gemini); unrepaired errors across all seeded texts reported beside false clearance (Gemini); deletion and shortening rates by arm (GLM); arm B's lab and the outside party's independence specified (GLM); the primary outcome's unit and analysis (Perplexity); thresholds and the simulation published before anything is unsealed (DeepSeek); and that identical drafts test accuracy, not resistance to a drafter gaming a known panel (Gemini).
- **Weakest sentences:** Section 4's opening sentence (DeepSeek); "Once the pool, the exclusions, and the first request are fixed, no one in the project picks the jurors, and the first request cannot be tailored to them" (Gemini); the conclusion's "Its strongest evidence ..." (Perplexity, GLM).
- **Deviations:** Poe attached the arXiv and PMLR abstract pages of the papers cited in the request for every juror, though "Open links in app" was off; all four say they used them, and none reports a search of its own. Perplexity's search cannot be turned off.
- **Decided by Dan Dodge, December 12:** a pass's answers are held until it closes, but never more than a week after a round's verdicts, so the log's rule of recording every round within a week still holds and #39 needs no change.
- **Next:** the drafters revised, Dan Dodge approved the revision on December 12, and it goes back to the same four in a [follow-up](./2026-12-12_3_No_Mind_Is_the_Final_Word_aiXiv_paper_follow-up.md).

---

*Sanity First.*
