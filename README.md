# agent-writing-skills

Three agent skills for long-form writing: a writing standard, an editing framework, and an interactive drafting workflow. Plain `SKILL.md` files — work in any agent that loads skills (pi, Codex, Claude Code, etc.).

## The three skills

| Skill | What it does | Best when |
|---|---|---|
| [`writing`](skills/writing/SKILL.md) | Enforces a technical long-form prose standard: voice, banned language, openings, reader-question structure, skimmability, titles, honesty rules | You want a draft written to a high bar in one shot |
| [`review`](skills/review/SKILL.md) | The Seven Sweeps editing framework: sequential single-dimension passes (clarity → voice → so-what → prove-it → …) plus quick word/sentence/paragraph checks | You have a draft and want it systematically improved, preserving the author's voice |
| [`interactive-writing`](skills/interactive-writing/SKILL.md) | Explore → shape → beats drafting workflow: mine raw fragments with the author, then grow the article block by block with the author picking the path | You want to sit with the agent and co-write, paragraph by paragraph |

## How they fit together

- **Quick drafts**: `writing` alone.
- **Serious pieces**: `interactive-writing` (collect fragments → shape them into an article), then `review` as the editing pass. Or `writing` → `review`.
- **Editing someone else's draft**: `review` alone.

## Install

Installable via the skills CLI:

```bash
npx skills add kripamishra/agent-writing-skills --skill writing --agent '*' -y
npx skills add kripamishra/agent-writing-skills --skill review --agent '*' -y
npx skills add kripamishra/agent-writing-skills --skill interactive-writing --agent '*' -y
```

Or copy manually (pi → `~/.pi/agent/skills/`, Codex → `~/.codex/skills/`):

```bash
cp -r skills/* ~/.pi/agent/skills/
cp -r skills/* ~/.codex/skills/
```

## Provenance

These skills are faithful adaptations of the best existing work in the open skills ecosystem. Full attribution and licenses in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

| Skill here | Derived from |
|---|---|
| `writing` | [getsentry/skills — blog-writing-guide](https://github.com/getsentry/skills) (Apache-2.0), de-branded |
| `review` | [coreyhaines31/marketingskills — copy-editing](https://github.com/coreyhaines31/marketingskills) (MIT), trimmed to long-form prose |
| `interactive-writing` | [mattpocock/skills — writing-fragments, writing-shape, writing-beats](https://github.com/mattpocock/skills) (MIT), bundled into one skill |
