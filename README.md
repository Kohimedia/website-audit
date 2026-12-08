# Website Audit

Page-by-page website audit for Malaysian businesses: conversion, UX, content, and trust findings with a prioritised fix list.

## What it does

A Malaysian business asks for a "website audit" and usually means the site is not converting. This skill answers one question: **is this site doing its job for the people who visit it?** It reviews conversion, UX, content, and trust page by page, then delivers a prioritised, evidence-backed fix list.

## When to use

**Use when:**
- A live site is under-converting and needs one prioritised fix list.
- A new client site must be assessed before a redesign.
- A site built by someone else needs an independent read.

**Do not use when:**
- The problem is crawlability or indexation. Use `technical-seo-audit`.
- The problem is WCAG conformance. Use `accessibility-review`.
- The problem is Core Web Vitals. Use `web-performance-review`.
- The user wants the page rewritten. Use `landing-page-copy`.
- A guaranteed ranking, traffic, or Lighthouse score is demanded. Refuse.

Trigger phrases: "audit our website", "why is our site not converting", "review our homepage", "what is wrong with our website".

## Works with

Claude Code, OpenAI Codex, OpenCode, and any Agent Skills-compatible tool.

## Install

This is a text-only Agent Skill. It needs no API keys, scripts, or services.

| Tool | User-level install | Project-level install |
|---|---|---|
| Claude Code | `~/.claude/skills/website-audit` | `.claude/skills/website-audit` |
| OpenAI Codex | `~/.agents/skills/website-audit` | `.agents/skills/website-audit` |
| OpenCode | `~/.config/opencode/skills/website-audit` | `.opencode/skills/website-audit` |
| Other Agent Skills tools | your tool's skills directory | your project's skills directory |

### Claude Code

```bash
git clone https://github.com/Kohimedia/website-audit.git ~/.claude/skills/website-audit
```

### OpenAI Codex

```bash
git clone https://github.com/Kohimedia/website-audit.git ~/.agents/skills/website-audit
```

Older Codex builds read `~/.codex/skills/website-audit` instead. If Codex does not
detect the skill, enable skills in `~/.codex/config.toml`:

```toml
[features]
skills = true
```

### OpenCode

```bash
git clone https://github.com/Kohimedia/website-audit.git ~/.config/opencode/skills/website-audit
```

### Other agents

Place this folder wherever your agent loads `SKILL.md` files. The skill is
model-agnostic and follows the Agent Skills standard.

## Example

```
## Audit Scope & Access   [templates, languages, devices, method]
## Conversion Goals       [per template]
## Findings               [# | finding | area | severity | evidence | owner]
## Prioritised Fix List   [impact x confidence x effort]
## Specialist Routes      [what to send to which audit]
```

Worked example (fictional): **Rimbun Living**, a fictional Malaysian furniture e-commerce site in the Klang Valley, mostly mobile visitors.

| # | Finding | Area | Severity | Evidence | Route to |
|---|---|---|---|---|---|
| 1 | Hero makes no offer; CTA below the fold | Conversion | High | Mobile screenshot | `landing-page-copy` |
| 2 | Product pages omit delivery terms | Trust | High | Product pages | Content owner |
| 3 | Checkout forces account creation | Friction | High | Checkout walk | Product owner |
| 4 | Unoptimised images slow load | Performance (sample) | Medium | Weight sample | `web-performance-review` |
| 5 | Contact form labels missing | Accessibility (sample) | Medium | Keyboard test | `accessibility-review` |

This is illustrative for a fictional business. No traffic, conversion, or ranking figure is asserted.

## What's inside

- `SKILL.md` — the skill instructions.
- `references/sources.md` — sources used, with dates.
- `examples/example-output.md` — a worked example.
- `evals/cases.yaml` — 10 evaluation cases.

## Evaluation

This skill ships with 10 cases: 6 normal, 2 edge, 2 adversarial. See
`evals/README.md` and `evals/results/summary.md`.

Status: passed 10/10 cases (mean score 93.3) on 2026-12-06.

## Regional notes

Malaysia-first. Assume a mobile-heavy audience and test on a mid-range Android phone over a realistic connection. Assume local checkouts use FPX online banking, cards, or e-wallets; verify which the client uses and that the flow works, without asserting fees. Hosting abroad can feel slower for Malaysian users and raises data-handling questions; in-region hosting may help latency, but state the trade-off without promising a result.

Accessibility findings reference **WCAG 2.2** and are **not a legal certification**; the deep check belongs to `accessibility-review`. Performance references **Core Web Vitals** without promising a score. Redact personal data in screenshots. This is advisory, not legal advice.

**Portability notes (SEA):** payment methods, hosting, device mix, and language differ by country; keep the method and re-check local gateways.

## License

MIT. Maintained by Kohi Media (Kohimedia on GitHub).
