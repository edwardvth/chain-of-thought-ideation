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

## Round 2 (2026-12-07)

Independent re-check. The PDF was downloaded fresh from arXiv (v1, the only version, 38 pages) and extracted with
`pdftotext -layout`, which gives the same 1,657 lines the notes cite. Every page was read, including Table 2,
Appendices A-F with all prompts, and Figures 2-4 as rendered images (PDF pages 10, 13, 14). `p.N` = PDF page.

### A. Changes

| # | File | What was wrong | Paper text that justifies the change | Fix |
|---|---|---|---|---|
| 1 | SKILL.md, "Long lists" | Said the authors "restated the requirements each time". The paper says the target market, and does not say "each time". | "It also helped ensure that the model did not stray away from the initial prompt and focused on college market ideas. Earlier tests that did not explicitly reprompt the target market indicated that the ideas became less and less relevant." (p.9, L358-361) | Now "restated the target market as they went", with the quote "became less and less relevant". |
| 2 | SKILL.md, "pool runs that use different prompts" | Sat under "From the paper" but told the reader which three prompts to pool. The paper never says which to combine. Also called them "the best single-step prompts", but four modifier variants score between them (0.354, 0.354, 0.367, 0.368). | "an attractive option might involve combining multiple strategies and picking the most diverse ideas" (p.13, L525-526); "generating smaller pools of ideas with different prompting strategies and then combining these pools, an attractive strategy" (p.16, L591-592). No strategy is named and no combined pool is scored. Table 2 (p.11). | States that the authors do not say which prompts to combine and did not score a combined pool; the three prompts are now labeled "Our pick" and described as bare persona openers that scored below the plain prompt. |
| 3 | SKILL.md, step 4 | `"pick the top 10"` was in quote marks but is not the paper's wording. | "Then, give your final top 10 ideas a name and combine it with a product description." (p.30-31, L1292-1294) | Quote changed to "final top 10". |
| 4 | paper-notes.md, section 3 | Round 1 open item: Figure 2 not inspected. Its legend disagrees with Table 2 on two values. | Figure 2 legend (p.10): "3. Creative Entrepreneur (0.347)", "8. Brainstorming (0.396)". Table 2 (p.11): 0.348 and 0.393. | Added a Figure 2 note recording both differences. Skill numbers stay on Table 2. |
| 5 | paper-notes.md, section 5 | Round 1 open item: Figure 3 not inspected. Also missing: the paper never prints the prompt used for the 30-idea increments, which the skill's long-list rule leans on. | Figure 3 (p.13), title "Cosine Similarity of Ideas Over Time, Lower is Better"; text at L497-510. Prompts shown for the test are the 100-idea ones only (p.12, L466-491). | Added a labeled "Our reading of Figure 3" (approximate axis readings) and a "Not printed" line. |
| 6 | paper-notes.md, section 6 | Round 1 open item: Figure 4 not inspected. | Figure 4 (p.14), "Average Idea Similarity Between Strategies"; "Figure 4 below suggests that the overlap between ideas from multiple strategies is small." (p.13, L526-527) | Added a labeled "Our reading of Figure 4": which pools are shown, and that the CoT pool is the least similar to the other GPT-4 pools by color. No numbers are given because the figure prints none. |
| 7 | paper-notes.md, section 8 | Said Kornish & Ulrich is "cited in the text as 2009". The text uses both years. | "(see Kornish and Ulrich 2011)" (p.2, L89); "Kornish & Ulrich 2009 propose" (p.8, L309); reference list 2011 (p.16, L625). | Reworded. This also corrects round 1's section E, which said "2009 in the text and 2011 in the references". |
| 8 | paper-notes.md, header | Did not say how `paper.txt` was made, so the line refs could not be reproduced. | - | Added: `pdftotext -layout`, arXiv v1, 38 pages. |

SKILL.md is 102 lines (was 100).

### B. Checked and found correct

Prompt template
- SKILL.md template, with `{THING}` = product, `{N}` = 100 and `{REQUIREMENTS}` = the three requirement sentences,
  is word-for-word the Chain of Thought prompt on p.12 (L478-491), checked by script after collapsing line wraps.
  The same text is in Appendix D (p.20, L759-778). Step line breaks match the PDF's layout.
