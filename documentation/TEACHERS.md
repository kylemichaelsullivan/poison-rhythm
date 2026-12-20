# Teacher Guide — Poison Rhythm

Classroom-oriented guide for music teachers. For setup and tech details, see [README.md](../README.md). For developers and coding agents, see [AGENTS.md](../AGENTS.md).

## What students practice

Poison Rhythm is a rhythm game about avoiding a known **poison** rhythm pattern shown in a variety of ways (Grid, Notation and Scroll). Students play every measure except the poison rhythm — and stay silent when it appears.

Skills it targets:

- Steady pulse and subdivision awareness (quarters → eighths → sixteenths)
- Pattern comparison (same vs different measures)
- Optional **auditory preview** before a “your turn” pass
- Optional **memory** (poison hidden during playback)

It is not a full notation curriculum. **Grid** mode is a piano-roll view; **Notation** mode uses SVG note/rest shapes (duration-proportional spacing) when you want staff-like reading practice.

## Five-minute classroom start

1. Open the app — a first-visit welcome is Simon Says: play the measures Simon says, skip the one he didn’t (labeled **Poison Rhythm**). **Don’t show again** is checked by default so the welcome will not return; uncheck it if you want it next time. Replay it anytime from **Settings → Mode → Welcome Tutorial**. A round is already generated behind it.
2. Set **Difficulty** (1–5) from the title **About** modal (click the Poison Rhythm title) or **Settings → Mode**; open the **i** control for level plain-language help.
3. Set **subdivision** in the header ShowNotes control (or Settings → Mode) to 1/4, 1/8 or 1/16 to match what students are ready to see and hear.
4. Point to the **Poison Rhythm** box so everyone knows the pattern to avoid.
5. Use **Prev / Next** to walk measures together, or **Play** so the class hears them (count-in beats appear on the Play control when count-in is on). The first-measure left control starts Play after a short cancelable countdown; the last-measure right control offers **New**, **Reuse** (same poison, new measures) or **Play**.
6. Click **New** for a fresh poison and set of measures, or **Reuse** to keep the same poison and regenerate decoys.

## Difficulty (what changes)

Difficulty raises **how many hits** and (on 1/8 and 1/16) **where they land**. Hit bands are hardcoded per **Show Notes** subdivision. On **1/4**, only downbeats exist, so help shows hit counts alone.

| Level | Placement (1/8 and 1/16) |
|-------|--------------------------|
| 1 | downbeats only |
| 2 | mostly downbeats |
| 3 | some offbeats |
| 4–5 | any allowed beat (5 is denser) |

Tip: raise **subdivision** before maxing difficulty if students struggle to *see* the grid, not just hear density.

## Play modes

Open the About modal from the **Poison Rhythm** header title or the Mode icon beside it — Play Mode and Difficulty are separate sections there. The same controls live under **Settings → Mode**.

| Mode | Use when… |
|------|-----------|
| **Poison Rhythm** (default) | You want a known poison rhythm to avoid among decoys; playback stops when the poison measure is reached and “That’s the Poison!” appears over a poison bottle that explodes into a Dominant splat, then clears (~1.8s). Endless / continuous skips it. System reduced-motion shows the bottle without the burst. |
| **Bucket Drumming** | You want endless practice without a poison rhythm to avoid (good for groove / sticking-focused work). Endless is forced on. |
| **Endless** (checkbox under Poison Rhythm mode) | Keep streaming measures without ending the set when poison appears — useful for longer warm-ups. |

## Poison visibility (Eye toggle)

On the Poison Rhythm section (also **Show Poison?** under **Settings → Mode → Practice**):

- **Visible** — students can see the poison rhythm while measures play.
- **Hidden during playback** — poison is concealed while playing (memory / recall challenge). Generation still uses a poison when Poison Rhythm mode has poison enabled.
- Poison can also be turned **off** depending on mode/settings (Bucket Drumming does not use poison).

Former separate Memory / Mirror play modes are gone; use **Poison Rhythm** mode + the Eye toggle instead.

## Listening then playing (demo pass)

From the Measures header (also **Settings → Mode**):

- **Show Next Measure** (eye) — peeks the upcoming measure under the live one.
- **Preview Before** (preview) — for each measure: a **Listening** (demo) pass, then a **Playing** (student) pass.

**Volume** (Measures speaker, also Settings → Sound) — mute **Metronome**, **Playback** (the student pass) or **Preview** (the Listening pass). Click the speaker while the menu is open to mute all three; click again to restore the previous mix, or unmute all if there is nothing to restore. Mute Playback and leave Preview on for call-and-response. Muting Preview while Playback stays on asks for confirmation: Mute Preview, Mute Both or Cancel. If Playback and Preview are both muted, turning Playback on restores Preview too.

