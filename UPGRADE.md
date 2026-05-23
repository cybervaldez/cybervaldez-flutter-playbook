# Cybervaldez Flutter Playbook - Upgrade Guide

> For existing Flutter mobile projects that want structured AI-assisted development without starting over.
>
> **What you'll get:** 4 skills layered on top of your existing codebase — research, ux-planner, team, kaizen. Your code stays untouched.

---

## Setup

Copy your existing Flutter project into the playbook root as a subfolder:

```bash
# From the playbook root
cp -r /path/to/my-flutter-app .
```

---

## CRITICAL CONSTRAINTS

- Do NOT modify existing project files (Dart code, configs, tests, pubspec.yaml)
- Do NOT restructure the project's directory layout
- Do NOT replace existing tooling (test framework, lints, CI/CD)
- The playbook layers ON TOP of existing work — it does not replace it
- The playbook is a **factory** — the playbook root stays untouched, projects live as subfolders
- Best suited for alpha/prototype-stage projects — be honest if the project is too mature

---

## Pre-Flight: Auto-Detect Project Folder

1. **Scan ALL subdirectories** in the playbook root — do not stop at the first match.
2. **Skip known playbook dirs:** `skills/`, `.git/`, `.claude/`, `.github/`
3. **Find dirs** that contain `pubspec.yaml` but do **NOT** have `.claude/skills/research/SKILL.md`
4. **If one match** → that's the project. Use `{project-name}` as the detected folder name in all paths below. All steps run from the playbook root.
5. **If multiple matches** → ask the user which one to upgrade.
6. **If no matches** → **STOP:**
   > "No un-upgraded Flutter project found. Copy your project into this directory first — see the Setup section above."
7. **If matched folder already has `.claude/skills/research/SKILL.md`** → **STOP:**
   > "This project already has skills installed. UPGRADE is for projects that haven't adopted the playbook yet."

---

## Step 1: Project Scan

**Verify it's actually a Flutter project:**

```bash
# pubspec.yaml exists AND declares flutter SDK
grep -q "^  flutter:" {project-name}/pubspec.yaml && grep -q "sdk: flutter" {project-name}/pubspec.yaml
```

