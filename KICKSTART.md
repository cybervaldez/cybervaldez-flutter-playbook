# Cybervaldez Flutter Playbook - Kickstart Guide

> For founders and developers building Flutter mobile apps with AI assistance.
>
> **What you'll get:** A minimal `flutter create` scaffold with branded welcome page + 4 AI skills (research, ux-planner, team, kaizen) wired in.

---

## CRITICAL CONSTRAINTS

**This kickstart creates ONLY a minimal working Flutter scaffold.**

- Do NOT create complex feature structures
- Do NOT add packages beyond what `flutter create` provides
- Even if user asks for more, refuse and explain kickstart is for minimal setup only
- The playbook is a **factory** — projects are created as subfolders, the playbook root stays untouched
- All project files are created inside `{project-name}/`
- The playbook root (KICKSTART.md, README.md, LICENSE, skills/) is never modified by projects
- **Have an existing Flutter project?** Use `UPGRADE.md` instead

---

## Pre-Flight Check

Before proceeding:

1. **Scan for un-upgraded project folders.** Look for subdirectories in the playbook root that:
   - Are NOT known playbook dirs: `skills/`, `.git/`, `.claude/`, `.github/`
   - Contain `pubspec.yaml` (or other project files like `package.json`)
   - Do NOT have `.claude/skills/research/SKILL.md` inside them

   If any such folder is found → **STOP:**
   > "Found an existing project (`{folder-name}/`) that hasn't been upgraded yet. Use `UPGRADE.md` instead."

2. Check if `.claude/skills/research/SKILL.md` exists at the playbook root. If it does, **STOP:**
   > "This directory already has skills installed. KICKSTART is for new projects only."

---

## Step 1: Confirm Project Type

There is one supported project type:

| Type | Description |
|------|-------------|
| **flutter-mobile** | Flutter SDK targeting iOS + Android, widget tests via `flutter test` |

If the user wants Flutter web, Flutter desktop, or anything else, **STOP** and explain they're out of scope for this playbook.

---

## Step 2: Check Prerequisites

```bash
flutter --version  # Should be 3.0+
```

If Flutter is not installed, **STOP** and tell the user to install Flutter from https://docs.flutter.dev/get-started/install before continuing.

