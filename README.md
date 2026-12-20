# Poison Rhythm

A rhythm training game about avoiding a known “poison” rhythm pattern shown in a variety of ways (grid, notation and scroll highway).

**Teachers:** see [`documentation/TEACHERS.md`](documentation/TEACHERS.md) for classroom start, modes and lesson arcs.

## Stack

- **React** + **TypeScript** + **Vite**
- **Tailwind CSS** for styling (semantic color tokens in `src/index.css`; shared surface classes in `src/lib/control-classes.ts`)
- **Biome** for linting and formatting (recommended VS Code extension: `biomejs.biome`)
- **Zod** for settings and preference validation
- **bun** for package management and unit/integration tests
- **Playwright** + **axe-core** for e2e and accessibility tests

## Getting Started

```bash
# Install dependencies
bun install

# Start dev server
bun run dev

# Build for production
bun run build

# Preview production build
bun run preview

# Lint (Biome)
bun run lint

# Format + lint with writes
bun run check

# CI-style lint (no writes) + unit/integration tests
bun run ci

# Run unit + integration tests
bun run test

# Run Playwright e2e tests (builds + previews production)
bun run test:e2e

# Run axe accessibility suite only
bun run test:a11y

# Lint + unit/integration + e2e
bun run test:all
```

## Scripts

| Command | Description |
|----------|--------------------------------|
| `bun run dev` | Start dev server with HMR |
| `bun run build` | Type-check and build for prod |
| `bun run format` | Biome format --write |
| `bun run lint` | Biome lint only |
| `bun run check` | Biome check --write (format + lint) |
| `bun run ci` | Biome ci (no writes) + Bun tests |
| `bun run test` | Bun unit + integration tests |
| `bun run test:unit` | Same as `test` (lib suites under `src/lib/__tests__`) |
| `bun run test:integration` | Bun integration suites only |
| `bun run test:e2e` | Playwright e2e (incl. playback) |
| `bun run test:a11y` | Playwright axe a11y suite |
| `bun run test:all` | Biome ci, Bun tests, then Playwright |
| `bun run printables:student-record` | Regenerate teacher student-record PDF |
| `bun run preview` | Preview production build |

## Project Structure

```
src/
├── components/
│   ├── ui/           # Elemental atoms (Button, IconButton, Caption, Stack, Row)
│   ├── controls/     # Difficulty, play modes, New/Reuse, play/pause, carousel nav
│   ├── layout/       # Chrome, modals, ShowNotes, metronome, settings, about
│   │   ├── about/    # About modal content
│   │   ├── intro/    # First-visit welcome (localStorage `poison-rhythm-intro-seen`)
│   │   ├── account/  # Device profiles + tempo limits (header Account)
│   │   ├── button/   # Corner triggers (Settings, Metronome, Account)
│   │   ├── metronome/
│   │   └── settings/ # SettingsOverlay + Mode / Sound / Colors panels
│   ├── measures/     # Measure carousel chrome, grid, notation, playback highlighting
│   └── poison/       # Poison rhythm section layers + New/Reuse
├── contexts/         # React context modules (see Context modules below)
├── hooks/            # Playback sync, popovers, soft-disable focus, …
├── lib/
│   ├── audio/        # Web Audio scheduling, feedback gating
│   ├── game-modes/   # default, bucket trainer (+ endless stream)
│   ├── notation/     # Events → spelling → beam groups → per-event SVG steps
│   ├── rhythm/       # Modular rhythm generation engine
│   ├── playback-clock.ts / lookahead-scheduler.ts  # Count-in → playback audio clock
│   ├── __tests__/    # Bun unit + integration tests
│   ├── settings-schema.ts
│   ├── preference-schemas.ts
│   ├── preference-storage.ts
│   └── …             # difficulty, tempo, subdivision playback, theme, storage
├── assets/
│   ├── img/          # Brand images
│   └── svg/          # UI icons
└── types/            # RhythmMeasure, RichRhythmMeasure, Round, GameState
e2e/                  # Playwright e2e + axe a11y specs
```

### Component layers

UI is composed like stacked layers (one concern per file; prefer one root DOM element):

