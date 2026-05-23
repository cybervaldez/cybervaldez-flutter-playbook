# Skill Index

Quick reference for the 4 skills in the Flutter mobile playbook.

## At a Glance

| Skill | One-Liner | When to Use |
|-------|-----------|-------------|
| `/ux-planner` | Conversational UX advisor for mobile flows | Planning new screens / interactions |
| `/research` | Flutter package research and classification | Before adding a new package |
| `/team` | Expert personas (Marketing, UX, Product, Technical) | Strategic decisions |
| `/kaizen` | Diverse user personas | User perspective, accessibility |

---

## By Category

### Planning
- `/ux-planner` — Define interaction flows before building

### Research
- `/research` — Vet packages before adoption

### Consultation (Anytime)
- `/team` — Expert advice (Marketing, UX, Product, Technical, Content, Business, Design)
- `/kaizen` — User feedback (accessibility, tech-spectrum, internal, emotional, context)

---

## Quick Decision Guide

| I want to... | Use |
|--------------|-----|
| Plan a new screen / feature | `/ux-planner` |
| Use a new Flutter package | `/research {package}` first |
| Get strategic advice | `/team` |
| Get user-perspective feedback | `/kaizen` |

---

## What's NOT Here

The main Cybervaldez Playbook has 10 additional skills (`/ui-planner`, `/ui-review`, `/create-task`, `/coding-guard`, `/cli-first`, `/ux-review`, `/e2e-guard`, `/e2e`, `/e2e-investigate`, `agent-browser`). They are excluded from this playbook because they were designed around browser-based testing (`agent-browser` DOM snapshots, `curl localhost`, HTML preview files).

Flutter-specific versions of those skills may be developed later, built around Flutter's actual primitives: Semantic tree, Keys, `flutter test`, `patrol`. They are not just web skills with mobile flavoring.

For now, this playbook is a **focused planning + research toolkit** for Flutter mobile.

---

## Skill Files Location

After kickstart, skills are in `.claude/skills/`:

```
.claude/skills/
├── SKILL_INDEX.md          # This file
├── TECH_CONTEXT.md         # Domain classification for Flutter packages
├── PROJECT_CONTEXT.md      # Content archetype taxonomy
├── research/SKILL.md       # /research
├── ux-planner/SKILL.md     # /ux-planner
├── team/SKILL.md           # /team
└── kaizen/SKILL.md         # /kaizen
```
