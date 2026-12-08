---
name: video
description: "Produce a video on the Bloom canvas through Bloom MCP — launch films, product promos, explainers, edited footage with voiceover, music and captions. One frame is the film; shots are Sequences; media are video/audio tags on the timeline; review with browse_frame at a time; the user exports MP4/WebM/GIF from the inspector. Covers cut craft, audio, captions, parallel shot authoring, self-review, reference analysis, and what is not possible yet."
---

# Video on the Bloom canvas

Read `skills({ name: "bloom-mcp" })` first; everything there (work activities, `basis`, review
loop, comments) applies. This skill adds the film-specific rules.

Adapted from [browser-use/video-use](https://github.com/browser-use/video-use) (MIT, Copyright (c)
2026 Browser Use; notice at the end): its editing rules, rewritten for canvas primitives instead of
ffmpeg filtergraphs.

## The model

- **The frame is the film.** One `artboard` frame holds the whole cut. Its source is the edit
  decision list: there is no EDL file, no render queue, no project folder. Collaborators scrub,
  comment and retime it in the timeline panel; every edit lands back in the same source.
- **Time is the frame clock.** Put `data-motion-fps` and `data-motion-duration` on the root
  element. Without a duration the timeline runs to the end of the last media clip (or 2 s).
- **Shots are `<Sequence>`s** from `@bloom-canvas/runtime`. `from` and `durationInFrames` are in
  frames at the root fps. Inside a Sequence, `useCurrentFrame()` starts at 0 and
  `useVideoConfig().durationInFrames` is the shot length. A Sequence renders nothing outside its
  window. `<Series>` / `<Series.Sequence>` place shots back to back, `<Loop>` repeats one and
  `<Freeze>` holds one on a frame. The runtime also has `useCurrentFrame`, `useVideoConfig`,
  `interpolate`, `Easing`, `spring`, `measureSpring` and `AbsoluteFill`.
- **`import … from "remotion"` works, and is Bloom's, not the npm package.** It is the runtime
  above plus the rest of Remotion's frame API: `interpolateColors`, `random`, `Img`,
  `OffthreadVideo` / `Video` / `Audio` (`trimBefore` / `trimAfter` in frames; a trimmed clip
  ends with its slice), `delayRender` / `continueRender`, `getRemotionEnvironment` (a frame is a
  Player). `spring` and `measureSpring` return Remotion's exact values, including `delay` and
  `reverse`. `@remotion/google-fonts/<Name>` works for any family in Bloom's Google Fonts
  catalog. Everything shares the one frame clock, so Remotion code scrubs, previews and exports
  like hand-written frame code. These throw with the reason: `<Composition>`, `<Player>`,
  `registerRoot` (the frame is the composition: set its length on the root), `staticFile`
  (there is no `public/` folder: pass the asset's https URL), `playbackRate` other than 1, media
  `loop` (wrap the clip in `<Loop>`), and every other `@remotion/*` package or `remotion/*`
  subpath (they depend on the npm `remotion` and its own clock, so the import map refuses them).
  Export does not wait on `delayRender`.
- **Media are plain tags.** `<video>` / `<audio>` with `data-motion-time` (where the clip starts)
  and `data-motion-trim="<in>,<out>"` (the slice of the file it plays). Values take `ms` or `s`
  (`"1.5s"`, `"240ms"`). Inside a Sequence, `data-motion-time` is relative to the Sequence start.
  The runtime seeks the element to `in + (t - start)`, clamped to the trim.
  Remotion's `<OffthreadVideo trimBefore={45}>` renders exactly such a tag (trims in frames become
  seconds). Prefer the plain tag for footage the user will retime: the timeline moves and trims
  the clips it can find in source, and a clip inside a reused component may not be one of them.
- **Motion is code or CSS.** CSS `@keyframes` (the timeline edits these directly), or
  `interpolate` / `spring` over `useCurrentFrame()`. A hand-written `requestAnimationFrame` loop
  also seeks correctly. Never read wall time any other way (`setTimeout`, `setInterval`,
  counters that increment per render) — it cannot be seeked, previewed or exported.
  Inside a `<Sequence>` use `useCurrentFrame()` (it is shot-relative); CSS `@keyframes` there
  still run on the film's absolute time.
