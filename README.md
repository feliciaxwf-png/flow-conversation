# Flow Conversation

Flow Conversation is a portable dialogue framework packaged as a Codex skill.

It helps users practice grounded, light, boundary-aware deep conversation: entering another person's world, translating subtext, adding respectful conversational slope, expressing sincerity without emotional demand, and closing boundaries gently when needed.

It is not a charm script, flirting framework, persuasion method, or "high EQ" performance template. It is a relational posture for co-created dialogue, equal self-expression, warmth, tension, and clean boundaries.

## What It Helps With

- Preparing for emotionally nuanced conversations
- Reflecting on chat logs or difficult exchanges
- Drafting replies that are warm but not self-abandoning
- Practicing workplace disagreement with equal presence
- Translating subtext without over-diagnosing people
- Building a repeatable "Flow-version of me" conversation mode
- Training conversational muscle memory through observation and real practice

## Repository Structure

```text
flow-conversation/
  README.md
  AGENT_PROMPT.md
  SKILL.md
  agents/
    openai.yaml
  references/
    training-plan.md
```

## Use With Codex

Copy or clone this folder into your Codex skills directory:

```bash
mkdir -p ~/.codex/skills
cp -R flow-conversation ~/.codex/skills/
```

Then invoke it in Codex:

```text
Use $flow-conversation to help me prepare for a difficult conversation.
```

Example prompts:

```text
Use $flow-conversation to analyze this chat and suggest what the Flow-version of me could say next.
```

```text
Use $flow-conversation to make this message lighter, more grounded, and more boundary-aware.
```

```text
Use $flow-conversation to help me practice workplace disagreement without sounding defensive.
```

```text
Use $flow-conversation to run a 7-day observation training plan.
```

## Use With Other AI Agents

This project is written in Codex skill format, but the core framework is portable.

If your agent does not support Codex skills, use one of these approaches:

- Copy `AGENT_PROMPT.md` into the agent's system prompt or custom instructions.
- Upload `SKILL.md` and `references/training-plan.md` as project knowledge.
- Link the GitHub repository and ask the agent to use the Flow Conversation framework.

Generic prompt:

```text
Use the Flow Conversation framework from this repository to help me translate subtext, add respectful conversational slope, express sincerity without emotional demand, and maintain clean boundaries.
```

## Core Loop

1. Enter the other person's world before proving your own view.
2. Translate subtext: what was said versus what may be felt underneath.
3. Add slope: understanding plus a small, respectful challenge.
4. Keep it light: depth should breathe.
5. Reveal truth without asking the other person to manage it.
6. Create a meaningful proposition.
7. Co-create instead of interviewing.
8. Close the boundary gently when immersion becomes too strong.

## Training

The structured training plan lives in `references/training-plan.md`.

It includes:

- 7 days of observation training
- 14 days of real conversation practice
- Personality anchor prompts
- A practice review template

## Privacy

This public version uses generic anchors such as "the triggering person" and "Light version of me." It does not require private names, chat histories, or personally identifying context.

Before publishing your own fork, review examples and prompts for any private details you may have added.

## Tagline

Not a charm script. A relational posture for deep, light, bounded conversation.
