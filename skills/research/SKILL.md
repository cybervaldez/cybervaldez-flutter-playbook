---
name: research
description: Research Flutter packages and classify their impact on the playbook. Use before adopting a new pub.dev package.
argument-hint: <package name>
---

## TL;DR

**What:** Research a Flutter package, classify its domain, document pipeline impact.

**When:** Before adopting a new pub.dev package. Enables tech-aware skills.

**Output:** `techs/{package}/README.md` with domain classification and skill impact matrix.

---

# /research — Flutter Package Research (Phase 1)

Research a Flutter package and classify its domain and pipeline impact. This is **Phase 1** of two-phase research:

1. **Phase 1 (this skill):** Domain classification → `techs/{package}/README.md`
2. **Phase 2 (automatic):** Skill-specific references produced lazily when skills are invoked with the package

**IMPORTANT:** Research should happen in your **kickstarted project**, not the playbook source. Projects have real context (existing packages, conventions, target platforms) that makes research deterministic and useful.

## What It Does

1. Identify and research the package via web search (pub.dev, GitHub, official docs)
2. Classify the package's domain(s) per `TECH_CONTEXT.md`
3. **Present findings to user for confirmation**
4. Document pipeline impact (which skills are affected)
5. Produce `techs/{package}/README.md` (only after user confirms)

## Usage

```
/research riverpod
/research go_router
/research drift
/research {any-pub.dev-package}
```

---

## Step 1: Check for Existing Research

Check if `techs/{package}/README.md` exists:

- If exists → report what's there. Ask user: update existing research or done?
- If not → proceed to Step 2.

---

## Step 2: Identify the Package

Web search for "{package} flutter pub.dev" to find the canonical package.

Key sources (in order of trust):
1. **pub.dev/packages/{package}** — the package page (pub points, likes, popularity)
2. **GitHub repo** — README, recent activity, maintainer
3. **Official docs site** (if separate from GitHub)

If multiple candidates (e.g., `provider` vs `riverpod` vs `flutter_riverpod`):

```
Which {package}?
  1. {Best match} — {one-line description, pub points}
  2. {Second match} — {one-line description, pub points}
  3. Something else
```

If one clear match, confirm directly:
```
{package}: {one-line description}. Correct?
```

**Maintenance signals to surface:**
- Null safety migrated? (un-migrated = likely abandoned)
- Last update on pub.dev (>1 year = caution flag)
- Flutter Favorite badge?
- Plugin verified publisher?

---

## Step 3: Research & Domain Classification

Using the confirmed identity, web search for:
- Core concepts (what problem does it solve?)
- Ecosystem (related packages, integrations)
- Common patterns and anti-patterns
- iOS vs Android divergence (if any)
- Testing considerations

Then classify into one or more domains using the Domain Classification Table from `TECH_CONTEXT.md`:

| Domain | Examples |
|--------|----------|
| **State Management** | Riverpod, Provider, Bloc, GetX, MobX |
| **UI Components** | Material, Cupertino, fluent_ui, shadcn_flutter |
| **Networking / Data Fetching** | dio, http, retrofit, chopper |
| **Form Handling** | flutter_form_builder, formz, reactive_forms |
| **Animation** | flutter_animate, Lottie, Rive |
| **Routing** | GoRouter, AutoRoute, Beamer |
| **Testing Tools** | flutter_test, mocktail, patrol, golden_toolkit |
| **Local Storage / DB** | shared_preferences, Hive, Drift, Isar |
| **Auth** | firebase_auth, supabase_flutter, google_sign_in |
| **Theming / Styling** | flex_color_scheme |
| **Platform Integration** | url_launcher, share_plus, image_picker |
| **Push / Notifications** | firebase_messaging, flutter_local_notifications |
| **Analytics / Monitoring** | firebase_analytics, sentry_flutter |
| **Internationalization** | intl, easy_localization |

(Full table with affected skills in `TECH_CONTEXT.md`.)

---

## Step 4: Present & Confirm (REQUIRED)

**CRITICAL:** Present research findings to user and wait for confirmation before saving.

Present findings in this format:

