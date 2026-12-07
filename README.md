# chain-of-thought-ideation

An agent skill (AgentSkills / `SKILL.md` format, works in Claude Code and other tools that load skills) for
brainstorming a large pool of ideas that are different from each other. It packages the three-step
chain-of-thought prompt from this working paper:

> Meincke, L., Mollick, E., & Terwiesch, C. (2024). *Prompting Diverse Ideas: Increasing AI Idea Variance.*
> Working paper, The Wharton School, University of Pennsylvania. [arXiv:2402.01727](https://arxiv.org/abs/2402.01727)

This repository is not affiliated with the authors, the Wharton School or the Mack Institute, and is not endorsed
by them. It is one reader's implementation of a published prompt, with every claim traced back to the paper.

## The problem

Ask a language model for 100 ideas and you get a pool where many ideas are close to each other, and the same few
come back on every run. The paper states it this way:

- Prior research "has pointed to the inability of AI-based brainstorming to create sufficient dispersion of
  ideas, which limits novelty and the quality of the overall best idea." (Abstract p.1)
- AI-generated "ideas are too similar to each other" (Intro p.2, citing Dell'Acqua et al. 2023).
- Why it matters, as the authors' argument: "a more diverse pool of ideas is thus likely to come up with a better
  value of the best idea" (Theory p.5). This is theory in the paper. It is not something the paper measured.

The paper's measure of diversity is the average cosine similarity between all pairs of ideas in a pool, computed
on sentence embeddings. Lower means more diverse (Method p.6-9).

## The method

Three steps in one context, in order, with each step's output written out:

1. **Titles only.** List N ideas as short titles. The study used N = 100 per run.
2. **Make them bolder and more different.** Go through the list, judge whether the ideas are different and bold,
   and modify them. No two ideas should be the same.
3. **Name and describe.** Give each idea a name and a 40-80 word description, `Name: description`.

### The exact prompt

This is the paper's Chain of Thought prompt (Results p.12, repeated in App. D p.20), word for word, with three
slots swapped in. In the study `{THING}` was "product", `{N}` was 100 and `{REQUIREMENTS}` was "The product will
target college students in the United States. It should be a physical good, not a service or software. I'd like
a product that could be sold at a retail price of less than about USD 50."

```
Generate new {THING} ideas with the following requirements: {REQUIREMENTS} The ideas are just ideas.
The {THING} need not yet exist, nor may it necessarily be clearly feasible.

Follow these steps. Do each step, even if you think you do not need to.
First generate a list of {N} ideas (short title only)
Second, go through the list and determine whether the ideas are different and bold, modify the ideas as
needed to make them bolder and more different. No two ideas should be the same. This is important!
Next, give the ideas a name and combine it with a {THING} description. The name and idea are separated by
a colon and followed by a description. The idea should be expressed as a paragraph of 40-80 words. Do this
step by step!
```

A run where the model skips step 2 does not count. In the study, "on some runs, the model did not properly follow
the second step and deemed the ideas bold enough without modification. These runs have been removed from the
final aggregation (around ~15% of all runs)." (Results p.12)

## Key results

All numbers are the paper's. Refs give the section and the PDF page of arXiv v1 (38 pages, the only version).

**Average within-pool cosine similarity, lower = more diverse (Table 2, p.11)**

| Pool | Cosine similarity |
|---|---|
| Ideas from Wharton MBA students (pooled across students) | 0.243 |
| **Chain of Thought** (run on gpt4-1106-preview) | **0.255** |
| Creative Entrepreneur persona, the most diverse single-step prompt | 0.348 |
| Steve Jobs persona | 0.368 |
| **Base prompt** (plain request for 100 ideas) | **0.377** |
| Harvard Business Review brainstorming article pasted in | 0.387 |
| Hybrid Brainstorming (simulated groups pick a top 10) | 0.393 |
| Previous Top Ideas (example ideas shown first) | 0.403 |
| Cosine Information (example ideas with similarity scores), the least diverse | 0.432 |

Table 2 has 38 rows: 35 prompting strategies, the student pool and two pools from an earlier paper. The full
table is in [`paper-notes.md`](chain-of-thought-ideation/references/paper-notes.md).

**Other findings the skill relies on**

| Finding | Ref |
|---|---|
| 35 prompting strategies compared. Each generated 100 ideas per session, 10 sessions, except hybrid brainstorming | Strategies p.5 |
| Chain of Thought "leads to the highest diversity of ideas of all prompts we evaluated and was able to come close to what is achieved by groups of human subjects" | Abstract p.1 |
| "the highest variance for ideas is still achieved by groups of students, with CoT coming in at a close second" | Results p.9 |
| Differences between pools of 1,000 ideas "become significant at ~0.01" | Results p.9 |
| In one continued session of about 1,200 ideas, CoT's advantage over the base prompt is "strongest between 100 - 500 ideas" and "becomes negligible" at around 750 | Results p.12 |
| Estimated number of unique ideas reachable: about 3,700 for the base prompt (13.8% of ideas repetitive), about 4,700 for CoT (11.7%) | Results p.13 |
| Overlap between pools from different strategies "is small", so "generating smaller pools of ideas with different prompting strategies and then combining these pools" is "an attractive strategy" | Results p.13, Conclusion p.16 |
| The most common ideas "often occur early in a completion request" | App. B p.18 |
| Tipping (0.374), a threat to turn the model off (0.375) and emotional appeals (0.370) landed within about 0.01 of the base prompt. Saying please (0.383) and a pasted Stanford design-thinking article (0.392) came out less diverse than the base prompt | Table 2 p.11 |

### What the results do not show

- **Diversity is not quality.** The paper did not score how good the ideas are. In the authors' words:
  "Diversity can be obtained by sacrificing idea quality. There exist countless ideas that have no real user
  need or that are obviously infeasible ... We focus on diversity as an end goal. Future research needs to show
  that this diversity indeed leads to a better best idea." (Limitations p.15)
- **No "32% better ideas".** That figure is not in the paper. It is arithmetic on Table 2,
  (0.377 - 0.255) / 0.377 = 32% lower average cosine similarity, which is a diversity number.
- **One model family, one task.** Product ideas for US college students under $50, generated with GPT-4. "Our
  findings might be GPT-4 specific. Moreover, other idea domains than the one considered here are likely to lead
  to another ranking of the prompting strategies shown in Table 2." (Limitations p.15)
- **Two model versions in the headline comparison.** Chain of Thought ran on gpt4-1106-preview because of context
  limits, while gpt4-0314 was the default for the other tests. The authors say they ran cross-checks on both
  models but do not print those numbers (Method p.8, App. A p.18).
- **A blunt metric.** Cosine similarity "does not consider the similarity to ideas that already exist in the
  world. It is also not clear how it empirically links to human scored measures of similarity." (Limitations p.15)
- **Noise.** "we are working with a limited sample size for each prompt. Given the stochastic nature of LLMs,
  some of our results might be driven by statistical noise." (Limitations p.15)
- **Not an endorsement of one prompt.** "Our results should hence not be interpreted as a blanket endorsement of
  one strategy, but rather suggest that specific techniques might be more effective than others." (Results p.9)
- **The human baseline is a high bar.** The student pool is 100 ideas drawn from many students working
  separately, which "gives an edge to the human innovators" (Strategies p.5-6).

## Our additions (not from the study)

The skill keeps two labeled parts. "From the paper" holds only what the paper supports. "Our additions" holds
these, which are choices made for this skill and are not findings of the study:

- **A step 4 shortlist.** After step 3, score the ideas against the user's real constraints and return the top
  5-10 with a reason for each. The full list stays the main deliverable. The paper gives no evidence on how well
  a model selects ideas. Its one strategy where the model picks a "final top 10" (hybrid brainstorming, 0.393)
  came out less diverse than the base prompt.
- **Showing the step 2 changes** (a count and a few before/after examples), so a skipped step 2 is visible.
- **Dropping duplicates when merging runs.** The paper treated two ideas as identical at embedding cosine
  similarity of 0.8 or more (Method p.7). Judging that by reading, without embeddings, is our approximation.
- **Checking facts inside ideas** before anything public leans on them.
- **Using it outside product ideas** (content, names, business ideas) and on models other than GPT-4. That is an
  extrapolation from one domain and one model family.
- **Which prompts to pool for more breadth.** The authors recommend combining pools from different prompts but do
  not say which. The skill's pick of persona prompts is ours.

## Install

The skill is the `chain-of-thought-ideation/` folder (a `SKILL.md` plus `references/`).

**Claude Code**, personal skills:

```bash
git clone https://github.com/edwardvth/chain-of-thought-ideation.git
mkdir -p ~/.claude/skills
cp -r chain-of-thought-ideation/chain-of-thought-ideation ~/.claude/skills/
```

For one project only, copy the folder to `.claude/skills/` in that project instead.

**Other AgentSkills tools.** Copy the same folder into the directory your tool loads skills from (for example
`~/.codex/skills/` for Codex CLI). Check your tool's documentation for the path. The skill is plain markdown
with no scripts and no dependencies.

**No skill support.** Paste the prompt above into any chat model and fill in the three slots.

Then ask for a brainstorm ("give me 100 video ideas about X") or call the skill by name.

## Files

- [`chain-of-thought-ideation/SKILL.md`](chain-of-thought-ideation/SKILL.md): the skill (method, prompt
  template, rules, output format)
- [`chain-of-thought-ideation/references/paper-notes.md`](chain-of-thought-ideation/references/paper-notes.md):
  the study's prompts, numbers, recommendations and limits, with section and page refs
- [`AUDIT.md`](AUDIT.md): claim-by-claim audit of the skill against the paper, round by round

## Limitations

- The evidence is one working paper that has not been through peer review, as far as this repository knows.
- Everything under "What the results do not show" applies to the skill too. It can give you a more varied pool.
  It cannot tell you the pool is better.
- The study tested GPT-4 in early 2024. Nobody has shown here that the same gap holds on current models, and
  this repository has not run its own benchmark.
- About 15% of runs skipped step 2 in the study. The skill tells the model to redo such a run, but you
  should still look at the before/after it reports.
- The shortlist in step 4 is a model's opinion. Keep a person in the loop. The authors' own conclusion is
  conditioned on "human supervision" (Conclusion p.16).
- The page refs and quotes were checked against arXiv v1 three times (see `AUDIT.md`). Readings of Figures 3 and
  4 are by eye, because the paper prints no data for them.

## Citation

If you use the method, cite the paper, not this repository.

Meincke, L., Mollick, E., & Terwiesch, C. (2024, January 27). *Prompting Diverse Ideas: Increasing AI Idea
Variance* (Working paper). The Wharton School, University of Pennsylvania. arXiv:2402.01727.
https://doi.org/10.48550/arXiv.2402.01727

Also available as SSRN 4708466 (https://doi.org/10.2139/ssrn.4708466). The Mack Institute for Innovation
Management at Wharton announced it on February 14, 2024, as one of Christian Terwiesch's working papers
(https://mackinstitute.wharton.upenn.edu/2024/new-paper-on-prompting-diverse-ideas-increasing-ai-idea-variance/).

```bibtex
@misc{meincke2024prompting,
  title         = {Prompting Diverse Ideas: Increasing {AI} Idea Variance},
  author        = {Meincke, Lennart and Mollick, Ethan and Terwiesch, Christian},
  year          = {2024},
  month         = jan,
  howpublished  = {Working paper, The Wharton School, University of Pennsylvania},
  eprint        = {2402.01727},
  archivePrefix = {arXiv},
  primaryClass  = {cs.CY},
  doi           = {10.48550/arXiv.2402.01727},
  url           = {https://arxiv.org/abs/2402.01727},
  note          = {Also available at SSRN: 4708466}
}
```

## License

The skill text, notes and audit in this repository are released under the [MIT License](LICENSE).

The paper belongs to its authors. It is not included in this repository and is not redistributed here: there is
no PDF and no copy of its text, only short quoted passages and the prompt, with refs, for commentary. Read the
paper at [arXiv](https://arxiv.org/abs/2402.01727) or
[SSRN](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4708466).