- **Camera and grade are CSS.** Push-in = `transform: scale()` driven by frame; crop = an
  `overflow-hidden` wrapper plus `object-position` / `translate`; grade = `filter:` (`contrast`,
  `saturate`, `brightness`, `sepia`, `hue-rotate`) on the media element or a wrapper; vignette =
  a radial-gradient overlay.

## Hard rules

These cause silent failures. Everything else is taste.

1. **Confirm the plan in plain English before writing.** 4–8 sentences: structure, shot list with
   durations, look (palette, type, grade), audio plan, caption style, total length, aspect.
   Wait for the user.
2. **Cut on word boundaries and pad.** Never start or end a clip inside a word. Pad 30–200 ms
   around the kept words (50 ms before, 80 ms after is a good default). Prefer silences ≥ 400 ms.
   Every cut must work for picture and sound together.
3. **No hard audio edges.** A clip that starts or ends mid-sound pops. Trim to silence, or bake a
   30 ms fade into the file (see "Not possible yet": clip volume is not authored in the frame).
4. **Captions last.** Render the caption layer as the last child of the root so no overlay
   paints over it. Time captions on the output timeline: `caption start = word start − trim in +
clip start + Sequence start`.
5. **Every animation is frame-driven.** Motion must be a function of the frame clock (rule above),
   or it will not appear in the export.
6. **Media must be CORS-readable.** Export draws every video frame into a canvas and decodes the
   audio; a cross-origin file without `Access-Control-Allow-Origin` taints the canvas and the
   export fails. Set `crossOrigin="anonymous"` on every `<video>` / `<audio>` and use hosts that
   send CORS headers.
7. **Never linear easing** for reveals: `Easing.out(Easing.cubic)` for landings,
   `Easing.inOut(Easing.cubic)` for continuous moves, `spring` for physical entrances.
8. **Review before you present** (see "Self-review"). Cap it at 3 fix passes; report what remains.

## Minimal film

```tsx
import {
    AbsoluteFill,
    Easing,
    Sequence,
    interpolate,
    spring,
    useCurrentFrame,
    useVideoConfig,
} from "@bloom-canvas/runtime";

const FPS = 30;
const f = (seconds: number) => Math.round(seconds * FPS);

function Title({ text }: { text: string }) {
    const frame = useCurrentFrame();
    const { fps } = useVideoConfig();
    const enter = spring({ frame, fps, config: { damping: 200 } });
    return (
        <AbsoluteFill className="items-center justify-center bg-neutral-950">
            <h1
                className="text-6xl font-semibold tracking-tight text-white"
                style={{ opacity: enter, transform: `translateY(${(1 - enter) * 24}px)` }}
            >
                {text}
            </h1>
        </AbsoluteFill>
    );
}

function PushIn({ children }) {
    const frame = useCurrentFrame();
    const { durationInFrames } = useVideoConfig();
    const scale = interpolate(frame, [0, durationInFrames], [1, 1.08], {
        easing: Easing.inOut(Easing.cubic),
        extrapolateRight: "clamp",
    });
    return (
        <AbsoluteFill className="overflow-hidden">
            <AbsoluteFill style={{ transform: `scale(${scale})` }}>{children}</AbsoluteFill>
        </AbsoluteFill>
    );
}

export default function LaunchFilm() {
    return (
        <div
            data-motion-fps={FPS}
            data-motion-duration="9s"
            className="relative h-[720px] w-[1280px] overflow-hidden bg-black"
        >
            <Sequence from={0} durationInFrames={f(3)}>
                <Title text="Meet Bloom" />
            </Sequence>
            <Sequence from={f(3)} durationInFrames={f(6)}>
                <PushIn>
                    <video
                        src="https://media.example.com/demo.mp4"
                        crossOrigin="anonymous"
                        playsInline
                        preload="auto"
                        data-motion-time="0s"
                        data-motion-trim="4.2s,10.2s"
                        className="h-full w-full object-cover"
                        style={{ filter: "contrast(1.08) saturate(0.9)" }}
                    />
                </PushIn>
            </Sequence>
            <audio
                src="https://media.example.com/bed.mp3"
                crossOrigin="anonymous"
                preload="auto"
                data-motion-time="0s"
                data-motion-trim="0s,9s"
            />
        </div>
    );
}
```

