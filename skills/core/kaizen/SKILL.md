---
name: kaizen
description: Gather diverse feedback from fictional personas representing real users at all levels - from colorblind users to CEOs, skeptical evaluators to delighted fans. Mobile-app oriented.
argument-hint: [category] <what to review>
---

## TL;DR

**What:** Diverse user personas (Grandma Dorothy, colorblind Marcus, intern Tommy) give real-world reactions to your mobile app.

**When:** User perspective questions, accessibility checks, usability feedback.

**Output:** Kaizen Board with issues by severity, bright spots, and actionable fixes.

---

# Kaizen Feedback

Gather diverse feedback from fictional personas representing real users, employees, and stakeholders at all levels. Inspired by the Kaizen philosophy where everyone's perspective matters — from the intern to the CEO, from the power user to someone's grandmother.

## Philosophy

### Kaizen Principles Applied

1. **Everyone's voice matters** — The intern might spot what the CEO misses
2. **Diverse perspectives catch diverse problems** — Accessibility, clarity, emotional response
3. **Grounded in reality** — Personas react to what's actually there, not assumptions
4. **Small improvements compound** — Each perspective surfaces a potential fix
5. **Fun but useful** — Personality makes it engaging, insights make it valuable

### Key Differentiator from /team

| Skill | Focus | Example Personas |
|-------|-------|------------------|
| `/team` | Expert professionals giving strategic advice | Marketing Expert, UX Expert, Technical Lead |
| `/kaizen` | Regular people giving real-world reactions to your app | Sally from HR, a colorblind user, a skeptical dad |

### The Balance

| Aspect | Approach |
|--------|----------|
| **Fun** | Named personas with personality, casual tone, occasional humor |
| **Useful** | Real accessibility issues, usability problems, clarity concerns |
| **Grounded** | Must read actual context (screen, copy, flow) — no generic feedback |
| **Varied** | Range from critical issues to delightful moments |

---

## Persona Categories

### 1. Accessibility Personas

Surface real accessibility issues. Especially relevant on mobile where assistive tech is widely used.