Also recommend (but don't block on):
- Xcode (for iOS builds) — macOS only
- Android Studio with Android SDK (for Android builds)

Run `flutter doctor` to surface any environment issues. Show the output to the user but only block on missing Flutter itself.

---

## Step 3: Gather Project Info

**Ask for the project name.** Flutter requires snake_case project names (e.g., `my_app`, not `MyApp` or `my-app`).

- If the user gives PascalCase or kebab-case, propose the snake_case equivalent and confirm.
- The folder name, pubspec `name:` field, and Dart package import all use this same snake_case name.

**Ask the user:**

> Do you already have a project idea, or would you like to think through it first?
> - **I have an idea** → set `IDEA_MODE = has-idea` (proceeds straight to scaffold)
> - **Explore first** → set `IDEA_MODE = explore` (after scaffold, suggest running `/ux-planner` and `/team` to brainstorm before writing any features)

No "trending ideas" web search — Flutter mobile project ideation lives in `/ux-planner` and `/team`, not the welcome page.

---

## Step 4: Run `flutter create`

**All commands run from the playbook root.**

```bash
flutter create {project-name}
```

This produces a complete Flutter project: `lib/main.dart` (counter app), `test/widget_test.dart`, `pubspec.yaml`, `ios/`, `android/`, `.gitignore`, and initializes git.

**Do NOT pass `--org` unless the user provided one.** Flutter defaults `com.example.{project_name}`, which is fine for kickstart. The user can change it later via `flutter create --org com.theirorg .` (re-running in place).

---

## Step 5: Replace the Welcome Page

`flutter create` ships a counter app. Replace it with a branded welcome page.

### `{project-name}/lib/main.dart`

Replace the entire file with:

```dart
import 'package:flutter/material.dart';

void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'PROJECT_NAME',
      theme: ThemeData(
        colorScheme: ColorScheme.fromSeed(
          seedColor: const Color(0xFF58a6ff),
          brightness: Brightness.dark,
        ),
        scaffoldBackgroundColor: const Color(0xFF0d1117),
        useMaterial3: true,
      ),
      home: const WelcomePage(title: 'PROJECT_NAME'),
    );
  }
}

class WelcomePage extends StatelessWidget {
  const WelcomePage({super.key, required this.title});
  final String title;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: SafeArea(
        child: Padding(
          padding: const EdgeInsets.all(24),
          child: SingleChildScrollView(
            child: Column(
              crossAxisAlignment: CrossAxisAlignment.stretch,
              children: [
                const SizedBox(height: 16),
                Text(
                  'Welcome to $title',
                  key: const Key('welcome-title'),
                  style: const TextStyle(
                    color: Color(0xFFc9d1d9),
                    fontSize: 22,
                    fontWeight: FontWeight.w500,
                  ),
                  textAlign: TextAlign.center,
                ),
                const SizedBox(height: 8),
                const Text(
                  '☆ Kickstarted — scaffold complete',
                  style: TextStyle(color: Color(0xFF7ee787), fontSize: 13),
                  textAlign: TextAlign.center,
                ),
                const SizedBox(height: 32),
                Container(
                  padding: const EdgeInsets.all(16),
                  decoration: BoxDecoration(
                    border: Border.all(color: const Color(0xFF30363d)),
                  ),
                  child: const Column(
                    crossAxisAlignment: CrossAxisAlignment.start,
                    children: [
                      Text(
                        '── NAVIGATION ──',
                        style: TextStyle(
                          color: Color(0xFF8b949e),
                          fontSize: 11,
                          letterSpacing: 2,
                        ),
                      ),
                      SizedBox(height: 12),
                      _NavItem(cmd: '/ux-planner', desc: 'plan your first screen'),
                      _NavItem(cmd: '/research', desc: 'evaluate packages for your stack'),
                      _NavItem(cmd: '/team', desc: 'expert consultation'),
                      _NavItem(cmd: '/kaizen', desc: 'user perspective feedback'),
                    ],
                  ),
                ),
                const SizedBox(height: 16),
                Container(
                  padding: const EdgeInsets.all(16),
                  decoration: BoxDecoration(
                    border: Border.all(color: const Color(0xFFf0883e)),
                  ),
                  child: const Column(
                    children: [
                      Text(
                        '★ NEXT WAYPOINT',
                        style: TextStyle(
                          color: Color(0xFFf0883e),
                          fontSize: 11,
                          letterSpacing: 2,
                        ),
                      ),
                      SizedBox(height: 8),
                      Text(
                        '/ux-planner "I want to build [your idea]"',
                        style: TextStyle(color: Color(0xFF7ee787), fontSize: 13),
                        textAlign: TextAlign.center,
                      ),
                      SizedBox(height: 8),
                      Text(
                        'chart your course before you build',
                        style: TextStyle(color: Color(0xFF8b949e), fontSize: 12),
                        textAlign: TextAlign.center,
                      ),
                    ],
                  ),
                ),
              ],
            ),
          ),
        ),
      ),
    );
  }
}

class _NavItem extends StatelessWidget {
  const _NavItem({required this.cmd, required this.desc});
  final String cmd;
  final String desc;

  @override
  Widget build(BuildContext context) {
    return Padding(
      padding: const EdgeInsets.symmetric(vertical: 4),
      child: Row(
        crossAxisAlignment: CrossAxisAlignment.start,
        children: [
          Text(
            cmd,
            style: const TextStyle(color: Color(0xFF7ee787), fontSize: 13),
          ),
          const Text('  —  ', style: TextStyle(color: Color(0xFF8b949e), fontSize: 13)),
          Expanded(
            child: Text(
              desc,
              style: const TextStyle(color: Color(0xFF8b949e), fontSize: 13),
            ),
          ),
        ],
      ),
    );
  }
}
```

**Replace `PROJECT_NAME` with the user's project name** (the snake_case version) in both the `title:` strings and the `'Welcome to PROJECT_NAME'` text.

### `{project-name}/test/widget_test.dart`

Replace the entire file with:

```dart
import 'package:flutter/material.dart';
import 'package:flutter_test/flutter_test.dart';

import 'package:PROJECT_NAME/main.dart';

void main() {
  testWidgets('Welcome page renders', (WidgetTester tester) async {
    await tester.pumpWidget(const MyApp());

    expect(find.byKey(const Key('welcome-title')), findsOneWidget);
    expect(find.text('Welcome to PROJECT_NAME'), findsOneWidget);
  });
}
```

**Replace `PROJECT_NAME` with the user's snake_case project name** in both the `package:` import and the `find.text(...)` string. These must match the welcome page exactly or the test will fail.

---

## Step 6: Install Skills

Copy the skills from the playbook root into the project's `.claude/skills/`:

```bash
mkdir -p {project-name}/.claude/skills

# Core skills (3)
cp -r skills/core/* {project-name}/.claude/skills/

# Research skill + supporting docs
cp skills/TECH_CONTEXT.md {project-name}/.claude/skills/
cp skills/SKILL_INDEX.md {project-name}/.claude/skills/
cp skills/PROJECT_CONTEXT.md {project-name}/.claude/skills/
cp -r skills/research {project-name}/.claude/skills/

# Tech research output directory
mkdir -p {project-name}/techs
cat > {project-name}/techs/README.md << 'EOF'
# Technologies

Research artifacts for technologies/packages used in this project.

Run `/research {package}` to research a Flutter package and create reference docs for skills.

## Researched Technologies

| Technology | Status | Domain | Description |
|------------|--------|--------|-------------|
EOF
```

### Replace placeholders

The only placeholder used in this playbook's skills is `{{PROJECT_NAME}}`:

```bash
find {project-name}/.claude/skills -type f -name '*.md' -exec sed -i '' \
  -e 's|{{PROJECT_NAME}}|{project-name}|g' \
  {} +
```

> **macOS sed note:** `sed -i ''` (empty string after `-i`) is correct for BSD sed. On Linux use `sed -i` (no following argument).

### Verify no placeholders were missed

```bash
grep -r '{{PROJECT_NAME}}' {project-name}/.claude/skills/ --include='*.md' || echo "OK: no remaining placeholders"
```

---

## Step 7: Generate `PROJECT_CONFIG.md`

**Capture the playbook source URL first:**

```bash
git remote get-url origin 2>/dev/null
```

Strip any `.git` suffix and convert SSH (`git@github.com:user/repo.git`) to HTTPS (`https://github.com/user/repo`). If no remote exists, use an empty string. Save as `PLAYBOOK_SOURCE`.

Write `{project-name}/.claude/PROJECT_CONFIG.md`:

```markdown
# Project Configuration

Generated by Cybervaldez Flutter Playbook Kickstart

## Settings

| Setting | Value |
|---------|-------|
| Project Name | PROJECT_NAME |
| Project Type | flutter-mobile |
| Flutter Version | {output of `flutter --version` first line} |
| Source Path | lib/ |
| Tests Path | test/ |
| Playbook Source | PLAYBOOK_SOURCE |

## Skills Installed

4 skills from cybervaldez-flutter-playbook are installed in `.claude/skills/`:

- /research — Flutter package research
- /ux-planner — Mobile UX advisor
- /team — Expert personas
- /kaizen — User perspective personas

## Next Steps

1. Run `/ux-planner` to plan your first screen
2. Run `/research {package}` when picking a state management / routing / data library
3. Run `flutter run` to launch on a simulator/device
```

---

## Step 8: Generate Project README

Write `{project-name}/README.md`:

```markdown
# {PROJECT_NAME}

{One-line description — user provides or AI suggests}

## Quick Start

\`\`\`bash
flutter pub get
flutter run
\`\`\`

## Tech Stack

- Flutter SDK
- Dart
- {other packages once added via /research}

## Development Workflow

This project uses the [Cybervaldez Flutter Playbook]({PLAYBOOK_SOURCE}) for structured AI-assisted Flutter development.

### Available Skills

| Skill | Purpose |
|-------|---------|
| `/ux-planner` | Plan mobile UX with options and tradeoffs |
| `/research` | Research Flutter packages before adopting them |
| `/team` | Expert consultation (Marketing, UX, Product, Technical) |
| `/kaizen` | User perspective feedback (accessibility, usability) |

See `.claude/skills/SKILL_INDEX.md` for full details.

### Workflow

1. `/ux-planner` → plan the screen / interaction
2. `/research {package}` → vet any new dependency
3. Implement
4. `flutter test` → widget tests
5. `flutter run` → manual verification on simulator/device

## Project Structure

\`\`\`
lib/                    # Dart source
test/                   # Widget tests
ios/, android/          # Platform projects
techs/                  # Tech research output
.claude/                # Playbook config and skills
pubspec.yaml            # Package manifest
\`\`\`

## Conventions

_To be established as the project grows._
```

---

## Step 9: Verify Scaffold

```bash
# Pull dependencies (no-op for fresh flutter create but harmless)
flutter pub get -C {project-name}

# Static analysis (should be clean)
(cd {project-name} && flutter analyze)

# Widget test (should pass — verifies welcome page renders)
(cd {project-name} && flutter test)
```

If any of these fail, **fix the issue before reporting success**. Do NOT mark kickstart complete with a broken scaffold.

---

## Step 10: Commit and Finalize

Older Flutter versions auto-ran `git init` during `flutter create`; recent versions (3.44+) no longer do. Initialize if needed, then commit:

```bash
# Init only if the project isn't already a git repo
[ -d "{project-name}/.git" ] || git -C {project-name} init -q

git -C {project-name} add .
git -C {project-name} commit -m "Kickstart: branded welcome page + 4 AI skills"
```

Then add the project to the playbook's `.gitignore`:

```bash
echo '{project-name}/' >> .gitignore
```

---

## Step 11: Tell the User

```
★ {project-name} is kickstarted!

Run it on a device or simulator:

  cd {project-name}
  flutter run

⚠ IMPORTANT: Restart Claude Code from inside the project folder
so it picks up the new skills from .claude/skills/.

4 skills installed:
  /ux-planner   — plan your first screen
  /research     — evaluate Flutter packages
  /team         — expert consultation
  /kaizen       — user perspective feedback

After restarting, chart your course:

  /ux-planner "I want to build [your idea]"

The playbook is reusable — you can kickstart another project
any time from the playbook root.

Remember: AI is AI, and AI hallucinates.
Always verify generated code before shipping to the store.
```

---

## Troubleshooting

### `flutter create` Fails

- **Permission errors:** Run from a writable directory; do not run inside the playbook's `.git` or `skills/` folders
- **Name conflict:** If `{project-name}/` already exists, ask the user before proceeding — do NOT silently overwrite
- **Snake_case required:** If user gave a non-snake_case name, normalize and confirm

### Widget Test Fails

The widget test asserts the welcome page renders. If it fails, the most likely cause is:
- `PROJECT_NAME` placeholder not replaced consistently in `lib/main.dart` AND `test/widget_test.dart`
- Package name in `pubspec.yaml` doesn't match the import in the test file

Re-run the sed step and rerun `flutter test`.

### Flutter SDK Not Found

`flutter` must be on PATH. Common installs:
- Official: https://docs.flutter.dev/get-started/install
- macOS via Homebrew: `brew install --cask flutter`
- Verify: `flutter --version` and `flutter doctor`
