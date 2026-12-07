# Audit log

Rule: the skill is improved only from what the published research says. Source for every verdict below is
Meincke, Mollick, Terwiesch (2024), "Prompting Diverse Ideas: Increasing AI Idea Variance" (arXiv 2402.01727).
`L123` = line in the plain-text extraction `paper.txt` (1,657 lines). Full quotes are in
`chain-of-thought-ideation/references/paper-notes.md`.

Verdicts: SUPPORTED, PARTLY (some of it is in the paper, some is gloss), UNSUPPORTED (not in the paper).

## Round 1 (2026-12-07)

The whole paper was read: body, Table 2, Figures 3-4 text, limitations, conclusion, Appendices A-F including
all 35 prompts.

### A. Audit of the previous SKILL.md

| # | Claim in the old skill | Verdict | Evidence | Action |
|---|---|---|---|---|
| 1 | "One-shot 'give me ideas' prompts collapse onto the same handful of safe ideas." | PARTLY | Similar: "ideas are too similar to each other" (L72). Recurring: three ideas at 30, 30, 25 of ~1,200 (L669-689). "Safe" is not in the paper. | Reworded to "too similar to each other, and the same few ideas keep recurring". |
| 2 | "Splitting the job into three forced steps spreads them out." | SUPPORTED | CoT 0.255 vs base 0.377 (L387, L415). | Kept, now with the numbers. |
| 3 | "GPT-4, 35 prompts compared" | SUPPORTED | "we evaluate 35 prompting strategies" (L198). | Kept. |
| 4 | "most diverse prompt they found and came close to a pool of ideas from real humans" | SUPPORTED | "highest diversity of ideas of all prompts we evaluated and was able to come close to what is achieved by groups of human subjects" (L34-35). | Kept; added 0.243 for the student pool. |
| 5 | Step 1: N titles, default 100, no descriptions | SUPPORTED | "First generate a list of 100 ideas (short title only)" (L485). | Kept; says 100 is what the study used. |
| 6 | Step 2: "Rewrite any that are safe, obvious, or close to another one." | PARTLY | Paper: "determine whether the ideas are different and bold, modify the ideas as needed to make them bolder and more different. No two ideas should be the same." (L486-488). "Safe, obvious" is our gloss. | Rewritten in the paper's terms. |
| 7 | Step 2: "This step is not optional." | SUPPORTED | Runs that skipped it were removed (L493-495). | Kept as the first rule. |
| 8 | Step 3: name plus 40-80 word description, `Name: description` | SUPPORTED | L489-491. | Kept. |
| 9 | Step 4 shortlist, "our addition, not part of the study" | Our addition, correctly labeled | Nothing in the paper on selection for quality. Its one model-run pick stage (hybrid brainstorming) scored 0.393, less diverse than base 0.377 (L441, L1286-1296). | Kept, moved under "Our additions", with that caveat and "full list stays the main deliverable". |
| 10 | "This is the study's wording, generalized." | PARTLY | The template had been paraphrased: "First, generate", a sentence split at "bold. Modify", "product description" shortened, "Express each idea as...", and "{TASK} with the following requirements" for the opening. | Replaced with the verbatim prompt (L478-491), changing only "product" -> `{THING}`, the three requirement sentences -> `{REQUIREMENTS}`, "100" -> `{N}`. |
| 11 | "about 15% of runs skipped step 2 ('already bold enough') and were thrown out" | SUPPORTED | "deemed the ideas bold enough without modification. These runs have been removed ... (around ~15% of all runs)" (L493-495). | Kept, quoted. |
| 12 | "Show the before/after of step 2 ... If almost nothing changed, redo it." | Our addition, was not labeled | Paper removed such runs; it does not prescribe a display. | Split: "discard and redo" under the paper's rules, "show the changes" under "Our additions". |
| 13 | "Keep the constraints concrete ... Vague asks give vague ideas." | UNSUPPORTED | The paper never varies constraint specificity. | Removed. Replaced by what the paper does say: its own requirements (in the template note) and that the requirements had to be restated in long sessions (L359-361). |
| 14 | "The diversity advantage held up to roughly 750 total ideas, then faded as the idea space ran dry." | SUPPORTED, missing context | L497-501. This is one continued session with history kept, in 30-idea increments (L354-357). | Kept, with the setup stated and "strongest between 100 - 500". |
| 15 | "For more than ~200 ideas, run several sessions" | UNSUPPORTED | No "200" anywhere. The exhaustion test did the opposite (one session, history retained), and Appendix B says "running longer, more exhaustive, requests could be beneficial" because common ideas "often occur early in a completion request" (L664-666). | Removed. Replaced with "continue the same session, 30 at a time, restate the requirements". |
| 16 | "dedupe by meaning, not wording" | PARTLY | Paper's measurement treats embedding cosine >= 0.8 as identical (L273-274, L317-320); it is not a recommendation to users. | Moved to "Our additions" with the paper's threshold and example, and reading-based matching called our approximation. |
| 17 | "Diversity is not quality. The study measured how different the ideas were, not how good." | SUPPORTED | "Diversity can be obtained by sacrificing idea quality ... Future research needs to show that this diversity indeed leads to a better best idea." (L558-561) | Kept, quoted. |
| 18 | "Step 4 and a human pick are where quality comes from." | UNSUPPORTED as written | Paper only says "with human supervision" (L597). | Replaced with "Keep a human in the loop" plus the quote. |
| 19 | "Facts inside ideas still need checking." | Not from the paper (house rule) | - | Kept under "Our additions". |
| 20 | Output format | Ours | - | Kept, headed "(ours)". |
| 21 | Description: use for business, content, video topics, names | Extrapolation | "other idea domains than the one considered here are likely to lead to another ranking ... Nevertheless, we believe that CoT has a fundamental advantage" (L568-570). | Trigger kept; a "Scope" rule now says this is an extrapolation. |