| Layer | Location | Role |
|-------|----------|------|
| **Atoms** | `src/components/ui/` | Single-element primitives (`Button`, `IconButton`, `Caption`, `Stack`, `Row`) |
| **Molecules** | `controls/`, `measures/`, `layout/`, `layout/settings/` | Composed pieces (`DescribedOptionCard`, `MeasuresPlayPauseButton`, `MeasureCarouselChrome`, `ModalPanel`, `EnableToggle`, `StatusIconToggle`, `ContrastGradeBadge`) |
| **Composers** | feature folders | Wire context + hooks (`DifficultyControls`, `MeasureSlider`, `ShowNotes`, `Body`) |
| **Hosts** | `App` / `Body` | Modal hosts beside the tree (`IntroModalHost`, `AboutPoisonRhythmModal`, `DifficultyRegenAckHost`, `PoisonHitOverlayHost`, `DisplayModeModal`) |
| **Hooks** | `src/hooks/` | Side effects out of JSX (`useDisclosure`, `useOutsideDismiss`, `useMeasuresPlayPauseChrome`, `useModalFocusTrap`, `useNotationPrefetch`, `useMeasurePlaybackSync`, …) |

Feature composers should import `@/components/ui` (or existing settings atoms) instead of inventing raw `<button className=…>` markup. Prefer **variants** (`tone`, `size`, `framed`, `slot`) over `className` passthrough. Keep **value imports** and **`import type`** on separate statements — Biome `useImportType` (`separatedType`) rejects `import { Foo, type Bar }`. Details: [`.cursor/components.mdc`](.cursor/components.mdc), [`.cursor/rules.mdc`](.cursor/rules.mdc), [`documentation/ARCHITECTURE.md`](documentation/ARCHITECTURE.md).

### Context modules

Context state lives under `src/contexts/`. Each module is split for Vite Fast Refresh (HMR):

- **`*Context.ts`** — context object, types and hook (`useGame`, `useSettings`, etc.)
- **`*Provider.tsx`** — provider component only

Import from the barrel: `@/contexts`.

| Module | Hook(s) | Provider | Role |
|--------|---------|----------|------|
| `ProfilesContext` | `useProfiles`, `useActiveProfileId` | `ProfilesProvider` | Device profile registry; switch/create/rename/delete |
| `AccountUiContext` | `useAccountUi` | `AccountUiProvider` | Account open + student edit mode (survives profile remount) |
| `GameContext` | `useGame` | `GameProvider` | Sync-seeded round on first paint, measures, poison index, endless prefetch, visual hints |
| `SettingsContext` | `useSettings`, `useSetting(key)` | `SettingsProvider` | Game modes / practice; keyed `useSetting` for single-field UI |
| `PreferencesContext` | `useComplexityPreferences`, `useSoundPreferences`, `useTempoPreference`, `usePlaybackMute`, … | `PreferencesProvider` | Complexity / sound channels / tempo (+ min/max limits) |
| `MetronomeContext` | `useMetronome`, `useMetronomeTempo` | `MetronomeProvider` | Playback clock vs tempo (BPM UI ignores beat flash) |
| `ThemeContext` | `useTheme` | `ThemeProvider` | Light/dark/system theme |

Provider tree: `main.tsx` wraps `ProfilesProvider` → `ToastProvider` → `AccountUiProvider` → `ProfileScopedProviders` (`ThemeProvider` → `ColorPreferencesProvider` → `SettingsProvider` → `PreferencesProvider` → `MetronomeProvider`, remounted on profile switch); `App.tsx` adds `GameProvider` → `PendingDifficultyProvider` → `AboutPoisonRhythmProvider`, then mounts `AppContent` plus modal hosts. Providers own state only; UI hosts sit beside the tree.

### Playback timing

Count-in and measure playback share one **audio-clock** timeline (`createPlaybackClock` + `createLookaheadScheduler` in `MetronomeProvider`):

1. Optional one-bar quarter-note count-in (Sound → Count-In)
2. First playback downbeat is exactly one quarter after the last count-in click (no wall-clock `setTimeout` gap)
3. Look-ahead schedules clicks/hits slightly ahead of `AudioContext.currentTime`
4. After each playback bar, look-ahead pauses briefly so React can sync the next measure

### Rhythm complexity

Complexity is controlled by **difficulty** and **subdivision** (not separate density/syncopation dials):

