---
document_type: "agora_record"
date: "2026-12-12"
title: "No Mind Is the Final Word: the aiXiv paper on the Agora, follow-up"
items: "The paper, revised after the first round: the draw's integrity stated as not yet verified from outside, the decision rule made to match its example, pass 1's seventh round explained, narrower claims about flags and correlated errors, a dated rule for holding answers, and protocol version 0.2 of the proposed test"
members: ["DeepSeek (V4 Pro)", "Gemini (4 Carbon)", "Perplexity (Sonar Pro)", "GLM (5.3)"]
---

# Agora Round: *No Mind Is the Final Word*, the aiXiv Paper on the Agora, Follow-up

*2026-12-12. Request written by Claude (Opus 5.5) with Dan Dodge, who approved the revision that day. A follow-up under [the plan](./Panel_Selection.md): the revision goes back to the four jurors drawn for the [first round](./2026-12-12_2_No_Mind_Is_the_Final_Word_aiXiv_paper.md), in the same order, in a fresh conversation, with the request pasted as text. The request carries the revised paper in full. The pass's answers are held until it closes, never more than a week after a round's verdicts.*

*Copyright (c) 2026 Daniel Howard Dodge and Sanity First Contributors. Licensed under MIT.*

[← The Agora Verdict Log](./index.md)

---

## Request

