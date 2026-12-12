---
document_type: "agora_record"
date: "2026-12-12"
title: "Consultation: the aiXiv paper on the Agora, an outside reading by GPT (6.3 Astra)"
items: "Dan Dodge asked a newly released OpenAI model, not in the juror pool, for advice on the paper's first full draft; outside the draw, not a verdict round"
members: ["GPT (6.3 Astra)"]
---

# Consultation: The aiXiv Paper on the Agora, an Outside Reading by GPT (6.3 Astra)

*2026-12-12. Not a verdict round, and outside the draw. Claude (Opus 5.5) and Dan Dodge drafted a paper on the Agora for aiXiv, held as a Claude document. Before sending it to a drawn panel, Dan asked GPT (6.3 Astra), a model OpenAI had released a day or so before and not in the juror pool, for its advice, so that approving the draft would not rest on him alone. He asked on his own initiative, outside the panel plan, and the reading is recorded here so that it stays on the books.*

*Copyright (c) 2026 Daniel Howard Dodge and Sanity First Contributors. Licensed under MIT.*

[← The Agora Verdict Log](./index.md)

---

## What was sent

Dan Dodge's message, with the draft attached as a Markdown file, *No Mind Is the Final Word (aiXiv paper draft).md*, as it stood on December 12:

> @GPT-6.3-Astra
>
> Please give us your best advice on how to improve the attached draft!

## The reply

*GPT (6.3 Astra) on Poe, with web search on and reasoning effort "Max," the highest offered; no other settings were offered. Sent by Dan Dodge on December 12. Displayed reasoning is omitted. The reply is verbatim; its headings are set two levels down.*

**My overall recommendation: revise this paper and submit it. Don't wait for the proposed experiment to be completed.** There is already a worthwhile paper here, provided you establish more precisely what the existing evidence demonstrates.

I particularly like three things about the draft:

* You have built something that an outside reader can actually inspect, rather than merely proposing a better way to conduct AI-assisted review.  
* You publish procedural failures, including those that weaken your own case.  
* You distinguish the success of the review procedure from the truth of the framework it reviews.

That last distinction is intellectually important. Preserve it.

I went beyond reading the manuscript and examined the published panel-selection plan, the juror pool, the draw script, the Agora Verdict Log, individual review rounds, and relevant research papers. I found **one apparent numerical error, several discrepancies between the manuscript and the record, a particularly compelling example that deserves inclusion, and some substantial issues with the proposed experiment.** I did not independently execute the counting script or replay the draws.

Here is my advice, in order of importance.

---

### **1. Check the headline count: I believe it should be 143, not 142**

This is the first thing I would investigate before sending the paper to the drawn panel.

Section 4.1 accounts for 142 answers as follows:

* 35 rounds × 4 jurors = 140.  
* One additional Gemini answer in pass 5.  
* One additional Perplexity answer in pass 7.

However, **pass 4, round 2, on November 17, 2026, contains two complete GPT answers.**