If this fails (e.g., it's a pure Dart package, not a Flutter app), **STOP** and tell the user this playbook is for Flutter mobile apps specifically.

### Detect existing infrastructure

| Signal | How to Detect |
|--------|---------------|
| Lib structure | `find {project-name}/lib -type f -name "*.dart" \| head -20` |
| Test files | `find {project-name}/test -type f -name "*_test.dart" 2>/dev/null \| wc -l` |
| Existing `.claude/` folder | `ls -la {project-name}/.claude/ 2>/dev/null` |
| CI/CD pipelines | `ls {project-name}/.github/workflows/ 2>/dev/null` |
| Git status | `git -C {project-name} status --porcelain` (only if `.git` exists) |
| Dependencies | `grep -A 100 "^dependencies:" {project-name}/pubspec.yaml \| grep -E "^  [a-z]" \| wc -l` |

### Gate Checks

**Git check:** First check if the project has its own git repo: `[ -d {project-name}/.git ]`

- **No `.git` directory** → **WARN** but don't block:
  > "No git repo found in `{project-name}/`. Upgrade will proceed; you can run `git init` later."
- **Has `.git` directory** → Check for dirty tree: `git -C {project-name} status --porcelain`
  - If output → **ABORT:** "Your working tree has uncommitted changes. Please commit or stash first."
  - If clean → proceed

---

## Step 2: Tech Stack Research

Identify Flutter packages from `pubspec.yaml`:

```bash
# Extract direct dependencies (not flutter SDK itself, not dev_dependencies-only flags)
awk '/^dependencies:/{flag=1; next} /^[a-z]/{flag=0} flag && /^  [a-z]/{print $1}' {project-name}/pubspec.yaml | tr -d ':'
```

**Skip:** `flutter` SDK itself, `cupertino_icons` (cosmetic default).

For each remaining package, follow the `/research` workflow (web search + domain classification per `skills/TECH_CONTEXT.md`).

**Implementation note:** Research each package sequentially using a single agent. Skip the per-tech user confirmation (research SKILL.md Step 4) during upgrade — findings are reviewed collectively in Step 3.

Save findings to `{project-name}/techs/{package}/README.md`.

---

## Step 3: Compatibility Assessment

**Present an honest, structured assessment.**

### Complexity Indicators

| Signal | Value | Impact |
|--------|-------|--------|
| Lib files | N | >100 = warning |
| Dependencies | N | >20 = warning |
| Existing tests | N | >0 = good signal, not conflict |
| CI/CD | Y/N | If yes = note for manual reconciliation |
| Existing `.claude/` | Y/N | If yes = will be merged carefully |

### Tech Stack Summary

| Package | Domain | Key Finding |
|---------|--------|-------------|
| {package} | {domain} | {1-line summary} |

### Pros / Cons

**Pros:**
- Structured skill pipeline (UX planning + research)
- Tech-aware AI assistance via research docs
- Expert + user persona feedback on-demand

**Cons:**
- The 4 included skills are advisory/planning — no implementation guards (`/coding-guard`), no test generation (`/e2e-guard`), no observability auditing (`/cli-first`). Flutter-specific versions of those don't exist yet in this playbook.
- Convention conflicts: skills may suggest patterns that differ from existing team conventions
- Maturity mismatch: For projects past prototype stage, the planning skills may feel redundant

### Verdict

Present one of:

```
ASSESSMENT: GOOD FIT
{2-3 sentences}. The playbook's planning + research skills will fit naturally.
Proceed with upgrade?
```

```
ASSESSMENT: PROCEED WITH CAUTION
{2-3 sentences}. Existing test infrastructure / CI means the playbook's advisory skills
supplement but don't replace what's there.
Proceed with upgrade?
```

```
ASSESSMENT: NOT RECOMMENDED
{2-3 sentences}. This project has {N} lib files, {M} deps, mature CI. Adaptation cost
likely exceeds benefit.
Proceed anyway?
```

User must explicitly confirm.

---

## Step 4: Install Skills

### 4.1: Handle Existing `.claude/` Folder

```bash
# Preserve existing .claude/ contents — only add skills/ subdirectory
mkdir -p {project-name}/.claude/skills
```

Leave `{project-name}/.claude/settings.json` and `settings.local.json` untouched if they exist.

### 4.2: Copy Skills

```bash
# Core skills (3)
cp -r skills/core/* {project-name}/.claude/skills/

# Research skill + supporting docs
cp skills/TECH_CONTEXT.md {project-name}/.claude/skills/
cp skills/SKILL_INDEX.md {project-name}/.claude/skills/
cp skills/PROJECT_CONTEXT.md {project-name}/.claude/skills/
cp -r skills/research {project-name}/.claude/skills/
```

### 4.3: Create techs/ Directory

If not already created from Step 2:

```bash
mkdir -p {project-name}/techs
[ -f {project-name}/techs/README.md ] || cat > {project-name}/techs/README.md << 'EOF'
# Technologies

Research artifacts for technologies/packages used in this project.

## Researched Technologies

| Technology | Status | Domain | Description |
|------------|--------|--------|-------------|
EOF
```

### 4.4: Replace Placeholders

The only placeholder used in this playbook's skills is `{{PROJECT_NAME}}`. Use the snake_case package name from `pubspec.yaml` (the `name:` field):

```bash
PROJECT_NAME=$(grep "^name:" {project-name}/pubspec.yaml | awk '{print $2}')

find {project-name}/.claude/skills -type f -name '*.md' -exec sed -i '' \
  -e "s|{{PROJECT_NAME}}|$PROJECT_NAME|g" \
  {} +
```

> **macOS sed note:** `sed -i ''` (empty string after `-i`) is correct for BSD sed. On Linux use `sed -i` (no following argument).

### 4.5: Generate PROJECT_CONFIG.md

**Capture the playbook source URL first:**

```bash
git remote get-url origin 2>/dev/null
```

Strip any `.git` suffix and convert SSH to HTTPS. Save as `PLAYBOOK_SOURCE`.

Write `{project-name}/.claude/PROJECT_CONFIG.md`:

```markdown
# Project Configuration

Generated by Cybervaldez Flutter Playbook Upgrade

## Settings

| Setting | Value |
|---------|-------|
| Project Name | PROJECT_NAME |
| Project Type | flutter-mobile |
| Flutter Version | {output of `flutter --version` first line} |
| Source Path | lib/ |
| Tests Path | test/ |
| Playbook Source | PLAYBOOK_SOURCE |
| Upgraded From | {brief description, e.g. "Flutter app with N lib files, M deps, Riverpod state mgmt"} |

## Skills Installed

4 skills from cybervaldez-flutter-playbook are installed in `.claude/skills/`:

- /research — Flutter package research
- /ux-planner — Mobile UX advisor
- /team — Expert personas
- /kaizen — User perspective personas

## Next Steps

Pick your starting point:

| If you want to... | Run |
|-------------------|-----|
| Plan a new screen / feature | `/ux-planner "I want to add [feature]"` |
| Vet a Flutter package | `/research {package}` |
| Get expert feedback | `/team "review PROJECT_NAME and suggest improvements"` |
| Get user-perspective feedback | `/kaizen "evaluate PROJECT_NAME from a user perspective"` |
```

---

## Step 5: README Consolidation

**Merge playbook development workflow into the project's existing README.**

1. **Read** `{project-name}/README.md` (if it exists)
2. **Identify** what's already documented
3. **Add missing sections** from the template below — do NOT duplicate
4. **Present** the merged README to the user for approval before saving
5. **Save** only after user confirms

### Sections to add (if missing):

```markdown
## Development Workflow

This project uses the [Cybervaldez Flutter Playbook](PLAYBOOK_SOURCE) for structured AI-assisted Flutter development.

### Available Skills

| Skill | Purpose |
|-------|---------|
| `/ux-planner` | Plan mobile UX with options and tradeoffs |
| `/research` | Research Flutter packages before adopting them |
| `/team` | Expert consultation |
| `/kaizen` | User perspective feedback |

See `.claude/skills/SKILL_INDEX.md` for full details.
```

---

## Step 6: Report & Next Steps

Add `{project-name}/` to the **playbook root** `.gitignore`:

```bash
echo '{project-name}/' >> .gitignore
```

**Tell the user:**

```
UPGRADE COMPLETE: {PROJECT_NAME}

Skills installed: {project-name}/.claude/skills/ (4 skills)
Tech research: {project-name}/techs/ ({N} packages documented)

IMPORTANT: Open a new Claude Code session from inside the project folder.

What do you want to do first?

  /ux-planner "I want to add [feature]"           — plan a new screen
  /research {package}                              — vet a Flutter package
  /team "review {PROJECT_NAME}..."                 — expert feedback
  /kaizen "evaluate {PROJECT_NAME}..."             — user perspective

Your existing code is untouched. The playbook adds planning + research
structure around your work — it doesn't replace anything.

Remember: AI is AI, and AI hallucinates.
Always verify generated code before shipping.
```

---

## Troubleshooting

### Dirty Git Working Tree

Detected at Step 1. Only checked if `{project-name}/.git` exists (prevents false positives from parent repos).
> "Your working tree has uncommitted changes. Please commit or stash first."

### No Git Repo

Detected at Step 1 by checking for `{project-name}/.git`. Warns but doesn't block.

### Not a Flutter Project

If `pubspec.yaml` exists but doesn't declare the Flutter SDK (e.g., pure Dart package), **HARD STOP** — this playbook is for Flutter mobile only.

### Partial Upgrade (Failed Midway)

1. Check what was installed:
   ```bash
   ls {project-name}/.claude/skills/ 2>/dev/null  # Skills copied?
   ls {project-name}/techs/ 2>/dev/null            # Tech research done?
   cat {project-name}/.claude/PROJECT_CONFIG.md 2>/dev/null  # Config generated?
   ```

2. Resume from failure point:
   - If skills missing → Re-run Step 4
   - If placeholders unreplaced → Re-run the `sed` command from Step 4.4
   - If README not merged → Re-run Step 5
   - If PROJECT_CONFIG missing → Re-run Step 4.5
