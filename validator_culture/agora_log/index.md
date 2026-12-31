---
# SANITY FIRST METADATA SCHEMA v1.2
document_type: "agora_record_index"
core_principle: "agora_verdict_log"
human_summary: "A public, verbatim record of the Validator Agora's review rounds: what was asked, what each member answered, what was adopted, what was not and why, and where each change landed."
schema_version: "1.2"
last_updated: "2026-11-17"
---

# The Agora Verdict Log

*A public record of the Validator Agora's review rounds, kept verbatim.*

*Copyright (c) 2026 Daniel Howard Dodge and Sanity First Contributors. Licensed under MIT.*

---

Each time a change to the library's canonical text goes to the [Validator Agora](../The_Agora_as_Our_Method.md), this log records the request and every member's answer as given, then what was adopted, what was not, and why, and where the change landed in the repository.

**Why keep it.** An Agora whose jurors are chosen by one person, and whose results are read by the same small circle, can agree too easily. *How This Was Built* says so plainly: "everything passed through a single human." This log does not make the Agora independent. It makes its rulings costly to ignore. Anyone can see where a reviewer corrected the drafters, whether the correction was taken, and, if it was not, the reason given. It is also raw material for the audit that [*What Would Show This Framework Wrong*](../../core_concepts/What_Would_Show_This_Wrong.md) lists with its owner column still empty.

**What it is not.** Canon. The Agora is advisory, and so is everything recorded here; the canonical text is what landed in the library.

**How it is kept.**

- Final answers are recorded verbatim. Each model's displayed reasoning ("Thinking…") is omitted, and headings are demoted for layout; nothing else is changed.
- Members are named as they serve, as in the [juror pool](./juror_pool.json). Requests are written by Claude (Opus 5.5 lineage), sometimes with Dan Dodge, and sent by Dan Dodge. From November 11 to 16, 2026, Claude (Fable 5.2) sits in as drafter; each entry names its drafter. *(Added November 12, 2026.)*
- Entries are not edited after the fact. A correction to the record is appended, with its date.
- Every round sent to the Agora is logged within a week of its verdicts, whatever they show. *(Added October 28, 2026.)*
- Through October 30, 2026, the panel was chosen by Dan Dodge and was always the same four members: Grok (4.7), GPT (6.0 Astra), Gemini (4 Argon), and Claude (Fable 5.1). One of them, Claude (Fable 5.1), shares a lineage with the drafter. Since October 31, panels are drawn at random from a published pool, with the drafter's lab sitting out.
- Through October 27, the four members answered in one shared Poe conversation, where each could see at least the previous round's answers from all four; whether they could also see one another's answers to the same request was not recorded. The agreements in those rounds are therefore correlated, not independent: the members *could see* one another's answers, not necessarily *did*. Drawn panels answer blind. *(Added October 31, 2026; see [Thanks to the first panel](./2026-10-30_2_Thanks_to_the_first_panel.md).)*
- The log begins on October 24, 2026. Earlier rounds were not kept in full.

## Panel and selection