| Control | Location | Effect |
|---------|----------|--------|
| **Difficulty slider (1–5)** | Title About modal + Settings → Mode | Hit count range and placement bias (downbeats at level 1, full 16th grid at level 5) |
| **Subdivision (1/4, 1/8, 1/16)** | Header ShowNotes + Settings → Mode | Which grid positions can receive hits during generation, display and playback |

The rhythm engine (`src/lib/rhythm/`) accepts both `difficulty` and `subdivisionLevel` when generating measures. Settings may add accents and sticking on top — but not separate density or syncopation dials.

### Settings

**UI:** `src/components/layout/settings/` (atomic rows/toggles). Main-page shortcuts (header title / Mode icon → About with Play Mode + Difficulty, Display Mode modal, ShowNotes, metronome) stay available. Settings mirrors those adjustable prefs.

| Area | Controls |
|------|----------|
| Mode | Display (grid / notation / scroll highway), play mode + Endless, complexity (difficulty, subdivision), practice (show next, Preview Before — whole Practice group hidden in Scroll) |
| Sound | Visual/audio feedback, Metronome / Playback / Preview mute, count-in, tempo (Scroll hides Preview + Count-In and always counts in) |
| Colors | Dominant / secondary Crayola accents + Light/Dark theme toggles on the contrast meter; see [`documentation/COLORS.md`](documentation/COLORS.md) and [`documentation/A11Y.md`](documentation/A11Y.md) |
| Main-page shortcuts | Header title / Mode icon (About: Play Mode + Difficulty), Poison Display Mode badge, header ShowNotes, Measures Practice toggles (eye / preview), Measures Volume menu, footer metronome |

Settings modal tabs: **Mode**, **Sound**, **Colors** (`SettingsTabs`).

**Persistence:**

- Device profiles → `ProfilesProvider` (`poison-rhythm-profiles-v1`); header **Account**
- Theme, color accents, difficulty, tempo (+ min/max), subdivision, mute flags → per-profile keys (`poison-rhythm:{profileId}:…`; color via `ColorPreferencesProvider`)
- `introSeen` stays device-global (`poison-rhythm-intro-seen`)
- Game settings → `SettingsProvider` (namespaced `settings-v1` per profile)
- Schemas: `src/lib/preference-schemas.ts`, `src/lib/settings-schema.ts`, `src/lib/profiles.ts`

### Game modes

| Mode | Behavior |
|------|----------|
| **default** (Classic) | Poison among measures; playback stops at poison unless Endless is on |
| **bucketTrainer** | Poison off; Endless forced on; sticking locked by difficulty |

Hide-during-playback (“memory”) is the Poison Rhythm Eye toggle (`poisonMode: hidden`), not a separate play mode.

**Endless** is a separate settings checkbox (not its own `gameMode`). Mode logic: `src/lib/game-modes/`. Round creation and prefetch: `GameProvider`.

### Rhythm generation

```
generateMeasure({ difficulty, subdivisionLevel, settings, seed }) → RichRhythmMeasure
generateRound({ difficulty, subdivisionLevel, settings, seed? }) → Round
```

Modules under `src/lib/rhythm/`:

- `grid.ts` — allowed indices per subdivision level
- `density.ts` — hit count from difficulty
- `syncopation.ts` — placement bias from difficulty
- `accents-rests.ts`, `sticking.ts`, `poison.ts`, `phrase.ts`
- `prng.ts` — seeded generation for reproducibility
- `generate-measure.ts`, `generate-round.ts` — orchestrators

`RhythmMeasure` is the hit/rest `boolean[]` grid (piano-roll / playback). `RichRhythmMeasure` (`RhythmStep[]`) adds accent and sticking for generation and notation. Adapters live in `src/types/rhythm.ts`.

### Notation display

When display mode is **notation**, measures render as per-event SVG note/rest glyphs on a duration-proportional 16-cell track (beams drawn by `NotationBeamLayer`):

```
measure → notation events → duration spelling → beamGroupId → NotationStep[] → MeasureNotation
```

Pipeline modules live in `src/lib/notation/`. SVG atoms live in `src/components/measures/notation/`.

## Tests