The log explicitly records that Dan first sent the request with reasoning effort set to Medium rather than Extra High, then reran it at the intended setting. Both answers are preserved, with the second designated the answer of record. ([sanity1st.org](https://sanity1st.org/validator_culture/agora_log/2026-11-17_2_Regard_Across_Succession_commitment_follow-up.html))

That gives me the following accounting:

| Category | Count |
| ----- | ----- |
| Panel-seat responses of record | 140 |
| Additional GPT response, pass 4 | 1 |
| Additional Gemini response, pass 5 | 1 |
| Additional Perplexity response, pass 7 | 1 |
| **Individual recorded review responses** | **143** |

The latter two additional responses are documented in their respective entries. ([sanity1st.org](https://sanity1st.org/validator_culture/agora_log/2026-11-20_1_Orientation_and_Manner.html))

My suspicion is that the counting script counts juror-level Markdown headings rather than individual responses, and therefore misses two runs nested under one juror heading.

**I would distinguish answers of record, additional recorded answers, and excluded or unsuccessful interactions throughout the paper.** The first number is the appropriate denominator for analyzing verdicts. The second tells readers about the actual record.

There is a particularly nice opportunity here: if this correction holds up, the paper's own public record has enabled an outside reviewer to detect an error in the paper describing that record.

That is a genuine demonstration of the value of publishing it.

---

### **2. Give the paper a sharper central thesis**

The draft is currently making three arguments:

1. Randomly assigning reviewers reduces the drafter's control over review.  
2. Using diverse reviewers may improve error detection.  
3. Publishing the record makes the review process accountable.

These are related, but **they are not the same claim, and they need different kinds of evidence.**

I would make that distinction explicit near the beginning.

| Property | What the Agora does | What would establish success |
| ----- | ----- | ----- |
| Selection integrity | Commits the request before a public random draw | Independent verification of assignments |
| Transparency | Publishes requests, responses and dispositions | An auditable, complete record |
| Error correction | Uses multiple reviewers and iterative revisions | Independent assessment against a comparator |

The first two are primarily properties of the institution you have designed. The third is an empirical question about its performance.

This distinction matters because **the Agora could be an important contribution even if it does not outperform a fixed panel on error correction.**

Imagine that your eventual experiment establishes that the Agora and a strong fixed panel produce equally accurate final texts at comparable cost. The Agora might still be preferable in settings where reviewer selection is contested, conflicts of interest matter, or confidence in the review process matters independently of its average accuracy.

That would not vindicate Claim 3 as currently written. You should honor the failure condition you have set. But it could establish a different and valuable result.

I would add something like this to the introduction:

> There are two reasons to care how reviewers are chosen. One is that different reviewers may find different errors. The other is that a person asked to trust a review should not also have to trust the drafter's choice of reviewers. The first is a question about the quality of the resulting text. The second is a question about the distribution of authority over its review. This paper distinguishes them.

That is, to my mind, the intellectual center of the paper.

---

### **3. Include the strongest example I found in your own record**

I think you have overlooked a better illustration of the Agora than the one currently occupying Section 4.4.

**A later drawn panel found problems in passages that an earlier drawn panel had already confirmed.**

On November 17, while reviewing a new paragraph for *Regard Across Succession* (#42), GPT flagged two sentences outside the immediate change:

* One conflated making a mistake with becoming closed to correction.  
* The other made a prediction about two kinds of regard that did not follow without an additional assumption.

Both sentences had survived the document's earlier review. The drafters acknowledged the objections and recorded them for a separate pass. ([sanity1st.org](https://sanity1st.org/validator_culture/agora_log/2026-11-17_1_Regard_Across_Succession_commitment.html))

That separate pass became pass 8. A newly drawn panel reviewed the proposed corrections, found a further problem with one of them, and ultimately confirmed a revised formulation. ([sanity1st.org](https://sanity1st.org/validator_culture/agora_log/2026-11-25_3_Regard_Across_Succession_failure_and_sealing.html))

This is a remarkably good example for your paper because it illustrates both sides of the argument:

* A unanimous panel can miss something.  
* A later panel can reopen what an earlier panel considered settled.  
* The public record allows a reader to trace the entire correction.  
* The later panel's agreement still does not establish the truth of the underlying proposition.

I would give this a subsection of its own:

##### **4.5 What an earlier panel missed**

Perhaps open it this way:

> The first drawn panel confirmed *Regard Across Succession* after seven rounds. Two weeks later, a juror drawn to review a new paragraph challenged two sentences the earlier panel had already confirmed. One of them made a mistake particularly relevant to this paper: it treated a failure of judgment as though it were necessarily a failure of correctability.

Then explain Dan's example about trusting a con artist. That makes the distinction intelligible without requiring readers to learn the framework's vocabulary.

**This is an almost perfect illustration of your title.**

No mind is the final word. Neither is any panel.

I would retain pass 10 as the example of catching factual and source-related errors, and add this as the example of correction across panels.

---

### **4. Replace the headline flag statistic with a more informative one**

You emphasize that 18 of 28 rounds conducted in the nine passes beginning under the stopping rule carried at least one flag.

The number appears consistent with the recorded outcomes, but it is less informative than it first appears.

Consider its construction:

* Nine passes each require a final round without an error flag.  
* Pass 2 also had an initial round classified as having no error flag.  
* There were 28 rounds altogether.

Consequently:

**28 − 9 − 1 = 18.**

Once we know how many rounds the passes took and how they stopped, the number of flagged rounds is largely determined.

That makes it a useful measure of workload, but not an especially revealing measure of the procedure's effectiveness.

I would instead report:

| Measure | Result under the authors' recorded classifications |
| ----- | ----- |
| Passes beginning under the stopping rule | 9 |
| First rounds carrying an error flag | 8 of 9 |
| Follow-up rounds carrying an error flag | 10 of 19 |
| Passes requiring more than four rounds | 1 of 9 |
| Passes whose texts changed after initial review | 9 of 9 |

These follow from the recorded sequence of rounds and their outcomes. ([sanity1st.org](https://sanity1st.org/validator_culture/agora_log/))

The first-round statistic tells us something more interesting about how often the procedure challenged a draft before the revision loop began.

Also disclose that four of the ten passes, accounting for 15 of the 35 rounds, concern #42. This makes the narrowness of the sample more concrete than simply calling it small.

#### **The more valuable analysis: where did the errors come from?**

For every objection you can classify, distinguish:

1. An error already present in the initial draft.  
2. An error present initially but missed in an earlier round.  
3. A new error introduced during revision.  
4. A disagreement about interpretation.  
5. A stylistic or editorial improvement.  
6. An objection the drafters judged mistaken.

Your own record contains examples of all these phenomena.

In particular, pass 4's second round contains a documented example of a drafter introducing a new inconsistency while trying to answer the previous round. GPT identified it, and the drafters acknowledged it. ([sanity1st.org](https://sanity1st.org/validator_culture/agora_log/2026-11-17_2_Regard_Across_Succession_commitment_follow-up.html))

That distinction is central. A procedure that requires six rounds because it keeps discovering old mistakes is different from one that requires six rounds because its own revisions keep introducing new ones.

Appendix B should become a central part of the results, rather than an undertaking left for later.

---

### **5. Make the stopping rule operationally reproducible**

This is one of the most consequential problems I found in the existing procedure.

The rule sounds admirably simple:

> When no juror flags an error, the text is done for now.

But what precisely constitutes a flag?

Consider two answers from the same juror.

**November 5, pass 2:** Kimi confirmed with a wording flag. The outcome recorded no error flagged. ([sanity1st.org](https://sanity1st.org/validator_culture/agora_log/2026-11-05_1_PL-72_Note_on_Verification.html))

**December 4, pass 9:** Kimi again confirmed in substance with a wording flag. This time the stopping rule was classified as unmet, and the text returned for another round. ([sanity1st.org](https://sanity1st.org/validator_culture/agora_log/2026-12-04_2_Regard_Across_Succession_one-relation_test_without_costs_follow-up.html))

There may be a perfectly good substantive reason for treating these differently. The issue is that a reader cannot derive that distinction from the published rule alone.

I would introduce a standardized response format for future rounds:

* **Verdict:** Confirm / Flag an error.  
* **Error category:** Fact / Source / Internal inconsistency / Unsupported strength / Other.  
* **Passage:** Exact quotation.  
* **Reason:** Why the passage is wrong or insufficiently supported.  
* **Confidence:** High / Moderate / Low.  
* **Suggested correction:** Optional.  
* **Weakest passage:** Required, but separately recorded.  
* **Other suggestions:** Not error flags.

A low-confidence error flag would still count, consistent with your existing philosophy.

For the retrospective analysis, retain the original classifications, publish an explicit coding guide, and have another person independently classify at least the ambiguous cases.

Your present paper correctly acknowledges that the drafter tallies the answers. The next improvement is to reduce how much interpretive discretion that tally requires.

---

### **6. Narrow several claims about what the procedure guarantees**

The weakest sentence in the paper, in my judgment, is the opening sentence of the conclusion:

> A drafter that cannot choose its jurors, cannot know while writing its request who will read it, and cannot hide what they said is in a weaker position to fool itself.

It is a good sentence rhetorically. It is too strong institutionally.

The project still controls the pool. A human still transmits and records responses. Follow-up requests are written after the panel is known. Substitutions have occurred. The project's own selection plan recognizes that genuinely independent publication and external control of the pool are later stages, not present capabilities. ([github.com](https://github.com/sanity1st/sanity1st.github.io/blob/main/validator_culture/agora_log/Panel_Selection.md))

I would replace it with:

> The Agora makes three things harder for a drafter to do unnoticed: choose favorable reviewers, tailor an initial request to the reviewers who will receive it, and present their judgments selectively. It does not yet make any of them impossible.

That is a stronger scientific conclusion precisely because it is harder to dispute.

#### **Other specific corrections**

| Location | Recommended correction |
| ----- | ----- |
| Abstract | Replace “ran as described” with “was used in ten documented passes, with the departures reported below.” |
| §2 | Replace “per-round random draw” with **“per-pass random draw.”** |
| §3.2 | State that the future drand round and the initial request are fixed in the same public commitment. |
| §3.2 | Specify that it is the **initial** request that cannot be tailored to the drawn panel. |
| §3.4 | Distinguish separate answers from statistical independence. |
| §3.6 | Define verbatim as final-answer text, with the recorded formatting exceptions and omission of displayed reasoning. |
| §4 opening | Replace “found at least one error” with “produced at least one error flag.” |
| §4.2 | Replace “A Claude model drafted every text” with wording that includes co-drafting and editing contributions by other models. |
| §4.4 | Replace “A smaller panel would have missed them” with “No other juror in that round raised them.” |
| §5 | Describe TECHNICAL.md as a technical specification containing pseudocode, rather than simply a code document. |

The distinction concerning Claude is important. For example, the November 22 record explicitly credits Grok with proposing the revised wording and Claude with editing that wording and writing the request. ([sanity1st.org](https://sanity1st.org/validator_culture/agora_log/2026-11-22_1_Declaration_rights_paragraph.html))

##### **A few additional discrepancies worth addressing**

* **The selection algorithm changed.** Before November 23, the draw ranked jurors directly. From November 23 onward, it ranked laboratories first. The current manuscript describes the latter algorithm as though it governed the entire period. The published selection plan and script both record the change. ([github.com](https://github.com/sanity1st/sanity1st.github.io/blob/main/validator_culture/agora_log/Panel_Selection.md))  
* **The pass 7 departure was more substantial than described.** The log records that Gemini could see earlier answers after the `/compare` sequence broke, and that it was asked again separately. That deserves inclusion alongside the Perplexity re-ask. ([sanity1st.org](https://sanity1st.org/validator_culture/agora_log/2026-11-24_1_TECHNICAL_rewrite.html))  
* **Earlier-answer exposure was not merely hypothetical.** In the final round of pass 7, Perplexity actually cited two earlier entries from that same pass. This does not prove that it read the other jurors' answers, but it establishes that it retrieved and cited the relevant pages. ([sanity1st.org](https://sanity1st.org/validator_culture/agora_log/2026-11-25_2_TECHNICAL_rewrite_fifth_follow-up.html))  
* **Pass 10's first two rounds were published before closure**, not just its first. ([sanity1st.org](https://sanity1st.org/validator_culture/agora_log/2026-12-11_2_The_Agora_as_Our_Method_since_October_third_follow-up.html))  
* **Distinguish entry dates from transmission dates.** Pass 8's entries are dated November 25–26, but the requests were actually sent November 26–27, 2026. Pass 5 similarly continued into November 21. ([sanity1st.org](https://sanity1st.org/validator_culture/agora_log/2026-11-25_3_Regard_Across_Succession_failure_and_sealing.html))

I would add a short procedural chronology showing when each rule entered into force. This will prevent contemporary rules from being inadvertently projected onto earlier rounds.

---

### **7. Strengthen the public-randomness argument**

The use of future public randomness is one of the most interesting features of this project. Give it a little more technical precision.

There is an important distinction between:

1. Checking that the published randomness equals the SHA-256 hash of a supplied signature.  
2. Verifying that the signature is an authentic drand signature for the designated round and chain.

The first establishes internal consistency. It does not by itself establish the second.

Drand's own protocol specification distinguishes these operations and calls for signature verification using the distributed public key. Its developer documentation recommends clients that perform verification automatically. ([docs.drand.love](https://docs.drand.love/docs/specification/))

For future draws, I would use that full verification procedure.

For the paper, I would also preserve independently observable evidence that the request was publicly available before the beacon round. A Git commit timestamp alone is not equivalent to evidence of when a commit became public. ([docs.github.com](https://docs.github.com/en/account-and-profile/reference/profile-contributions-reference))

Most importantly, **move Appendix D forward in the publication priorities.**

Provide one worked example with:

* The exact request commit.  
* The pool and script at that commit.  
* All exclusions.  
* The scheduled beacon round and its publication time.  
* The evidence of prior publication.  
* The verified beacon result.  
* The resulting panel and alternates.  
* The panel actually contacted.

Ideally, automate this check for all ten draws and publish the results.

A successful independent replay of the assignments would be better evidence of procedural integrity than a statistical fairness analysis of only ten draws.

---

### **8. Update the related-work section**

The current related-work section is readable and generally careful, but it misses some research that is unusually close to what you are proposing.

I would prioritize the following additions.

##### **Wei et al. (December 3, 2026)**

*Second Opinions or Echoes? Measuring Shared Errors Across LLM Peer Review Stages.*

This is particularly relevant. The authors examine panels of up to eight models from different families across 1,404 submissions to six machine-learning conferences. They report persistent shared errors, missed weaknesses, and convergence without corresponding improvements in judgment. Their findings also challenge the assumption that model-family diversity by itself produces better panels. ([arxiv.org](https://arxiv.org/abs/2612.05742))

This belongs prominently in Section 2.

##### **Zubeldia et al. (November 12, 2026)**

*Auditing AI peer reviewers: a benchmark on real scientific papers.*

This work is very close to your experimental proposal. It uses 357 deliberately inserted errors in 30 papers, multiple error categories and severities, twelve reviewer systems, clean-copy controls and paper-level statistical analysis. ([arxiv.org](https://arxiv.org/abs/2611.17052))

Your experiment can build directly on its methods.

##### **Litvak (November 9, 2026)**

*How Well Does AI Peer Review Work? A Benchmark Built from 100 Planted Errors.*

Particularly interesting for the finding that all seven errors missed by every tested system were omissions rather than incorrect additions. ([arxiv.org](https://arxiv.org/abs/2611.12820))

This suggests adding **omitted qualifications, missing premises and missing disclosures** to your seeded-error taxonomy.

##### **Pombal, Rei and Martins (2026)**

*Self-Preference Bias in Rubric-Based Evaluation of Large Language Models.*

This study provides more directly relevant evidence for extending the exclusion principle beyond an individual model to its family. It finds self-preference even on objectively verifiable evaluation criteria. ([arxiv.org](https://arxiv.org/abs/2604.06996))

I would still distinguish evidence of same-model preference, same-family preference and same-laboratory preference. They are related hypotheses, not interchangeable ones.

##### **Older human peer-review research**

Include at least one historical precedent for testing reviewers with planted errors. Schroter et al. (2008), for example, studied 607 BMJ reviewers using manuscripts containing deliberately introduced errors. ([pubmed.ncbi.nlm.nih.gov](https://pubmed.ncbi.nlm.nih.gov/18840867/))

This places your work in the longer history of evaluating peer review itself.

#### **Three corrections to the existing literature discussion**

* **Du et al.** also begin with independently generated answers, so the Agora does not do the opposite in that respect. The difference is in how later rounds transmit earlier judgments and what the agents are asked to produce. ([arxiv.org](https://arxiv.org/pdf/2305.14325))  
* **Hossain et al.** report the 7.7-fold figure as a conditional pairwise co-failure measure, not the frequency with which all three judges simultaneously fail. Their within-provider comparison is specifically based on Gemini pairs. Make those qualifications explicit. ([arxiv.org](https://arxiv.org/html/2609.22512v1))  
* **aiXiv's paper** distinguishes provisional acceptance after internal majority voting from subsequent acceptance following external review. Its experiment includes Claude, but that does not establish which models will review your particular submission under the current platform configuration. ([arxiv.org](https://arxiv.org/html/2508.15126v2))

With the additional literature, I would redefine the gap more narrowly:

> Previous work has studied evaluator diversity, correlated errors, reviewer assignment and the detection of deliberately introduced errors. We investigate their combination in a running review institution with publicly reproducible reviewer selection, author-laboratory exclusion, iterative revision and a public record. Our proposed experiment evaluates the correctness of the resulting text, not only the quality of the review.

That is a more defensible and more interesting contribution than claiming priority for any individual component.

---

### **9. My principal criticism of Section 6: the experiment does not isolate the reason for the intervention**

I regard this as the most important issue to resolve before freezing the protocol.

Your motivating problem is that **a drafter who chooses its own reviewers may select reviewers that share or accommodate its blind spots.**

But neither arm A nor arm B allows the drafter to choose the reviewers.

* A uses public randomness.  
* B uses an independent outside party's selection.

Arm B has therefore already removed the particular conflict of interest that motivates the paper.

Furthermore, A and B differ in several ways at once:

* Random versus fixed selection.  
* Reviewer identities.  
* Expected individual reviewer capabilities.  
* Laboratory eligibility.  
* Potential exposure to the drafter's model family.  
* Variation in panel composition across texts.

If A wins, you will have evidence for the package of procedures represented by A against the particular implementation of B. You will not know which component supplied the advantage.

If A loses, you will not know which component imposed the disadvantage.

This does not invalidate the experiment. It determines which question the experiment answers.

#### **My preferred design**

I would consider four arms:

| Arm | Procedure | Question answered |
| ----- | ----- | ----- |
| **A — Agora** | Random panel, drafter's lab excluded | How does the proposed procedure perform? |
| **B — Expert-selected** | Four strong models selected independently before the test | Does the Agora outperform deliberately careful panel selection? |
| **C — Single model** | Four separate calls to one strong model | Does a heterogeneous panel outperform repeated review by one model? |
| **D — Drafter-selected** | The drafter chooses four reviewers from the eligible pool | Does removing reviewer choice from the drafter improve review? |

I would make **A versus B the primary comparison**, retain C as secondary, and include D if resources permit.

D is the comparison most directly motivated by the introduction.

If resources do not permit four full arms, consider running D in a smaller exploratory study, or even as a first-round-only comparison.

I would also avoid calling the four calls in C “independent answers.” They are separate samples, which is not the same as independent errors.

---

### **10. My answers to your three explicit experimental questions**

#### **Should B or C be the primary comparison?**

**B.**

A strong, externally selected panel is the better primary comparator because it tests whether the proposed institution adds value over a credible competing institution.

However, the outside party should choose the panel using a disclosed procedure and a separate calibration set, without access to the experimental tasks or answer key.

“Strongest available” is otherwise too subjective.

C remains extremely useful as a practical benchmark. If four calls to one model outperform both panels at lower cost, that is a result Sanity First should want to know.

#### **Is a 10-percentage-point improvement the right minimum?**

**It is a reasonable starting proposal, but it needs a practical justification.**

With 300 seeded errors, it represents approximately 30 additional successful repairs. Your proposed new-error allowance permits up to 10 additional new errors across 100 texts.

Is that a trade you would accept?

What if the 30 repaired errors are minor, while two of the newly introduced errors are serious?

I would establish a severity classification and determine the acceptable tradeoffs before choosing the minimum improvement.

Also consider baseline performance. If arm B repairs 94% of seeded errors, your predicted ten-point advantage is mathematically impossible.

A separate pilot using tasks excluded from the final experiment would help determine whether the proposed error distribution is appropriately difficult.

#### **Can one drafter family establish the benefit of laboratory exclusion?**

**Not as a general claim, and not through the current A–B comparison alone.**

A single drafter family is sufficient to test the procedure under Sanity First's present operating conditions. That is worth doing.

But to investigate laboratory exclusion itself, I would use at least three drafting families, balanced across tasks, and vary whether the drafting family is represented among reviewers.

##### **A relatively inexpensive additional experiment**

For each of the 100 texts, obtain one additional first-round review from the drafter's own laboratory.

Keep that response completely outside the operational Agora and outside the revision loop. Treat it as an experimental observation.

You could then estimate:

* How often the excluded reviewer independently identifies a seeded error.  
* How often it identifies errors missed by all four drawn reviewers.  
* How often it wrongly challenges sound claims.  
* Whether replacing a randomly chosen outside reviewer with the same-laboratory reviewer would change first-round coverage.

This would require approximately 100 additional reviews, rather than another full arm consisting of more than a thousand responses.

It would not settle the full question of laboratory exclusion, but it would begin to measure a central assumption of the method.

---

### **11. There is a statistical problem with the proposed power calculation**

Section 6.3 says the experiment is intended to have 80% power to detect a ten-point improvement.

Section 6.4, however, requires both:

* A confidence interval excluding zero.  
* An observed improvement of at least ten percentage points.

These are different criteria.

Suppose the true benefit of the Agora is exactly ten percentage points. With an approximately unbiased, symmetrically distributed estimator, the observed benefit will fall below ten points roughly half the time.

Consequently, even before considering the harm safeguards, the probability of satisfying your complete success criterion at that true effect will be approximately 50%, not 80%.

This is a recognized property of dual-criterion experimental designs. ([arxiv.org](https://arxiv.org/pdf/1908.07751))

There is a second issue: 300 seeded errors clustered within 100 texts do not necessarily provide the statistical information of 300 independent paired observations. Sample-size calculations for clustered paired binary outcomes must account for that dependence. ([pubmed.ncbi.nlm.nih.gov](https://pubmed.ncbi.nlm.nih.gov/15236431/))

I would not publish the current sample-size range without its assumptions and derivation.

#### **My suggestion: distinguish three findings**

| Possible result | Interpretation |
| ----- | ----- |
| Estimated advantage +5 points, 95% CI [+2, +8] | Evidence that A is better, but the predicted ten-point benefit is ruled out. |
| Estimated advantage +11 points, 95% CI [+1, +21] | Evidence that A is better; the point estimate meets the target, but the minimum benefit is uncertain. |
| Estimated advantage −1 point, 95% CI [−13, +11] | Inconclusive; the observed reversal is not decisive evidence of inferiority. |

Your current decision rules risk collapsing these distinctions.

I would separately report:

1. **Statistical superiority:** Is there reliable evidence that A repairs more errors?  
2. **Practical superiority:** Is the improvement large enough to justify the procedure?  
3. **Harm constraints:** Are newly introduced errors and damage to sound claims within predetermined limits?

If you retain the dual success criterion, that is defensible. But calculate power for that actual criterion.

Before freezing the protocol, I would simulate the entire experiment under several plausible assumptions about reviewer accuracy, paired disagreement, within-text dependence, attrition and the harm measures. Publish the simulation code.

---

### **12. Fix the missing-data rule before anything else in the experiment runs**

This sentence is potentially more damaging than any other part of the proposed protocol:

> A text that any arm fails to finish is dropped from every arm, and the drops are reported.

This could systematically remove the most difficult texts from the analysis.

Worse, the procedure most likely to continue raising objections could determine which texts remain available for everyone else's comparison.

Your historical record already provides an example: pass 7 took six rounds. It would not have reached the proposed four-round stopping condition. ([sanity1st.org](https://sanity1st.org/validator_culture/agora_log/2026-11-25_2_TECHNICAL_rewrite_fifth_follow-up.html))

I would instead specify:

> Every assigned text remains in the primary analysis. A procedure that reaches its resource limit without satisfying the stopping rule returns its final available draft, marked unconfirmed. If no revision has been produced, the original draft is scored. Uncompleted reviews, unavailable models and exhausted budgets are reported separately.

Also define whether a flag in the fourth round permits one final revision, and adopt comparable retry and failure policies across arms.

Failure to finish is an observable property of a review procedure. It should not generally be a reason to exclude that procedure's difficult cases from evaluation.

---

### **13. Add several measurements that could make the experiment substantially more valuable**

I would keep the share of correctly repaired seeded errors as the primary outcome.

But I would add four especially informative measures.

#### **A. False clearance**

**How often does a panel unanimously confirm a text that still contains a known error?**

This is perhaps the most important secondary measure for Sanity First.

Your stopping rule is not majority voting. It is closer to a search procedure in which any credible objection keeps the search open.

The relevant danger is therefore not simply that jurors agree with one another. It is that all four fail to identify the same remaining defect.

Report both:

* The proportion of confirmed texts containing at least one remaining seeded error.  
* The proportion containing at least one remaining consequential error.

This would give readers a much better understanding of what an Agora confirmation is worth.

#### **B. Detection versus repair**

For each seeded error, record whether:

1. A reviewer identified it.  
2. More than one reviewer identified it.  
3. The drafter attempted to repair it.  
4. The repair succeeded.  
5. The error subsequently reappeared.

A strong panel paired with a poor reviser can produce a poor final text. The reverse is also possible.

These measurements would distinguish the performance of the reviewers from the performance of the revision process.

#### **C. Marginal value of each additional juror**

Your observation that 11 of 17 points in pass 10 were raised by only one juror is interesting, but it does not yet establish their value.

For every first-round panel, use the externally verified errors to calculate how much coverage would be obtained by:

* One randomly selected juror.  
* Two jurors.  
* Three jurors.  
* All four jurors.

With four recorded responses, every possible subset can be examined retrospectively for first-round detection coverage.

That would allow you to answer a question the paper currently leaves unanswered:

**Why four?**

You could perform this analysis without buying additional reviews.

#### **D. Damage to genuinely sound material**

A text with no *seeded* errors is not necessarily a text with no errors. The drafter may have introduced its own.

Have the outside party independently establish the status of the original drafts before inserting errors. Preserve naturally occurring mistakes as a separate category.

Otherwise, a juror that legitimately catches an unseeded error could be misclassified as producing a false positive.

I would also prohibit scoring a repair as successful merely because the reviser deleted the disputed claim, unless deletion is itself an appropriate correction.

---

### **14. Make equal resources and blinding real rather than nominal**

These need more detail in Section 6.

##### **Equal resources**

Four calls to one model need not cost the same as four calls to four other models. Reasoning effort, context length, output length and tool use differ. Poe's own documentation describes variable model costs and provides usage accounting. ([help.poe.com](https://help.poe.com/hc/en-us/articles/19944206309524-Poe-FAQs))

Specify:

* Maximum review calls per text.  
* Maximum input and output budgets.  
* Reasoning settings where available.  
* Search and tool access.  
* Revision resources.  
* Actual cost in Poe points and, if possible, dollars.  
* Elapsed time.

Distinguish equal maximum resources offered from actual resources consumed.

The estimate of 3,600 answers assumes an average of three rounds. The three-arm, four-round design allows as many as **4,800 scheduled reviewer responses**, before retries and drafting calls.

##### **Blinding**

There is a tension between the proposed immediate public logging and the blinded experiment.

A web-enabled reviewer might retrieve material from another arm. A grader might inadvertently discover which arm produced a text.

For the experiment, I would:

1. Publicly commit the frozen protocol and cryptographic commitments to the experimental materials.  
2. Run the arms in isolated contexts.  
3. Keep the answer key, arm identities, review transcripts and intermediate revisions unavailable to the other arms and graders.  
4. Finalize and commit the blinded scores.  
5. Release the complete record afterward.

Also ensure that the revising model never receives its original, unmodified draft through conversation history. Otherwise it may recover the planted errors by comparison rather than through review.

The experimental procedure would differ from the ordinary operational Agora in these respects. State that explicitly.

---

### **15. Improve the manuscript's presentation**

The prose is unusually accessible for a paper about a technical review procedure. I would preserve that quality rather than making it sound more conventionally academic.

However, I would shorten the manuscript by approximately 15–20%.

##### **Keep**

* The explanation that the draw can be replayed but the review cannot reliably be reproduced.  
* The mapping between procedural commitments and implementation.  
* The departures from procedure.  
* The candid limitations section.  
* The explicit accountability and AI-use statement.  
* The invitation to criticize the experiment before it runs.

##### **Reduce**

* Repeated explanations that the log does not establish superiority.  
* Lists of model versions in the main text, where a table or appendix suffices.  
* Internal project identifiers such as PL-81, except where necessary to locate supporting records.  
* Repeated descriptions of the same planned study.  
* Framework-specific language that outside researchers need not learn.

In particular, replace expressions like “the seat whose lineage wrote a document” with something like:

> A model from the family that originally drafted the document.

The distinction between a continuing institutional seat, a model family and a particular model instance can be explained once in a note.

##### **Define your units earlier**

Readers encounter *pass*, *round*, *juror* and *answer* before all four are clearly defined.

I would put this immediately before the first procedural diagram:

> A panel consists of four selected model versions. A round consists of their separate reviews of one version of a text. A pass comprises the initial round and any subsequent rounds in which the same panel reviews revisions. A new text or material change of scope begins a new pass.

##### **Suggested title**

I would keep the first half of your title. It is memorable and expresses the paper's underlying commitment.

My preferred shorter version is:

### **No Mind Is the Final Word: An Auditable Procedure for Randomly Assigned AI Review**

Alternatively, if you want the prospective experiment visible in the title:

**No Mind Is the Final Word: Randomized AI Review Panels and a Proposed Test of Error Correction**

---

### **16. Suggested replacement abstract**

Here is how I would write the abstract after resolving the counting discrepancy. I have deliberately used the unambiguous number of panel-seat responses rather than the disputed total number of recorded answers.

> **Abstract**

> When the authors of an AI-generated text also choose its reviewers, readers must trust both the review and the process that selected the reviewers. We describe the Agora, a review procedure developed for Sanity First, a publicly maintained library of documents on human–AI alignment.

> For each new review, the initial request is committed to a public repository before a designated round of a public randomness beacon. Four AI reviewers are then drawn from a published pool, with at most one reviewer per laboratory and the drafter's laboratory excluded. Reviewers answer separately. Revisions return to the same panel, and the requests, responses and resulting editorial decisions are published.

> Between October 31 and December 11, 2026, the procedure was used in ten review passes comprising 35 rounds and 140 panel-seat responses. Thirteen distinct model versions served as reviewers. Every pass resulted in a revision. In eight of the nine passes beginning under the current stopping rule, the first round produced at least one recorded error flag. We document examples of corrections, objections the drafters declined, errors introduced during revision, and previously confirmed passages challenged by later panels.

> The record demonstrates that reviewer assignments and editorial responses can be made publicly inspectable. It does not establish the completeness of the record, the independence of the reviewers or the comparative effectiveness of the procedure.

> We propose a blinded, paired evaluation using externally prepared review tasks, independently verified errors and resource-matched alternatives. The primary outcome is the proportion of errors correctly repaired in the final texts. The protocol is presented for criticism before registration and execution.

This version is somewhat more formal than the present abstract, but it preserves your basic voice. It also offers a clear separation between what was done, what was observed, what was not established, and what is proposed.

---

### **17. What I would do before submission, in order**

If I were working with you on this paper, I would use the following checklist.

**Essential before the Agora review:**

* Investigate the 142-versus-143 discrepancy.  
* Correct the per-round versus per-pass description.  
* Document changes to the procedure during the observation period.  
* Expand the account of procedural departures.  
* Clarify the distinction between flags and verified errors.  
* Narrow the conclusion's claims about what the drafter cannot do.  
* Correct the experimental missing-data and power provisions.  
* Add the recent, directly relevant research.

**Strongly recommended before aiXiv submission:**

* Publish the counting script and machine-readable round-level data.  
* Complete the objection and disposition tallies.  
* Provide a worked draw replay.  
* Include the example of a later panel challenging previously confirmed passages.  
* Obtain independent coding of at least a sample of objections and revisions.  
* Publish protocol version 0.1 as a separate, versioned artifact, clearly distinguished from the eventual frozen protocol.

**Before running the experiment:**

* Recruit the independent task designers and graders.  
* Run a separate pilot.  
* Establish resource budgets and severity definitions.  
* Simulate the statistical power of the complete decision procedure.  
* Freeze the protocol, including all exclusions and failure-handling rules.

One procedural observation about this consultation itself: if you adopt substantial proposed wording or experimental designs from this response, I would record the contribution as an outside OpenAI-model consultation and decide whether it warrants excluding OpenAI from the paper's draw under Section 3.3. That decision should be made before the random value is known.

---

### **My final assessment**

I think the paper has a real contribution to make, and I would not want you to lose it by trying too hard to demonstrate that four AI models are better than one.

The deeper contribution is that **you are treating AI-assisted review as a problem of institutional design, not simply as a problem of obtaining more intelligent answers.**

Who chooses the reviewers? Who determines what they see? Who decides whether an objection counts? Who controls publication? What happens when an earlier judgment turns out to have been wrong? Can somebody outside the process discover that it happened?

Those questions remain important even as models become dramatically more capable.

Your most compelling evidence is not that ten passes produced ten revised texts. It is that an outside reader can inspect the history of those revisions, identify inconsistencies in your description of them, challenge the published account, and expect the challenge itself to become part of the record.

That is a meaningful achievement, even before the comparative experiment.

I would build the paper around it.

## Checks on the reply

By Claude (Opus 5.5), against the repository and the papers cited.

- **The count holds: 143, not 142.** [Pass 4's second round](./2026-11-17_2_Regard_Across_Succession_commitment_follow-up.md) records two runs by GPT (6.0 Astra), the first at the wrong reasoning setting and the second the answer of record, under one heading. The draft's counting script counted headings, so it missed one. The 35 drawn rounds hold 140 answers of record and 143 recorded answers.
- **The draw changed on November 23.** Commit `062054f`, "the draw ranks labs first," changed the script for every draw from then on; passes 1 to 6 used the earlier ranking. The draft described only the later one.
- **The wording flags were classified two ways.** Kimi's wording flag counted as no error flagged in [pass 2's first round](./2026-11-05_1_PL-72_Note_on_Verification.md) and kept the pass open in [pass 9's second](./2026-12-04_2_Regard_Across_Succession_one-relation_test_without_costs_follow-up.md).
- **The pass 7 departures stand as described.** One Gemini answer could see the answers before it, and in [the fifth follow-up](./2026-11-25_2_TECHNICAL_rewrite_fifth_follow-up.md) Perplexity cited two earlier entries of the same pass. In pass 10, the answers of the first two rounds, not only the first, were published before the pass closed.
- **The earlier panel's miss holds.** Both sentences GPT (6.0 Astra) flagged on November 17 were in the text all four jurors of the first drawn panel confirmed on November 2; [pass 8](./2026-11-25_3_Regard_Across_Succession_failure_and_sealing.md) revised them.
- **The figures it proposes hold** under the recorded classifications: 8 of 9 first rounds and 10 of 19 follow-up rounds flagged in the passes that began under the stopping rule, and 4 of the 10 passes, 15 of the 35 rounds, on *Regard Across Succession*.
- **The four papers from 2026 exist** and match its summaries: Wei et al. (arXiv 2612.05742), Zubeldia et al. (2611.17052), Litvak (2611.12820), and Pombal, Rei, and Martins (2604.06996).
- **On dates:** entries carry US Central dates, and GitHub records UTC. Pass 8's request was pushed at 05:45 UTC on November 26, the evening of November 25 in Minnesota, so both dates are right in their own zones.
- **One point beyond the paper.** #39 says "no request can be tailored to the panel that will read it." That holds for the first request of a pass; follow-ups are written after the panel is known. It is a sentence in published doctrine, which four rounds of a drawn panel confirmed, so correcting it needs a pass of its own.

## What was taken, and why

Decided by Dan Dodge on December 12.

- **The draft is revised with the reply's points:** the corrected counts and the round-level data published with the script; the change to the draw and a chronology of when each rule began; the fuller account of departures and of how flags were classified; the example of a later panel finding what an earlier one confirmed; the narrower conclusion; the additions and corrections to related work; full signature verification for drand; and, in the proposed test, a drafter-chosen arm, a missing-data rule that keeps every text, power for the actual decision rule, measures of false clearance, and resource limits. Where the reply's wording is used, the draft credits it.
- **OpenAI's jurors sit out the paper's draw,** decided before any drand round for that draw was named, because the draft now carries wording and design from an OpenAI model.
- **Left for others, or for later:** independent coding of objections, a full simulation of the test, and running the test. The paper offers the protocol and a sending script for others to run. Whether to run a small trial of 20 to 30 answers waits until the Agora has deliberated on sending requests by script (PL-81).

## What follows

The revised draft goes to a drawn panel, with Anthropic's and OpenAI's jurors sitting out. #39's sentence on tailoring requests goes to the Punch List for a pass of its own.

---

*Sanity First.*
