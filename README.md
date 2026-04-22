# /evaluate-idea

A Claude Code skill that stress-tests product, feature, or startup ideas before you commit to building them. Runs an idea through eight phases and lands on a single clear next step.

## Attribution

**Phase 2 (the "Thinking in Four Directions" framework) is Jaclyn Konzelmann's work**, from her post ["Is Your Idea Big Enough? A Framework I Keep Coming Back To"](https://blog.jaclynkonzelmann.com/p/is-your-idea-big-enough-a-framework). The four directions (Backwards, Forwards, Deeper, Up & Out) and the framing questions that make the phase actually useful come from her. Read the original before running the skill.

Phase 8 (the three artifacts that should precede a PRD: vision deck, strategy doc, prototype) also comes from her writing.

Everything else in the skill (phases 1, 3, 4, 5, 6, 7, the social-proof web search, the contrarian check, the expansion map, optional vault integration) is my own extension.

## What the skill does

Given an idea (passed as an argument or typed after invocation), the skill runs eight phases in order:

| Phase | Purpose | Source |
|---|---|---|
| 1. Understand the Idea | Clarify what, who, problem, state | mine |
| 2. Four Directions | Backwards, Forwards, Deeper, Up & Out | Jaclyn Konzelmann |
| 3. Social Proof | Web-search Reddit, HN, Product Hunt, app store reviews for real demand signals | mine |
| 4. Why Shouldn't I Pursue This? | Market saturation, timing, effort vs. impact, personal fit | mine |
| 5. The Verdict | Size assessment, overall call, biggest blind spot | mine |
| 6. Expansion Map | Quick wins, high-impact bets, watch list | mine |
| 7. Recommended Next Step | A single "start here" action | mine |
| 8. Three Artifacts (opt-in) | Vision deck, strategy doc, prototype | Jaclyn Konzelmann |

Phase 2 and Phase 8 in `SKILL.md` contain only the section scaffolding, not the framework content itself. That's on purpose, to preserve attribution. Read Jaclyn's post for the substance.

## Installation

Clone the repo and copy `SKILL.md` into your Claude Code commands directory:

```bash
git clone https://github.com/<your-username>/evaluate-idea.git
cp evaluate-idea/SKILL.md ~/.claude/commands/evaluate-idea.md
```

Or into the skills directory:

```bash
mkdir -p ~/.claude/skills/evaluate-idea
cp evaluate-idea/SKILL.md ~/.claude/skills/evaluate-idea/
```

Restart Claude Code. The slash command `/evaluate-idea` will be available.

## Usage

```
/evaluate-idea should I build a screen time accountability app?
```

Or invoke without an argument and the skill will ask you to describe your idea first.

## Optional: Vault Integration

The skill has two opt-in sections near the top of `SKILL.md` that save every evaluation to a note vault and update a Map of Content index. They're Obsidian-friendly (YAML frontmatter, inline hashtags, wikilinks) but work with any markdown-based setup.

To enable: set your own paths in the `Vault path` and `Index path` placeholders in `SKILL.md`. To disable: delete those two sections and the skill will just run the evaluation inline.

## Why I built this

I kept reading great PM frameworks and doing nothing with them. Screenshots in a Notion doc, voice memos, content that never turned into action. Turning a framework into a slash command means I run it every time I need it, not once.

If you read something good this week, try turning it into a slash command before you close the tab.

## License

MIT. See [LICENSE](LICENSE).
