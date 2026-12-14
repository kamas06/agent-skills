# agent-skills

My agent skills for GitHub Copilot (CLI and VS Code), and anything else that reads
`SKILL.md`. Each skill lives in its own folder under `skills/`.

## Skills

| Skill | Say | What it does |
| --- | --- | --- |
| [`council`](skills/council/SKILL.md) | `council` or `council N` | Sends the same read-only review to several flagship models in parallel (default: Claude Opus 5.5 and GPT-6.1 Sol, both on high). Fixes real findings and runs fresh rounds until every member scores N/10 (default 9). Then writes a "Council review" score table into the PR description. If you run it on a plan or decision instead of code, you get agree/clash/recommendation without scores. |

## Install

Copy the skill folders into your personal Copilot skills folder. Both Copilot CLI
and VS Code read them from there.

```powershell
# Windows
Copy-Item -Recurse -Force .\skills\* "$HOME\.copilot\skills\"
```

```bash
# macOS / Linux / WSL
cp -R skills/* ~/.copilot/skills/
```

Then restart Copilot CLI (or run `/skills reload`) and check `/skills list`.

**council: before the first run:** open `/model`, copy the exact model IDs, and fix the
"Council config" table at the top of `SKILL.md` if they differ.

**VS Code:** use Agent mode with the most expensive council model as the chat
model, and enable Run Subagent (`agent/runSubagent`) under Configure Tools.

**Check it's really cross-model:** each member reports its model, and the
Copilot UI shows which model each subagent ran on. If they all ran on the
session model, your Copilot version isn't honouring the per-call model. In that
case, add one small `~/.copilot/agents/council-<name>.agent.md` per member with
`model: <id>` set, and tell the skill to call those agents.

## Other LLM councils

- [karpathy/llm-council](https://github.com/karpathy/llm-council): the original.
  A local web app that asks several models through OpenRouter, has them rank
  each other anonymously, and a chairman model writes the final answer.
- [t3dotgg/tstack](https://github.com/t3dotgg/tstack): Theo's skills. `council`
  (three providers, scored rounds) is what this repo ports. The repo also has
  `sol-loop`, `full-send` and the PR skills.
- [aiwithremy/claude-skills-llm-council](https://github.com/aiwithremy/claude-skills-llm-council):
  Ole Lehmann's persona council (Contrarian, First Principles, Expansionist,
  Outsider, Executor, and a Chairman), all in one lightweight SKILL.md.
  [Raw SKILL.md](https://raw.githubusercontent.com/aiwithremy/claude-skills-llm-council/main/SKILL.md)
- [tenfoldmarc/llm-council-skill](https://github.com/tenfoldmarc/llm-council-skill):
  the same five advisors, with an HTML report and a markdown transcript.
- [gcpdev/llm-council-skill](https://github.com/gcpdev/llm-council-skill): Claude
  brainstorms with ChatGPT and Gemini before planning. Needs OpenAI and Gemini
  API keys.

## Credit

`council` is adapted from Theo Browne's [tstack](https://github.com/t3dotgg/tstack)
(MIT). The idea comes from Andrej Karpathy's LLM Council.