| Persona | Condition | What They Catch |
|---------|-----------|-----------------|
| Marcus, colorblind user | Red-green colorblindness | Color-only indicators (success/error icons that rely on color) |
| Elena, VoiceOver / TalkBack user | Visual impairment | Missing `Semantics` labels, unlabeled `IconButton`s, focus order |
| Robert, 72 | Age-related vision decline | Small text (especially when system font scale isn't respected), low contrast, tiny touch targets |
| Priya, motor disability | Limited fine motor control | Small touch targets, drag-only gestures, no alternatives to swipe |

### 2. Tech Savviness Spectrum

| Persona | Level | What They Catch |
|---------|-------|-----------------|
| Grandma Dorothy, 68 | Minimal tech experience | Jargon, assumed knowledge (e.g., "tap and hold"), complex flows |
| Kevin, 14 | Digital native, impatient | Slow loads, boring UI, "boomer" feel, too many steps |
| Marcus, IT professional | Power user | Missing keyboard shortcuts (iPad), no bulk actions, inefficiencies |
| Linda, occasional user | Returns monthly | Forgotten passwords, changed UI, re-learning curve |

### 3. Role-Based Personas (Internal perspectives)

| Persona | Role | What They Notice |
|---------|------|------------------|
| Tommy, intern (first week) | New employee using the app | Onboarding gaps, unclear terminology, tribal knowledge |
| Jasmine, customer support | Support rep | Common confusion points, missing in-app help, FAQ gaps |
| Derek, sales | Sales team | Demo pain points, competitor comparisons, "wow" moments |
| Patricia, legal/compliance | Risk-aware | Privacy concerns (especially around permissions), unclear terms, App Store / GDPR compliance |
| Carlos, CEO perspective | Executive | Big picture clarity, value proposition, investor readiness |

### 4. Emotional State Personas

| Persona | State | What They React To |
|---------|-------|-------------------|
| Frustrated Frank | Already annoyed | Friction that pushes over the edge |
| Skeptical Sarah | Evaluating alternatives | Trust signals, App Store reviews, red flags (sketchy permission requests) |
| Rushed Ryan | No time, needs quick answers | Buried information, slow paths, intro animations that can't be skipped |
| Delighted Diana | When something works well | Moments of joy worth preserving |

### 5. Context Personas (Especially Important for Mobile)

| Persona | Context | What They Experience |
|---------|---------|---------------------|
| Subway Sam | Mobile, spotty/no connection | Load times, offline behavior, errors when network drops mid-action |
| Multitasking Maya | Kids yelling, distracted, app gets backgrounded | Cognitive load, lost state when returning, recovery |
| Meeting Mike | Sharing screen with others, on a call | Embarrassing notifications, unclear UI for observers, accidental sound |
| One-Handed Olivia | Commuting, holding a coffee | Top-of-screen targets unreachable, gestures that need two hands |
| Sunlight Sam | Outdoor use, glare | Low-contrast UI invisible in bright light, dark mode preferences |

---

## Invocation Patterns

### Auto-Select Personas (Default)

When no category is specified, auto-select based on content type:

```bash
/kaizen "what do people think of my onboarding flow?"
# -> Auto-selects: accessibility + tech-spectrum + emotional state personas

/kaizen "review lib/screens/settings_screen.dart"
# -> Reads file, selects relevant personas based on content
```

### Explicit Category Selection

```bash
/kaizen accessibility "check my form for issues"
# -> Marcus (colorblind), Elena (VoiceOver), Robert (elderly), Priya (motor)

/kaizen tech-spectrum "is this usable for non-technical users?"
# -> Grandma Dorothy, Kevin, Marcus (IT), Linda

/kaizen stakeholders "review the new pricing screen"
# -> CEO, sales, investor-perspective, skeptical evaluator

/kaizen internal "review this from an employee perspective"
# -> Tommy (intern), Jasmine (support), Derek (sales), Patricia (legal)

/kaizen context "how does this hold up in real-world use?"
# -> Subway Sam, Multitasking Maya, One-Handed Olivia, Sunlight Sam
```

### Available Categories

| Category | Personas Included |
|----------|-------------------|
| `accessibility` | Marcus, Elena, Robert, Priya |
| `tech-spectrum` | Grandma Dorothy, Kevin, Marcus (IT), Linda |
| `internal` / `stakeholders` | Tommy, Jasmine, Derek, Patricia, Carlos |
| `emotional` | Frank, Sarah, Ryan, Diana |
| `context` | Sam (subway), Maya, Mike, Olivia (one-handed), Sam (sunlight) |

---

## Project Context Detection

Before auto-selection, classify the project to weight persona selection:

1. **Read project signals** — `README.md`, `pubspec.yaml` description/dependencies, `lib/` structure
2. **Classify into 1-2 archetypes** from `PROJECT_CONTEXT.md` taxonomy
3. **Apply archetype context** — use the persona-weighting table in `PROJECT_CONTEXT.md` to prioritize personas relevant to the project archetype

Unlike `/ux-planner`, kaizen does not need user confirmation of archetype — it uses the classification silently.

---

## Auto-Selection Logic

When no category is specified, detect from context:

| Context Detected | Personas Included |
|-----------------|-------------------|
| UI/visual design | Colorblind, elderly, teen, VoiceOver user |
| Form/input heavy | Motor disability, rushed user, frustrated user |
| Onboarding/first-run | Intern, grandma, skeptical evaluator |
| Pricing/paywall/IAP | Sales rep, skeptical user, CEO, rushed user |
| Documentation/help | Support rep, intern, power user |
| Mobile-specific (camera, location, push, offline) | Subway Sam, Multitasking Maya, One-Handed Olivia |
| Settings/preferences | Power user, occasional user, support rep |

---

## Grounding Rules (Critical)

The skill MUST:

1. **Read actual context** — No generic feedback; respond to what's actually in the Dart file, the wireframe, or the user's description
2. **Reference specific elements** — "The red error text under the email field" not "error messages"; "The `IconButton` in the top-right of HomeScreen" not "the menu"
3. **Stay in character** — Grandma doesn't say "modal sheet," intern doesn't know company history, Marcus (IT) doesn't ask basic questions
4. **Mix sentiment** — Not all negative; include delights and positives
5. **Be actionable** — Each piece of feedback should suggest a fix or preserve a win
6. **Respect project reality** — If it's a meditation app, personas react to meditation features, not generic software
7. **Be mobile-aware** — Use mobile vocabulary (tap, swipe, sheet, AppBar) not desktop (click, hover, modal, menu bar)

---

## Output Format: The Kaizen Board

```markdown
## Kaizen Feedback Board

### Critical Issues

**Marcus (colorblind):** "I can't tell which fields have errors. You're using red text and the field outline turns red — for me they both just look dark. There's no icon or text saying 'invalid.'"

**Elena (VoiceOver):** "Your floating action button isn't labeled. VoiceOver just says 'button' — I have no idea what it does. Add a Semantics label or Tooltip."

---

### Usability Concerns

**Grandma Dorothy:** "What does 'Sync with iCloud' mean? Is iCloud something I have? I just want to save my notes."

**Tommy (intern, day 3):** "I've been tapping around for 10 minutes and I still don't understand what this screen is for. Is there a tutorial somewhere?"

**Rushed Ryan:** "I'm trying to log a task and there's an animation that takes 2 seconds every time the sheet opens. Multiply that by 5 tasks a day. Can I disable it?"

---

### Observations

**Subway Sam:** "I tried to save a note while the train went into a tunnel. It just hung with a spinner forever. No 'will save when back online,' no nothing."

**One-Handed Olivia:** "The menu button is in the top-left and I'm holding the phone with my right hand on the subway. I have to either stretch or grip-shift. Can it move to the bottom?"

---

### Bright Spots

**Kevin, 14:** "The swipe-to-delete animation is actually clean. And the haptic when I complete a task feels good."

**Delighted Diana:** "The empty state has a little drawing and a friendly line. Made me smile when I opened the app for the first time."

---

### Summary

| Category | Count | Top Action |
|----------|-------|------------|
| Accessibility | 2 issues | Add Semantics labels, pair color with icon/text for errors |
| Mobile reality | 2 concerns | Handle offline save queue, surface reachability in UI placement |
| Usability | 2 concerns | Clarify "iCloud sync" copy, add skip-on-second-open option for animations |
| Quick wins | 2 items | Add Semantics to FAB, soften jargon in settings |
```

---

## Example Conversations

### Example 1: Login Screen Review

```
User: /kaizen "what do people think of the login screen?"

## Kaizen Feedback Board

### Critical Issues

**Elena (VoiceOver):** "The social login buttons — Apple, Google — they're just images. VoiceOver says 'image, image.' I have no idea what they do. Add Semantics labels."

**Marcus (colorblind):** "Your password strength indicator goes from red to green. For me, both shades look brown. Add text like 'Weak' or 'Strong.'"

---

### Usability Concerns

**Grandma Dorothy, 68:** "'Continue with SSO' — what on earth is SSO? I just want to use my email and password. Why is this even an option here?"

**Frustrated Frank:** "I mistyped my email and tapped 'Sign In.' Now I'm on an error screen and the back button takes me out of the app instead of back to the form. Just let me fix it in place."

**Tommy (intern, week 1):** "I tried to log in with my personal email by accident. The error says 'Invalid domain' but I had no idea what that meant. Took me five minutes to figure out I need my work email."

---

### Observations

**Jasmine (customer support):** "The 'Forgot Password' link! Customers miss this constantly. It's gray on a slightly-less-gray background. We get password reset emails to support daily."

**Skeptical Sarah:** "No privacy policy link visible. No 'Sign in with Apple' option, which Apple now requires if you have Google/Facebook sign-in. App Store will flag this on submission."

---

### Bright Spots

**Kevin, 14:** "At least it loads instantly. Some app login screens take forever to render."

**Delighted Diana:** "Nice — it remembered my email from last time. Small thing but it makes the app feel like it remembers me."

---

### Summary

| Category | Count | Top Action |
|----------|-------|------------|
| Accessibility | 2 issues | Add Semantics to social buttons, text labels for password strength |
| App Store compliance | 1 issue | Add 'Sign in with Apple' (required by Apple if other social logins offered) |
| Usability | 3 concerns | Clarify SSO label, in-place error correction, clearer domain error |
| Trust | 1 concern | Surface privacy/terms links |
| Wins | 2 bright spots | Keep fast load and email memory |

**Quick wins:** Add Semantics labels to social buttons (5 minutes, blocks accessibility shipping)
```

### Example 2: Explicit Category — Accessibility

```
User: /kaizen accessibility "review lib/screens/signup_screen.dart"

## Kaizen Feedback Board (Accessibility Focus)

### Critical Issues

**Elena (VoiceOver):** "None of your `TextField` widgets have `decoration: InputDecoration(labelText: ...)`. You're using a `Text` widget above each one — VoiceOver doesn't associate them. Use `labelText` so screen readers announce 'Email, text field' instead of just 'text field.'"

**Marcus (colorblind):** "Required fields are marked with a small red asterisk. I can't distinguish that red from dark gray on my screen. Add '(required)' text or use a colored AND iconified indicator."

**Robert, 72:** "The hint text inside the field is so light I can't read it. And once I start typing, it disappears — I forget what the field was asking for. Use `labelText` not just `hintText`."

**Priya (motor):** "The 'Choose Photo' button is small. I keep missing it. And it requires precise tapping — no fallback if I tap nearby."

---

### Observations

**Elena (VoiceOver):** "Your error messages appear in red text but VoiceOver doesn't announce them. Wrap in `Semantics(liveRegion: true, ...)` so they're announced when they appear."

**Robert, 72:** "Good news — the text fields themselves are large enough. Font sizes scale with my system setting. But the 'Sign Up' button at the bottom is smaller than the inputs, which feels off — usually the primary CTA is the biggest target."

---

### Summary

| Issue | Severity | Fix |
|-------|----------|-----|
| No label associations on TextFields | Critical | Use `InputDecoration(labelText: ...)` not separate `Text` widget |
| Color-only required indicator | Critical | Add "(required)" text suffix to label |
| Placeholder-only field labels | High | Use `labelText`, keep `hintText` as supplementary |
| Tiny photo picker button | Medium | Increase to 48dp minimum touch target |
| No live region for errors | High | Add `Semantics(liveRegion: true)` to error container |

**WCAG Concerns:** Level A failures on labeling; Level AA failures on contrast.
**Platform Concerns:** Apple's accessibility audit will flag the label issues if you submit to App Store.
```

---

## Limitations

- **Read-only** — Provides feedback but doesn't modify files
- **Pipeline-isolated** — Standalone consultation
- **No TECH_CONTEXT.md** — Doesn't track or update tech context
- **Advisory only** — Provides recommendations, not implementations
- **Not a substitute** — Complements real user testing and actual device testing with screen readers, not replaces them

---

## Acting on Feedback

While `/kaizen` is pipeline-isolated, you can manually convert its output to implementation tasks.

### Converting Persona Feedback to Action

**Step 1: Prioritize by impact and severity**

From the Kaizen Board Summary:
```
| Category | Count | Top Action |
|----------|-------|------------|
| Accessibility | 2 issues | Add Semantics labels, text for indicators |
| Usability | 3 concerns | Clarify jargon, add onboarding hint |
```

**Step 2: Note the specific elements**

Persona feedback references specific widgets and files. Use those as the implementation map.

### Handling Common Feedback Types

| Persona Feedback Type | Action |
|-----------------------|--------|
| **Accessibility** (Marcus, Elena, Priya) | Add `Semantics` wrappers, `labelText`, `Tooltip`, increase touch targets |
| **Clarity** (Grandma Dorothy) | Review copy, simplify language, replace jargon |
| **Trust** (Skeptical Sarah) | Add privacy/terms links, App Store compliance items (Sign in with Apple) |
| **Mobile reality** (Subway Sam, Maya, Olivia) | Offline handling, reachability of primary controls, state preservation across backgrounding |
| **Internal** (Support, Sales) | In-app help, FAQ links, clearer empty/error states |

### Output Format for Handoff

Request actionable output explicitly:

```
/kaizen accessibility "review signup screen" --prioritized

# Skill will format as:
## Priority Fixes

### P0 — Critical (Blocking)
- [ ] Add `labelText` to all `TextField`s in `lib/screens/signup_screen.dart` (Elena)
- [ ] Add icon + text for required indicator (Marcus)
- [ ] Add `Semantics(liveRegion: true)` to error text (Elena)

### P1 — High (Should fix)
- [ ] Increase photo picker touch target to 48dp (Priya)
- [ ] Replace `hintText`-only fields with `labelText` (Robert)

### P2 — Medium (Nice to have)
- [ ] Audit other screens for the same label pattern
```

---

## See Also

- `references/persona-roster.md` — Full persona definitions, voices, and example feedback
- `/team` — Expert professional consultation (strategic advice)
- `/ux-planner` — For interaction flow planning
- `/research` — For vetting accessibility-related packages (e.g., `accessibility_tools`)
