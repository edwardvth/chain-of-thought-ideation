# chain-of-thought-ideation

An agent skill (Claude Code / AgentSkills format) for brainstorming lots of genuinely different ideas, based on
Wharton's study *Prompting Diverse Ideas: Increasing AI Idea Variance* (Meincke, Mollick, Terwiesch 2024).

The study's method: titles only first, then a pass that makes them bolder and more different, then the
descriptions. The study measured how different the ideas are, not how good they are. The skill adds a shortlist
step and a few running rules of its own, kept apart from the study's findings and labeled as ours.

## Install

Claude Code (personal skills):

```bash
git clone https://github.com/edwardvth/chain-of-thought-ideation.git
cp -r chain-of-thought-ideation/chain-of-thought-ideation ~/.claude/skills/
```

Then ask for a brainstorm ("give me 100 video ideas about X") or call the skill by name.

## Files

- `chain-of-thought-ideation/SKILL.md`: the skill (method, prompt template, rules, output format)
- `chain-of-thought-ideation/references/paper-notes.md`: the study's prompts, numbers, recommendations and limits, quoted with line refs
- `AUDIT.md`: claim-by-claim audit of the skill against the paper, per round
