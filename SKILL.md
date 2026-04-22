---
name: evaluate-idea
description: Evaluate whether a product/feature/startup idea is big enough using the "Thinking in Four Directions" framework. Stress-tests ideas by exploring backwards, forwards, deeper, and up & out. Use when the user wants to evaluate, pressure-test, or expand an idea.
user-invocable: true
argument-hint: "[idea to evaluate]"
---

Evaluate the given idea using the **"Thinking in Four Directions"** framework (adapted from Jaclyn Konzelmann's post, "Is Your Idea Big Enough? A Framework I Keep Coming Back To", https://blog.jaclynkonzelmann.com/p/is-your-idea-big-enough-a-framework). The goal is to determine whether the idea is big enough, and to reveal the full landscape of opportunity before committing to a path.

If no idea is provided as an argument, ask the user to describe their idea before proceeding.

---

## Optional: Save Output to a Vault

*(This section is opt-in. Delete it if you don't use a note vault. Otherwise, set your vault path below and the skill will save each evaluation there.)*

**Vault path**: `<SET YOUR OWN PATH, e.g. ~/Vault/Ideas/Idea Evaluation/>`

If a vault path is configured, save the full evaluation as a `.md` file in that directory.

**File naming**: Use the idea name in kebab-case with the current date, e.g. `screen-time-app-2026-04-09.md`. If a file with the same name already exists, append a version number (e.g. `-v2`).

**File format**: The saved file should contain the full evaluation output from all phases, formatted as clean markdown with a YAML frontmatter block (Obsidian-compatible):

```yaml
---
idea: "[Idea name]"
date: "[YYYY-MM-DD]"
verdict: "[Too small / Right-sized / Potentially huge]"
biggest_blind_spot: "[One-line summary]"
tags:
  - idea-evaluation
  - [domain tags: e.g. restaurants, health, productivity]
  - [form tags: e.g. app-idea, consumer-app, mobile-app, web-app]
  - [tech tags if relevant: e.g. llm-application, location-based, ai-powered]
  - [verdict tag: too-small | right-sized | potentially-huge]
---
```

**Tags**: Always include `idea-evaluation` plus 5 to 8 specific tags covering domain, form factor, relevant tech, and the verdict. Use kebab-case.

**Inline hashtags**: Directly under the frontmatter, repeat the tags as inline hashtags on one line (e.g. `#idea-evaluation #app-idea #restaurants ...`) so Obsidian's tag pane picks them up reliably.

**Backlinks (Obsidian)**: Immediately after the H1 title, add a `**Related**:` line with Obsidian-style wikilinks. Include:
- A link back to the folder's index note
- A link to a "Four Directions Framework" note if you keep one
- Any active projects in the vault that share domain, audience, or tech with this idea (only link projects with a genuine connection, don't force unrelated links)

Confirm the file path to the user after saving.

---

## Optional: Update an Ideas Index

*(Also opt-in. Skip if you don't keep an index.)*

**Index path**: `<SET YOUR OWN PATH, e.g. ~/Vault/Ideas/00 - Idea Evaluation Index.md>`

If an index path is configured, update it after saving the evaluation:

1. **Read the current index file** to see its structure.
2. **Add a new bullet** under the section that matches the idea's verdict (`### Potentially Huge`, `### Right-Sized`, `### Too Small`, or `### Discarded`). Preserve existing order.
3. **Bullet format**, match the existing style:
   ```markdown
   - [[<filename-without-extension>|<Short Display Name>]] *(YYYY-MM-DD)* — **Blind spot**: <one-line blind spot from the evaluation>.
   ```
4. **Do not rewrite other sections**, only insert the new bullet.

After updating, mention both files in the confirmation to the user.

---

## Phase 1: Understand the Idea

Before evaluating, make sure you have enough context. Ask the user (if not already clear):

1. **What's the idea?** the feature, product, or problem space
2. **Who is it for?** target user or audience
3. **What problem does it solve?** the core need
4. **Where is it now?** is this greenfield (new) or brownfield (existing product)?

Keep this brief, 2 to 4 questions max. If the idea description is rich enough, skip straight to Phase 2.

---

## Phase 2: Four Directions

> The full framework (framing questions, guidance, and the deeper reasoning for each direction) belongs to Jaclyn Konzelmann. Read the original post before running this skill so this phase has real substance: https://blog.jaclynkonzelmann.com/p/is-your-idea-big-enough-a-framework

Evaluate the idea from all four directions, applying the questions and prompts from Jaclyn's post to the user's specific idea.

### 1. Backwards

### 2. Forwards

### 3. Deeper

### 4. Up & Out

---

## Phase 3: Social Proof, are people actually asking for this?

Search for real-world evidence that people are struggling with this problem or actively requesting a solution. Use web search to find:

- **Reddit threads, forums, or communities** where people describe the pain point
- **Twitter/X posts** where people complain about the problem or wish for a solution
- **Product Hunt, Indie Hackers, or HN discussions** about similar ideas or the underlying problem
- **App store reviews** of existing tools where users describe unmet needs
- **Google Trends or search volume** signals that suggest growing interest

Present findings as concrete evidence:

### Signals of Demand
- Direct quotes or paraphrased examples from real posts/threads (with source context)
- Volume indicators, how many people are talking about this, how frequently

### Signals of Skepticism
- Evidence that people have tried similar things and abandoned them
- Communities where the idea was proposed and received lukewarm response

### Demand Verdict
- **Strong signal**: Multiple independent sources show people actively seeking this
- **Moderate signal**: Some evidence of the pain point, but no one is desperately asking for a solution
- **Weak signal**: Hard to find anyone discussing this problem unprompted

---

## Phase 4: Why Shouldn't I Pursue This?

Play contrarian. Be brutally honest about the reasons this idea might not be worth pursuing:

- **Market saturation**: Are there already strong, established solutions? What would make someone switch?
- **Timing problems**: Is this too early (market isn't ready) or too late (window has closed)?
- **Effort vs. impact**: Is the build cost disproportionate to the value delivered?
- **Sustainability**: Can this become a viable, ongoing thing, or is it a one-time novelty?
- **Personal fit**: Is the user the right person to build this? Do they have the domain knowledge, access to users, or unfair advantage needed?

Don't sugarcoat it. The goal is to surface the hardest objections now, before time and energy are invested. If the idea survives this section, it's stronger for it.

**Key question**: What would make a smart, supportive friend talk you out of this?

---

## Phase 5: The Verdict

### Idea Size Assessment

Rate the idea on these dimensions:

| Dimension | Rating | Notes |
|-----------|--------|-------|
| **Upstream opportunity** (Backwards) | Small / Medium / Large | How much pre-work could you absorb? |
| **Downstream runway** (Forwards) | Short / Medium / Long | How many next-steps extend naturally? |
| **Depth potential** (Deeper) | Shallow / Moderate / Deep | How much further could the core go? |
| **Disruption risk** (Up & Out) | Low / Medium / High | How likely is a different answer to emerge? |

### Overall: Is the Idea Big Enough?

Give an honest, direct assessment:
- **Too small**: The idea solves a narrow problem with limited room to grow. Risk of shipping and walking away.
- **Right-sized**: The idea has clear room in at least 2 to 3 directions. Good foundation for an MVP with expansion potential.
- **Potentially huge**: The idea has significant room in all four directions. Worth investing seriously.

### Biggest Blind Spot

Identify the single direction the user is most likely underestimating or ignoring. This is the most valuable part of the evaluation, the thing they haven't seen yet.

---

## Phase 6: Expansion Map

Based on the analysis, present a concrete expansion map:

### Quick Wins (could explore now)
- 2 to 3 specific, actionable ways to expand the idea that are low-effort

### High-Impact Bets (worth prototyping)
- 2 to 3 bigger moves in the most promising direction(s)

### Watch List (not now, but keep an eye on)
- 1 to 2 "Up & Out" shifts that could change the game, new tech, emerging patterns, or competitor moves to monitor

---

## Phase 7: Recommended Next Step

End with a single, clear recommendation:

> **Start here**: [One specific thing the user should do next, whether that's prototyping, talking to users, exploring a direction further, or scoping an MVP]

Remind the user: *"The four directions won't tell you which way to walk. That's still on you, that's where taste and judgment come in. But now you've seen the full landscape."*

**After the evaluation is done, ask the user:**

> *"Want to move on to Phase 8 and map out the first three artifacts (vision deck, strategy doc, prototype)?"*

Only proceed to Phase 8 if the user says yes. Otherwise, stop here.

---

## Phase 8: If Pursuing, Start With Three Artifacts (Not a PRD)

*Only run this phase if the user opts in at the end of Phase 7.*

> The three-artifact approach (vision deck, strategy/pitch doc, prototype) comes from Jaclyn Konzelmann's writing. Read her post for the full reasoning on why these three beat starting with a PRD.

### 1. Vision deck

### 2. Product pitch / strategy doc

### 3. Prototype

**The PRD itself?** Still gets written, eventually. But start it as a voice note. Brain dump into a memo, hand it to an LLM to shape into a doc, iterate from there.

End the phase by asking the user which of the three they want to tackle first, so the evaluation flows directly into action.
