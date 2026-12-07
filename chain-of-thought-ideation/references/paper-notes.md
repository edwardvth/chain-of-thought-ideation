# Paper notes: "Prompting Diverse Ideas: Increasing AI Idea Variance"

Lennart Meincke, Ethan Mollick, Christian Terwiesch. The Wharton School, January 2024.
- arXiv: https://arxiv.org/abs/2402.01727
- SSRN: https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4708466

**Setup.** GPT-4 generated new consumer product ideas for US college students, under $50. Each prompt was run as
10 sessions x 100 ideas. Diversity was measured as the average cosine similarity of the idea pool (lower = more
different). The baseline was ideas from a Wharton MBA class, pooled from separate students.

**Numbers (from the paper)**

| Pool | Cosine similarity (lower = more diverse) |
|---|---|
| Group of students | 0.243 |
| Chain of thought (gpt-4-1106-preview) | 0.255 |
| "Think like Steve Jobs" | 0.368 |
| Base prompt | 0.377 |
| Harvard Business Review creativity tips | 0.387 |
| Range across all GPT-4 prompts | 0.255 - 0.432 |

- Unique ideas the prompt could reach before repeating: about 3,700 (base) vs 4,700 (chain of thought).
- The chain-of-thought advantage was strongest between 100 and 500 ideas, and gone by about 750-800.
- About 15% of chain-of-thought runs skipped step 2 and were removed from the results.

**What the popular "32% better ideas" claim actually is.** 0.377 -> 0.255 is about a 32% drop in similarity.
That's a diversity gain. The paper did not score idea quality, so "32% better ideas" overstates it.

**Limits.** One domain (student products), one model family (GPT-4), and an automated diversity metric. Newer
models may behave differently; the method is cheap, so test it on your own task.
