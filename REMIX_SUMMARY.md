# Canasta Hand & Foot v1.03 — Pre-Remix Project Summary

**App Name:** Canasta Hand & Foot v1.03 (Rimouski Rules)  
**Designers:** Gilles Therreault · Johanne Boudreault  
**Stack:** React 19, TypeScript, Vite 8, Tailwind CSS v4, Firebase (Firestore + Google Auth), PWA (`vite-plugin-pwa`), `lucide-react`  
**Languages Supported:** English (`en`), French (`fr`), Spanish (`es`), German (`de`), Italian (`it`)

---

## 1. Core Gameplay & Rimouski Rules

- **Match Structure:** 4 rounds, 10,000-point target, 4 players (2 teams of 2: Human + Partner Bot vs. 2 Opponent Bots).
- **Round Setup (`CutDeckModal.tsx` & `firstPlayerCut.ts`):**
  - Personal deck shuffle and interactive **Cut 22 for the Foot** with proportional slider and exact-cut bonus.
  - **Round 1 Cut for First Player:** Immediately after Cut 22, each player cuts their personal deck and reveals a face-up card (`2 < ... < 10 < J < Q < K < A < Joker`, suit-agnostic). Highest card starts Round 1. Exact-rank ties automatically isolate **only the tied players** for a tie-breaker cut until a single winner emerges.
  - **Rounds 2–4 Starter Rotation:** Automatically rotates clockwise to the player on the left (`+1 mod 4`) each round, previewed in Round 1 and called out at the start of Rounds 2–4.
- **Meld & Scoring Engine (`canastaRules.ts`):**
  - Dynamic opening point thresholds based on team score, requiring 1 Pure + 1 Impure meld to open.
  - 3 Pure Canastas (500 pts) + 3 Impure Canastas (300 pts) go-out condition, Classique bonus, per-player Foot bonuses, and blocked discard pile mechanics.
  - Interactive `ImpureMeldBuilderModal` and smart player hints.

---

## 2. Main Gameplay & Full Table View UX

- **Main Gameplay Arena (`App.tsx` & `TeamBoardCard.tsx`):**
  - **Unified Two-Team Boxes:** Side-by-side linked team cards — **Left (Warm Orange)** = Your Team (Human + Partner Bot + Team 1 Canastas & Melds), **Right (Royal Purple)** = Bot Team (2 Opponent Bots + Team 2 Canastas & Melds).
  - **In-Box Live Points:** Each team's current points (`X pts`) sit prominently directly below the team name inside its box alongside opening status (`Open: 50` / `Opened (1/2)`) and the `P:x/3 · I:x/3` tally.
  - **Clean Top Header:** Compact `Save`, `Quit`, `Round X/4`, and utility controls (`Table Actions`, `Language`, `Sound`, `Rules`, `Standings`, `Admin`) with no crowded score pills.
  - **View Switcher:** `Both`, `Our Melds (N)`, and `Opp. Melds (N)` buttons plus quick `Table ▲` toggle.
- **Full Table View (`TableOverviewModal.tsx`):**
  - Mirrors the unified two-team layout so players and their Canastas & Melds stay merged in one box per team (Your Team on left, Bot Team on right), with each team's live points directly below the team name.
  - **Pinned Switcher Bar:** `Both`, `Our Melds (N)`, and `Opposing Melds (N)` pinned directly below the modal header so mobile users can jump to either team immediately without scrolling.
  - **Shared Info Strip:** Displays total Personal Decks cards, top Discard card + count + last discarder + blocked state, and `Now Playing`.

---

## 3. Persistent Players, Saved Team Names & Firebase Cloud Save

- **Custom Human Players & Avatars (`AvatarPhotosModal.tsx`, `AvatarGalleryPicker.tsx`, `players.ts`):**
  - Create, edit, and delete custom human players with avatars, gender, and skill tags; persisted locally and synced to the cloud.
