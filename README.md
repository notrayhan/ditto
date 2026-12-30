# ditto

A skill that drafts emails, messages, and posts in your voice.

Works with **OpenCode**, **Claude Code**, **Cursor**, and any agent that reads `SKILL.md`.

---

## how it works

Most AI email drafts are too long, padded with corporate filler, and sound nothing like the person sending them. Telling the model *"casual, direct, and warm"* does not fix that because adjectives cannot be checked.

Ditto gives the model things it can check:

* **Length bands** for quick replies, inquiries, and outreach.
* **Exact openers and sign-offs** you actually use.
* **Real exemplars** (two or three messages you sent) that show your rhythm.
* **No pleasantry filler** and a no-invention rule so it avoids fluff and hallucination.

Heavy stylometry tools work, but they bring Python environments, mailbox exports, databases, and extra skills. Ditto is one Markdown file.

---

## quick start

### Option 1: Let the agent onboard you

Copy `SKILL.md` to your agent's skills directory, for example `~/.config/opencode/skills/ditto/SKILL.md` or `~/.claude/skills/ditto/SKILL.md`.

Start a new session and say:

```text
Set up ditto. Ask me the four setup questions. If I have a mail tool connected, offer to pull a few of my sent messages for examples.
```

The skill sees the placeholders, asks four questions, fills the file, and shows you the result. If your agent has a mail tool (for example Gmail through MCP), it asks for permission before reading mail and lets you pick which messages to use. Without a mail tool, you paste the examples yourself.

### Option 2: Fill it in by hand

Fill in the bracketed placeholders in `SKILL.md`.

---

## structure

```text
ditto/
├── Identity & Ground Truth  -> Name, role, background (stops invented facts)
├── Measured Stylometry      -> Word-count bands, exact openers, sign-offs
├── Few-Shot Exemplars       -> 3 real messages you wrote in different contexts
└── Workflow Guards          -> Copy-ready text on Turn 1, no commentary
```

---

## related skills

Ditto works on its own. These skills cover jobs outside correspondence:

- [`simple-english`](https://github.com/AminBlg/SimpleEnglish): plain English for docs, READMEs, and procedures.
- [`anti-slop-writing`](https://github.com/adewale/anti-slop-writing): review and rewrite prose that reads like generic AI output.

---

## license

MIT License. Free to use, share, and adapt.

---

AI assistance was used during development of this project.
