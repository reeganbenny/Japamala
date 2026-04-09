# Japamala — Technical Requirements

Christian prayer app (**ജപമാല**). This document captures stack, architecture, and engineering constraints agreed during planning.

---

## 1. Platforms & release strategy

| Item | Requirement |
|------|-------------|
| Primary framework | **React Native** |
| Initial target | **Android** (emulator + physical devices) |
| Secondary target | **iOS** (same codebase; Xcode, signing, and App Store deferred until after Android MVP) |
| Tooling | **Expo (managed workflow)** recommended unless native modules require ejecting early |

---

## 2. Language & tooling

| Item | Requirement |
|------|-------------|
| Application language | **TypeScript** |
| UI text / content | **Malayalam** primary; **English** where dual labels are specified (e.g. prayer categories) |
| Malayalam rendering | Bundle a **Malayalam-capable font**; do not rely solely on system fallback on Android |
| Package manager | Align with template default (npm or yarn); lock versions for reproducible builds |

---

## 3. Core dependencies (planned)

| Concern | Suggested library / approach |
|---------|------------------------------|
| Navigation | `@react-navigation/native`, native stack, bottom tabs |
| Gestures / animations | `react-native-gesture-handler`, `react-native-reanimated` (sidebar, card transitions) |
| Icons | `react-native-svg` and/or image assets for category icons |
| Local persistence | **AsyncStorage** or **MMKV** for settings (e.g. prayer text size) and optional resume state |
| State | **React Context** and/or **Zustand** — keep global state minimal |

SQLite or heavier storage is **out of scope** until history/sync requirements grow.

---

## 4. Navigation architecture

- **Splash** → after **2.5s** auto-navigate to **Home** (replace or reset stack to avoid back to splash).
- **Home** hosts **bottom navigation** (Menu, Rosary, Prayers).
- **Stack / modal routes** from Home:
  - **Vachanapetty** (daily verses)
  - **Prayer Player** (Our Father, line-by-line)
- **Prayers**: **slide-in panel from the right** (drawer-style overlay or animated modal), not necessarily a full-screen stack route.
- Sub-screens expose **Back** returning to **Home**; **Android hardware back** must behave consistently (confirm dismiss vs navigate).

---

## 5. Seasonal & occasion logic

- Central module (e.g. `getSeason(date)`) returns identifiers such as `christmas` | `easter` | `default`.
- **Consumers**: splash hero image resolver, home background resolver.
- **Configuration**: explicit **date ranges** per season (document civil-calendar assumptions; liturgical variance is a known limitation for v1).
- **Extensibility**: asset map keyed by season `{ splashImage, homeBackground, ... }` to add occasions without scattering conditionals.

---

## 6. Content & assets

| Asset type | Notes |
|------------|--------|
| Splash images | Variants per occasion (default, Christmas, Easter, …) |
| Home backgrounds | Matching seasonal set |
| Our Father | Data as ordered list of Malayalam **lines** (strings) |
| Bible verses (Vachanapetty) | **6** entries: verse text + reference; stored as JSON/TS constants under a dedicated content folder |
| Prayer categories | **8** items: icon + Malayalam + English labels; taps may route to placeholders until content exists |

Version text and references **before** release; avoid embedding unreviewed scripture in code without a single source file for updates.

---

## 7. Feature-specific technical notes

### Splash

- Timer-driven navigation (**2.5 seconds**); handle unmount if user backgrounds app (cancel timer / no crash).

### Home

- Bottom bar: **Rosary** is **primary** — elevated styling (e.g. gold accent), larger or centered treatment per design.

### Prayer Player

- **Highlight** active line; **dim** inactive lines.
- **Progress** derived from line index ÷ total lines (or time-based if audio is added later).
- **A− / A+** adjusts font size; **persist** preference.
- **Open product decision**: v1 may be **text stepping only** (play/pause as line auto-advance or no-op until audio exists) — implement one coherent behavior and document it here when chosen.

### Vachanapetty

- Flashcard UI, **gradient** card, **dot** indicator for 1 of 6.
- **Refresh** behavior: define **ordered cycle** vs **random** vs **shuffle without repeat** in implementation spec.
- Use **one** transition pattern (fade/slide) for consistency.

### Prayers sidebar

- Right-edge slide-in; **dismiss** via overlay tap, back, or swipe as per platform norms.
- List of **8** categories with accessible labels (screen reader).

---

## 8. Accessibility & UX

- Large tap targets for prayer and navigation during use in dim environments.
- **Accessibility labels** for icons and primary actions (Malayalam/English as appropriate).
- **Safe area** handling early (reduces iOS retrofit cost).

---

## 9. Privacy & data

- **No backend** required for described MVP; data **on-device** only.
- If analytics or crash reporting are added later, document data collection in a privacy notice.

---

## 10. iOS deferral checklist (post–Android MVP)

- Run on simulator and device; fix safe areas, fonts, and haptics if used.
- App icons, splash, store assets, signing, TestFlight / App Store flow.
- Verify **sidebar** and **back** behavior with iOS gestures.

---

## 11. Open decisions (to resolve before or during implementation)

1. **Menu** tab: first-version screen (settings, about, placeholder).
2. **Prayer Player**: text-only stepping vs bundled **audio** in v1.
3. **Vachanapetty refresh**: strict order vs random.
4. **Season date ranges**: exact start/end for Christmas and Easter windows.
5. **Expo vs bare** React Native if native requirements emerge (e.g. custom audio pipeline).

---

## 12. Document maintenance

Update this file when stack choices are finalized, when open decisions close, and when new technical constraints (notifications, sync, audio) are introduced.