### B. Audit of the previous paper-notes.md

| # | Claim | Verdict | Evidence | Action |
|---|---|---|---|---|
| 1 | Authors, Wharton, January 2024 | SUPPORTED | L3-16. | Kept, date made exact. |
| 2 | "GPT-4 generated new consumer product ideas for US college students, under $50." | SUPPORTED | L92-93. | Kept. |
| 3 | "Each prompt was run as 10 sessions x 100 ideas." | PARTLY | True except hybrid brainstorming and the two Girotra pools, which are 1x100 (L200-203, L1256, L1454-1460). | Corrected. |
| 4 | "average cosine similarity of the idea pool" | SUPPORTED | L347-349. | Kept; added the embedding model. |
| 5 | Baseline pooled from separate MBA students | SUPPORTED | L193-196. | Kept; added the authors' "gives an edge to the human innovators" (L237-238). |
| 6 | Table of five numbers and the 0.255-0.432 range | SUPPORTED | L100-102, Table 2. | Replaced with the full Table 2. |
| 7 | "Unique ideas the prompt could reach before repeating: about 3,700 vs 4,700" | PARTLY | It is an estimate of "the average size of the opportunity space" (L517-520); repetition starts long before (13.8% / 11.7% repetitive). | Reworded, with the caveat at L325-326. |
| 8 | Advantage strongest 100-500, gone by 750-800 | SUPPORTED | L497-500. | Kept, quoted. |
| 9 | ~15% of runs removed | SUPPORTED | L493-495. | Kept, quoted. |
| 10 | "32% better ideas" explanation | PARTLY | The 32% is our arithmetic on Table 2; no such figure in the paper. Quality not scored (L558-561). | Kept, labeled as arithmetic not in the paper, plus the two-model caveat. |
| 11 | "One domain, one model family, an automated diversity metric" | SUPPORTED | L546-548, L567-569. | Kept, quoted. |
| 12 | "Newer models may behave differently" | PARTLY | Paper: "Our findings might be GPT-4 specific" (L568). | Replaced with the quote. |
| 13 | "the method is cheap, so test it on your own task" | UNSUPPORTED | Not in the paper. | Removed. |