Size the frame to the film (`write_files` `size`). Author at 1280×720 and export at 1.5× for 1080p;
a very large frame can exceed the screenshot budget.

## Rich motion: snapcn

[snapcn](https://snapcn.dev) (MIT) is a registry of Remotion components built for launch films:
kinetic type (`text-reveal`, `word-flip`, `type-morph`, `karaoke-captions`), product UI on a
clock (`prompt-send`, `terminal-simulator`, `cursor-track`, `search-typing`), device mockups
(`phone-frame`, `laptop-frame`, `screen-recording`) and logo and collage reveals. Its source runs
in a frame almost unchanged, and it is a better start than an empty frame for a title card, a
UI demo or captions:

1. Read the component's source at
   `https://github.com/snapcndev/snapcn/tree/main/registry/snap-cn/<name>` and the helpers it imports
   from `registry/snap-cn-ui/core`.
2. Write one provider frame per component (or helper module), keeping the `remotion` and
   `@remotion/google-fonts/*` imports as they are. Rewrite `@/lib/snap-cn-ui` and sibling imports
   to the provider frame paths, inline `@/lib/customizer-config` defaults as props, and replace
   `process.env.NODE_ENV` checks (there is no `process` in a frame). `culori` and
   `class-variance-authority` load from npm: if the write reports them `unresolvable`, pin them
   with `write_files` `packageVersions` (snapcn uses `culori@4`).
3. Use it in the film inside a `<Sequence>`; its `useCurrentFrame()` is shot-relative.
4. Keep its MIT notice (`Copyright (c) 2026 Sri Nath (snap-cn)`) in a comment at the top of each
   ported frame.

snapcn's media URLs (`media.snapcn.dev`) send CORS headers, so its demo assets also export.

## Workflow

1. **Inventory.** Resolve project/branch/page as in `bloom-mcp`. List the media the user gave you,
   with durations. If there is a reference video, run "Reference analysis" first.
2. **Converse and confirm** (Hard rule 1). Pick a structure — launch: HOOK → PROBLEM → SOLUTION →
   PROOF → CTA; tutorial: INTRO → STEPS → RECAP — or invent one. Hold the final frame ≥ 1 s.
   Explanatory cards need 3–7 s at 1×; beat accents may be 0.5–2 s.
3. **Build the spine.** Write the master frame first: root clock, one empty `Sequence` per shot at
   its planned time, the music bed and voiceover `<audio>` tags. Screenshot it at each shot start.
4. **Build shots in parallel** (below). Land each shot's payoff on its spoken word: start the
   reveal `revealDuration` before the word's timestamp.
5. **Captions last** (Hard rule 4), from word timestamps.
6. **Self-review**, fix, re-review.
7. **Hand off.** Post one short comment on the frame naming what to check, and tell the user how to
   export (below).

## Parallel shots

Build independent shots at the same time, never one after another. Two agents editing one frame
race on its `basis`, so give each shot its own frame:

- Each sub-agent writes ONE frame (a shot), sized like the film, whose default
  export renders the shot from its own frame 0. Its brief is self-contained: one-sentence goal,
  exact size and fps, shot duration in frames, palette as hex values, font, a beat-by-beat
  timeline with easing, an anti-list ("no titles, no chrome unless specified"), and "do not ask
  questions; pick the most obvious reading and proceed". It reviews its own shot with
  `browse_frame` at 0, the payoff, and the last frame.
- The master frame imports each shot and places it in a `<Sequence>` (see `bloom-mcp`,
  "Compose frames correctly"). The shot's `useCurrentFrame()` becomes Sequence-relative, so it
  plays unchanged.
- Timeline edits apply to the frame that owns the element: retime a shot's inner motion in the
  shot frame, its placement in the master.

## Self-review

`browse_frame({ path, time })` pins the playhead (milliseconds) and returns a screenshot of that
instant; the pin persists across calls. When you also drive the film with `commands` (a tab, a
pause button), pin the playhead first with `seek <ms>` or `time`, and move forward by seeking to
a later time rather than sending `play`: a film left playing while it is driven can crash the
private browser (`MCP_BROWSE_FRAME_BROWSER_UNAVAILABLE`); the next call restores it. Before
presenting:

- At every cut: `time` = cut − 100 ms, cut, cut + 100 ms. Look for flashes, a blank shot (media not
  loaded, a Sequence off by a frame), a jump in grade, captions covered.
- First 2 s and last 2 s, plus 2–3 midpoints: type legibility at phone size, palette, font actually
  loaded (a fallback face renders silently), captions readable.
- At each payoff word: the animation has landed.
- `list_canvas_frames` shows `status: "error"` for a frame that stopped rendering.

You cannot hear the frame. Say so, and review audio as numbers: clip placement vs transcript
times, and loudness from the devbox (below). For anything the user will publish, have one critic
sub-agent review screenshots at every cut against the brief and any reference, and return a
verdict with ranked problems at timecodes.

## Export

Export is the user's action; no MCP tool renders a file. Tell the user: select the frame, open
the inspector's **Export** section, add **MP4** or **WebM** (picture + the frame's audio) or
**GIF** (no audio, ≤ 30 fps), and export. It renders in their browser at the timeline's fps and
duration, up to 3840×2160. Output fidelity is the DOM rasteriser's: check the downloaded file,
especially heavy `backdrop-filter`, blend modes and text effects.