- Base and CoT prompts in notes section 2 are word-for-word (p.12, L468-491).

SKILL.md numbers and quotes
- 35 prompts (L109, L198). Table 2 has 38 rows; minus the student pool and the two Girotra et al. pools leaves 35.
- 0.255 CoT, 0.377 base, 0.243 students (Table 2, p.11). "most diverse of the prompts": abstract, L33-34.
- N = 100 per run (L200-201). 40-80 words, `Name: description` (L489-491).
- "deemed the ideas bold enough without modification", ~15% removed (p.12, L493-495).
- Strongest 100-500, negligible by 750-800 (p.12, L497-500); "diminishing returns" (p.13, L505).
- ~1,200 ideas, increments of 30, history kept (p.9, L354-357). Continue in the same context (Appendix A, L655-656).
- Common ideas early; longer requests "could be beneficial" (Appendix B, p.18, L664-666).
- Persona and modifier figures: Steve Jobs 0.368 -> 0.371, 0.381, 0.387, 0.411, 0.397; Creative Entrepreneur 0.348 ->
  0.354, 0.354, 0.393, 0.400, 0.380; Entrepreneur 0.406 -> 0.368, 0.367, 0.390, 0.386, 0.392; Creative AI 0.359. Each
  matched to its Appendix D prompt, including which closing sentence belongs to which "Mod #".
- Tipping 0.374, turn off 0.375, emotional appeals 0.370, say please 0.383, HBR 0.387, Stanford 0.392, previous
  top ideas 0.403, cosine information 0.432. Significance "at ~0.01" (p.9, L376-377).
- "Diversity can be obtained by sacrificing idea quality." (p.15, L558). "human supervision" (p.16, L597).
  "might be GPT-4 specific", "likely to lead to another ranking" (p.15, L568-569).
- Hybrid brainstorming 0.393, 1x100 (L441, L1256). Identical at 0.8, sewing-kit example 0.82 (L273-274, L288-294,
  L317-320).
- Everything under "Our additions" is labeled as ours and none of it is presented as a finding.

paper-notes.md
- All 38 Table 2 values against p.11, and against the Appendix D "Cosine similarity" column.
- Every line ref in the file was opened and matched to its quote or fact (round 1 had spot-checked 19). 69 quoted
  passages were also checked by script against the extraction; all are verbatim. Three sit in table cells that
  the extraction splits across columns ("Lowest Cosine Add", its comment, "Almost identical") and were checked
  by eye.
- Model and settings (L344-346), CoT on gpt4-1106-preview and the unreported cross-checks (Appendix A, L650-659),
  metric and embedding model (L347-351), human baseline (L193-196, L237-238), hybrid brainstorming procedure
  (L205-211) and its 120-vs-40 mismatch (L209 vs L1286), opportunity-space estimate 3,700 / 4,700 and 13.8% /
  11.7% (L517-520), common ideas 30, 30, 25 of 1,200 (L669-689), all limitations (L535-571), section 8 citations.
- The 32% arithmetic: (0.377 - 0.255) / 0.377 = 32.4%. Not a figure in the paper, and the notes say so.
- SSRN id 4708466 resolves to this paper (search result; SSRN itself blocks automated fetches).

### C. Looked at and left alone

- "Don't stack extras into one prompt" and "What did not help" are headings we wrote over Table 2 numbers. The
  text under each gives the numbers and says where results were mixed or within noise, so nothing is overstated.
- Emotional appeals (0.370) is listed under "did not help" while Steve Jobs (0.368) is listed as a pooling option.
  Both are within about 0.01 of base. The notes already say this ("at the edge of the ~0.01").
- Group 1 in the paper's list says "seven successful ideas" (L215) while the printed Previous Top Ideas prompt
  has five. The skill does not use this, so it is not recorded in the notes.

### D. Not verified

- Figure 3 and Figure 4 readings are by eye from the rendered pages. The paper prints no data behind either plot.
