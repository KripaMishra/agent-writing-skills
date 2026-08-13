# agent-writing-skills

Three agent skills for long-form writing: a writing standard, an editing framework, and an interactive drafting workflow. Plain `SKILL.md` files — work in any agent that loads skills (pi, Codex, Claude Code, etc.).

## The three skills

| Skill | What it does | Best when |
|---|---|---|
| [`write-docs`](skills/write-docs/SKILL.md) | Enforces a technical long-form prose standard: voice, banned language, openings, reader-question structure, skimmability, titles, honesty rules | You want a draft written to a high bar in one shot |
| [`review-docs`](skills/review-docs/SKILL.md) | The Seven Sweeps editing framework: sequential single-dimension passes (clarity → voice → so-what → prove-it → …) plus quick word/sentence/paragraph checks | You have a draft and want it systematically improved, preserving the author's voice |
| [`write-interactive`](skills/write-interactive/SKILL.md) | Explore → shape → beats drafting workflow: mine raw fragments with the author, then grow the article block by block with the author picking the path | You want to sit with the agent and co-write, paragraph by paragraph |

## How they fit together

- **Quick drafts**: `write-docs` alone.
- **Serious pieces**: `write-interactive` (collect fragments → shape them into an article), then `review-docs` as the editing pass. Or `write-docs` → `review-docs`.
- **Editing someone else's draft**: `review-docs` alone.

## Install

Installable via the skills CLI:

```bash
npx skills add kripamishra/agent-writing-skills --skill write-docs --agent '*' -y
npx skills add kripamishra/agent-writing-skills --skill review-docs --agent '*' -y
npx skills add kripamishra/agent-writing-skills --skill write-interactive --agent '*' -y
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
| `write-docs` | [getsentry/skills — blog-writing-guide](https://github.com/getsentry/skills) (Apache-2.0), de-branded |
| `review-docs` | [coreyhaines31/marketingskills — copy-editing](https://github.com/coreyhaines31/marketingskills) (MIT), trimmed to long-form prose |
| `write-interactive` | [mattpocock/skills — writing-fragments, writing-shape, writing-beats](https://github.com/mattpocock/skills) (MIT), bundled into one skill |