```
Based on my research:

**{package}:** {one paragraph description of what it is and what problem it solves}

**Domain(s):** {domain classification from table above}

**Maintenance signals:**
- Null safety: {Yes/No}
- Last pub.dev update: {date}
- Pub points / likes: {numbers}
- Flutter Favorite: {Yes/No}
- Verified publisher: {Yes/No or name}

**Platform support:** {iOS / Android / Both / Plus Web/Desktop}

**Pipeline Impact:**
- /ux-planner: {why this skill is affected, or "not affected"}
- (other skills are advisory and don't consume tech references)

**Key Patterns:**
- {pattern 1}
- {pattern 2}
- {pattern 3}

**Common Anti-Patterns:**
- {anti-pattern 1}
- {anti-pattern 2}

Is this correct? Any corrections or additional context about how you'll use {package}?
```

**User can respond:**
- **Confirm** — "Yes" or "Correct" → Proceed to Step 5
- **Correct** — "Actually I'm using it for X, not Y" → Update classification and re-confirm
- **Add context** — "I'll use this alongside Riverpod" → Include in README

**Do NOT proceed to Step 5 until user confirms.**

---

## Step 5: Produce Package README (After Confirmation)

**Only after user confirms findings in Step 4**, create `techs/{package}/README.md`:

```markdown
# {Package Name}

{One paragraph description — what it is, what problem it solves}

## Package Info

| Field | Value |
|-------|-------|
| pub.dev | https://pub.dev/packages/{package} |
| GitHub | {url} |
| Null safety | {Yes/No} |
| Latest version | {version} |
| Pub points | {N}/160 |
| Flutter Favorite | {Yes/No} |
| Verified publisher | {Yes/No, publisher name} |
| Platforms | {iOS, Android, Web, Desktop} |

## Domain Classification

| Domain | Applies |
|--------|---------|
| State Management | {Yes/No} |
| UI Components | {Yes/No} |
| Networking / Data Fetching | {Yes/No} |
| Form Handling | {Yes/No} |
| Animation | {Yes/No} |
| Routing | {Yes/No} |
| Testing Tools | {Yes/No} |
| Local Storage / DB | {Yes/No} |
| Auth | {Yes/No} |
| Theming / Styling | {Yes/No} |
| Platform Integration | {Yes/No} |
| Push / Notifications | {Yes/No} |
| Analytics / Monitoring | {Yes/No} |
| Internationalization | {Yes/No} |

## Pipeline Impact

| Skill | Impact | Reason |
|-------|--------|--------|
| /ux-planner | {High/Medium/Low/None} | {Why} |

## User's Use Case

{If user provided context during confirmation, include it here}

## Core Concepts

{Brief summary — just enough for skills to understand the package}

## Common Patterns

{Patterns that affect how skills operate, with Dart code snippets}

## Anti-Patterns & Gotchas

{Common mistakes — useful as a future linter checklist}

## Platform Divergence

{Any iOS vs Android differences, required Info.plist / AndroidManifest entries, permission prompts}

## Testing Considerations

{How this package affects widget testing — mocking strategies, golden tests, etc.}

## Resources

- pub.dev: {url}
- GitHub: {url}
- Official docs: {url if separate}
```

---

## Step 6: Report

After saving the README, report to the user:

```
✓ Research complete for {package}

Domain: {primary domain(s)}
Pipeline impact: {affected skills, or "advisory only"}
Use case: {user's stated use case, if provided}
Maintenance: {Yes/No null safety, last update date}

Saved: techs/{package}/README.md

Skill-specific reference docs will be produced automatically when you invoke
/ux-planner with {package} context.

To manually produce all reference docs now, say "produce all {package} references".
```

---

## Manual Full Research (Optional)

If user requests "produce all {package} references", evaluate `/ux-planner` against the package using the Skill Concern Matrix in `TECH_CONTEXT.md` and produce a reference doc if 2+ concerns are relevant.

This bypasses lazy evaluation for users who want complete docs upfront.

---

## Limitations

- **Modifies files** — Creates `techs/{package}/README.md` after user confirmation
- **Pipeline position** — Pre-implementation; informs `/ux-planner` for the current playbook
- **Prerequisites** — Web search access required; user confirmation before saving
- **Scope** — This playbook only includes `/ux-planner` as a tech-consuming skill. As more skills are added to this playbook, the impact table will grow.

## See Also

- `/ux-planner` — Consumes tech context for UX planning
- `TECH_CONTEXT.md` — Domain classification and skill concern matrix
