---
name: chain-of-thought-ideation
description: Brainstorm many genuinely different ideas (business, product, content, video topics, names, angles) with the 3-step chain-of-thought method from Wharton's "Prompting Diverse Ideas" study. Use when asked to brainstorm, ideate, find business ideas, list video/post topics, or when AI ideas keep coming out samey.
---

# Chain-of-thought ideation

One-shot "give me ideas" prompts collapse onto the same handful of safe ideas. Splitting the job into three
forced steps spreads them out. In Wharton's test (Meincke, Mollick, Terwiesch 2024, GPT-4, 35 prompts compared),
this was the most diverse prompt they found and came close to a pool of ideas from real humans.

## The method (do every step, in order)

1. **Volume, titles only.** Generate N ideas (default 100) as short titles. No descriptions yet.
2. **Push them apart.** Go back through the whole list. Check whether the ideas are different and bold. Rewrite any
   that are safe, obvious, or close to another one. No two ideas may be the same. This step is not optional.
3. **Only now, flesh out.** Give each idea a name and a 40-80 word description in the form `Name: description`.

Then (our addition, not part of the study):

4. **Shortlist.** Score against the user's real constraints (budget, skills, time, audience, rules they've set) and
   return the top 5-10 with one line on why each beat the rest. Keep the full list available on request.

## Prompt template

Fill in `{TASK}` and `{CONSTRAINTS}`. This is the study's wording, generalized.

```
{TASK} with the following requirements: {CONSTRAINTS}
The ideas are just ideas. They need not exist yet, nor be clearly feasible.

Follow these steps. Do each step, even if you think you do not need to.
First, generate a list of {N} ideas (short title only).
Second, go through the list and determine whether the ideas are different and bold. Modify the ideas as needed
to make them bolder and more different. No two ideas should be the same. This is important!
Next, give the ideas a name and combine it with a description. The name and idea are separated by a colon and
followed by a description. Express each idea as a paragraph of 40-80 words. Do this step by step!
```

## Rules for running it

- **Make step 2 visible.** In the study, about 15% of runs skipped step 2 ("already bold enough") and were thrown
  out. Show the before/after of step 2, or at least the count of ideas changed. If almost nothing changed, redo it.
- **Keep the constraints concrete.** Audience, price, format, channel, what's off-limits. Vague asks give vague ideas.
- **Big lists need several runs.** The diversity advantage held up to roughly 750 total ideas, then faded as the
  idea space ran dry. For more than ~200 ideas, run several sessions and dedupe by meaning, not wording.
- **Diversity is not quality.** The study measured how different the ideas were, not how good. Step 4 and a human
  pick are where quality comes from.
- **Facts inside ideas still need checking.** Any number, name or claim an idea leans on gets verified against a
  primary source before it goes into anything public.

## Output format

- Step 1 list (collapsed or summarized if long)
- Step 2: count of ideas changed, plus a few before -> after examples
- Step 3: full named list
- Step 4: shortlist with reasons

See `references/paper-notes.md` for the study's numbers and what they do and don't show.