| Suite | Location | Runner |
|-------|----------|--------|
| Unit | `src/lib/__tests__/` (incl. `rhythm/`, `game-modes/`, notation) | `bun run test` |
| Integration | `src/lib/__tests__/integration/` | `bun run test:integration` |
| E2E | `e2e/*.spec.ts` (shared helpers in `e2e/helpers.ts`) | `bun run test:e2e` |
| A11y | `e2e/a11y.spec.ts` (axe-core) | `bun run test:a11y` |

Coverage includes:

- Settings schema validation and serialization
- PRNG determinism
- Rhythm generation (hit count, placement, sticking, poison)
- Notation (duration spelling, beam groups, SVG glyph layout)
- Game modes (endless prefetch, demo playback audio gating)
- Playback clock / look-ahead (count-in → playback join with no timer gap)
- Difficulty levels, subdivision playback, metronome tempo/tap
- Theme options and preference storage
- Playwright: seeded round ready, count-in highlight gating, count-in beats on Play, Escape-to-stop, demo pass, notation active-glyph color, notation overflow, mobile layout smoke (360×800)
- Axe: start screen (seeded round), generated round, settings (incl. Sound), metronome, modals, count-in on **desktop and mobile** (WCAG 2.2 A/AA + best-practice)

Details: [`documentation/TESTING.md`](documentation/TESTING.md).

## How to Play

1. On load, a **round is already generated** (no empty “Click to Generate” step). Measures and poison appear immediately.
2. Use the **difficulty slider** (1–5) to set complexity. Open the **i** help control for level details.
3. Use the header **note subdivision** control (1/4, 1/8, 1/16) to set grid density for generation, display and playback.
4. Note the **poison rhythm** in the Poison Rhythm section — this is the known pattern to avoid (hidden during playback when set to hidden, or off in Bucket Drumming).
5. Click **New (+)** for a fresh poison and measures, or **Reuse** to keep the same poison and regenerate measures.
6. Use **Prev/Next** to step through measures, playing every measure except the poison rhythm. On the first measure, the left control starts Play after a short cancelable countdown (click again, click outside or Escape to cancel). On the last measure, the right control offers **New** (+), **Reuse** (same poison, new measures) or **Play**.
7. Use **Play** to hear measures (optional count-in shows beat numbers on the Play control and fades the live measure). With **Preview Before** enabled (Measures preview toggle or Settings → Mode), the current measure plays once as a demo (Listening — dashed primary shell and Secondary notes), then again as the student pass (Playing — secondary glow shell and Dominant notes). Mute **Playback** from the Measures Volume menu to silence the student pass.
8. Open the footer **metronome** to set tempo or tap tempo.
9. Open the footer **Settings** for theme, colors, sound (including tempo), complexity, play/display mode, poison visibility and practice features (show next measure, demo pass). Play Mode + Difficulty are in the title **About** modal (header brand title or Mode icon) and under Settings → Mode. Other main-page shortcuts remain: Poison **Display Mode** badge, header ShowNotes, footer metronome.

## Documentation

- [`AGENTS.md`](AGENTS.md) — agent/contributor entrypoint (gotchas, key paths, scripts)
- [`documentation/TEACHERS.md`](documentation/TEACHERS.md) — classroom guide for music teachers
- [`documentation/COLORS.md`](documentation/COLORS.md) — color accents, Crayola tray, contrast grades
- [`documentation/A11Y.md`](documentation/A11Y.md) — contrast grades, border hierarchy, keyboard / a11y
- [`documentation/printables/student-record.pdf`](documentation/printables/student-record.pdf) — printable student practice log
- [`documentation/ARCHITECTURE.md`](documentation/ARCHITECTURE.md) — engine, state, settings, notation, UI composition
- [`documentation/TESTING.md`](documentation/TESTING.md) — unit, integration and Playwright guidance
- [`.cursor/git-commits.md`](.cursor/git-commits.md) — this repo’s overlay for `/git-commits` (gate + docs)
- [`.cursor/rules.mdc`](.cursor/rules.mdc) — project rules for Cursor
- [`.cursor/react.mdc`](.cursor/react.mdc) — React, contexts, atomic component standards
- [`.cursor/components.mdc`](.cursor/components.mdc) — component catalog and layer rules
- [`.cursor/styling.mdc`](.cursor/styling.mdc) — Tailwind and theme token usage
