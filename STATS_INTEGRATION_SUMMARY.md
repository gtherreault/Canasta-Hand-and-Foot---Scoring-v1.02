# Integration Summary — Canasta • Hand and Foot (V1.02 — Build 20261223.01)

Complete specification of data structures, scoring rules, stats formulas, UI views/filters, persistence/export formats, and color conventions for rebuilding or remixing the application and its stats module.

---

## 1. Data Types & Schema

### Root State (`AppState`)
```ts
interface AppState {
  tournaments: Tournament[];
  teams: Team[];
  players: Player[];
  matches: SavedMatch[];       // Chronological array; 1-based gameNumber = index + 1
  activeMatch: ActiveMatch;    // Currently open score sheet
}
```

### Entities
```ts
interface Tournament {
  id: string;                  // e.g. "tourney_<base36>_<rand>"
  name: string;                // Unique (case & accent insensitive)
  location: string;            // Default location (optional)
}

interface Player {
  id: string;                  // e.g. "player_<base36>_<rand>"
  name: string;                // Unique (case & accent insensitive)
}

interface Team {
  id: string;                  // e.g. "team_<base36>_<rand>"
  name: string;                // Unique (case & accent insensitive)
  playerIds: [string, string, string]; // Fixed 3-slot roster ("" = empty), no duplicates
}
```

### Rounds & Match Objects
```ts
interface RoundSide {
  classique: boolean;                     // Preset toggle (see Section 2)
  pure: number;                           // >= 0; steps of 500 (0..7500 via 0..15 select)
  impure: number;                         // >= 0; steps of 300 (0..4500 via 0..15 select)
  cartes: number;                         // Signed integer (negative or positive)
  cartesDraftSign: boolean;               // UI-only draft "-" state when cartes === 0
  bonus: number;                          // Derived: count(checked assigned players) * 100
  playerBonuses: Record<string, boolean>; // Map of playerId -> received +100 bonus this round
  sortie: number;                         // 0 or 100
}

interface Round {
  roundNumber: 1 | 2 | 3 | 4 | 5;
  locked: boolean;
  t1: RoundSide;
  t2: RoundSide;
}

interface MatchBreakdown {
  cumul: number;   // Sum of pure + impure + bonus + cartes + sortie across all rounds (up to 5)
  pure: number;
  impure: number;
  bonus: number;
  cartes: number;
  sortie: number;
}

interface ActiveMatch {
  id: string;
  loadedFromMatchId: string;   // Set when loaded via "Charger" to prevent duplicate saving
  tournamentId: string;        // "" = "Partie libre"
  dateTime: string;            // "YYYY-MM-DDTHH:mm" or ""
  city: string;                // Always starts blank ("")
  team1Id: string;
  team2Id: string;
  team1Players: [string, string, string]; // Synced from Team.playerIds
  team2Players: [string, string, string];
  rounds: [Round, Round, Round, Round, Round]; // 5 rounds; legacy 4-round saves auto-pad round 5 on load
  status: "in_progress";
}

interface SavedMatch {
  id: string;
  tournamentId: string;
  dateTime: string;
  city: string;
  team1Id: string;
  team2Id: string;
  team1Name: string;           // Snapshot at save time
  team2Name: string;
  team1PlayerIds: string[];    // Non-empty assigned player IDs at save time
  team2PlayerIds: string[];
  team1Players: string[];      // Snapshot display names (also legacy fallback)
  team2Players: string[];
  rounds: Round[];             // 5 rounds for new games; legacy 4-round games remain supported
  finalScore: { t1: number; t2: number };
  breakdown: { t1: MatchBreakdown; t2: MatchBreakdown };
  savedAt: string;             // ISO-8601 timestamp
}
```

### Normalization & Identity Resolution
- **Normalization (`normalizeNameKey`)**: `trim()`, collapse whitespace to single spaces, Unicode NFD strip diacritics (`[\u0300-\u036f]`), lowercase. Used for deduplicating tournaments, teams, players, and player-team stint keys.
- **Alphabetical sorting (`compareFrenchAlpha`)**: `a.localeCompare(b, 'fr', { sensitivity: 'base', numeric: true })`.
- **Saved match player resolution (`resolveSavedMatchSidePlayers`)**:
  1. Combine `team{N}PlayerIds` + `team{N}Players`. If both are empty, fall back to live `Team.playerIds`.
  2. Resolve each non-empty token by matching live `Player.id`, then normalized live `Player.name`, else preserve non-`player_*` legacy strings as `{ id: "", name }`.
  3. Deduplicate per side using `id:<player.id>` or `name:<normalizedName>`.

---