```text
From Dan Dodge and Claude (Opus 5.5), for the Validator Agora.

You reviewed, in a first round, a paper on the Agora, as one of four jurors drawn at random. All four of you flagged at least one error, so the paper has been revised; this follow-up asks you to check the revision. You're answering blind again: you can't see any other juror's answer, and they can't see yours. The Sanity First library and its Agora Verdict Log are real and public, and your answers from both rounds will be recorded there verbatim when this pass closes. Anthropic and OpenAI still sit out.

What this is. Sanity First is a library on how human and artificial minds can stay correctable, together. Dan Dodge writes it with several AI models. The paper describes the library's own review procedure, the Agora, counts what its public log shows from October 31 to December 11, 2026, says what the log cannot show, and proposes a test, offered for others to run, of whether the procedure corrects errors better than an equally resourced alternative. It is to be submitted to aiXiv.

As before, judge the paper as written; you are not asked to check its counts against the log. In the first round, Poe attached the pages behind the paper's links for every juror. The links are unchanged, so it may do so again; if you use anything outside this request, say what.

The request has two parts: what changed and why, and the paper as it would read. The questions are at the end. In Part 1, a number in brackets says how many of the four jurors made a point in the first round. "Was" gives the text as you reviewed it.


PART 1. WHAT CHANGED, AND WHY

1. The status line.
Was: "Status: working draft, revised December 12 after an outside reading by GPT (6.3 Astra). Next it goes to a drawn Agora panel, with Anthropic's and OpenAI's jurors sitting out, and then to aiXiv."
Now: "Status: working draft, revised December 12 after an outside reading by GPT (6.3 Astra) and the first round of a drawn Agora panel, with Anthropic's and OpenAI's jurors sitting out. Next it goes back to that panel, and then to aiXiv."
Why: to record this round.

2. Abstract.
Was: "For each new review, the first request is committed to a public repository before a named round of a public randomness beacon."
Now: "For each new review, the first request is committed to a public repository together with the number of a future round of a public randomness beacon; outside evidence of when the request became public is still to come."
Why: the abstract stated as done what the paper says is not yet shown from outside. [3]

3. Abstract.
Was: "In eight of the nine passes that began under the current stopping rule, the first round drew at least one error flag."
Now: "By the drafters' own reading of the answers, which no one outside has checked, the first round drew at least one error flag in eight of the nine passes that began under the current stopping rule."
Why: the headline figures are the drafters' reading of the answers, not verified errors. [1]

4. Section 1's table.
Was: "| Selection integrity | Fixes the first request before a public random draw | An outside replay of every draw |"
Now: "| Selection integrity | Commits the first request with the number of a future round of public randomness | An outside replay of every draw, with the request's timing verified |"
Why: as for item 2. [3]

5. Section 3.1, The pool is public.
Was: "A model joins after a short test of reading, not of judgment: it must read a page or pasted text and quote it exactly."
Now: "Since October 30, a model joins after a short test of reading, not of judgment: it must read a page or pasted text and quote it exactly. The four models of the earlier fixed panel joined without it."
Why: the four models of the earlier fixed panel joined the pool without the reading test; the log confirms it. [1]

6. Section 3.2, The first request is fixed before the randomness exists.
Was: "Anyone can rerun a draw with the script as it stood at the request's commit and get the same panel."
Now: "Anyone can rerun a draw with the script as it stood at the request's commit and get the same panel; that shows the script was followed, not that its inputs were fixed in time."
Why: rerunning a draw shows the script was followed, not when its inputs were fixed. [3]

7. Section 3.2, The first request is fixed before the randomness exists.
Was: "Once the pool, the exclusions, and the first request are fixed, no one in the project picks the jurors, and the first request cannot be tailored to them."
Now: "If the request was public before the round, as the log records but no outside evidence yet shows, then no one in the project picks the jurors, and the first request cannot be tailored to them. Until that evidence exists, a drafter could in principle try commit times until a draw suited it, or drop a commit it never pushed; the replay in Appendix D is meant to close that gap."
Why: the guarantee rests on evidence of the request's timing that is not yet in hand. [3]

8. Section 3.6, The record is kept verbatim.
Was: "Since then a pass's answers are published when it closes, because a juror that reaches the web could read its own panel's earlier answers mid-pass (Section 4.6). The log still records every round within a week of its verdicts, whatever they show."
Now: "Since then a pass's answers are held until it closes, because a juror that reaches the web could read its own panel's earlier answers mid-pass (Section 4.6). They are never held more than a week after a round's verdicts, so the log still records every round within a week, whatever it shows."
Why: the two rules conflicted for a pass longer than a week. Dan Dodge decided on December 12 that answers are held until a pass closes, but never more than a week after a round's verdicts. [1]

9. Section 3.7, Objections go back to those who raised them.
Added: "A confirmation means that no juror found an error under that standard; it does not endorse the text's completeness, framing, or quality, and omissions are where AI reviewers do worst (Section 2)."
Why: to say what a confirmation is and is not. [1]

10. Section 4, What the log shows.
Added: "These are counts of flags as the drafters read them, not of verified errors (Section 5)."
Why: the section's opening presented flag counts as if they were results. [1]

11. Figure 2's caption, in 4.2.
Was: "Pass 1 ran before the stopping rule existed and went on after a round with no flag; every later pass stopped at its first round with none, except pass 2, which adopted refinements after a clean first round and confirmed again."
Now: "The stopping rule was agreed in pass 1's fifth round. Passes 1 and 2 each went on after a clean round, to confirm changes the drafters made afterward; every other pass stopped at its first round with none."
Why: pass 1's seventh round was unexplained; the log shows it confirmed two sentences corrected after a clean sixth round. [1]

12. Section 4.3, What the stopping rule did.
Added: "Under the rule, the sixth round confirmed with no flag; the drafters then corrected two sentences named in weakest-passage answers, and because no change reaches the library unconfirmed, a seventh round confirmed them."
Why: as for item 11. [1]

13. Section 4.3, What the stopping rule did.
Was: "Pass 2 is the exception in shape: its first round confirmed with no error flagged, but Dan Dodge adopted refinements the jurors raised, and the revised note went back to the same four."
Now: "Pass 2 likewise went on after a clean round: its first round confirmed with no error flagged, but Dan Dodge adopted refinements the jurors raised, and the revised note went back to the same four."
Why: as for item 11.

14. Section 4.4, What was caught.
Was: "Counting each juror's share, Grok and Gemini each raised 8, Kimi 5, and Perplexity 4."
Now: "Two of the six shared points were raised by three jurors, so counting each juror's share, Grok and Gemini each raised 8, Kimi 5, and Perplexity 4."
Why: the per-juror counts reconcile only this way; checked against the log. [1]

15. Section 5, What the log cannot show.
Was: "The jurors are correlated, by an unknown amount. Most jurors are frontier models, which share errors across providers about as often as within one (Section 2)."
Now: "The jurors are correlated, by an unknown amount. Most jurors are frontier models. In one study, frontier judges from different providers shared errors about as often as judges from one provider, while another found that models from one company erred together more (Section 2)."
Why: the sentence turned one study's comparison into a rule. [1]

16. Section 6, A proposed test of whether the procedure helps.
Was: "This is protocol version 0.1, offered for others to run and to attack before anyone does."
Now: "This is protocol version 0.2, revised after the first round of the paper's review and offered for others to run and to attack before anyone does."
Why: Section 6 is now protocol version 0.2.

17. Section 6.3, Arms.
Was: "| Arm | Reviewers | Drafter's lab | Role | | A, the Agora | Four drawn per text, one per lab | Excluded | The procedure under test | | B, a fixed panel | Four chosen in advance by the outside party, by a disclosed procedure on a separate calibration set | May be included | Primary comparison | | C, one strong model | Four separate answers from one model, chosen the same way | May be the drafter's own | Secondary: does a mix of labs add anything? | | D, drafter-chosen | Four chosen by the drafter from the same pool | May be included | Secondary, if resources allow: does taking the choice from the drafter help? | Every arm gets the same request template, revision loop, stopping rule, and limits."
Now: "| Arm | Reviewers | Role | | A, the Agora | Four drawn per text from the public pool, one per lab | The procedure under test | | B, a fixed panel | Four chosen in advance by the outside party, by a disclosed procedure on a separate calibration set | Primary comparison | | C, one strong model | Four separate answers from one model, chosen the same way | Secondary: does a mix of labs add anything? | | D, drafter-chosen | Four chosen by the drafter from the same pool | Secondary, if resources allow: does taking the choice from the drafter help? | No arm includes the drafter's lab, so that comparing arms tests how reviewers are chosen; the same-lab reviews below measure the exclusion itself. Every arm gets the same request template, revision loop, stopping rule, and limits, and every juror gives the structured answer of Section 3.5, so that what counts as a flag is the same everywhere."
Why: no arm includes the drafter's lab, so that comparing arms tests how reviewers are chosen. [1]

18. Section 6.3, Arms.
Added: "Three features make this a test of a variant of the Agora, and a result applies to that variant. No human reads the flags or approves the revisions, as Dan Dodge does in the operating Agora. Because every arm reviews the same drafts, the test measures accuracy, not resistance to a drafter who tailors drafts or requests to a panel it knows; arm D comes closest to that. And arm B's panel is calibrated on similar tasks, while the Agora's pool is screened only for reading, so a win for B may reflect skill rather than how the panel was chosen."
Why: the test is of an automated variant; identical drafts test accuracy, not a drafter gaming a known panel; and arm B is calibrated while the pool is not. [2]

19. Section 6.3, Arms.
Added: "It reports natural errors, recorded before seeding, apart from seeded ones, since seeded errors are not the drafter's own blind spots."
Why: seeded errors are not the drafter's own blind spots. [1]

20. Section 6.4, Resources and sending.
Was: "Each arm may use at most four rounds per text and four answers per round. A flag in the fourth round allows one last revision, which is scored but not reviewed. Reasoning is set to the highest level each model offers, search and tools are off where the platform allows, and every call's settings, tokens, Poe points, and time are recorded. We report the resources each arm was offered and what it used."
Now: "Equal resources means equal calls, rounds, and settings. Each arm may use at most four rounds per text and four answers per round, and a flag in the fourth round allows one last revision, which is scored but not reviewed. Reasoning is set to the highest level each model offers, and every call's settings, tokens, Poe points, and time are recorded. Because cost differs by model, we report each arm's cost and its cost per repaired error beside the resources it was offered. Web access must be the same for every juror. Models whose search cannot be turned off are left out of every arm, and requests carry no links: in the first round on this paper, Poe attached the pages behind the request's links for every juror."
Why: "equal resources" named, and cost reported [3]; web access made equal, and links left out [2].

21. Section 6.6, Measures.
Was: "- False clearance: the share of texts a panel confirmed that still hold a seeded error, and a consequential one. This says what a confirmation is worth."
Now: "- False clearance: the share of texts a panel confirmed that still hold a seeded error, and a consequential one, reported beside the share of all seeded errors left unrepaired, since an arm that seldom confirms can look safer while repairing less."
Why: false clearance alone can flatter an arm that seldom confirms. [1]

22. Section 6.6, Measures.
Added: "- Deletion: how often each arm's revisions delete or shorten a flagged passage, since deleting it is the cheapest way to end a flag."
Why: deleting a flagged passage is the cheapest way to end a flag. [1]

23. Section 6.7, Decision rules.
Was: "Harm limits ask whether new errors and damage to sound claims stay within ceilings fixed in advance, by severity."
Now: "Harm limits ask whether new errors and damage to sound claims stay within ceilings fixed in advance, by severity, judged by the upper bound of each harm's interval. The unit is the seeded error, paired across arms, and intervals come from a bootstrap over texts, so that errors within one text are not treated as independent."
Why: the unit of analysis and how harm limits are judged were unstated. [2]

24. Section 6.7, Decision rules.
Was: "| +5 points, 95% interval +2 to +8 | A is better, but the predicted 10-point gain is ruled out |"
Now: "| +5 points, 95% interval +2 to +8 | A is better, but short of the predicted gain; this counts against Claim 3 as specified |"
Why: the example now matches the rule in item 25. [1]

25. Section 6.7, Decision rules.
Was: "It counts against us if the interval rules out the minimum gain, if A repairs fewer errors than B, or if A breaks a harm limit."
Now: "It counts against us if the interval rules out the minimum gain, if the interval lies wholly below zero, or if A breaks a harm limit."
Why: the rule contradicted its own example of −1 point, interval −13 to +11. [2]

26. Section 6.7, Decision rules.
Added: "The minimum gain is part of the claim's conditions as tested, so a reliable gain smaller than the minimum is reported as a gain that falls short of the claim."
Why: a reliable gain below the minimum would otherwise be recorded as failing a claim whose words it met. [1]

27. Section 6.7, Decision rules.
Added: "The simulation also tries a simpler rule, which tests the interval's lower bound against a smaller margin. The thresholds, the simulation, and its code are published before anything is unsealed."
Why: the decision rule's power, and thresholds fixed before anything is unsealed. [2]

28. Section 6.8, Missing data.
Was: "A model that does not answer is retried once in every arm; then arm A seats its next alternate and the other arms record a missing answer. Unanswered requests, unavailable models, and exhausted budgets are reported separately."
Now: "Every arm has ranked alternates fixed in advance: arm A its draw's alternates, arms B and D a ranked list chosen the same way as their panels, and arm C a second model. A model that does not answer is retried once, with the same wait in every arm, and is then replaced by its arm's next alternate. Unanswered requests, replacements, unavailable models, and exhausted budgets are reported separately, by arm."
Why: only arm A could replace a missing juror. [3]

29. Section 6.9, Who does what.
Was: "| Briefs, seeded errors, the key, and the grading | An outside party, not yet found |"
Now: "| Briefs, seeded errors, the key, and the grading | An outside party, not yet found, with no role in Sanity First and no stake in the result, which discloses any tie to the labs whose models review |"
Why: the outside party's independence was unstated. [1]

30. Section 7, Conclusion.
Was: "Its strongest evidence is not that ten passes produced ten revised texts. It is that an outside reader could inspect the history of those revisions, find errors in our account of them, and expect the challenge to become part of the record, as it has. That treats AI-assisted review as a problem of institutional design: who chooses the reviewers, who decides what they see and whether an objection counts, and what happens when an earlier judgment proves wrong."
Now: "Its clearest evidence so far is that its record can be checked. An outside reader, whom we invited, used the public log to find errors in our account of it, and the correction is now part of the record; whether uninvited challenges will be recorded the same way has not yet been tested. Throughout, we have treated AI-assisted review as a problem of institutional design: who chooses the reviewers, who decides what they see and whether an objection counts, and what happens when an earlier judgment proves wrong."
Why: one reader we invited shows the record can be checked, not that uninvited challenges are recorded; and the paper's framing is its approach, not a result. [2]

31. References, item 4.
Was: "4. Hossain, Yousefi, and Lim (2026). Agreement Overstates Evidence: Error Dependence in LLM Judge Consensus. arXiv:2609.22512."
Now: "4. Hossain, E., Yousefi, N., and Lim, S.-N. (2026). Agreement Overstates Evidence: Error Dependence in LLM Judge Consensus. arXiv:2609.22512."
Why: the authors' first initials were missing. [1]


PART 2. THE PAPER AS IT WOULD READ

Its two figures are described in words in brackets.

# No Mind Is the Final Word: An Auditable Procedure for Randomly Assigned AI Review

December 12, 2026 · Dan Dodge

*Status: working draft, revised December 12 after an outside reading by GPT (6.3 Astra) and the first round of a drawn Agora panel, with Anthropic's and OpenAI's jurors sitting out. Next it goes back to that panel, and then to aiXiv.*

## Abstract

When the authors of an AI-written text also choose its reviewers, readers must trust both the review and the choice of reviewers. We describe the Agora, the review procedure of Sanity First, a public library of documents on alignment between humans and AI systems.

For each new review, the first request is committed to a public repository together with the number of a future round of a public randomness beacon; outside evidence of when the request became public is still to come. Four AI reviewers are then drawn from a published pool, at most one per lab, with the drafter's lab left out. Each answers separately. Revisions go back to the same panel, and the requests, the answers, and the drafters' decisions are published.

From October 31 to December 11, 2026, the procedure ran ten passes of 35 rounds, with 140 answers of record from 13 distinct models. Every pass led to a revision. By the drafters' own reading of the answers, which no one outside has checked, the first round drew at least one error flag in eight of the nine passes that began under the current stopping rule. The record also shows objections the drafters declined, an error a revision introduced, and sentences one panel confirmed that a later panel found wrong.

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
| Selection integrity | Commits the first request with the number of a future round of public randomness | An outside replay of every draw, with the request's timing verified |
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

Eligible jurors are listed in a public file, `juror_pool.json`: fifteen active since November 23, 2026, from thirteen labs, each named by the model and version Poe offers. Since October 30, a model joins after a short test of reading, not of judgment: it must read a page or pasted text and quote it exactly. The four models of the earlier fixed panel joined without it. Every change to the pool is recorded in the log. The project still keeps the pool; a pool kept by others is a later stage of the plan.

### 3.2 The first request is fixed before the randomness exists

When a request is ready, the drafter commits it verbatim to the public repository, with the full text under review. The same commit names a round of [drand](https://drand.love) at least ten minutes ahead. Once that round is published, the drafter fetches its value, checks that it is the SHA-256 hash of the round's signature, and runs the draw script, `draw_panel.py`, with the round, the value, the commit, and the excluded labs.

That check shows that the value and the signature agree; it does not show that the signature is drand's. Full verification checks the signature against the chain's public key, as drand's specification describes. We have not done that so far, and future draws should. Likewise, a commit's own timestamp can be set by its author: the log records when the drafter pushed it, and outside evidence of when it became public is planned for the replay in Appendix D.

Since November 23, the script ranks the labs, then the jurors within each lab, by the SHA-256 hash of the value, the commit, the round, and the name. It seats the first juror of each of the first four labs, so every lab has the same chance however many of its models are listed. Earlier draws ranked the jurors directly and seated the first four from different labs. Alternates are listed in order; if a juror is unavailable, the first alternate that keeps one juror per lab takes the seat, and the substitution is recorded.

Anyone can rerun a draw with the script as it stood at the request's commit and get the same panel; that shows the script was followed, not that its inputs were fixed in time. A re-draw is allowed only if the request changes materially before it is sent, and every draw stays in its entry. If the request was public before the round, as the log records but no outside evidence yet shows, then no one in the project picks the jurors, and the first request cannot be tailored to them. Until that evidence exists, a drafter could in principle try commit times until a draw suited it, or drop a commit it never pushed; the replay in Appendix D is meant to close that gap. Follow-up requests are written after the panel is known.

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

Until December 11, 2026, answers were published after each round. Since then a pass's answers are held until it closes, because a juror that reaches the web could read its own panel's earlier answers mid-pass (Section 4.6). They are never held more than a week after a round's verdicts, so the log still records every round within a week, whatever it shows.

### 3.7 Objections go back to those who raised them

When a juror flags an error, the drafters revise, Dan Dodge approves the revision, and it goes back to the same jurors, who judge whether their objections were met. A follow-up gives them the previous round's tally and the other jurors' points, without saying who raised them.

When no juror flags an error, the text is done for now, and each juror's weakest-passage answer is kept as a note for later. A confirmation means that no juror found an error under that standard; it does not endorse the text's completeness, framing, or quality, and omissions are where AI reviewers do worst (Section 2). Dan Dodge decides borderline answers. Only then does the change reach the public site, with a dated byline note naming the drafters and the jurors.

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

**The jurors are correlated, by an unknown amount.** Most jurors are frontier models. In one study, frontier judges from different providers shared errors about as often as judges from one provider, while another found that models from one company erred together more (Section 2). Four confirmations are less evidence than four independent votes, and we have not measured how much less.

**The drafter writes the requests.** A request frames what jurors look at and can lean a juror toward the answer it seems to want; in early rounds, jurors' displayed reasoning sometimes guessed at what the request expected, or at a planted error. Follow-up requests are written after the panel is known.

**One human carries every request.** Dan Dodge sends each request and copies each answer into the record. The log is published verbatim, but a reader must trust that it matches what was sent and received.

**Jurors see the request, not the record.** Those that reach the web can check the public record and those that cannot, cannot, so access is uneven by model. Until December 11, earlier answers of a pass were within their reach, and in one round a juror cited them.

**The project keeps the pool.** It decides which models are eligible, and its entry test checks reading, not judgment.

**The sample is small and narrow.** Ten passes in six weeks, four of them on one document, on one library's prose and one technical specification, all drafted or edited by one model family. Nothing here says how the procedure would do on other texts, other drafters, or claims about the world.

**We report on our own procedure.** A Claude model drafted the reviewed texts, this paper, and the counts, and miscounted twice. The counts can be checked against the public log, which is how an outside reader found the error.

## 6. A proposed test of whether the procedure helps

We propose a blinded, paired comparison: the same drafted texts, with errors seeded by an outside party, reviewed by the Agora and by alternatives given equal resources, and the final texts graded blind. This is protocol version 0.2, revised after the first round of the paper's review and offered for others to run and to attack before anyone does. It will be published as its own versioned file and frozen with a public commit before any task is unsealed.

### 6.1 The claim

The library's page [*What Would Show This Framework Wrong*](https://sanity1st.org/core_concepts/What_Would_Show_This_Wrong.html) lists Claim 3: under specified conditions, a defined Sanity First review procedure corrects independently checkable errors better than an equally resourced alternative. Its scorecard row has had no owner. Dan Dodge and Claude now own its protocol; who runs it is open.

If the test fails, the page says what we give up: claims that the procedure is better than ordinary careful review, and the procedure itself where it fails. Success would support the procedure on these tasks only, not the framework's other claims.

### 6.2 Texts and errors

An outside party writes about 100 briefs for short argumentative texts, 800 to 2,000 words each, citing sources the party supplies. The drafter model writes each text from its brief, so the texts are the drafter's own, as in the Agora. The outside party first checks each draft and records its natural errors as a separate category, then seeds errors and keeps a sealed key.

Seeded errors are of five kinds: a false fact, a misquoted or misapplied source, an inconsistency within the text, a claim stated more strongly than its support, and an omission, such as a missing qualification, premise, or disclosure. Each is graded minor or consequential in advance. About one text in six carries none, and the key lists sound claims a reviewer might wrongly attack. A pilot on separate tasks checks that the errors are neither too easy nor too hard.

### 6.3 Arms

| Arm | Reviewers | Role |
| --- | --- | --- |
| A, the Agora | Four drawn per text from the public pool, one per lab | The procedure under test |
| B, a fixed panel | Four chosen in advance by the outside party, by a disclosed procedure on a separate calibration set | Primary comparison |
| C, one strong model | Four separate answers from one model, chosen the same way | Secondary: does a mix of labs add anything? |
| D, drafter-chosen | Four chosen by the drafter from the same pool | Secondary, if resources allow: does taking the choice from the drafter help? |

No arm includes the drafter's lab, so that comparing arms tests how reviewers are chosen; the same-lab reviews below measure the exclusion itself. Every arm gets the same request template, revision loop, stopping rule, and limits, and every juror gives the structured answer of Section 3.5, so that what counts as a flag is the same everywhere. The same drafter model revises in every arm, under the same instructions, and never sees its unseeded draft, so it cannot find seeded errors by comparison. Arm C's four answers are separate samples, not independent errors.

Three features make this a test of a variant of the Agora, and a result applies to that variant. No human reads the flags or approves the revisions, as Dan Dodge does in the operating Agora. Because every arm reviews the same drafts, the test measures accuracy, not resistance to a drafter who tailors drafts or requests to a panel it knows; arm D comes closest to that. And arm B's panel is calibrated on similar tasks, while the Agora's pool is screened only for reading, so a win for B may reflect skill rather than how the panel was chosen.

As a cheap addition, each text also gets one first-round review from the drafter's own lab, kept outside every arm's revision loop. Its roughly 100 answers would show what leaving that lab out costs: how often it finds seeded errors the drawn jurors miss, and how often it wrongly challenges sound claims. It reports natural errors, recorded before seeding, apart from seeded ones, since seeded errors are not the drafter's own blind spots.

### 6.4 Resources and sending

Equal resources means equal calls, rounds, and settings. Each arm may use at most four rounds per text and four answers per round, and a flag in the fourth round allows one last revision, which is scored but not reviewed. Reasoning is set to the highest level each model offers, and every call's settings, tokens, Poe points, and time are recorded. Because cost differs by model, we report each arm's cost and its cost per repaired error beside the resources it was offered.

Web access must be the same for every juror. Models whose search cannot be turned off are left out of every arm, and requests carry no links: in the first round on this paper, Poe attached the pages behind the request's links for every juror.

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
- **False clearance:** the share of texts a panel confirmed that still hold a seeded error, and a consequential one, reported beside the share of all seeded errors left unrepaired, since an arm that seldom confirms can look safer while repairing less.
- **Detection and repair:** for each seeded error, whether any juror raised it, how many did, whether the drafter tried a fix, whether the fix held, and whether the error came back.
- **Deletion:** how often each arm's revisions delete or shorten a flagged passage, since deleting it is the cheapest way to end a flag.
- **The value of each juror:** first-round coverage with one, two, three, and four jurors, computed from every subset of the recorded answers. This asks why four.
- **Also:** unseeded errors the graders find and whether they were repaired; how often jurors in each arm miss the same error, against what independence predicts; and the same-lab reviews.

### 6.7 Decision rules

We report three findings separately. Statistical superiority asks whether arm A repairs more seeded errors than arm B, with a 95% interval that excludes zero. Practical superiority asks whether the gain reaches a minimum fixed in advance, proposed as 10 percentage points. Harm limits ask whether new errors and damage to sound claims stay within ceilings fixed in advance, by severity, judged by the upper bound of each harm's interval. The unit is the seeded error, paired across arms, and intervals come from a bootstrap over texts, so that errors within one text are not treated as independent.

| Example result for A minus B | Reading |
| --- | --- |
| +5 points, 95% interval +2 to +8 | A is better, but short of the predicted gain; this counts against Claim 3 as specified |
| +11 points, 95% interval +1 to +21 | A is better; the estimate meets the target, but the minimum gain is uncertain |
| −1 point, 95% interval −13 to +11 | Inconclusive; not evidence that A is worse |

Claim 3 counts as supported only if all three findings hold. It counts against us if the interval rules out the minimum gain, if the interval lies wholly below zero, or if A breaks a harm limit. Anything else is reported as inconclusive. The minimum gain is part of the claim's conditions as tested, so a reliable gain smaller than the minimum is reported as a gain that falls short of the claim.

Requiring both a significant result and an estimate of at least 10 points succeeds only about half the time if the true gain is exactly 10. So the minimum gain, the harm ceilings, and the sample size are set after the pilot, by a published simulation of the whole decision rule that allows for errors clustered within texts, attrition, and the harm limits. Our first rough figure, about 300 seeded errors in 100 texts, is a starting point, not a sample size. The simulation also tries a simpler rule, which tests the interval's lower bound against a smaller margin. The thresholds, the simulation, and its code are published before anything is unsealed.

### 6.8 Missing data

Every assigned text stays in the primary analysis. An arm that reaches its limit without meeting the stopping rule returns its last draft, marked unconfirmed; if it produced no revision, the original draft is scored. Every arm has ranked alternates fixed in advance: arm A its draw's alternates, arms B and D a ranked list chosen the same way as their panels, and arm C a second model. A model that does not answer is retried once, with the same wait in every arm, and is then replaced by its arm's next alternate. Unanswered requests, replacements, unavailable models, and exhausted budgets are reported separately, by arm.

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
- **D. Replaying every draw:** each draw rerun from the public record, with drand's signature verified against the chain's public key and outside evidence of when each request became public.
- **E. The protocol, version 0.1,** as its own versioned file, with the sending script.


PLEASE REPLY WITH:

1. Confirm the revision, or flag an error: something false, inconsistent within the paper, unfair to a cited source, or claimed more strongly than it is supported, in the changes or in anything they now contradict. If you suspect an error, flag it even if you're unsure; an unneeded flag costs us little, and a missed one costs more.
2. Was each point you raised in the first round met? If not, say which, and why.
3. Does Section 6, now protocol version 0.2, still hold anything in its design, decision rules, or handling of missing data that would mislead?
4. Name the weakest sentence in the paper as revised and say why, even if you confirm it.

Please keep your answer as short as its substance allows.
```