## Reference analysis (DEVBOX)

Needs a shell with ffmpeg, yt-dlp and word-level transcription — the Bloom V2 devbox. An MCP
client with a local shell may run the same steps locally. Produce a shot table (start, duration,
content, motion, on-screen text, audio) and pace targets before planning.

```bash
yt-dlp -f "bv*+ba/b" -o ref.mp4 "<url>"
ffprobe -v error -show_entries format=duration:stream=width,height,r_frame_rate ref.mp4
ffmpeg -i ref.mp4 -vf "select='gt(scene,0.3)',showinfo" -f null - 2>&1 | grep pts_time   # cuts
ffmpeg -i ref.mp4 -vf "fps=1,scale=320:-1,tile=6x5" -frames:v 1 sheet.png             # contact sheet
ffmpeg -i ref.mp4 -af silencedetect=n=-35dB:d=0.3 -f null - 2>&1 | grep silence_       # pauses
ffmpeg -i ref.mp4 -af ebur128=peak=true -f null - 2>&1 | tail -12                      # loudness
```

Transcribe word-level and verbatim (keep fillers; never phrase-level SRT). Cache the transcript
per source file; never re-transcribe unchanged media. Use the same recipe on your own footage to
find cut points, and on the exported file to measure loudness (target about −14 LUFS integrated,
true peak ≤ −1 dBTP; speech above music by 12–15 dB).

## Audio craft

- Fewer sound effects, each tied to a visible event. Start an effect its attack-time before the
  contact frame.
- Duck music under speech and end the bed before the CTA rather than under it.
- Music taste is the user's: offer two contrasting beds. Never claim a mix sounds good.

## Not possible yet

| Missing                                                                             | Depends on                                           | Until then                                                       |
| ----------------------------------------------------------------------------------- | ---------------------------------------------------- | ---------------------------------------------------------------- |
| Import media as `bloom:file/...` (dropped, uploaded, generated or downloaded files) | Files V2 `bloomFiles` + Canvas `bloom:file` resolver | HTTPS URLs from a CORS-enabled host                              |
| Generate voiceover, music or SFX from MCP                                           | `generate_file` → Bloom Files, exposed on MCP        | The user supplies audio, or `start_work_session` asks Bloom      |
| Download footage, transcribe, detect scenes/silence, measure loudness inside Bloom  | Bloom V2 devbox                                      | A local shell in the MCP client, or ask the user for timings     |
| Per-clip volume, fades, ducking, loudness normalisation in the frame                | Canvas audio graph                                   | Bake fades and levels into the audio file                        |
| Hear the film                                                                       | Audio review (transcript / waveform of the export)   | Review placement against transcript times; measure in the devbox |
| Render long or 4K+ films off the user's browser; render from MCP                    | Server-side render                                   | The user exports from the inspector                              |

## License notice

Portions of this guide are adapted from browser-use/video-use.

MIT License

Copyright (c) 2026 Browser Use

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and
associated documentation files (the "Software"), to deal in the Software without restriction,
including without limitation the rights to use, copy, modify, merge, publish, distribute,
sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or
substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT
NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND
NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES
OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN
CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
