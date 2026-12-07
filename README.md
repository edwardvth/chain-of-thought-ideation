# chain-of-thought-ideation

An agent skill (Claude Code / AgentSkills format) for brainstorming large pools of ideas that are actually
different from each other. It implements the three-step chain-of-thought (CoT) prompt from the Wharton working
paper *Prompting Diverse Ideas: Increasing AI Idea Variance* (Meincke, Mollick and Terwiesch, 2024).

Everything the skill states as a finding is backed by a verbatim quote, with page and line refs, in
`chain-of-thought-ideation/references/paper-notes.md`. Everything the skill adds on its own is kept in a
separate section and labeled as ours.

## The problem it addresses

Ask an LLM for 100 ideas and you tend to get variations on a handful of themes, and the same ideas come back on
the next run. The paper calls this low idea variance and tests 35 prompting strategies on GPT-4 to see which
ones produce the most diverse pool.

## The method

One conversation, three steps, in order, with each step's output written out:

1. **Titles only.** Generate a list of N ideas, short title only (the study used N = 100).
2. **Make them bolder and more different.** Go back through the list, judge whether the ideas are different and
   bold, and rewrite them as needed. No two ideas should be the same.
3. **Name and describe.** `Name: description`, 40 to 80 words per idea.

The prompt, verbatim from the paper with only the domain replaced by slots (the study's `{THING}` was
"product", its `{REQUIREMENTS}` described college students, a physical good, and a price of about USD 50 or
less, and its `{N}` was 100):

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

## What the paper found

Diversity was measured as the average pairwise cosine similarity of idea embeddings (lower means more diverse).

| Pool | Avg. cosine similarity |
|---|---|
| Plain GPT-4 prompt (baseline) | 0.377 |
| Chain-of-thought prompt (best of the 35 strategies) | 0.255 |
| Wharton MBA students (human benchmark) | 0.243 |

Other results the skill uses:

- In about 15% of runs the model skipped step 2, judging the ideas "bold enough without modification". The
  authors removed those runs, so the skill treats a skipped step 2 as a failed run.
- In one long continued session, CoT's advantage over the plain prompt was largest between about 100 and 500
  ideas and had mostly disappeared by about 750 to 800.
- Tipping, threats and emotional pleading landed within about 0.01 of the baseline. Saying please, pasting in
  HBR or Stanford brainstorming articles, and showing example ideas first all made pools *less* diverse.
- Pools made with different prompting strategies overlapped little, so the authors suggest combining smaller
  pools from different strategies.

## What the numbers do not show

- **Diversity is not quality.** The study measured how different ideas are from each other, not how good they
  are. The authors note that diversity "can be obtained by sacrificing idea quality". Whether a more diverse
  pool produces a better best idea is left to future research.
- **Narrow setting.** One domain (consumer products for college students, $50 or less), GPT-4 only, one
  automated similarity metric, a limited number of runs per prompt. The authors say the results "might be GPT-4
  specific" and that other domains are "likely to lead to another ranking". Using the method for content,
  names, business ideas, or with a different model is an extrapolation.
- **The "32%" figure** that circulates online is our own arithmetic, (0.377 - 0.255) / 0.377. The paper does
  not state it, and it describes a drop in similarity, not an improvement in idea quality.

## Our additions (not from the paper)

- **Step 4, shortlist.** Score the step 3 list against the user's real constraints and return the top 5 to 10
  with a one-line reason each. The paper has no evidence on how well a model selects ideas.
- **Show the step 2 changes** (count plus a few before/after examples), so a skipped step 2 is visible.
- **Merging runs.** Drop near-duplicates. The paper treated two ideas as identical at cosine similarity >= 0.8;
  judging by reading is our approximation when embeddings are not available.
- **Fact-check** any number, name or claim an idea depends on before it is used publicly.

## Install

Claude Code (personal skills):

```bash
git clone https://github.com/edwardvth/chain-of-thought-ideation.git
cp -r chain-of-thought-ideation/chain-of-thought-ideation ~/.claude/skills/
```

Then ask for a brainstorm ("give me 100 video ideas about X") or invoke the skill by name. Any agent that reads
AgentSkills-format `SKILL.md` files can use the same folder.

## Files

- `chain-of-thought-ideation/SKILL.md`: the skill (method, prompt template, rules, output format)
- `chain-of-thought-ideation/references/paper-notes.md`: the study's prompts, numbers, recommendations and
  limits, quoted with page and line refs
- `AUDIT.md`: claim-by-claim audit of the skill against the paper, one section per review round

## Citation

This skill is based on the following paper. Please cite it, not this repository, for any of the findings.

> Meincke, L., Mollick, E., & Terwiesch, C. (2024). *Prompting Diverse Ideas: Increasing AI Idea Variance*.
> Working paper, The Wharton School, University of Pennsylvania. arXiv:2402.01727.
> https://arxiv.org/abs/2402.01727 (also on SSRN: https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4708466)

```bibtex
@misc{meincke2024prompting,
  title         = {Prompting Diverse Ideas: Increasing AI Idea Variance},
  author        = {Meincke, Lennart and Mollick, Ethan and Terwiesch, Christian},
  year          = {2024},
  eprint        = {2402.01727},
  archivePrefix = {arXiv},
  primaryClass  = {cs.CY},
  url           = {https://arxiv.org/abs/2402.01727}
}
```

## License

The skill text in this repository is MIT licensed (see `LICENSE`). The paper is the work of its authors and is
not included here; the short quotations in the skill and notes are used for commentary and attribution. This
project is not affiliated with or endorsed by the authors or the Wharton School.