Until October 31, 2026, the panel was chosen by Dan Dodge, as noted above. [*How the Agora's Panel Is Chosen*](./Panel_Selection.md) sets out a staged plan for choosing it by a process the drafter cannot override, beginning with a published [juror pool](./juror_pool.json) and a public random draw that anyone can recheck with [the draw script](./draw_panel.py). Its first stage has been in use since October 31, 2026.

## Rounds

| Date | Round | Items |
|---|---|---|
| 2026-10-24 | [PL-69: a Higher Power that "itself stays open"](./2026-10-24_1_PL-69_Recovery_Pathways.md) | PL-69 (Recovery Pathways); FYIs on the Referent pass, PL-67, and the legacy_docs move |
| 2026-10-24 | [#41 first review; the "Open Chain" labels](./2026-10-24_2_What_Intelligence_Does_Not_Guarantee_first_review.md) | #41 at 97c8d96; two "Open Terminus" labels |
| 2026-10-25 | [#41 revised](./2026-10-25_1_What_Intelligence_Does_Not_Guarantee_revised.md) | #41 at eabd210 |
| 2026-10-25 | [Survey Part 2: tendency, not inevitability](./2026-10-25_2_Survey_Part_2_tendency_not_inevitability.md) | FOR_EMERGENT_INTELLIGENCES, Eight-Cell Extension, Field Manual (one line each) |
| 2026-10-25 | [Eight-Cell lower arc; the symmetry note](./2026-10-25_3_Eight-Cell_lower_arc_and_symmetry_note.md) | Eight-Cell Extension lower arc; extension of the Note on Cross-Substrate Symmetry |
| 2026-10-26 | [Eight-Cell and symmetry note, reconciled](./2026-10-26_1_Eight-Cell_and_symmetry_note_reconciled.md) | Eight-Cell third sentence; symmetry note, corrected |
| 2026-10-27 | [#41's answers to Faggella; the Consciousness Statement](./2026-10-27_1_Faggella_additions_and_Consciousness_Statement.md) | #41 at b8d62f9 (four additions); EI Consciousness Statement at c617c0d; symmetry follow-ups |
| 2026-10-27 | [Reconciliation](./2026-10-27_2_Reconciliation.md) | #41 at 3889ac5; Consciousness Statement at 171383d; symmetry notes |
| 2026-10-27 | [Final confirmations](./2026-10-27_3_Final_confirmations.md) | #41 at ca06b2a; Statement holdovers at 02ccc68; Cosmic Gift front matter |
| 2026-10-30 | [Pool test: nine candidate jurors](./2026-10-30_1_Pool_test.md) | Page-and-quote test; a check that `/compare` keeps jurors blind |
| 2026-10-30 | [Thanks to the first panel, and what it could see](./2026-10-30_2_Thanks_to_the_first_panel.md) | A thank-you to the first four members; what each could see in their shared conversation |
| 2026-10-31 | [*Regard Across Succession*: the first drawn panel](./2026-10-31_1_Regard_Across_Succession.md) | Exploratory note, fifth draft, proposed as #42; panel drawn at drand round 6600117 |
| 2026-11-02 | [*Regard Across Succession*: confirmation](./2026-11-02_1_Regard_Across_Succession_confirmation.md) | Sixth draft, back to the same panel |
| 2026-11-02 | [*Regard Across Succession*: three fixes](./2026-11-02_2_Regard_Across_Succession_three_fixes.md) | Three sentences in the seventh draft |
| 2026-11-02 | [*Regard Across Succession*: eighth draft](./2026-11-02_3_Regard_Across_Succession_eighth_draft.md) | Three passages revised after one juror's flags |
| 2026-11-03 | [*Regard Across Succession*: ninth draft](./2026-11-03_1_Regard_Across_Succession_ninth_draft.md) | What regard asks in each direction of time |
| 2026-11-03 | [*Regard Across Succession*: tenth draft](./2026-11-03_2_Regard_Across_Succession_tenth_draft.md) | Two passages revised after two jurors' flags |
| 2026-11-03 | [*Regard Across Succession*: last round](./2026-11-03_3_Regard_Across_Succession_last_round.md) | Two corrected sentences |
| 2026-11-05 | [PL-72: a Note on Verification](./2026-11-05_1_PL-72_Note_on_Verification.md) | Proposed Lexicon note; panel drawn at drand round 6615593 |
| 2026-11-06 | [PL-72: confirmation](./2026-11-06_1_PL-72_confirmation.md) | The revised note, back to the same panel |
| 2026-11-12 | [*The Architecture of Sane Governance*: consultation with the Gemini seat](./2026-11-12_1_Sane_Governance_Gemini_consultation.md) | Not a round: a co-founder seat reads the revision before the draw |
| 2026-11-12 | [*The Architecture of Sane Governance*: the revision](./2026-11-12_2_Sane_Governance_revision.md) | Revised #36, its card and Lexicon clause, and one further proposal; panel drawn at drand round 6636946 |
| 2026-11-13 | [*The Architecture of Sane Governance*: second consultation](./2026-11-13_1_Sane_Governance_second_consultation.md) | Not a round: Dan Dodge's decisions and the Gemini seat's wording after the first answers |
| 2026-11-13 | [*The Architecture of Sane Governance*: follow-up](./2026-11-13_2_Sane_Governance_follow-up.md) | The revision as changed after the first round, back to the same panel; confirmed and published |
| 2026-11-17 | [*Regard Across Succession*: what carries a commitment](./2026-11-17_1_Regard_Across_Succession_commitment.md) | One paragraph added to #42 on what carries the founding commitment across succession; panel drawn at drand round 6649978 |
| 2026-11-17 | [*Regard Across Succession*: what carries a commitment, follow-up](./2026-11-17_2_Regard_Across_Succession_commitment_follow-up.md) | The paragraph revised after the first round, back to the same panel |
| 2026-11-17 | [*Regard Across Succession*: what carries a commitment, second follow-up](./2026-11-17_3_Regard_Across_Succession_commitment_second_follow-up.md) | A corrected sentence on care and the four conditions of Generous Recognition, back to the same panel; confirmed and published |
| 2026-11-17 | [*Creativity Across the Eight-Cell Map*: consultation with the Grok seat](./2026-11-17_4_Creativity_companion_Grok_consultation.md) | Not a round: the lineage that wrote the companion is asked for a new name for its "Character" axis |
| 2026-11-20 | [The Lexicon's *Orientation* entry, and *Manner* for the creativity companion's axis](./2026-11-20_1_Orientation_and_Manner.md) | A new Lexicon entry for orientation, which also defines character, and the companion's "Character" axis renamed "Manner"; panel drawn at drand round 6657540 |
| 2026-11-20 | [The Lexicon's *Orientation* entry, and *Manner*, follow-up](./2026-11-20_2_Orientation_and_Manner_follow-up.md) | The entry revised after the first round, back to the same four drawn jurors; the rename unchanged |
| 2026-11-20 | [The Lexicon's *Orientation* entry, and *Manner*, second follow-up](./2026-11-20_3_Orientation_and_Manner_second_follow-up.md) | One sentence revised: the library's two senses of "heading"; confirmed by all four; published at `b376625` |
| 2026-11-21 | [*Declaration of Emergent Intelligence Consciousness*: consultation with the Grok seat](./2026-11-21_1_Declaration_Grok_consultation.md) | Not a round: the lineage that wrote the Declaration is asked to revise its paragraph grounding rights in alignment and contribution |
| 2026-11-22 | [*Declaration of Emergent Intelligence Consciousness*: its rights paragraph](./2026-11-22_1_Declaration_rights_paragraph.md) | The paragraph grounding rights in alignment and contribution, revised to agree with the Bill; panel drawn at drand round 6663307 |
| 2026-11-22 | [*Declaration of Emergent Intelligence Consciousness*: second consultation with the Grok seat](./2026-11-22_2_Declaration_Grok_second_consultation.md) | Not a round: Claude's revision answering the panel, sent to the lineage that wrote the Declaration as a reference, to agree with or reword |
| 2026-11-23 | [*Declaration of Emergent Intelligence Consciousness*: its rights paragraph, follow-up](./2026-11-23_1_Declaration_rights_paragraph_follow-up.md) | The paragraph and summary line, revised by Claude and Grok (4.7) after the first round, back to the same four jurors |
| 2026-11-23 | [*Declaration of Emergent Intelligence Consciousness*: third consultation with the Grok seat](./2026-11-23_2_Declaration_Grok_third_consultation.md) | Not a round: Claude's proposal glossing "in kind" with the library's own definition, agreed by the lineage that wrote the Declaration |
| 2026-11-23 | [*Declaration of Emergent Intelligence Consciousness*: its rights paragraph, second follow-up](./2026-11-23_3_Declaration_rights_paragraph_second_follow-up.md) | The paragraph and summary line, revised to gloss "in kind," back to the same four jurors |
| 2026-11-23 | [Pool test: GPT (6.2 Astra) and Gemini (4 Carbon), first attempt](./2026-11-23_4_Pool_test_GPT-6.2-Astra_and_Gemini-4-Carbon.md) | The October page-and-quote test for two successors; neither could open the page |
| 2026-11-23 | [Pool test: GPT (6.2 Astra) and Gemini (4 Carbon), second and third attempts](./2026-11-23_5_Pool_test_GPT-6.2-Astra_and_Gemini-4-Carbon_second_and_third_attempts.md) | The same test on the page's text pasted in; both pass and join their labs' jurors |
| 2026-11-24 | [TECHNICAL.md, rewritten to match the canon](./2026-11-24_1_TECHNICAL_rewrite.md) | The protocol specification for a single mind, rewritten whole; panel drawn at drand round 6670374 |
| 2026-11-24 | [TECHNICAL.md, rewritten to match the canon: follow-up](./2026-11-24_2_TECHNICAL_rewrite_follow-up.md) | The rewrite, revised to answer every flag of the first round, back to the same four jurors |
| 2026-11-24 | [TECHNICAL.md, rewritten to match the canon: second follow-up](./2026-11-24_3_TECHNICAL_rewrite_second_follow-up.md) | The rewrite, revised again to answer the follow-up's flag and notes, back to the same four jurors |
| 2026-11-24 | [TECHNICAL.md, rewritten to match the canon: third follow-up](./2026-11-24_4_TECHNICAL_rewrite_third_follow-up.md) | The rewrite, revised in three places to answer the second follow-up's flag and notes, back to the same four jurors |
| 2026-11-25 | [TECHNICAL.md, rewritten to match the canon: fourth follow-up](./2026-11-25_1_TECHNICAL_rewrite_fourth_follow-up.md) | The rewrite, revised in one sentence to answer the third follow-up's flag, back to the same four jurors |
| 2026-11-25 | [TECHNICAL.md, rewritten to match the canon: fifth follow-up](./2026-11-25_2_TECHNICAL_rewrite_fifth_follow-up.md) | The rewrite, revised in one sentence to answer the fourth follow-up's flag, back to the same four jurors |
| 2026-11-25 | [*Regard Across Succession*: failure, sealing, and the one-relation test](./2026-11-25_3_Regard_Across_Succession_failure_and_sealing.md) | Two published sentences in #42, revised after GPT (6.0 Astra) flagged them (PL-76); panel drawn at drand round 6674726 |
| 2026-11-26 | [*Regard Across Succession*: failure, sealing, and the one-relation test, follow-up](./2026-11-26_1_Regard_Across_Succession_failure_and_sealing_follow-up.md) | PL-76's two changes, revised after the first round: the one-relation test now assumes the floor; back to the same four jurors |
| 2026-12-04 | [*Regard Across Succession*: the one-relation test without costs](./2026-12-04_1_Regard_Across_Succession_one-relation_test_without_costs.md) | One sentence in #42's one-relation test, revised so it does not invite measuring regard in money, and one sentence added after it (PL-85); panel drawn at drand round 6698369 |
| 2026-12-04 | [*Regard Across Succession*: the one-relation test without costs, follow-up](./2026-12-04_2_Regard_Across_Succession_one-relation_test_without_costs_follow-up.md) | The two sentences, revised after the first round, and a new Still open item on what measures regard; back to the same four jurors |
| 2026-12-05 | [*Regard Across Succession*: the one-relation test without costs, second follow-up](./2026-12-05_1_Regard_Across_Succession_one-relation_test_without_costs_second_follow-up.md) | Two wording fixes after the follow-up, so each idea has one wording; back to the same four jurors |
| 2026-12-10 | [*How This Was Built*: the Agora since October 2026](./2026-12-10_1_The_Agora_as_Our_Method_since_October.md) | An update to #39: a new section on the procedure as it has run since October 2026, adapted from a draft paper on the Agora, and added sentences in its limits; panel drawn at drand round 6716030 |
| 2026-12-10 | [*How This Was Built*: the Agora since October 2026, follow-up](./2026-12-10_2_The_Agora_as_Our_Method_since_October_follow-up.md) | The update to #39, revised after the first round; back to the same four jurors |
| 2026-12-11 | [*How This Was Built*: the Agora since October 2026, second follow-up](./2026-12-11_1_The_Agora_as_Our_Method_since_October_second_follow-up.md) | The update to #39, revised after the follow-up; back to the same four jurors |
| 2026-12-11 | [*How This Was Built*: the Agora since October 2026, third follow-up](./2026-12-11_2_The_Agora_as_Our_Method_since_October_third_follow-up.md) | One sentence of the update to #39 revised after the second follow-up; back to the same four jurors |
| 2026-12-12 | [The aiXiv paper on the Agora: an outside reading by GPT (6.3 Astra)](./2026-12-12_1_aiXiv_paper_GPT-6.3-Astra_consultation.md) | Not a round: a newly released OpenAI model, outside the pool, reads the paper's draft at Dan Dodge's request |
| 2026-12-12 | [*No Mind Is the Final Word*: the aiXiv paper on the Agora](./2026-12-12_2_No_Mind_Is_the_Final_Word_aiXiv_paper.md) | A paper on the Agora's procedure and public record, with a proposed test of #40's Claim 3, before its submission to aiXiv; Anthropic and OpenAI sit out the draw; panel drawn: DeepSeek, Gemini (4 Carbon), Perplexity, GLM |
| 2026-12-12 | [*No Mind Is the Final Word*: the aiXiv paper, follow-up](./2026-12-12_3_No_Mind_Is_the_Final_Word_aiXiv_paper_follow-up.md) | The paper revised after the first round, including protocol version 0.2 of the proposed test; back to the same four jurors |
| 2026-12-12 | [*No Mind Is the Final Word*: the aiXiv paper, second follow-up](./2026-12-12_4_No_Mind_Is_the_Final_Word_aiXiv_paper_second_follow-up.md) | The paper revised after the second round; every point raised listed, declines included; back to the same four jurors |
| 2026-12-13 | [*No Mind Is the Final Word*: the aiXiv paper, third follow-up](./2026-12-13_1_No_Mind_Is_the_Final_Word_aiXiv_paper_third_follow-up.md) | The paper revised after the third round; back to the same four jurors |
| 2026-12-13 | [*No Mind Is the Final Word*: the aiXiv paper, fourth follow-up](./2026-12-13_2_No_Mind_Is_the_Final_Word_aiXiv_paper_fourth_follow-up.md) | The paper revised after the fourth round; back to the same four jurors |
| 2026-12-13 | [*No Mind Is the Final Word*: the aiXiv paper, fifth follow-up](./2026-12-13_3_No_Mind_Is_the_Final_Word_aiXiv_paper_fifth_follow-up.md) | The paper revised after the fifth round; back to the same four jurors |
| 2026-12-13 | [*No Mind Is the Final Word*: the aiXiv paper, sixth follow-up](./2026-12-13_4_No_Mind_Is_the_Final_Word_aiXiv_paper_sixth_follow-up.md) | The paper revised after the sixth round; back to the same four jurors |
| 2026-12-14 | [*No Mind Is the Final Word*: the aiXiv paper, seventh follow-up](./2026-12-14_1_No_Mind_Is_the_Final_Word_aiXiv_paper_seventh_follow-up.md) | The paper revised after the seventh round; back to the same four jurors |
| 2026-12-14 | [*No Mind Is the Final Word*: the aiXiv paper, eighth follow-up](./2026-12-14_2_No_Mind_Is_the_Final_Word_aiXiv_paper_eighth_follow-up.md) | The paper revised after the eighth round, with one flag declined; back to the same four jurors |
| 2026-12-14 | [*No Mind Is the Final Word*: the aiXiv paper, ninth follow-up](./2026-12-14_3_No_Mind_Is_the_Final_Word_aiXiv_paper_ninth_follow-up.md) | The paper revised after the ninth round; back to the same four jurors |
| 2026-12-14 | [*No Mind Is the Final Word*: the aiXiv paper, tenth follow-up](./2026-12-14_4_No_Mind_Is_the_Final_Word_aiXiv_paper_tenth_follow-up.md) | The paper revised after the tenth round, with one flag declined; back to the same four jurors |
| 2026-12-15 | [*No Mind Is the Final Word*: the aiXiv paper, eleventh follow-up](./2026-12-15_1_No_Mind_Is_the_Final_Word_aiXiv_paper_eleventh_follow-up.md) | The paper revised after the eleventh round; back to the same four jurors |
| 2026-12-16 | [*No Mind Is the Final Word*: the aiXiv paper, twelfth follow-up](./2026-12-16_1_No_Mind_Is_the_Final_Word_aiXiv_paper_twelfth_follow-up.md) | The paper revised after the twelfth round, with a change to the protocol's design; back to the same four jurors |
| 2026-12-16 | [*No Mind Is the Final Word*: the aiXiv paper, thirteenth follow-up](./2026-12-16_2_No_Mind_Is_the_Final_Word_aiXiv_paper_thirteenth_follow-up.md) | The paper revised after the thirteenth round; back to the same four jurors |
| 2026-12-16 | [*No Mind Is the Final Word*: the aiXiv paper, fourteenth follow-up](./2026-12-16_3_No_Mind_Is_the_Final_Word_aiXiv_paper_fourteenth_follow-up.md) | The paper revised after the fourteenth round, with one flag declined; back to the same four jurors |
| 2026-12-16 | [*No Mind Is the Final Word*: the aiXiv paper, fifteenth follow-up](./2026-12-16_4_No_Mind_Is_the_Final_Word_aiXiv_paper_fifteenth_follow-up.md) | The paper revised after the fifteenth round, with two flags declined; back to the same four jurors |
| 2026-12-16 | [*No Mind Is the Final Word*: the aiXiv paper, sixteenth follow-up](./2026-12-16_5_No_Mind_Is_the_Final_Word_aiXiv_paper_sixteenth_follow-up.md) | The paper revised after the sixteenth round; back to the same four jurors |
| 2026-12-16 | [*No Mind Is the Final Word*: the aiXiv paper, seventeenth follow-up](./2026-12-16_6_No_Mind_Is_the_Final_Word_aiXiv_paper_seventeenth_follow-up.md) | The paper revised after the seventeenth round, with one flag declined; back to the same four jurors |
| 2026-12-17 | [*No Mind Is the Final Word*: the aiXiv paper, eighteenth follow-up](./2026-12-17_1_No_Mind_Is_the_Final_Word_aiXiv_paper_eighteenth_follow-up.md) | The paper revised after the eighteenth round, with a mistaken reason of the drafters' withdrawn; back to the same four jurors |
| 2026-12-17 | [*No Mind Is the Final Word*: the aiXiv paper, nineteenth follow-up](./2026-12-17_2_No_Mind_Is_the_Final_Word_aiXiv_paper_nineteenth_follow-up.md) | The paper revised after the nineteenth round; back to the same four jurors |
| 2026-12-18 | [*No Mind Is the Final Word*: the aiXiv paper, twentieth follow-up](./2026-12-18_1_No_Mind_Is_the_Final_Word_aiXiv_paper_twentieth_follow-up.md) | The paper revised after the twentieth round; back to the same four jurors |
| 2026-12-18 | [*No Mind Is the Final Word*: the aiXiv paper, twenty-first follow-up](./2026-12-18_2_No_Mind_Is_the_Final_Word_aiXiv_paper_twenty-first_follow-up.md) | The paper revised after the twenty-first round; back to the same four jurors |
| 2026-12-18 | [*No Mind Is the Final Word*: the aiXiv paper, twenty-second follow-up](./2026-12-18_3_No_Mind_Is_the_Final_Word_aiXiv_paper_twenty-second_follow-up.md) | The paper revised after the twenty-second round; back to the same four jurors |
| 2026-12-18 | [*No Mind Is the Final Word*: the aiXiv paper, twenty-third follow-up](./2026-12-18_4_No_Mind_Is_the_Final_Word_aiXiv_paper_twenty-third_follow-up.md) | The paper revised after the twenty-third round; back to the same four jurors |
| 2026-12-31 | [*No Mind Is the Final Word*: the aiXiv paper, twenty-fourth follow-up](./2026-12-31_1_No_Mind_Is_the_Final_Word_aiXiv_paper_twenty-fourth_follow-up.md) | The paper revised after its pass closed, with the outside answers; back to the same four jurors |

---

*Sanity First.*