## 2. Tracked Stats & Calculation Formulas

### A. Per-Round Scoring
- **Round Side Total (`computeSideRoundTotal(side)`)**:
  `Math.max(0, pure) + Math.max(0, impure) + Number(cartes) + Math.max(0, bonus) + Math.max(0, sortie)`
  *(Only `cartes` can be negative.)*
- **Opening Threshold (`getOpeningThreshold(cumulativeScore)`)**:
  - `< 2000` -> `50 pts`
  - `2000..3999` -> `90 pts`
  - `4000..5999` -> `120 pts`
  - `6000..7999` -> `150 pts`
  - `>= 8000` -> `190 pts`
- **Match Objective**: `10 000 pts` over up to 5 rounds (`total1 >= 10000 || total2 >= 10000`).
- **Canastas**:
  - `Pure`: `500 pts` each (selector `0..15` -> `0..7 500`)
  - `Impure`: `300 pts` each (selector `0..15` -> `0..4 500`)
- **Sortie**: `+100 pts` boolean checkbox. Mutually exclusive across `t1` and `t2` per round (disabled if opponent has `classique` or `sortie > 0`).
- **Classique Toggle**: Mutually exclusive with opponent `classique` or `sortie > 0`.
  - **ON**: sets `pure = 1500`, `impure = 900`, `sortie = 100` (2,500 pts total); clears opponent `classique = false`, `sortie = 0`.
  - **OFF**: sets `pure = 0`, `impure = 0`, `sortie = 0`.
- **Per-Player Bonus (`syncSidePlayerBonus`)**:
  - `+100 pts` per checked assigned player on that team (`max = assignedPlayers.length * 100`, up to `300 pts` for 3 players).
  - Stored individually in `side.playerBonuses[playerId]` and summed into `side.bonus`.
- **Card Points Calculator (`getCartesCalcBreakdown`)**:
  `cartes = (q3 * -100) + (qJokers * 50) + (q2 * 20) + (qAces * 20) + (q10 * 10) + (q5 * 5)`
  - Select ranges: 3's (`0..12`), Jokers (`0..8`), 2's (`0..12`), As (`0..12`), Val. 10 (`0..30`), Val. 5 (`0..40`).

### B. Match Outcome Logic
For each saved match `m`:
- `s1 = m.finalScore ? Number(m.finalScore.t1) : computeTeamMatchBreakdown(m, 't1').cumul`
- `s2 = m.finalScore ? Number(m.finalScore.t2) : computeTeamMatchBreakdown(m, 't2').cumul`
- `t1Won = s1 > s2`, `t2Won = s2 > s1` (ties increment `gp` and `pf`, but neither `w` nor `l`).
- `bd1 = m.breakdown?.t1 || b1`, `bd2 = m.breakdown?.t2 || b2`.

### C. Team Standings (`teamRows`)
Seeded with all registered `appState.teams` (starting at `0`), plus any historical `team1Id`/`team2Id` found in filtered matches.

| Field | Column Label | Formula |
|---|---|---|
| `gp` | `P` | Filtered matches played by `teamId` |
| `w` | `V` | Filtered matches where team score > opponent score |
| `l` | `D` | Filtered matches where team score < opponent score |
| — | `%V` | `gp > 0 ? Math.round((w / gp) * 100) + '%' : '—'` |
| `pf` | `Cumul` | Sum of `finalScore` across filtered matches |
| — | `Moy.` | `gp > 0 ? Math.round(pf / gp) : '—'` |

**Sort Order**:
1. `w` descending
2. Win ratio (`gp > 0 ? w / gp : -1`) descending
3. `pf` (`Cumul`) descending

### D. Player Stats (`playerRows`) — Grouped by `(Player + Team)` Stint
Each row represents a unique canonical player + team pairing: `stintKey = "${playerKey}__${normalizeNameKey(teamName)}"` (`playerKey` = `id:<player.id>` or `name:<normalized>`).
Registered players with `0` played matches are still listed under each assigned team (or `"Sans équipe"` if unassigned and unplayed).

| Field | Column Label | Formula |
|---|---|---|
| `gp` | `P` | Filtered matches played for that team |
| `w` | `V` | Filtered wins with that team |
| `bonus` | `Bonus` | **Individual per-player bonus**: if any round has a non-empty `side.playerBonuses` map, sum `+100` for each round where `playerBonuses[playerId]` is true; otherwise fall back to `Math.max(0, bd.bonus)` |
| `pure` | `Pure` | Sum of `Math.max(0, bd.pure)` across played matches |
| `impure` | `Impure` | Sum of `Math.max(0, bd.impure)` across played matches |
| `cartes` | `Cartes` | Sum of `Number(bd.cartes)` across played matches (signed) |
| `sortie` | `Sortie` | Sum of `Math.max(0, bd.sortie)` across played matches |
| `pf` | `Total` | Sum of `pBonus + pPure + pImpure + pCartes + pSortie` |