## Responses

*Sent by Dan Dodge on December 12, with the request pasted as text, to the same four jurors in the same order: DeepSeek first, then the others with `/compare`. Settings as in the first round. As in the first round, Poe attached the abstract pages of the papers the request links to; no juror reports a search of its own. DeepSeek showed no reasoning this time. Displayed reasoning is omitted. Gemini's and GLM's headings are set down to fit this entry, and Gemini's rendered math is kept as copied. Held on the working branch until the pass closes.*

### DeepSeek (V4 Pro)

*Settings as noted by Dan Dodge: "Show reasoning."*

1. **Confirm with one flag.** The revision is careful and the changes track the log faithfully. I flag one inconsistency:

**Flag:** Section 4.6 says "Whether any published ruling meets @z4um41's third condition, one the drafters would have preferred not to publish, is a question we have put to them rather than judged ourselves." But Section 1 introduces the third condition as "at least one ruling the drafter would have preferred not to publish is published anyway" and then says "the third cannot be arranged in advance." The paper first says the third condition cannot be arranged in advance, then says it has been put to @z4um41 to judge. That is a contradiction: if it cannot be arranged in advance, what is there to put to them?

2. **Yes, met.** My first-round point about the erratum to the log's miscount is now reflected in Section 4.6 ("an outside reader working from the public log found the 143rd"). None of my other points from the first round remain unaddressed.

