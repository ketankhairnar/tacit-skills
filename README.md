# Tacit Skills

> One command for any lonely technical decision.

Five Claude Code skills for senior engineers making decisions alone —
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

Installs all five skills into `~/.claude/commands/`. Re-run the same
command to update.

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
| [`/tacit`](skills/tacit.md) | The Triage Operator | Router — describe your situation, get the right skill |

Once installed, use them in Claude Code:

```
/tacit had a 34-min outage last night, need the postmortem before all-hands
/verdict deciding between Mixpanel, Amplitude, and building on ClickHouse
/scrutiny review our checkout architecture before we double traffic
/fracture stress-test this PRD — something feels off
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
- **Distinct voice per skill.** Five characters, each calibrated to
  the task.
- **Banned hedges.** "Likely", "approximately", "might", "perhaps",
  "sort of". Gone.
- **500-1200 word ceiling.** The discipline of the brief.

Full launch narrative and design rationale at **[tacit.sh/skills](https://tacit.sh/skills)**.

---

## Roadmap

Four installed. Seven planned. The `/tacit` router tells users
honestly when they ask for one of the planned seven, and offers the
closest installed partial fit.

| | Skill | Status |
|---|-------|--------|
| 05 | `/foresight` — phase-by-phase growth plan | planned |
| 06 | `/bridge` — translate technical → business | planned |
| 07 | `/tradeoff` — build vs buy, vendor selection | planned |
| 08 | `/armor` — production hardening checklist | planned |
| 09 | `/signal` — meeting outcomes → owners + actions | planned |
| 10 | `/blindspot` — meta-review | planned |
| 11 | `/clarity` — anti-jargon writing audit | planned |

Release order is signal-driven — whichever planned skill the router
gets asked for most, gets built first.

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

## License

MIT — see [LICENSE](LICENSE).

---

Made in Pune by [Ketan Khairnar](https://github.com/ketankhairnar). Part
of the [Tacit](https://tacit.sh) ecosystem — session memory for
Claude Code.
