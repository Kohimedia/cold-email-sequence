# Cold Email Sequence

Writes a three-email cold outreach sequence with personalisation fields for Malaysian B2B teams, in BM and English.

## What it does

A cold email sequence is a short, ordered set of first-contact emails for one segment and one role. Each earns the next reply and offers an easy stop. This skill writes three emails — an opener and two follow-ups — plus the personalisation fields the sender verifies.

## When to use

**Use when:**
- A defined segment and role exist but no first-contact email does.
- Existing emails get few replies and the copy is suspected.
- BM and English versions needed.

**Do not use when:**
- The user needs a contact list. Use lawful list building.
- The user needs timing or channel mix. Use `follow-up-cadence`.
- The user wants WhatsApp messages. Use `whatsapp-sales-scripts`.
- The user wants a mass blast to a purchased list. Refuse.
- The offer and buyer are undefined. Fix the ICP first.

Trigger phrases: "write a cold email", "our outreach gets no replies", "buat email cold outreach dalam BM".

## Works with

Claude Code, OpenAI Codex, OpenCode, and any Agent Skills-compatible tool.

## Install

This is a text-only Agent Skill. It needs no API keys, scripts, or services.

| Tool | User-level install | Project-level install |
|---|---|---|
| Claude Code | `~/.claude/skills/cold-email-sequence` | `.claude/skills/cold-email-sequence` |
| OpenAI Codex | `~/.agents/skills/cold-email-sequence` | `.agents/skills/cold-email-sequence` |
| OpenCode | `~/.config/opencode/skills/cold-email-sequence` | `.opencode/skills/cold-email-sequence` |
| Other Agent Skills tools | your tool's skills directory | your project's skills directory |

### Claude Code

```bash
git clone https://github.com/Kohimedia/cold-email-sequence.git ~/.claude/skills/cold-email-sequence
```

### OpenAI Codex

```bash
git clone https://github.com/Kohimedia/cold-email-sequence.git ~/.agents/skills/cold-email-sequence
```

Older Codex builds read `~/.codex/skills/cold-email-sequence` instead. If Codex does not
detect the skill, enable skills in `~/.codex/config.toml`:

```toml
[features]
skills = true
```

### OpenCode

```bash
git clone https://github.com/Kohimedia/cold-email-sequence.git ~/.config/opencode/skills/cold-email-sequence
```

### Other agents

Place this folder wherever your agent loads `SKILL.md` files. The skill is
model-agnostic and follows the Agent Skills standard.

## Example

```
## Sequence Summary
[Segment, role, trigger, offer, language]

[If rewriting]
## Diagnosis of old email
[2-4 weaknesses]

## Proof
[Supplied proof, or "none supplied"]

## Personalisation Fields
[Fields to verify per prospect]

## Email 1 — Opener
Subject (BM / EN):
Body (BM / EN):

## Email 2 — Follow-up
Subject (BM / EN):
Body (BM / EN):

## Email 3 — Close the loop
Subject (BM / EN):
Body (BM / EN):

## Opt-Out Line
[One clear stop instruction used in every email]

## QA Notes
[Proven, assumed, must be verified]
```

Worked example (fictional): KedaiOps, a Petaling Jaya software house, writes to Selera Nusantara, a nine-outlet F&B group. Reader: operations manager Puan Aisyah; trigger: a new Bangsar outlet.

BM subject: "Rekonsiliasi stok antara outlet dan dapur pusat". Body: "Hai Puan Aisyah, saya Farid dari KedaiOps. Saya nampak Selera Nusantara baru buka outlet di Bangsar. Bila outlet bertambah, rekonsiliasi stok antara POS dan spreadsheet pusat selalu jadi titik geseran. Kami bina aliran yang menyatukan jualan outlet dan penerimaan stok. Kalau berguna, saya boleh hantar contoh untuk semakan 15 minit minggu depan? Jika tidak relevan, balas 'berhenti'." English subject: "Stock reconciliation across outlets and the central kitchen". No client result was supplied, so none appears.

## What's inside

- `SKILL.md` — the skill instructions.
- `references/sources.md` — sources used, with dates.
- `examples/example-output.md` — a worked example.
- `evals/cases.yaml` — 10 evaluation cases.

## Evaluation

This skill ships with 10 cases: 6 normal, 2 edge, 2 adversarial. See
`evals/README.md` and `evals/results/summary.md`.

Status: passed 10/10 cases (mean score 97.2) on 2026-12-06.

## Regional notes

Malaysian B2B email sits between formal and conversational. Use "Puan" or "Encik" where the role expects it; write BM like an operator, not a textbook.

For deliverability, use the domain's current authentication (SPF, DKIM, DMARC), keep lists clean, and send relevant mail. Avoid misleading subjects, hidden unsubscribe, and unrelated blasts.

Every sequence carries a clear opt-out, honoured promptly. Treat Malaysia's anti-spam position as something to verify with PDPA and MCMC guidance, not a settled rule. This is not legal advice.

**Portability notes (SEA):** consent norms, regulators, and deliverability rules differ by country. Verify current local rules.

## License

MIT. Maintained by Kohi Media (Kohimedia on GitHub).
