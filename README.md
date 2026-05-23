# Cybervaldez Flutter Playbook

**My approach to AI-assisted Flutter mobile development — a focused subset of the [Cybervaldez Playbook](https://github.com/cybervaldez/cybervaldez-playbook) adapted for native mobile.**

## Why This Exists

The main [Cybervaldez Playbook](https://github.com/cybervaldez/cybervaldez-playbook) is built around web-based CLI-first debugging — `curl localhost` + `agent-browser` DOM snapshots. That entire abstraction does not apply to Flutter mobile, which runs on a simulator/device with no DOM and no HTTP server you can grep.

Rather than dilute the main playbook's identity by bolting on a second-class mobile mode, Flutter gets its own playbook with only the skills that **fully apply to native mobile**.

## What's Included

Only the **4 platform-agnostic skills** from the main playbook:

| Skill | Purpose |
|-------|---------|
| `/research` | Research Flutter packages and classify pipeline impact |
| `/ux-planner` | Conversational UX advisor for mobile flows and interactions |
| `/team` | Expert personas (Marketing, UX, Product, Technical) for strategic advice |
| `/kaizen` | Diverse user personas (accessibility, tech-spectrum, emotional) for real-world feedback |

## What's NOT Included (and Why)

The main playbook's other 10 skills are deliberately excluded:

| Excluded Skill | Reason |
|----------------|--------|
| `/ui-planner`, `/ui-review` | Designed around HTML preview files and CSS styleguides — Flutter uses `ThemeData` and widget composition instead |
| `/ux-review` | Depends on `agent-browser` browser screenshots |
| `/create-task`, `/coding-guard`, `/cli-first` | Conventions assume web testIDs (`data-testid`), `window.appState`, debug containers in HTML/JSX |
| `/e2e-guard`, `/e2e`, `/e2e-investigate` | Built on bash + `agent-browser` + `curl localhost` — no DOM, no localhost on mobile |

These skills may be reintroduced later, **rewritten from the ground up for Flutter's reality** (Semantic tree, Keys, `patrol` CLI, `flutter test` widget tests). They are not just web skills with mobile flavoring.

## A Note on Philosophy

The main playbook's true norths still apply in spirit:
- **Forced pauses** before implementation
- **Explicit over implicit** — fail loudly
- **Greppability** — meaningful widget Keys, named test files
- **Testable conventions** — widget tests over none

But the operationalization is different. Mobile observability for AI is an open question I'll work through in this playbook over time.

---

## Quick Start

**Requirements:**
- Claude Code or compatible AI assistant
- [Flutter SDK](https://docs.flutter.dev/get-started/install) (3.0+)
- Xcode (for iOS builds) and/or Android Studio (for Android builds)

**Setup:**

1. Clone this repo — it's a **factory** that produces projects as subfolders:
```bash
git clone <this-repo-url> cybervaldez-flutter-playbook
cd cybervaldez-flutter-playbook
```

2. **New project?** Tell your AI assistant:
```
Kickstart a new project using KICKSTART.md
```
The AI creates a project subfolder (e.g., `my-app/`) via `flutter create`, installs the 4 skills, and replaces the default counter with a branded welcome page.

3. **Existing Flutter project?** Copy it in and upgrade:
```bash
cp -r /path/to/my-flutter-app .
```
Then tell your AI assistant:
```
Upgrade my project using UPGRADE.md
```

4. Start building (from inside the project folder):
```bash
cd my-app
# Restart Claude Code, then:
/ux-planner "I want to build [your idea]"
```

The playbook root stays untouched and reusable across many projects.

---

## Project Type

This playbook supports a single project type for now:

| Type | Description |
|------|-------------|
| **flutter-mobile** | Flutter SDK targeting iOS + Android, widget tests via `flutter test` |

Flutter web, Flutter desktop, and full E2E mobile testing (via `patrol` or `integration_test`) are deliberately out of scope for the initial version. They can be added as separate project types when the patterns are worked out.

---

## Project Structure

```
cybervaldez-flutter-playbook/             # Factory (untouched, reusable)
├── KICKSTART.md                          # New project scaffold flow
├── UPGRADE.md                            # Existing project adoption flow
├── README.md                             # This file
├── LICENSE                               # MIT
└── skills/                               # Source skills
    ├── SKILL_INDEX.md
    ├── TECH_CONTEXT.md
    ├── PROJECT_CONTEXT.md
    ├── research/
    │   └── SKILL.md
    └── core/
        ├── ux-planner/
        │   ├── SKILL.md
        │   └── references/ux-patterns.md
        ├── team/
        │   ├── SKILL.md
        │   └── references/expert-personas.md
        └── kaizen/
            ├── SKILL.md
            └── references/persona-roster.md
```

After kickstart:

```
cybervaldez-flutter-playbook/
└── your-app/                             # Created by kickstart (gitignored)
    ├── lib/main.dart                     # Branded welcome page
    ├── test/widget_test.dart             # Welcome page widget test
    ├── pubspec.yaml
    ├── ios/, android/                    # flutter create defaults
    ├── techs/                            # Tech research output
    ├── .claude/
    │   ├── PROJECT_CONFIG.md
    │   └── skills/                       # 4 skills + supporting docs
    └── .git/                             # Own git history
```

---

## License

MIT License — see [LICENSE](LICENSE)

---

## About

Sibling playbook to the main [Cybervaldez Playbook](https://github.com/cybervaldez/cybervaldez-playbook). The main playbook is for web; this one is for Flutter mobile. They share philosophy but not implementation.
