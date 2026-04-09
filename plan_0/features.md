# Japamala — Feature List (Plan 0)

**Japamala** — A Christian Prayer App  
Malayalam name: **ജപമാല**  
Tagline: **Pray without ceasing**

This document lists the features scoped for current planning.

---

## 1. Splash Screen

- App branding with **cross** symbol and Malayalam name **ജപമാല** (Japamala).
- Hero **image can change by occasion** (e.g. Christmas, Easter, default — extensible).
- Tagline: **"Pray without ceasing"**.
- **Auto-transition to Home** after **2.5 seconds**.

---

## 2. Home Screen

- **Dynamic seasonal backgrounds** based on current date:
  - Christmas
  - Easter
  - Default (non-seasonal)
- **"Vachanapetty"** card button — navigates to **Daily Bible Verses**.
- **Bottom navigation** with **3** options:
  1. **Menu** button
  2. **Rosary** button — **primary action**, **highlighted in gold** (center)
  3. **Prayers** button — opens **sidebar** (slide-in panel)

---

## 3. Prayer Player Screen

- Displays **"Our Father"** prayer in **Malayalam**, **line by line**.
- **Audio player–style controls**:
  - Play / Pause
  - Previous line
  - Next line
- **Progress bar** showing current position in the prayer (e.g. through lines).
- **Text size adjustment**: **A−** / **A+**.
- **Current line highlighted**; other lines **dimmed**.
- **Back** button to return **Home**.

---

## 4. Vachanapetty (Daily Bible Verses)

- **Flashcard-style** UI for Bible verses in **Malayalam**.
- **6 pre-loaded verses** each with **reference**.
- **Refresh** button to move to another verse (cycle / next).
- **Animated transitions** between verses.
- **Progress indicator dots** (e.g. 6 dots for 6 verses).
- **Gradient card** design.

---

## 5. Prayers Sidebar

- **Slide-in panel from the right**.
- **8 prayer categories**, each with **custom icon** and **Malayalam + English** labels:

| # | English | Malayalam |
|---|---------|-----------|
| 1 | Novena | നൊവേന |
| 2 | Litany | ലിത്താനിയ |
| 3 | Angelus | മാലാഖമാരുടെ പ്രാർത്ഥന |
| 4 | Holy Mass | വിശുദ്ധ കുർബാന |
| 5 | Way of the Cross | കുരിശുമാർഗം |
| 6 | Evening Prayer | വൈകുന്നേരത്തെ പ്രാർത്ഥന |
| 7 | Morning Prayer | രാവിലത്തെ പ്രാർത്ഥന |
| 8 | Divine Mercy | കൃപാമയി |

---

## 6. User Flows

1. **App opens** → **Splash screen** → **auto-navigate to Home** (after 2.5s).
2. **Home** → tap **Rosary** → **Prayer Player** (Our Father).
3. **Home** → tap **Vachanapetty** → **Daily Bible Verses** screen.
4. **Home** → tap **Prayers** → **Sidebar** opens with prayer categories.
5. **Sub-screens** use **Back** to return to **Home**.

---

## 7. Out of scope for this list (unless added later)

- Full prayer text for each of the 8 sidebar categories (may be placeholders in early builds).
- iOS-specific release tasks (tracked separately in technical planning).
- Backend, accounts, or cloud sync.
