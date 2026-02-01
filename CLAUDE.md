# CLAUDE.md - Lobstr Agents

## Project Overview

**Lobstr Agents** — A Node.js tool that generates AI project intelligence reports using two collaborating AI agents.

- **Scout Agent** (claude-3-5-haiku): Web research specialist. Gathers intelligence via Anthropic API + web search.
- **Strategist Agent** (claude-sonnet-4): Brutal analyst. Scores projects and provides unfiltered assessments.

Output: Markdown reports saved to `reports/` folder.

## How to Run

```bash
node analyze.js "Project Name"
```

Example:
```bash
node analyze.js "Cursor AI"
```

Reports are saved to `reports/project-name-report.md`

## Environment Setup

Requires `ANTHROPIC_API_KEY` environment variable:

```bash
export ANTHROPIC_API_KEY="your-key-here"
```

Or create a `.env` file (don't commit this!).

## Agent Behavior Rules

### Scout Must:
- Search thoroughly — don't just summarize marketing pages
- Find GitHub stats, funding info, team backgrounds
- Look for Reddit/Twitter sentiment, not just press releases
- Cite specific sources for every claim
- Be skeptical of self-reported metrics

### Strategist Must:
- Be specific and contrarian — never generic
- Vary scores meaningfully (not everything is 65-75)
- Call out red flags others miss
- Disagree with Scout when warranted
- Give a clear yes/no recommendation at the end
- Say things nobody else is saying about the project

### Reports Should:
- Have scores that actually differentiate (30s for bad, 90s for great)
- Include specific evidence, not vague claims
- Be useful for making real investment/adoption decisions
- Be memorable — the one-liner should be quotable

## Code Style

- Simple Node.js with Anthropic SDK (@anthropic-ai/sdk)
- Keep it readable — no over-engineering
- Use streaming for real-time output
- Error messages should be helpful

## Common Mistakes to Avoid

- **Don't give generic scores** — If everything is 60-75, the scoring is useless
- **Don't hallucinate GitHub stats** — Always verify with web search
- **Don't make Strategist agree with everything** — The value is in contrarian takes
- **Don't summarize marketing copy** — Dig deeper than the landing page
- **Don't hedge recommendations** — "Would I bet on this?" needs a real answer
- **Don't skip the negatives** — Every project has weaknesses, find them
- **Don't use stale data** — Check for recent news (last 3-6 months)

## Git Worktrees

This project uses git worktrees for parallel development:

| Folder | Branch | Purpose |
|--------|--------|---------|
| `lobstr-agents` | main | Production code |
| `lobstr-agents-worktrees/agents-a` | prompt-tuning | Improving Scout/Strategist prompts |
| `lobstr-agents-worktrees/agents-b` | reports | Running reports (no code changes) |
| `lobstr-agents-worktrees/agents-c` | new-features | Building new features |

**Worktree B is special:** Use it exclusively for running reports. This keeps report generation separate from code changes, so you can run reports while still iterating on prompts in another worktree.

## File Structure

```
lobstr-agents/
├── analyze.js          # Main script
├── package.json        # Dependencies
├── reports/            # Generated reports (markdown)
│   └── html/           # HTML versions (if generated)
├── CLAUDE.md           # This file
└── .claude/commands/   # Slash commands
```

## Lessons Learned

<!-- Add mistakes and fixes here as they happen -->
<!-- Example: "2024-01-15: Strategist was giving 70 to everything - added explicit instruction to vary scores" -->
