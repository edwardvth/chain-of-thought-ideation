# chain-of-thought-ideation

An agent skill (Claude Code / AgentSkills format) for brainstorming lots of genuinely different ideas, based on
Wharton's study *Prompting Diverse Ideas: Increasing AI Idea Variance* (Meincke, Mollick, Terwiesch 2024).

The method: titles only first, then force a pass that makes them bolder and more different, then write the
descriptions, then shortlist.

## Install

Claude Code (personal skills):

```bash
git clone https://github.com/edwardvth/chain-of-thought-ideation.git
cp -r chain-of-thought-ideation/chain-of-thought-ideation ~/.claude/skills/
```

Then ask for a brainstorm ("give me 100 video ideas about X") or call the skill by name.

## Files

- `chain-of-thought-ideation/SKILL.md`: the skill (method, prompt template, rules, output format)
- `chain-of-thought-ideation/references/paper-notes.md`: the study's numbers and limits