Optional **Count-In** is under **Settings → Sound** (Grid / Notation). During count-in, beat numbers show on the Play button. **Scroll** always counts in and hides the Mode **Practice** group, Preview and the Count-In toggle.

## Display mode

From the badge on the Poison Rhythm section, or **Settings → Mode → Display**:

| Mode | Teacher note |
|------|----------------|
| **Grid** | Clearest for counting cells and subdivisions; great for beginners. |
| **Notation** | SVG note/rest glyphs with conventional beams; better once students can map duration shapes. |
| **Scroll** | Guitar Hero–style highway; rounded hit bars approach a judgment line and sound when they reach it (locked to the audio clock). Faint bar lines mark beat 1 of each measure (including the count-in lead). The highway stays within the browser viewport (never taller or wider than the screen); short screens show less lookahead rather than packing hits tighter. Pick travel direction with a single-press D-pad (Up / Down / Left / Right). Always counts in (one lead-in measure so the first hit arrives with the downbeat); no Practice toggles or Preview mute. The Poison Rhythm box shows sheet music and the grid stacked; Measures is the highway. Extra decoy patterns more than fill the highway past the poison so students can’t spot it by empty space; Classic still stops playback on the poison. |

## Suggested lesson arcs

**Warm-up (5–8 min)** — Subdivision 1/4 or 1/8, difficulty 1–2, Poison Rhythm mode, poison visible. Class plays along with each measure and freezes when the poison rhythm appears.

**Compare & contrast (10–15 min)** — Subdivision 1/8, difficulty 2–3. Reuse the same poison while regenerating decoys so students practice avoiding the same known pattern across fresh measure sets.

**Memory challenge** — Same as above, but Eye → hidden during playback. Preview Before on; mute Playback (leave Preview on) so students must internalize the Listening pass.

**Bucket groove** — Bucket Drumming mode, raise difficulty gradually; set tempo from the footer metronome or **Settings → Sound**.

**Notation bridge** — Switch Display Mode to Notation after students can avoid the poison rhythm in Grid; keep subdivision fixed so only the visual language changes.

## Accessibility & projection tips

- Prefer a larger window or projected display; section titles and the poison box are the visual anchors.
- Phones work from about **360px** wide (smaller widths stay operable); on narrow screens only the **sixteenth** grid stacks into a 2×2 beat layout so all 16 cells stay visible (quarters and eighths stay in one row).
- Count-in and measure chrome (faded dashed shell while counting in; dashed primary shell + Secondary notes on Listening; solid secondary glow + Dominant notes on Playing — same border width so layout stays stable) help shared listening.
- **Escape** stops playback (including when the Play/Pause control is focused).
- Theme (light/dark/system) is on the contrast meter under **Settings → Colors** (Light and Dark lightbulbs).
- Colors (dominant / secondary) are under **Settings → Colors** — prefer the **Poison Rhythm** pairing for shared classrooms; each crayon shows a letter grade (A / B / C / D / F). See [`COLORS.md`](COLORS.md) and [`A11Y.md`](A11Y.md).
- Feedback toggles (visual / audio) live under **Settings → Sound** if the room setup needs quieter or less flashy play.

## Device profiles (this browser)

Use the header **Account** control to keep named student profiles on a shared station:

- Every device starts with a built-in **Default** profile (cannot rename or delete). Create additional profiles per student; switch before they play so colors, mode, mutes and tempo come back with them.
- Tap a profile name to switch. Drag the handle or use the arrows to reorder (keyboard: focus the handle and press Arrow Up / Arrow Down).
- Tap the pencil (**Edit**) to open that student’s settings: name (except Default), **Tempo Limits** and the full **Mode / Sound / Colors** tabs. **Done** or Escape returns to the profile list without closing Account. Delete is available on inactive non-Default profiles only.
- Profiles stay on this device/browser only (no cloud sign-in yet). Prefer brand colors on a projected shared screen if students are not switching profiles.

## Student records (printable PDF)

Use the one-page letter-size form to log sessions and observed skills:

- **PDF:** [`printables/student-record.pdf`](printables/student-record.pdf)
- **HTML source** (edit then regenerate): [`printables/student-record.html`](printables/student-record.html)

Regenerate after editing the HTML:

```bash
bun run printables:student-record
```

## What this guide is not

- It does not replace your curriculum sequence (stickings, accents and multi-bar phrases are not yet Settings controls).
- It does not document commit messages, architecture or test commands — see [`/git-commits`](../.cursor/git-commits.md), [ARCHITECTURE.md](ARCHITECTURE.md) and [TESTING.md](TESTING.md).