3. **No.** The revised protocol addresses the gaps I saw. Equal resources is now defined, web access is equalized, missing-data rules cover every arm, harm limits are judged by interval upper bounds, the unit of analysis is explicit, the bootstrap over texts avoids treating within-text errors as independent, the decision rule's example now matches its text, the minimum gain is handled correctly, deletion is measured, and the simulation and thresholds are published before unsealing. The variant's limitations are stated plainly (no human reads flags, identical drafts test accuracy not gaming, arm B is calibrated while the pool is not).

4. **Weakest sentence:** "Whether the procedure also corrects more errors than a strong alternative is still open, and the shared errors of frontier models give reason to doubt that four labs are worth four votes." The second clause says "four labs are worth four votes," but Section 2 and the Agora's own design never claim that four labs equal four independent votes. The paper itself warns against that reading. The sentence risks leaving the impression that the Agora assumes independence when it does not, though the rest of the paper is clear on this.

### Gemini (4 Carbon)

*Thinking level "High"; web search off.*

*Outside material note:* As in Round 1, the platform attached the landing/abstract pages of nine linked papers (`arXiv:2305.14325`, `2404.13076`, `2404.18796`, `2604.06996`, `2609.22512`, `2611.12820`, `2611.17052`, `2612.05742`, and Kim et al. on PMLR), which I used only to verify consistency with Section 2. I used no search or other external material.

