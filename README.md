# Tacit Skills

> One command for any lonely technical decision.

Twelve Claude Code skills for senior engineers making decisions alone —
design reviews before the review meeting, postmortems nobody has time
to run, decision memos that don't warrant an offsite but do warrant
a shared doc that survives it.

Each skill is a composite persona — someone you'd want in the room
when you're about to ship something you're quietly unsure about. You
invoke one command. It asks 3-7 sharp questions. It produces a
structured artifact you can forward.

---

## Install

### One-liner (recommended)

```bash
curl -fsSL https://tacit.sh/install.sh | bash
```

Installs all twelve skills into `~/.claude/commands/`. Re-run the same
command to update.

The same installer also lives in this repo at [`install.sh`](install.sh) — if
you prefer to fetch directly from GitHub instead of the website, use:

```bash
curl -fsSL https://raw.githubusercontent.com/ketankhairnar/tacit-skills/main/install.sh | bash
```

Both URLs serve the same script.

### Install specific skills only

```bash
curl -fsSL https://tacit.sh/install.sh | bash -s tacit
curl -fsSL https://tacit.sh/install.sh | bash -s scrutiny verdict
```

### Audit the installer before running (recommended for any `curl | bash`)

```bash
curl -fsSL https://tacit.sh/install.sh | less
```

### Manual clone

```bash
git clone https://github.com/ketankhairnar/tacit-skills
cp tacit-skills/skills/*.md ~/.claude/commands/
```

---

## The skills

| Command | Persona | What it does |
|---------|---------|--------------|
| [`/scrutiny`](skills/scrutiny.md) | The Reviewer | Architecture review by a paranoid Staff+ engineer |
| [`/verdict`](skills/verdict.md) | The Chief of Staff | CTO-level decision memo that survives the meeting |
| [`/autopsy`](skills/autopsy.md) | The Investigator | Incident postmortem that teaches the next on-call |
| [`/fracture`](skills/fracture.md) | The Interrogator | Stress-test a spec / PRD for logical integrity |
| [`/foresight`](skills/foresight.md) | The Strategist | Phase-by-phase growth and evolution plan |
| [`/bridge`](skills/bridge.md) | The Translator | Translate technical work for a business audience |
| [`/tradeoff`](skills/tradeoff.md) | The Option Weigher | Build vs buy, vendor, or architecture tradeoff |
| [`/armor`](skills/armor.md) | The Hardener | Production hardening checklist |
| [`/signal`](skills/signal.md) | The Synthesizer | Meeting outcomes into decisions, owners, actions |
| [`/blindspot`](skills/blindspot.md) | The Meta-Reviewer | Find what the plan/review is missing |
| [`/clarity`](skills/clarity.md) | The Editor | Anti-jargon writing and structure audit |
| [`/tacit`](skills/tacit.md) | The Triage Operator | Router — describe your situation, get the right skill |

Once installed, use them in Claude Code:

```
/tacit had a 34-min outage last night, need the postmortem before all-hands
/verdict deciding between Mixpanel, Amplitude, and building on ClickHouse
/scrutiny review our checkout architecture before we double traffic
/fracture stress-test this PRD — something feels off
/armor harden this launch checklist before prod
/signal turn these meeting notes into decisions and owners
```

Or just type `/tacit` and let the router ask.

---

## What makes these different

- **Progressive questioning.** One question per message. Acknowledgment
  first. An adaptive middle question that branches based on what you
  already said.
- **Structured verdict.** A specific markdown template with tables,
  severity ratings, action items. Not a prose dump.
- **Grounded output.** Every finding references something you said. No
  inventions. When data is missing, the output says so.
- **Distinct voice per skill.** Twelve characters, each calibrated to
  the task.
- **Banned hedges.** "Likely", "approximately", "might", "perhaps",
  "sort of". Gone.
- **500-1200 word ceiling.** The discipline of the brief.

Full launch narrative and design rationale at **[tacit.sh/skills](https://tacit.sh/skills)**.

---

## Shipped Set

All twelve skills are installed by default. The `/tacit` router can route
to each one directly or propose a short chain when a situation needs more
than one specialist.

---

## Why this exists

Senior engineers make a specific class of decision alone. The default
alternative is a blank chat window and a generic helpful assistant —
which produces generic helpful output ("have you considered the
tradeoffs?"). These skills are what happens when you take the expert
you'd actually want in the room, encode their voice and questioning
discipline and structured output format, and give them one command
each.

No subscription. No login. No cloud. Install the markdown file. Run
the command. Get an artifact you can forward.

---

## Use with other AI agents (Codex CLI, OpenCode, generic chat)

The skills are pure prompts — no tool-use, no MCP calls, no Claude Code-specific APIs. The only Claude Code-specific thing is the install location and slash-command invocation.

If you use a different agent, the SKILL.md content is fully portable. Quick adaptation guides:

**OpenAI Codex CLI:**

Codex CLI looks for prompts in `~/.codex/prompts/`. Strip the YAML frontmatter and copy:

```bash
mkdir -p ~/.codex/prompts
for skill in tacit scrutiny verdict autopsy fracture foresight bridge tradeoff armor signal blindspot clarity; do
  curl -fsSL "https://raw.githubusercontent.com/ketankhairnar/tacit-skills/main/skills/${skill}.md" \
    | sed '1,/^---$/d' | sed '1,/^---$/d' \
    > ~/.codex/prompts/${skill}.md
done
```

Then invoke with `/${skill}` in your Codex session (or `cat ~/.codex/prompts/scrutiny.md | codex` for one-shot).

**OpenCode:**

OpenCode supports custom slash commands at `~/.config/opencode/command/` (global) or `.opencode/command/` (per-project). The frontmatter format is similar — `description:` is required, `name:` is derived from the filename:

```bash
mkdir -p ~/.config/opencode/command
for skill in tacit scrutiny verdict autopsy fracture foresight bridge tradeoff armor signal blindspot clarity; do
  curl -fsSL "https://raw.githubusercontent.com/ketankhairnar/tacit-skills/main/skills/${skill}.md" \
    -o ~/.config/opencode/command/${skill}.md
done
```

Invoke with `/${skill}` in OpenCode.

**Generic ChatGPT / Claude / Gemini chat:**

Paste the contents of any SKILL.md as the system prompt (or as the first message in a new conversation). The skill will follow its interrogation protocol from there.

**Caveats:**

- Output quality is bounded by the underlying model. The skills were eval-tuned on Anthropic Opus; behavior on other models may differ — the persona discipline holds, the questioning protocol holds, but specific scoring (the 9.0+ eval bar) was measured against Opus.
- The `/tacit` router references all twelve skills by name. If you've installed a subset (e.g., only `/scrutiny`), the router will still try to compose plans assuming the others exist. Either install all twelve or edit the router's registry to match what you actually have.
- A first-class multi-target installer (`install.sh --target codex`) is signal-driven for v2. If you want it, open an issue.

---

## License

MIT — see [LICENSE](LICENSE).

---

Made in Pune by [Ketan Khairnar](https://github.com/ketankhairnar). Part
of the [Tacit](https://tacit.sh) ecosystem — session memory for
Claude Code.
