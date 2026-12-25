# Personal Voice

A lean, zero-dependency Agent Skill for drafting emails, messages, and outreach in your authentic voice.

Compatible with **OpenCode**, **Claude Code**, **Cursor**, and any agent that reads Agent Skills (`SKILL.md`).

---

## Why This Exists

1. **The 2.7x Inflation Problem:** Large language models draft emails that average ~2.7x longer than what humans actually send. They default to corporate filler, throat-clearing, and stiff pleasantries.
2. **Adjectives Fail:** Telling an AI to write *"casual, direct, and warm"* produces a caricature. Adjectives cannot be checked.
3. **Heavy Pipelines Are Bloated:** Complex stylometry setups often require Python environments, `.mbox` mailbox dumps, database indexes, and multiple sub-skills.

**Personal Voice** solves this with a single Markdown file:
* **Measured word bands** (hard length limits that prevent inflation).
* **Positive openers and closers** (exact phrases you actually use).
* **Few-shot exemplars** (3 real emails you sent that teach the model your rhythm).

---

## Quick Start: Personalize in 3 Minutes

### Option 1: AI Onboarding (Fastest)
Copy this prompt into your agent (Claude Code, OpenCode, or Cursor):

```text
Help me personalize the personal-voice skill. Ask me 4 quick questions:
1. My name, role/school, and 1-2 background facts I often mention in emails.
2. How I open emails to colleagues vs. recruiters vs. friends.
3. How I sign off across those same channels.
4. Have me paste 2 or 3 short emails I actually sent that felt like me.
Then generate my completed SKILL.md.
```

### Option 2: Manual Fill-in
Copy `SKILL.md` to your agent's skills directory (e.g. `~/.config/opencode/skills/personal-voice/SKILL.md` or `.claude/skills/personal-voice/SKILL.md`), and fill in the bracketed placeholders.

---

## Skill Architecture

A good personal voice skill has four compact components:

```text
personal-voice/
├── Identity & Ground Truth  -> Name, role, background (prevents hallucinations)
├── Measured Stylometry      -> Target word-count bands, exact openers, sign-offs
├── Few-Shot Exemplars       -> 3 real messages you wrote across different contexts
└── Workflow Guards          -> Output copy-ready text on Turn 1; no meta-talk
```

---

## License

MIT License. Free to use, share, and adapt.