### C. Added from the paper

| Addition | Where | Supporting text |
|---|---|---|
| Verbatim base and CoT prompts | notes 2, SKILL prompt | L466-491 |
| Model, temperature, top P; CoT ran on gpt4-1106-preview while the default was gpt4-0314; cross-checks run but not reported | notes 1 | L344-346, L650-659 |
| How 100 and 10 were set: "to account for temperature and other possible variance"; no other rationale given | notes 1 | L200-203 |
| Long lists: 30-idea increments, history retained, requirements restated or ideas drift | SKILL rule, notes 5 | L354-361 |
| Common ideas come early in a request; longer requests "could be beneficial" | SKILL rule, notes 5 | L664-666 |
| Authors' recommendation: pool smaller runs from different prompting strategies | SKILL rule, notes 6 | L524-532, L590-592 |
| Which single-step prompts did best (creative entrepreneur 0.348, creative AI 0.359, Steve Jobs 0.368) | SKILL rule, notes 3 | Table 2, L780-791, L828-838, L875-886 |
| Stacking modifiers onto personas: mixed, none beat the bare creative-entrepreneur prompt; CoT + persona never run | SKILL rule, notes 3 | Table 2, Appendix D |
| What did not help: tipping, threat, pleading, please, HBR article, Stanford article, example ideas, similarity info | SKILL rule, notes 3 | Table 2; significance threshold L376-377 |
| Hybrid brainstorming procedure and its 0.393 result | notes 4, SKILL step 4 caveat | L205-211, L441, L1256-1296 |
| Authors' caution: "not ... a blanket endorsement of one strategy" | notes 3 | L377-381 |
| "Identical" = cosine >= 0.8, with the paper's example | SKILL merging note, notes 5 | L273-274, L288-294 |
| Limitations in full: noise, metric, human baseline is a high bar, GPT-4 specific, other domains | notes 7, SKILL scope | L535-571 |
| "human supervision" | SKILL rule, notes 6 | L597-598 |
| What the paper says about Girotra 2010, Dell'Acqua 2023, Girotra 2023, Kornish & Ulrich, Wei 2022 | notes 8 | L52-54, L70-72, L369-370, L309-311, L114-116 |

### D. Inferences that are ours, and are labeled so in the notes

These read numbers off the paper's tables; the authors do not state them.

- Hybrid brainstorming (0.393) is less diverse than base (0.377), so a model-run pick stage is not supported as a
  diversity tool. It is one 1x100 pool.
- Tipping, the threat and pleading fall inside the ~0.01 the authors give for significance. Steve Jobs vs base
  (0.009) is at the edge, although the authors call it "effective" (L105-107).
- Example-seeded prompts and pasted articles scored less diverse than base.
- The HBR/Stanford results sit awkwardly with "longer and more elaborate prompts work well" (L588).
- The 0.255 vs 0.377 headline crosses two GPT-4 versions; the within-model checks are mentioned but not printed.

### E. Inconsistencies inside the paper (noted, not resolved)

- Abstract says CoT gave "the highest diversity"; introduction says "one of the highest" (L33-34 vs L111-113).
- Student pool: text says 100 ideas, Appendix D lists "10x100" (L193 vs L757).
- Hybrid brainstorming: text says 30 ideas per member and 120 per group, the prompt says 10 each and 40 total
  (L205-211 vs L1279-1286).
- Kornish & Ulrich is cited as 2009 in the text and 2011 in the references (L309 vs L625).

### F. Not verified this round

- Figures 2-4 were read only through the paper's text; the plots themselves were not inspected in the PDF.
- Line refs were taken from one read of `paper.txt`. 19 of them were spot-checked against the file after writing
  and matched; the rest were not re-checked one by one.
