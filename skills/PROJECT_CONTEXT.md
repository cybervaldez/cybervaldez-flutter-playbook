# Project Context Detection (Flutter Mobile)

Shared reference for `/ux-planner` and `/kaizen` to classify projects by content archetype and rank suggestions/personas accordingly.

---

## Content Archetype Taxonomy

Every Flutter mobile app maps to 1-2 archetypes. These drive UX recommendations and persona selection — not restrictions.

| Archetype | Mobile Examples | Natural Navigation Patterns |
|-----------|----------------|----------------------------|
| `text-heavy` | Reader apps, news, knowledge base, Bible/Quran apps | Push-based hierarchical, drawer for sections |
| `data-dashboard` | Analytics, fitness trackers, finance apps | Bottom nav with overview tab, drill-down to detail screens |
| `form-heavy` | Onboarding, settings, surveys, banking applications | Multi-step flow with progress indicator, modal sheets |
| `media-gallery` | Photo apps, video catalogs, marketplace browsing | Grid views, hero transitions to detail, lightbox/gallery views |
| `task-management` | Todo, project mgmt, habit trackers | List + bottom nav, FAB for create, swipe actions |
| `real-time` | Chat, social feeds, multiplayer, collaboration | Tab navigation, push notifications, in-app banners |
| `e-commerce` | Mobile commerce, food delivery, ticket booking | Bottom nav (Home/Search/Cart/Profile), product detail screens |
| `landing-page` | (Less common on mobile) Marketing apps, pre-launch waitlists | Single hero screen with CTA, minimal navigation |

---

## Detection Instructions

**When:** At the start of `/ux-planner`, after Tech Context Detection.

**How:**

1. **Read project signals** (in priority order):
   - `README.md` — project description, purpose, features
   - `pubspec.yaml` — `description:` field, dependencies (e.g., `fl_chart` → data-dashboard, `chewie`/`video_player` → media-gallery, `cached_network_image` → media-heavy)
   - `lib/` structure — scan for route definitions or feature folders

2. **Classify into 1-2 archetypes** based on:
   - Primary content type (text, data, media, tasks, forms)
   - User interaction model (reading, monitoring, creating, browsing, managing)
   - Core dependencies that signal domain

3. **Present to user for confirmation** before applying:

```
Based on your project, I'd classify this as: **task-management**
(Todo app with persistence via Drift, list-focused UI)

Does this match your intent? If not, which archetype fits better?
- text-heavy, data-dashboard, form-heavy, media-gallery
- task-management, real-time, e-commerce, landing-page
```

4. **Apply classification** only after user confirms or corrects.

**Session-scoped:** Classification is NOT written to disk. Each session re-reads project files.

---

## Per-Skill Mapping

### ux-planner

Use the confirmed archetype to prioritize clarifying questions:

| Archetype | Priority Questions |
|-----------|-------------------|
| `text-heavy` | "How long are typical articles?" · "Reading mode (font size adjust, dark mode)?" · "Offline reading needed?" · "Search or category-first?" |
| `data-dashboard` | "Primary metric the user opens the app to check?" · "Drill-down depth?" · "Pull-to-refresh or real-time?" · "Offline data tolerance?" |
| `form-heavy` | "How many steps/fields?" · "Resume mid-form across sessions?" · "Conditional fields based on prior answers?" · "Keyboard handling (autofill, biometric)?" |
| `media-gallery` | "Grid browsing or feed?" · "Filtering/sorting needed?" · "Upload/capture or consume-only?" · "Lazy-load strategy?" |
| `task-management` | "Status workflow (how many states)?" · "Single user or collaborative?" · "Swipe actions or long-press menus?" · "Offline-first?" |
| `real-time` | "Threading or flat?" · "Presence/typing indicators?" · "Push notification design?" · "Read receipt model?" |
| `e-commerce` | "Cart model?" · "Checkout steps?" · "Guest checkout vs forced login?" · "Payment methods (Apple Pay, Google Pay, cards)?" |
| `landing-page` | "Primary CTA?" · "App preview or feature carousel?" · "Pre-launch waitlist or full launch?" |

Annotate options analysis with archetype fit:
```
### Option A: [Name] (Recommended for {archetype})
```

### kaizen

Archetype guides persona auto-selection weighting:

| Archetype | Priority Personas | Why |
|-----------|------------------|-----|
| `text-heavy` | Grandma Dorothy, Rushed Ryan, Elena (screen reader), Robert (72) | Readability, scannability, accessibility, font size |
| `data-dashboard` | Marcus (IT professional), Marcus (colorblind), Frustrated Frank | Efficiency, data legibility, loading tolerance |
| `form-heavy` | Tommy (intern), Frustrated Frank, Priya (motor disability), Robert (72) | Field clarity, friction, input precision, autofill |
| `media-gallery` | Kevin (14), Robert (72), Subway Sam | Visual appeal, touch targets, slow connections |
| `task-management` | Marcus (IT professional), Tommy (intern), Multitasking Maya | Efficiency, learnability, multitasking |
| `real-time` | Rushed Ryan, Elena (screen reader), Subway Sam | Speed, accessibility, connectivity |
| `e-commerce` | Skeptical Sarah, Carlos (CEO), Grandma Dorothy, Subway Sam | Trust, decision-making, usability, payment friction |
| `landing-page` | Derek (sales), Skeptical Sarah, Rushed Ryan | Persuasion, trust, attention span |

---

## Web Research Guidance

**When:** User asks for design inspiration, or context would benefit from current mobile trends.

**How:** Use inline `WebSearch` (NOT `/research` — design trends aren't package classifications).

```
WebSearch "{archetype} mobile app design trends {current_year}"
WebSearch "{archetype} iOS Android UI patterns {current_year}"
```

**Output:** Summarize 2-3 trending patterns to inform recommendations.

**Skip when:** User wants to move fast, or the archetype mapping already provides sufficient guidance.

---

## Design Decisions

| Decision | Rationale |
|----------|-----------|
| Session-scoped, not persisted | Respects Assumption 3 — each session re-reads README.md / pubspec.yaml |
| Soft recommendations, not hard filters | All options remain available; archetype just annotates "Recommended" |
| User confirmation required | Present classification before applying |
| Web research is optional | Only when user asks; uses `WebSearch`, not `/research` |
| 1-2 archetypes per project | Apps can blend (e.g., "task-management + form-heavy" for a todo app with detailed task creation) |

---

## Mobile-Specific Considerations

When classifying mobile projects, weigh these signals:

| Signal | Likely Archetype |
|--------|-----------------|
| `fl_chart`, `syncfusion_flutter_charts` in deps | data-dashboard |
| `video_player`, `chewie`, image-heavy deps | media-gallery |
| `flutter_chat_ui`, websockets, `socket_io_client` | real-time |
| `flutter_stripe`, `pay`, `in_app_purchase` | e-commerce |
| `flutter_form_builder`, `reactive_forms` | form-heavy |
| `flutter_local_notifications` prominent | task-management or real-time |
| Heavy use of `RichText`, `flutter_markdown` | text-heavy |
| Only one route, no bottom nav | landing-page (rare) |