**Sort Order**:
1. Active players (`gp > 0`) before inactive (`gp === 0`)
2. If both active: `pf` descending, then `w` descending
3. Tie-breaker / inactive: `compareFrenchAlpha(playerName)` ascending

---

## 3. Tabs, Views, Modals & Filters

No charting libraries are used; stats are displayed via responsive tables, horizontal metric strips, and 2x Retina HTML5 `<canvas>` PNG exports.

### Launch Splash Screen & Header
- **Initial Splash Screen (`#splashScreen`)**: Fullscreen dark-navy launch overlay featuring the JG Interactive Gaming logo (`/assets/aistudio/95441706-B788-43AC-B7D7-7BB880AD11EB_e6114af4.png`) and a **Continuer** button (tapping either the logo or button enters the app).
- **Main App Header (`.header-card`)**: Canasta Hand and Foot logo (`/assets/aistudio/att.7Jf96e9LU_kw27GQAXZoGKRoLWmBxDM0n5hZ95-Vy84_ec97fde9.jpeg`) paired with vertically centered metadata (`Feuille de pointage`, `V1.02`, `Date: 23/12/2026`, `Créé avec Google AI Studio`, `Par : Gilles Therreault / Johanne Boudreault`) and a single-line footer (`Une création de JG Interactive Gaming — Rimouski, Québec`). Tapping the header reopens the splash screen.

### Tabs & Views
1. **`Partie` (`#view-partie`)**:
   - Setup card: Tournament dropdown (+ inline quick create), Date/Time (`Maintenant` shortcut), blank-by-default City/Location input with inline `📍` GPS/recent-location popover (`#locationPickerPopup`), Team 1 & Team 2 selectors (blocks duplicate team or shared players across opposing teams), printable blank sheet button.
   - Sticky Cumulative Banner: Team names, rosters, dynamic opening thresholds, live scores, and status badge (`En cours` / `Objectif atteint`).
   - 5 Round Cards (`Manche 1` to `Manche 5`): Lock/unlock per round, per-team panels (per-player bonus checkboxes, Classique switch, Pure/Impure `0..15` selectors, Cartes input with `Calc` and `+/-`, Sortie checkbox) + cumulative subtotal bar after each round.
   - Bottom action: `💾 Enregistrer la Partie` (`#saveMatchBtn`), automatically disabled/greyed out when `activeMatch.loadedFromMatchId` matches an existing saved game.
2. **`Barème` (`#baremeModal`)**: Reference modal of rules, opening thresholds, card values, Canasta/Classique values, and bonus rules.
3. **`Gestion` (`#view-gestion`)**: Alphabetical CRUD management for **Tournois**, **Équipes** (3-player roster + max bonus display), and **Joueurs**.
4. **`Tournoi` (`#view-tournoi`)** — *Stats & Reporting Module*:
   - **Filter (`#tournoiFilterSelect`)**: `"ALL"` (`Tous les tournois`) or any `tournamentId`. Applies uniformly to Team Standings, Player Stats, Match History, and PNG/TXT tournament reports.
   - **Report Buttons**: `📸 Rapport PNG (Classements)` and `📝 Rapport TXT (Facebook)`.
   - **Classement des Joueurs**: Per-stint horizontal rows (`#`, Player, Team badge, `Bonus`, `Pure`, `Impure`, `Cartes`, `Sortie`, `Total`).
   - **Classement des Équipes**: Table (`#`, `Équipe`, `P`, `V`, `D`, `%V`, `Cumul`, `Moy.`).
   - **Historique des Parties**: Reverse-chronological match cards (`#gameNumber`, tournament, date/city, scores, rosters, responsive 4- or 5-round mini grid) with `📸 PNG`, `📝 TXT`, `Charger`, and `✕` actions.
5. **`Admin` (`#view-admin`)**: Printable/PDF blank sheet, standalone HTML export, JSON export/import, local DB summary, demo data seeder, reset current match, clear history, and factory reset.

### Modals
- `#baremeModal`: Scoring reference
- `#cartesCalcModal`: Card points calculator
- `#blankSheetModal`: Printable blank sheet preview + Print + 1-page Letter PDF export
- `#sharePngModal`: Generated PNG preview + Save PNG + Copy Image
- `#shareTxtModal`: Editable TXT/Facebook report + Save `.txt` + Copy Text
- `#confirmModal`: Confirmation dialog
- `#htmlSourceModal`: Fallback HTML copy dialog