- **Saved Human & AI Bot Team Names (`savedTeams.ts`):**
  - Create and manage reusable custom team names for both Human teams and AI Bot teams (shown ahead of built-in bot team presets).
- **Cloud Persistence (`firebase.ts`, `cloudSync.ts`, `firestore.rules`, `firebase-blueprint.json`):**
  - Optional Google Sign-In via **Cloud Save** in the title bar and player management modal.
  - Stores each user's custom players, saved team names, and standings under their own Firestore user document (`/users/{uid}`), keeping data private per signed-in user and surviving app updates/rebuilds.
  - Works seamlessly offline with `localStorage` fallback when not signed in.

---

## 4. AI Bot Simulator, Standings & Reports

- **16 Persistent AI Bots (`players.ts`, `botLeague.ts`):**
  - 4 skill tiers (`Beginner`, `Intermediate`, `Expert`, `Guru`) with consistent player names across all 5 languages.
- **All-Combos Team Level Simulator (`AdminModal.tsx`, `LeagueStatsViewer.tsx`):**
  - Supports running simulations across all combinations of player skill levels teamed together (e.g., Guru + Beginner vs. Intermediate + Expert) to compare win rates, Canastas, Cut-22 accuracy, and point averages.
- **Unified Printable Reports (`reportHtml.ts`):**
  - Consistent table columns (`Won/Played`, `%`, `Cut 22`, 4-column Canasta breakdown, `Foot`, `Points`) for Human standings, Multi-Tier Bot reports, and All-Combos reports.

---

## 5. Key Project Files

| Area | Files |
| :--- | :--- |
| **App Shell & Gameplay** | `src/App.tsx`, `src/components/TeamBoardCard.tsx`, `src/components/TableOverviewModal.tsx`, `src/components/PlayingCard.tsx`, `src/components/MeldGroup.tsx` |
| **Round Setup & Rules** | `src/engine/canastaRules.ts`, `src/engine/firstPlayerCut.ts`, `src/components/CutDeckModal.tsx`, `src/components/RoundSummaryModal.tsx`, `src/components/RulesModal.tsx`, `RULES.md` |
| **Players, Teams & Cloud** | `src/data/players.ts`, `src/data/savedTeams.ts`, `src/data/cloudSync.ts`, `src/firebase.ts`, `src/components/AvatarPhotosModal.tsx`, `firestore.rules`, `firebase-blueprint.json` |
| **Bot League & Reports** | `src/data/botLeague.ts`, `src/data/reportHtml.ts`, `src/components/AdminModal.tsx`, `src/components/StandingsModal.tsx`, `src/components/LeagueStatsViewer.tsx` |
| **i18n & Types** | `src/i18n/translations.ts`, `src/types/canasta.ts` |
| **PWA & Shell** | `vite.config.ts`, `src/components/PWAInstallButton.tsx`, `src/components/OfflineBadge.tsx`, `src/components/IntroSequenceOverlay.tsx`, `src/components/ErrorBoundary.tsx` |

---

## 6. Verification & Build Commands

```bash
# Type-check (0 errors)
npm run lint

# Production build (Vite + PWA)
npm run build

# Unit tests
npx --yes tsx --test src/engine/firstPlayerCut.test.ts src/data/savedTeams.test.ts src/data/reportHtml.test.ts src/data/botLeague.test.ts src/data/players.test.ts src/data/introSequence.test.ts
```

## 7. Notes Before Remixing

- **PWA Cache Limit:** `vite.config.ts` sets `workbox.maximumFileSizeToCacheInBytes: 6 * 1024 * 1024` to support the bundled app assets cleanly.
- **Firebase Config:** `firebase-applet-config.json` and `firestore.rules` are configured for Cloud Save; if remixing into a separate project, keep or re-provision Firebase as needed.
- **No Uncommitted Temporary Artifacts:** `.playwright-cli/` is gitignored and excluded from production builds.
