# Tech Context Detection (Flutter)

Shared reference for skills to detect and handle technology-specific patterns. Scoped to Flutter mobile packages.

---

## Preflight: Playbook Assumptions

### Assumption 1: Single Project Context

The playbook assumes Claude is working within **one coherent Flutter project** (one `pubspec.yaml`).

| Works Well | May Need Adjustment |
|------------|---------------------|
| Single Flutter app | Melos / multi-package monorepo |
| App + small package alongside | Federated plugin development |

### Assumption 2: Tech Detection is Task-Scoped

Skills detect packages mentioned in **the current task**, not the entire `pubspec.yaml`.

| Implication | Mitigation |
|-------------|------------|
| May miss packages used elsewhere | Run `/research` for key packages upfront |
| Reference docs are per-package, not per-project | Keep `techs/` folder as project memory |

### Assumption 3: No Persistent Project Type

Each session re-reads `pubspec.yaml` and project files. Run `/research {your-state-mgmt-package}` early to establish project context.

---

## What the Playbook IS and ISN'T

| IS | ISN'T |
|----|-------|
| Planning + research toolkit for Flutter | Implementation guard / linter |
| Convention guide | Architectural constraint |
| Documentation pipeline | "Pick one per category" framework |

The playbook doesn't restrict which packages you use. It documents patterns for whatever you choose.

---

## Two-Phase Research

Skills use lazy evaluation:

1. **Phase 1 (On package mention):** `/research` creates `techs/{package}/README.md` with domain classification
2. **Phase 2 (On skill invocation):** Each skill produces `references/{package}.md` when needed

---

## Domain Classification Table (Flutter)

| Domain | Examples | Skills Affected |
|--------|----------|-----------------|
| **State Management** | Riverpod, Provider, Bloc, GetX, MobX, Redux | ux-planner |
| **UI Components** | Material widgets, Cupertino, fluent_ui, shadcn_flutter, flutter_svg | ux-planner |
| **Networking / Data Fetching** | dio, http, retrofit, chopper, graphql_flutter | ux-planner |
| **Form Handling** | flutter_form_builder, formz, reactive_forms | ux-planner |
| **Animation** | Implicit animations, Hero, Lottie, Rive, flutter_animate, animations | ux-planner |
| **Routing** | GoRouter, AutoRoute, Beamer, Navigator 1.0 | ux-planner |
| **Testing Tools** | flutter_test, mocktail, mockito, patrol, golden_toolkit, integration_test | (no skills currently — Flutter test skills are TBD) |
| **Local Storage / DB** | shared_preferences, Hive, Drift, Isar, sqflite, ObjectBox | ux-planner |
| **Auth** | firebase_auth, supabase_flutter, google_sign_in, sign_in_with_apple | ux-planner |
| **Theming / Styling** | ThemeData, flex_color_scheme, flutter_styled_toast | ux-planner |
| **Platform Integration** | url_launcher, share_plus, image_picker, permission_handler | ux-planner |
| **Push / Notifications** | firebase_messaging, flutter_local_notifications | ux-planner |
| **Analytics / Monitoring** | firebase_analytics, sentry_flutter, posthog_flutter | (advisory only) |
| **Internationalization** | intl, flutter_localizations, easy_localization | ux-planner |

**Note on "Skills Affected":** This playbook only ships `/ux-planner` as a technical skill — `/research`, `/team`, and `/kaizen` are advisory and don't consume tech-specific references. When implementation/testing/observability skills are added later, this table will expand.

---

## Skill Concern Matrix

When producing a reference doc for `/ux-planner`, evaluate these concerns against the package:

### ux-planner
| Concern | Question |
|---------|----------|
| Widget constraints | Does this package provide widgets that constrain or enable specific UI patterns? (e.g., Bloc's BlocBuilder, GoRouter's ShellRoute) |
| Async feedback | Does this package affect how loading/error states should be shown? (e.g., AsyncValue from Riverpod, Bloc state classes) |
| Accessibility | Does this package have accessibility implications? (e.g., custom widgets needing Semantics wrappers) |
| Navigation patterns | Does this package change how navigation should be planned? (e.g., GoRouter declarative vs Navigator 2.0 imperative) |
| Form patterns | Does this package change how forms should be designed? (e.g., reactive_forms, formz validators) |
| Platform behavior | Does this package introduce iOS vs Android divergence the UX plan should address? (e.g., Cupertino-aware navigation) |

**Threshold:** Produce a `references/{package}.md` if 2+ concerns are relevant.

---

## Tech Context Detection Preamble

Each skill that consumes tech context should include this check:

```markdown
## Tech Context Detection

Before executing:
1. Scan task for Flutter package mentions
2. For each package detected:
   a. Check `techs/{package}/README.md` exists — if not, run `/research {package}` first
   b. Check `references/{package}.md` exists in this skill's directory — if not AND domain affects this skill:
      - Read `TECH_CONTEXT.md` for concern matrix
      - Evaluate concerns (see matrix above)
      - If 2+ concerns relevant, produce reference doc
3. Read relevant reference docs and apply patterns
```

---

## Reference Doc Style

- **Practical and actionable** — Dart code snippets, widget patterns, conventions
- **Tables for quick reference** — patterns, anti-patterns, checklists
- **No theory/overview** — just patterns the skill needs
- **Anti-patterns clearly marked** — GOOD vs BAD examples
- **Greppable section headers** — easy to search

---

## Extending the Domain Table

The domain table is extensible. When a new package doesn't fit existing domains, add a new row.

### When to Add a Domain

- Multiple packages share similar pipeline impacts
- Existing domains don't capture the package's nature
- 2+ skills would need similar reference patterns

### Example: A new "Camera / Media Capture" domain

If you adopt `camera`, `image_picker`, `mobile_scanner`, etc.:

| Domain | Examples | Skills Affected |
|--------|----------|-----------------|
| **Camera / Media Capture** | camera, image_picker, mobile_scanner | ux-planner |

Concerns for ux-planner: permission flows (iOS vs Android), preview behavior, error states (denied permission, hardware unavailable).

---

## Flutter-Specific Notes

### Platform Divergence

Many Flutter packages behave differently on iOS vs Android. When producing references, call out:
- iOS-only or Android-only APIs
- Platform channel requirements (Info.plist, AndroidManifest.xml)
- Permission prompt differences
- Visual conventions (Cupertino vs Material)

### Null Safety

Assume sound null safety. Flag packages that haven't migrated as a research finding (likely unmaintained).

### Federated Plugins

Some packages are federated (`package_name`, `package_name_platform_interface`, `package_name_ios`, etc.). Reference docs should target the user-facing package, not the platform implementations.