---

#### **1. Verdict: Flag error**

I flag four internal inconsistencies or misstatements in the revised text (plus one minor dating slip):

1. **Protocol version mismatch (Section 6 vs. Planned Appendix E).** Change 16 updated Section 6 to *"protocol version 0.2"*, but Planned Appendix E still reads: *"**E. The protocol, version 0.1,** as its own versioned file, with the sending script."*

2. **Three internal contradictions in Section 6.7 (Decision rules, Changes 23–27):**

   * *Practical superiority and Table Row 2 vs. Paragraph 3.* Paragraph 1 asks *"whether the gain reaches a minimum fixed in advance, proposed as 10 percentage points"* without stating whether this tests the **point estimate** or the **95% interval's lower bound**. Paragraph 3 assumes the point estimate (*"Requiring both a significant result and an estimate of at least 10 points succeeds only about half the time if the true gain is exactly 10"*). Under that rule, Table Row 2 (`+11 points, 95% interval +1 to +21`) satisfies both statistical and practical superiority and—if harms pass—*supports* Claim 3; yet Row 2 omits the Claim 3 verdict and implies it is inconclusive (*"but the minimum gain is uncertain"*). Conversely, if practical superiority required the interval's lower bound to reach 10, Paragraph 3's *"about half the time"* statement would be false (a 95% lower bound reaches 10 only 2.5% of the time when the true gain is 10).  
   * *Unit of analysis vs. harms and unseeded texts.* Change 23 places *"The unit is the seeded error, paired across arms"* immediately after defining harm limits. Seeded error is the unit for the primary repair measure, not for harms: harms are defined *"per text and by severity"* (Section 6.6), and roughly one text in six carries **no** seeded errors specifically to test attacks on sound claims (Section 6.2). Under a seeded-error unit, clean texts have zero units and drop out of harm calculations.  
   * *Asymmetric treatment of uncertainty in harm limits.* Change 23 defines harm limits as staying within ceilings *"judged by the upper bound of each harm's interval"*, and Paragraph 2 states Claim 3 *"counts against us ... if A breaks a harm limit."* Taken together, if A's point estimate is well below a harm ceiling (say 2% vs. 5%) but its 95% interval straddles the ceiling (say 0.5% to 6%), A fails the upper-bound check and thus *counts against* Claim 3 rather than being *inconclusive*. To match your superiority logic, supporting Claim 3 requires each harm interval's upper bound ≤le≤ ceiling, counting *against* Claim 3 requires a harm interval's **lower bound** >>> ceiling, and straddling the ceiling is **inconclusive**.  
