---
name: guided-tour
description: "Build a guided tour over an animated film, walkthrough or interactive diagram on the Bloom canvas, so a reviewer is walked through it stop by stop. Use when a plan or recap animates a sequence of changes, or when the user asks for a tour, tutorial mode, walkthrough or \"explain what happens between steps\". Covers stops and pins, event coverage, pacing, keyboard and verification."
---

# Guided tour over an animated frame

Read `skills({ name: "bloom-mcp" })` first; this skill adds the tour rules. The frames a tour
usually sits on are in `skills({ name: "plans" })`.

A tour is a promise: **nothing changes on screen that the tour does not explain.** A reviewer who
presses Next and then sees three things move with one sentence of explanation is lost by the third
stop. Each rule below fixes a failure a reviewer hit on a real tour.

## The model: stops, pins and an event inventory

```ts
type Pin = { ev: number[]; target: string | null; title: string; body: string; more?: Detail };
type Stop = { at: number; title: string; pins: Pin[] };
```

- **The film owns an event inventory.** Every visible change is a frame number. Derive it from the
  same data the film renders: transcript lines, store field `at`/`changes`, travelling artifacts,
  and one explicit list for everything else. Anything that animates is data, never an inline
  literal the inventory cannot see.
- **A stop owns the changes in `[previous stop, this stop)`.** A change that starts exactly on a
  stop's frame is not visible there yet, so the next stop owns it.
- **A pin explains one on-screen thing and claims the event frames where it changed.** Pins with
  `ev: []` add context about something that did not change (for example, "the canonical row is
  still here").
- **Enforce coverage at module load.** Fail loudly, with a red header badge and `console.error`,
  when any of these happen:
    - an event has no pin;
    - a pin claims a frame where nothing changes;
    - a claim falls outside its stop's interval;
    - a stop pauses fewer than ~10 frames after a change it claims.

    Fix the stops until the badge is gone. Never silence the check.

## Multiple pins per moment

When several things change between two stops, **all of them are shown at once**:

- Dim the stage with one SVG mask that has a hole per pin rect. A single spotlight hides the other
  changes, and those hidden changes are exactly where the reviewer gets lost.
- Put a numbered badge on each rect. The active pin pulses and the rest get a dashed ring. Badges
  and card chips are clickable.
- The card shows `stop k / N`, `M changes here` with the numbered chips, then the active pin's
  number, title and body. Put implementation detail (file, function) behind a "Where in the code"
  disclosure.
- Measure pin rects every animation frame from `[data-tour="…"]` targets, converted to stage
  coordinates. The host scales frames after mount and content grows while you look. Report
  missing targets in the same red badge.

## Next must never feel idle

- **Next steps through the pins first, with the film paused.** Only after the last pin does it
  become "Play on ▶". On the last stop it becomes "Finish".
- **Pause after the change settles, never at its onset.** A stop at the onset frame shows nothing
  yet, so the reviewer reads about a change they cannot see.
- **Use critically damped springs.** Something like `damping: 26, stiffness: 170` settles in about
  13 frames. An overdamped spring (`damping: 200`) crawls for over a second and looks like
  nothing happened.
- **Skip idle frames while touring.** Build a `BUSY[frame]` mask from the inventory: a few frames
  of lead-in before each event, the settle tail after it, and the flight of each travelling
  artifact. While a tour plays toward a stop, jump over non-busy frames. Free play still plays
  every frame.
- **Measure it.** Simulate the stepping from every stop and print the time from Next to the first
  motion. Target ≤ 0.25 s. Anything over ~0.5 s needs an explanation, such as an earlier travel
  still visibly fading.
- **Transient artifacts rest while touring.** A pill travelling between boxes fades out quickly in
  free play. On tour it stays where it landed until its stop, so its pin still has a target.

## Hard to leave, easy to come back

- Esc closes hover tips only. Leaving the tour is a deliberate click on × or "exit to free play".
- Enter advances. Arrow keys belong to the host's frame navigation.
- The timeline shows one dot per stop. Hovering (or focusing) a dot previews
  `stop k · N pins · title` and lists the pin titles. Clicking it jumps there with pin 1 open, from
  inside the tour or from free play. Chapters stay as coarse labels.
- Seeking during a tour re-aims it at the next stop.
- The default speed is slower than feels natural to the author. The reviewer is reading, not
  watching.
- **Validate stored indices on every render.** A live canvas frame keeps its hook state across
  source writes. A tour index from an older stop list then reads `undefined.title` and the reviewer
  sees a render warning. Derive `tour`, `hoverStop` and `frame` from raw state, and treat any value
  that doesn't name a real stop and pin as free play.

## Writing pins

- Title: what changed, in the reader's words ("A render token appears"), not the code's.
- Body: one or two sentences on why it matters or what it proves. Name the owning file only in
  `more`.
- Order the pins in reading order of cause → effect. A stop with more than ~9 pins is two stops, and
  two stops less than ~1 s apart are one.

## Verify

Walk the tour with `browse_frame` `commands` (`click` Next, `screenshot` each stop), and check:

1. **Coverage badge clean**: no red badge at any stop. The badge is the module-load check above;
   it also lists pin targets that are missing.
2. **Every target exists at its stop**: at each stop, `snapshot` shows each pin's `data-tour`
   element, and every ring sits on something visible.
3. **Timing**: the Next → first-motion measurement above.
4. **Pixels**: keep the initial tour state in one constant (`INIT_TOUR`, `INIT_FRAME`). Write a
   variant that opens the busiest stop on a middle pin, screenshot it, then write the real file.
   Check that the card does not cover the active pin.