---

## 4. Persistence & Export Formats

1. **`localStorage`**:
   - Key: `canasta_hand_and_foot_v1_00` (serialized `AppState` JSON).
   - Fallback when empty: parses embedded `<script id="embeddedStatePayload" type="application/json">`.
2. **JSON Export / Import**:
   - Filename: `canasta_sauvegarde_YYYY-MM-DD.json`
   - Wrapper schema (importer supports both wrapped `{ data: AppState }` and raw `AppState`):
     ```json
     {
       "app": "Canasta Hand and Foot",
       "version": "1.02",
       "exportedAt": "2026-12-19T00:00:00.000Z",
       "data": { /* AppState */ }
     }
     ```
3. **Standalone HTML Export (`index.html`)**:
   - Clones `document.documentElement`, closes modals, clears transient previews (`#sharePngPreviewImg`, `#shareTxtTextarea`, `#locationPickerPopup`), embeds `appState` in `#embeddedStatePayload`, and downloads `index.html`.
4. **PNG Image Exports (2x Retina HTML5 `<canvas>`)**:
   - **Game Result PNG** (`1080` logical width, dynamic height: `1080` for 4 rounds / `1156` for 5 rounds, 2x scale): Header (game #, tournament, date, city), Winner/Leader banner + margin, Team 1 & Team 2 scorecards + rosters, 4- or 5-round breakdown table + cumulative footer. Filename: `canasta_partie_<N>.png`.
   - **Tournament Standings & Player Stats PNG** (`1080px` logical width, dynamic height, 2x scale): Header (tournament filter, match count, date), Team Standings table, Player Stats table (`P (V)` + all 6 point columns). Filename: `canasta_classement_<slug>.png`.
5. **TXT / Facebook Exports**:
   - Plain-text emoji-formatted summary for a single match (`canasta_partie_<N>.txt`) or filtered tournament standings + player stats (`canasta_classement_<slug>.txt`), downloadable as `text/plain;charset=utf-8` or copied to clipboard.
6. **Blank Score Sheet PDF**:
   - Pure client-side US Letter (`612x792` pt) 1-page PDF generator (WinAnsi encoding) in a 2×3 grid (Manches 1–5 + Reference Barème & Notes box), pre-filling selected tournament/teams/players.

---

## 5. Color Conventions

### UI Surfaces & Text (`:root`)
| Role | CSS Variable | Value |
|---|---|---|
| Page background | `--bg-page` | `#f1f5f9` |
| Card surface / PNG mid gradient | `--bg-card` | `#0f172a` |
| Deep background / PNG outer gradient | `--bg-darker` | `#090e1a` |
| Panel & row surface / PNG cards | `--bg-panel` | `#162033` |
| Input background | `--bg-input` | `#0b1220` |
| Subtle / strong borders | `--border-subtle` / `--border-strong` | `rgba(148, 163, 184, 0.16)` / `0.28` |
| Primary / secondary / muted text | `--text-white` / `200` / `300` / `400` | `#f8fafc` / `#e2e8f0` / `#cbd5e1` / `#94a3b8` |

### Team, Stat & Semantic Colors
| Concept | Color | Hex (UI / Canvas) |
|---|---|---|
| **Équipe 1 (Team 1)** | Sky Blue (`--accent-sky`) | `#38bdf8` (tint `rgba(56, 189, 248, 0.14)`) |
| **Équipe 2 (Team 2)** | Pink (`--accent-pink`) | `#f472b6` (tint `rgba(244, 114, 182, 0.14)`) |
| **Bonus / Tournaments / #1 Rank** | Amber (`--accent-amber-light` / `--accent-amber`) | `#fbbf24` / `#f59e0b` |
| **Pure Canastas / Player Stats Header** | Sky Blue | `#38bdf8` |
| **Impure Canastas** | Pink | `#f472b6` |
| **Cartes (Positive / Zero)** | Slate 200 | `#e2e8f0` |
| **Cartes (Negative) / Defeats (`D`) / Conflicts** | Red (`--accent-red-light` / `--accent-red`) | `#f87171` / `#ef4444` |
| **Sortie / Victories (`V`) / Winner Banner** | Emerald (`--accent-emerald` / `--accent-emerald-text`) | `#10b981` / `#34d399` (Canvas highlight `#6ee7b7`) |
| **Total (`pf`)** | White | `#f8fafc` / `#ffffff` |
| **Disabled Save Button** | Slate 700 / Slate 400 | `#334155` bg / `#94a3b8` text (`opacity: 0.65`) |