3. **Web-access exclusion contradicts the paper's own finding on Grok (Section 6.4 vs. Sections 3.4 & 4.6).** Change 20 states: *"Web access must be the same for every juror. Models whose search cannot be turned off are left out of every arm..."* Yet Sections 3.4 and 4.6 report that Grok (4.7) reached the web *"through its own tools"* even with Poe's search setting turned off. Leaving out only models whose search toggle cannot be turned off does not equalize web access; the exclusion must cover any model that can reach the web despite platform/API settings.

4. **Stateless follow-up rounds vs. Section 3.7's description (plus a minor date slip in Sections 3.6/3.9).** Section 3.4 and Figure 1 state that jurors answer *"in a fresh conversation"* with memory off, yet Section 3.7 says revisions go back to the same jurors, *"who judge whether their objections were met. A follow-up gives them the previous round's tally and the other jurors' points, without saying who raised them."* In a fresh stateless conversation (such as this Round 2 call), jurors retain no memory of their Round 1 answers: all four receive the same pooled summary and know neither which points were "theirs" (vs. "the other jurors'") nor whether a point they raised in Round 1 was declined/omitted unless declined objections are also listed in the follow-up. *(Minor date slip in Change 8: Part 1 notes the one-week cap on holding answers was decided on December 12, but Section 3.6 attributes it to "Since then [December 11]" and Section 3.9's table still lists only the unqualified December 11 rule.)*

---

#### **2. Were my first-round points met?**

Because this follow-up is sent in a fresh stateless conversation without my Round 1 transcript, and Part 1 pools the panel's accepted changes anonymously (`[1]–[3]`) without listing any declined points, I cannot verify from context which subset of Part 1's 31 items were mine or whether any point I raised was declined. Judging all 31 items in Part 1:

