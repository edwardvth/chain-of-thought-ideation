---
name: chain-of-thought-ideation
description: Brainstorm many different ideas (business, product, content, video topics, names, angles) with the 3-step chain-of-thought prompt from Wharton's "Prompting Diverse Ideas" study (Meincke, Mollick, Terwiesch 2024). Use when asked to brainstorm, ideate, find business ideas, list video/post topics, or when AI ideas keep coming out samey.
---

# Chain-of-thought ideation

Pools of LLM-generated ideas are too similar to each other, and the same few ideas keep recurring across runs.
In Meincke, Mollick and Terwiesch (2024), a three-step chain-of-thought (CoT) prompt gave the most diverse idea
pool of the 35 GPT-4 prompts they compared: average cosine similarity 0.255, against 0.377 for the plain prompt
and 0.243 for a pool of ideas from Wharton MBA students (lower = more diverse).

Everything under "From the paper" is backed by a quote in `references/paper-notes.md`. Everything under
"Our additions" is not a finding of the study.

## From the paper

### The three steps (one context, in order, each step's output written out)

1. **Titles only.** Generate a list of N ideas, short title only. The study used N = 100 per run.
2. **Make them bolder and more different.** Go through the list, judge whether the ideas are different and bold,
   and modify them as needed. No two ideas should be the same.
3. **Name and describe.** Give each idea a name and a description, `Name: description`, 40-80 words each.

### Prompt

The study's wording, verbatim, with only the domain swapped for slots. Their `{THING}` was "product"; their
`{REQUIREMENTS}` were three concrete sentences (target customer, physical good not service/software, retail
price under about USD 50); their `{N}` was 100.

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

### Rules the paper supports

- **A run that skips step 2 does not count.** In about 15% of runs the model "deemed the ideas bold enough
  without modification"; the authors removed those runs. Do the same: discard the run and redo it.
- **How many ideas.** 100 per run is what was tested. In one continued session, CoT's edge over the plain prompt
  was strongest between 100 and 500 ideas and negligible by about 750-800. The paper names no ideal number; it
  shows diminishing returns. Past ~750 ideas in one session, CoT is not buying anything over a plain prompt.
- **Long lists: continue the same session.** For ~1,200 ideas the authors generated in increments of 30 with
  all earlier ideas kept in context, and restated the target market as they went, because in earlier tests
  without that the ideas "became less and less relevant". If output is cut off, continue in the same context;
  don't restart.
- **The most common ideas come early in a fresh request.** The authors suggest longer, more exhaustive requests
  for this reason. Expect repeats across fresh runs.
- **For more breadth, pool runs that use different prompts.** Overlap between pools from different strategies
  was small, so the authors call generating smaller pools with different prompting strategies and combining
  them "an attractive strategy". They do not say which prompts to combine and did not score a combined pool.
  Our pick, from their table, is the bare persona openers that scored below the plain prompt (0.377): "You are
  an extremely creative entrepreneur looking to generate new {THING} ideas." (0.348), "You are an AI looking
  to..." (0.359), "You are Steve Jobs looking to..." (0.368). Run each as its own pool, then combine.
- **Don't stack extras into one prompt.** CoT combined with a persona was not tested. Where the study stacked
  modifiers onto a persona ("most novel ideas the world has ever seen", "extremely important that these ideas
  be good", "diverse and bold"), results were mixed: Steve Jobs 0.368 -> 0.371-0.411 and creative entrepreneur
  0.348 -> 0.354-0.400 got no better or worse, plain entrepreneur 0.406 -> 0.367-0.392 got better. No stacked
  variant beat the bare creative-entrepreneur prompt.
- **What did not help in the study.** Tipping (0.374), threatening to turn the model off (0.375) and emotional
  pleading (0.370) landed within ~0.01 of the plain prompt, which is about the size of difference the authors
  say is needed for significance. Saying please (0.383), pasting an HBR brainstorming article (0.387) or a
  Stanford design-thinking article (0.392), showing example ideas first (0.403), and showing example ideas
  with their similarity scores (0.432) all came out less diverse than the plain prompt.
- **Diversity is not quality.** "Diversity can be obtained by sacrificing idea quality." The study measured how
  different ideas are, not how good; whether more diversity yields a better best idea is left to future
  research. Never describe the output as "better ideas" on the strength of this paper.
- **Keep a human in the loop.** The authors' conclusion is conditioned on "human supervision".
- **Scope.** One domain (products for US college students under $50), GPT-4 only, one automated similarity
  metric, a limited number of runs per prompt. The authors say results "might be GPT-4 specific" and that
  other domains are "likely to lead to another ranking" of prompts. Using this for content, names or business
  ideas, on a different model, is an extrapolation. Say so if asked how strong the evidence is.

## Our additions (not from the study)

- **Step 4, shortlist.** After step 3, score against the user's real constraints (budget, skills, time,
  audience, rules they've set) and return the top 5-10 with one line on why each was picked. The full step 3
  list stays the main deliverable. The paper gives no evidence on how well a model selects ideas, and its one
  strategy where the model picks a "final top 10" (hybrid brainstorming, 0.393) came out less diverse than the
  plain prompt.
- **Show the step 2 changes.** Report how many titles changed, with a few before -> after examples. This is how
  to tell a skipped step 2, which the paper treats as a failed run.
- **Merging runs.** Drop ideas that match one already in the pool. The paper counted two ideas as identical at
  embedding cosine similarity >= 0.8 (example: two differently named clothing-repair kits at 0.82). Without
  embeddings, judging "same need, same solution" by reading is our approximation of that.
- **Facts inside ideas get checked.** Any number, name or claim an idea leans on is verified against a primary
  source before it goes into anything public.

## Output format (ours)

- Step 1 titles (collapsed or summarized if long)
- Step 2: count of titles changed, plus a few before -> after examples
- Step 3: full `Name: description` list
- Step 4: shortlist with reasons, labeled as a pick, not as a study-backed ranking