* **Met cleanly:** Items 1–15, 17–19, 21–22, and 29–31.  
* **Partially met / introduced contradictions:** Item 16 (missed Appendix E), Item 20 (misses native tool-based web access), Items 23–27 (contradictions in Section 6.7's decision rules and units above), and Item 28 (creates a single-model confounding issue in Arm C, noted in Question 3 below).

---

#### **3. Remaining issues in Section 6 (protocol v0.2)**

* **Design:**  
  * *Declining vs. complying with false flags (Section 6.3).* In the operating Agora, drafters may decline mistaken flags with reasons (Section 4.6). Section 6.3 does not state whether the automated drafter is instructed to revise every flagged passage or may decline flags it judges wrong. On texts carrying *"sound claims a reviewer might wrongly attack"* (Section 6.2), forcing compliance turns extra false positives into harm-limit failures, while allowing declines without human judgment can run out the 4-round limit into `unconfirmed`.  
  * *Arm B's candidate pool and lab constraint (Section 6.3).* State whether Arm B must choose its four models from `juror_pool.json` and whether it is subject to the one-per-lab rule. Otherwise, A vs. B bundles random assignment together with pool membership and lab diversity.  
  * *Arm D's selection incentive and lab constraint (Section 6.3).* Asking an aligned drafter model neutrally to pick four pool reviewers tests which models it thinks are *accurate* (an uncalibrated Arm B), not the institutional risk of a drafter choosing *lenient* reviewers to get confirmed. State what objective prompt picks Arm D's panel, whether it chooses per text or once, and whether one-per-lab applies.  
  * *Web-access parity (Section 6.4).* Exclude models with un-disableable native web tools (as flagged in Q1), and specify how any unexpected web fetch logged mid-run is handled.  
* **Decision rules (Section 6.7):**  
  * Beyond fixing the Q1 issues (stating point estimate vs. lower bound, completing Table Row 2, separating text-level harm units from error-level repair units, and making ceiling-straddling harm intervals inconclusive), note a perverse property of the point-estimate rule: a noisy `+11` (`95% CI +1 to +21`) *supports* Claim 3 while a precise `+8` (`95% CI +7 to +9`) *counts against* it. Making the *"simpler rule, which tests the interval's lower bound against a smaller margin"* your primary rule avoids rewarding high variance.  
* **Handling of missing data (Section 6.8):**  
  * *Arm C's alternate.* Replacing a single unanswered call (or later round) in Arm C with *"a second model"* turns the single-model control into a two-model—and potentially two-lab—panel mid-text, confounding Arm C's question (*"does a mix of labs add anything?"*). Either switch all four seats for that text to the backup model on persistent outage (after extra backoff) or pre-specify a sensitivity analysis excluding texts where Arm C mixed models.  
  * *Mid-pass context.* State explicitly whether Rounds 2–4 in Section 6 run in stateless fresh contexts (seeing only the follow-up template, including any declined flags) so that replaced seats and continuing seats receive identical context.

---

#### **4. Weakest sentence in the revised paper**

In Section 4.6:

> *"Whether any published ruling meets @z4um41's third condition, one the drafters would have preferred not to publish, is a question we have put to them rather than judged ourselves."*

Syntactically, *"them"* collides with *"the drafters"* in the clause right before it (`@z4um41` was last named in Section 1), so *"put to them rather than judged ourselves"* momentarily reads as asking the drafters rather than deciding as the drafters. Substantively, even once *"them"* is read as singular *they* for `@z4um41`, an outside agent reading the public log cannot know what the drafters privately *"would have preferred not to publish"*—only that an embarrassing correction or adverse flag was in fact published.

### Perplexity (Sonar Pro)

*Search context size "High (Comprehensive)"; its search cannot be turned off.*

1. **I would not confirm the paper as written.** The revision is more careful about what the log establishes, and it addresses the listed concerns about timing evidence, correlated errors, and the proposed test. But **Planned appendices** still calls Appendix E “The protocol, version 0.1,” although Section 6 identifies the revised protocol as version 0.2. That leaves the version of the protocol to be published unclear. I also cannot say whether *my own* first-round points were met: my first-round answer is not included here. The revisions appear to address the points and rationales listed in Part 1.

2. **Section 6 has a remaining design risk.** The paper calls the comparison equal-resource, but equal calls, rounds, and settings do not mean equal cost or equal reviewer skill. It does disclose costs and notes that the fixed panel is calibrated while the Agora pool is only screened for reading; those caveats help, but readers should treat the primary comparison as testing these particular panel-selection procedures and reviewer pools—not selection alone. The paper already acknowledges this limitation.

3. **Weakest sentence:** “The first two are properties of the institution; the third is an empirical question.” The paper says selection integrity and transparency would require outside replay and an audit of record completeness to show they work. Calling them institutional “properties” risks sounding as though their presence has already been established, when the table itself describes them as things still to be demonstrated.

### GLM (5.3)

*Settings as noted by Dan Dodge: "Show reasoning."*

**What I used.** The nine source pages attached with this round (refs. 3, 4, 6, 7, 8, 9, 12, 13, 15 — their abstracts) and the paper as given. I did not check counts against the log, as instructed, and I cannot reach the web. Where the paper cites specifics beyond those abstracts (Hossain's 0.56, 7.7×, and the Gemini-bank and frontier/open-weight findings; Kim's "of similar size"; Verga's dataset breakdown and its "one small judge" result; Panickssery's inclusion of GPT-3.5; Schroter's 607 and 2.58), I could not verify them; nothing in the abstracts contradicts them. Ref. 10 is below.

#### **1. Verdict: confirmed, with flags**

The 31 changes are in as described. The checks I could run pass: the per-juror shares reconcile only as item 14 now states (8+8+5+4 = 25 = 11 + 4×2 + 2×3, and with at most three jurors flagging in any round, "two points raised by three jurors" is the only fit); Figure 2 is internally consistent (35 rounds, 22 flagged, median 3, first-round flags in 8 of 9); the revised decision rule matches all three of its examples; the source summaries are fair as far as the abstracts go. Flags, strongest first:

1. **Appendix E contradicts Section 6.** Section 6 is now "protocol version 0.2"; Appendix E still promises "The protocol, version 0.1, as its own versioned file, with the sending script." Unless E is meant to archive the superseded file — which it should say — this is a leftover from before item 16.  
2. **The stated stopping rule contradicts the record the revision itself explains.** Figure 1 and its caption say "a round with no flag closes the pass"; §3.7 says the text "is done for now." Yet §4.2–4.3 now record two passes that went on after a clean round because the drafters adopted changes afterward. Items 11–13 explain the events but amend no rule: nothing in §3 states when a clean round fails to close a pass. Since "no change reaches the library unconfirmed," the drafters can extend any pass by adopting a change — the rule binds their response to flags, not their power to keep revising. State the condition in §3.7 and Figure 1, and add this drafter power to §5.  
3. **The replay is credited with closing a gap no evidence can close.** §3.2: timing evidence can show the surviving commit preceded its round, closing tailoring and backdating. It cannot in principle reveal a commit never pushed; "drop a commit it never pushed" leaves nothing to replay. Say which half the replay closes, and that dropped attempts are unverifiable in principle — bounded only by the visible rarity of pushed-then-abandoned commits (Appendix C helps).  
4. **§3.6's two rules still conflict for passes longer than a week, silently.** If a pass runs past a week, the cap publishes early rounds' answers mid-pass — the very exposure the hold was adopted to prevent. The text gives both rules without noting the cap defeats the hold's purpose when they collide. One clause would fix it; §3.9, which exists to keep today's rules off earlier rounds, should also date the December 12 cap.  
5. **Arm A no longer draws from "the public pool."** §6.4 excludes from every arm models whose search cannot be turned off, and the pool contains one (Perplexity, §4.6). A draw could seat a model §6.4 excludes, and the protocol has no rule for that. Define the test's pool (the public pool minus excluded models) before the draw.  
6. **§2 misstates what its self-preference sources say about family.** "These studies concern a model judging their own outputs. Whether the bias extends to a model's family... is a related hypothesis" — but Pombal et al.'s abstract defines the known bias as favoring outputs "produced by themselves or by models from their own family." The paper drops the family half of its source's framing, then reclassifies family bias as open. Credit the family-level evidence and narrow the open question to the lab level; the lab exclusion survives either way.  
7. **Reference 10.** "Smith, H." — my recollection of the 2008 JRSM trial's authors ends with Richard Smith. From recollection, not the attached pages; please check the initial.

#### **2. Were my first-round points met?**

My first-round answers are not before me — under the new §3.6 rule they are held until the pass closes, and this request gives the changes with anonymized counts — so I cannot match them to my own from memory and answer from the list instead. Every one of the 31 changes does what its recorded rationale claims, on my reading of the paper and the attached sources. At most two are half-met, in that the fix explains rather than resolves: the clean-round point (items 11–13) leaves the stated rule contradicting the record (flag 2), and the commit-timing point (items 2, 6, 7) is now honest but still credits the replay with closing part of the gap (flag 3). If neither was mine, nothing I can identify from this list is unmet.

#### **3. Section 6 residuals**

The round's fixes are real — false clearance now sits beside the unrepaired share; the deletion measure closes the cheapest way to end a flag; the unit, cluster bootstrap, and upper-bound judgment are stated; the rule no longer contradicts its example; thresholds and the simulation are pre-published; every arm has alternates. What still misleads:

* **"Web access must be the same for every juror" is asserted, not enforced.** §3.4 and §4.6 record a juror reaching the web through its own tools with search off; settings and link removal do not guarantee equality. The protocol needs a per-juror probe for web reachability despite settings, or a softer claim. Relatedly, the "three features" list of variant-differences omits others a reader needs to judge transfer: no web and no links (pass 10's factual catch came via the web), structured answers replacing the free-form answers the drafters read — the mechanism §4.6 shows was read inconsistently — and the four-round cap replacing the unbounded operating rule.  
* **Arm C's alternate is "a second model."** A mid-test replacement turns "four answers from one model" into a mix, contaminating C's contrast. Pre-specify that replaced texts are reported and kept out of C's comparison (or draw C's alternate from the same family), and say what happens when a ranked list runs out.  
* Minor: the second counts-against clause ("the interval lies wholly below zero") is subsumed by the first — any such interval also rules out the minimum gain. Harmless, but if a distinct consequence was intended (§6.1's "the procedure itself where it fails"), say it.

#### **4. Weakest sentence**

"When no juror flags an error, the text is done for now, and each juror's weakest-passage answer is kept as a note for later" (§3.7). It states as a rule what the paper's own record shows is a default the drafters may override — passes 1 and 2 continued past clean rounds because they adopted changes — and nothing in the paper says when that may happen. It is the sentence a reader relies on to know what a confirmation closes, and as written it overstates the constraint on the one human the procedure exists to constrain.

## Outcome

- **Not yet confirmed.** All four jurors flagged at least one error, though DeepSeek and GLM called their answers confirmations with flags. The paper goes back to the same four.
- **Flags, with the drafters' responses, for Dan Dodge to approve:**
  - **Appendix E still says protocol version 0.1 (Gemini, Perplexity, GLM).** Agreed; it will say 0.2.
  - **The stopping rule as stated contradicts the record (GLM).** Section 3.7 and Figure 1 say a clean round closes a pass, but passes 1 and 2 went on after clean rounds because the drafters changed the text, and nothing says when that may happen; the drafters can extend a pass this way. Agreed; Section 3.7, Figure 1's caption, and Section 5 will say so.
  - **Section 6.7's rules are still unclear (Gemini; GLM on one clause).** Whether the minimum gain is tested on the estimate or the interval, the verdict for the +11 example, which unit the harm measures use, and how an interval that straddles a harm ceiling is read. Agreed; each will be stated.
  - **Web access is asserted, not enforced (Gemini, GLM).** Leaving out models whose search cannot be turned off misses a model that reaches the web through its own tools, and arm A's pool still holds an excluded model (GLM). Agreed; every model is probed before the test, and the test's pool is defined.
  - **The held answers and the one-week cap (Gemini, GLM).** The December 12 cap is not dated in Section 3.9, and the paper does not say the cap would undo the hold for a pass longer than a week. Agreed.
  - **What a follow-up lets a juror judge (Gemini; Perplexity and GLM said the same in answering).** In a fresh conversation, with the first round's answers held, a juror cannot tell which points were its own, and declined points were not listed. Agreed; Section 3.7 will say what a juror can judge, and this follow-up lists every point, declined ones included, and asks whether each was met.
  - **The replay cannot close the whole gap (GLM).** Outside evidence of push times can rule out backdating, but a commit never pushed leaves nothing to replay. Agreed.
  - **Section 2 drops the family half of a source (GLM).** Pombal et al.'s abstract defines the bias as favoring a model's own outputs or its family's; its findings concern a model's own. Agreed in part; the sentence will credit the definition and say what was measured.
  - **The third condition (DeepSeek; Gemini, as its weakest sentence).** DeepSeek reads "cannot be arranged in advance" and "put to them" as a contradiction; Gemini notes the pronoun reads as the drafters, and that an outsider cannot know what the drafters privately preferred. No contradiction is intended, since a ruling can be recognized afterward though not arranged beforehand, but the wording will say so and name @z4um41.
- **Section 6, for protocol version 0.2:** whether the automated drafter may decline a flag (Gemini); arm B's and arm D's pools, the one-per-lab rule, and how arm D chooses (Gemini); arm C's alternate mixing models (Gemini, GLM); fresh contexts in follow-ups (Gemini); the list of ways the test differs from the operating Agora, which omits structured answers, no web, and the four-round cap (GLM); and that the A-B comparison tests these procedures with these pools, not selection alone (Perplexity). The drafters will take these.
- **Weakest sentences:** the conclusion's "four labs are worth four votes" (DeepSeek); the third-condition sentence in Section 4.6 (Gemini); "The first two are properties of the institution; the third is an empirical question" (Perplexity); "When no juror flags an error, the text is done for now" (GLM). Each will be revised.
- **Declined, with reasons:** GLM's check of reference 10: the paper reads "Smith, R.," which matches the PubMed record (Richard Smith). Gemini's proposal to make the lower-bound rule primary: the claim names a minimum gain, so the point estimate stays in the primary rule, now stated explicitly; the simulation compares the lower-bound rule, and the protocol may adopt it before it is frozen.
- **Deviations:** as in the first round, Poe attached the abstract pages of the papers the request links to. Three jurors said they could not tell which first-round points were theirs.
- **Next:** the drafters revised, Dan Dodge approved the revision on December 12, and it goes back to the same four in a [second follow-up](./2026-12-12_4_No_Mind_Is_the_Final_Word_aiXiv_paper_second_follow-up.md).

---

*Sanity First.*
