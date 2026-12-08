---
name: plans
description: "Put a plan, design proposal or recap of finished work on the Bloom canvas and review it in comments — implementation and product plans, architecture and data-flow diagrams, before/after proposals, storyboards, PR or branch recaps. Covers choosing frames, grounding, readability, plan sizing, recap scope and the review handoff."
---

# Plans and recaps on the Bloom canvas

Read `skills({ name: "bloom-mcp" })` first; everything there (work, `basis`, the screenshot loop,
comments as the review loop, links) applies. This skill adds what a plan or a recap needs.

A plan or recap is a set of frames on a canvas page, reviewed in comment threads on those frames.
Do not use a separate planning, diagram, document or recap tool, and do not send the reviewer to
another review surface.

## Start from what exists

- Search the canvas before adding anything: `code_search({ target: "canvas" })` for the system's
  names, `list_canvas_pages` for a page that already covers it, and `list_canvas_frames` on that
  page (newest-edited first) for the frames people last worked on. Extend the page and frames that
  already cover the system rather than starting a parallel page.
- Read the open threads on those frames (`openCommentThreads`) before you revise them.
- When a frame should match an existing design language, read the most recently edited frames on
  the person's page and reuse their vocabulary (tokens, type, spacing), not their exact chrome.
- Skip the canvas for a small, unambiguous change that gains nothing from a visual review.

## What a plan communicates

The canvas must make sense to a reviewer who did not read your conversation. Ground every frame in
the real code, the Bloom project's source, the existing canvas or material the person gave you.

- The objective, and the observable behavior that proves it is done.
- One concrete user or system example near the start. Use it to explain the abstraction without
  narrowing the plan to it.
- Current and target behavior; the current state only as far as needed to understand the change.
- The boundary of the change and its important data flow.
- Public APIs, schemas, ownership and authorization decisions, named precisely.
- Ordered work, by dependency rather than discovery order.
- Verification: tests and the end-to-end checks that exercise the real workflow, including the
  concrete example.
- Explicit assumptions, and only the genuinely open questions.

State settled decisions as decisions with a short reason. Do not offer menus of options for choices
the plan should make; record a default instead. Separate facts from inferences, mark proposed names
as proposed, and never present unverified current behavior as fact. Name only the files and symbols
that make the work unambiguous.

For a data flow, show for each meaningful hop: the caller, the interface it calls, the identity or
capability it presents, who authorizes the call, where durable state is read or written, where side
effects happen, and what comes back. Mark every boundary where identity, authorization, data
ownership or credential handling changes, so a reviewer can tell which component sees which secret.

## Choose the frames

Use only the frames the plan needs, and consolidate before you add one.

- **One system, one frame.** When the plan is one system that many cases pass through (an agent,
  a pipeline, a review loop), draw the system once: its stages run across the frame, each concrete
  case is a flow picked from a list that lights up its steps on those stages, and the detail
  (who acts, cost, rules, open decisions) sits in an inspector on the same frame. A new case is a
  new flow in that frame, never a new frame ("connecting to the company's data is just another
  flow"). When a page already has frames that each draw part of one system, fold them into the
  system frame and move their threads onto it.
- Split off a frame only for what the system frame cannot show: a product screen, or another
  system. Consolidating never means a dense poster: detail lives behind the selected flow and the
  inspector, not as prose on the board.

| Frame            | Holds                                                                             |
| ---------------- | --------------------------------------------------------------------------------- |
| Overview         | Objective, done criteria, the concrete example                                    |
| Current → Target | The before/after screen or architecture boundary                                  |
| Data flow        | Actors, interfaces, state, authorization, external systems                        |
| Implementation   | Ordered work grouped by subsystem, with the load-bearing files or contracts       |
| Verification     | The checks that prove it, and the gaps                                            |
| Open questions   | Only decisions that change the implementation, each also a pinned question thread |

- **A UI or product change** leads with realistic screen states inside the existing product shell.
  Import the real screen from the repository (below), keep unchanged controls in both states so the delta is obvious, use
  real content (never lorem ipsum or grey bars), and show the loading, empty, error, permission and
  confirmation states that matter. For a small surface (a menu, a dialog), show the surrounding
  screen once and then focused states.
- **A multi-step flow** is a storyboard: one frame per meaningful step, in reading order, each
  showing that step inside a product-context mock built from the real components, imported from
  the repository (`bloom:devbox/repo/<path>` or `bloom:repo/<path>`), never copied. The mock
  needs only enough of the product to orient the reader (the screen, panel or card the step
  happens in), never a list of steps in prose or a page of cards. People reject a plan they cannot
  place in the product ("you don't need the whole product, but some ui mocks to orient myself").
- **Architecture or data flow** gets a diagram frame with grouped boundaries, owners, request and
  response data, and the failure and approval branches. Prefer lanes or bounded regions to one long
  chain, and connect only real sequences or dependencies.
- **Keep product screens pure.** Arrows, file paths, policy notes and review notes go in a separate
  diagram frame or a comment, never inside a screen people should recognize as real UI.
- Shared pieces (a legend, a node, a header) are ordinary frames that the plan frames import; create
  them before the frames that import them.
- To show a screen or component the project's repository already has, import it:
  `import { Sidebar } from "bloom:devbox/repo/<path>"` (live checkout) or `bloom:repo/<path>`
  (committed), and render it with the props for each state. Never copy or redraw it. Only a
  screen from a codebase this project does not have is reproduced, as its visual shell.

## Make it readable at canvas zoom

Every frame is read at canvas zoom, on a screen you do not control, by someone who has not seen the
plan.

- **Titles win.** A title is never truncated behind its badges: put it on its own line and the
  metadata on a second, smaller line. Never ellipsize the one string the reader needs.
- **One hover card per entity.** Anything that opens detail on click also shows a summary on hover
  and keyboard focus (name, one-sentence gist, the two or three numbers that matter), and the same
  entity shows the same card wherever it is mentioned. Render it `position: fixed` from the
  element's bounding rect so scroll containers cannot clip it.
- **Badges are secondary**: small, muted, after the title. Long identifiers (migration names, paths)
  go in a table with fixed columns, not bullets with wrapped chips.
- **Hierarchy is typographic.** One size step between section title, item title and metadata; color
  marks an owner (a phase, a lane), not importance.
- **Keyboard and screen readers.** Every interactive element is a `button` or `a` with an accessible
  name that includes its title; hover cards use `role="tooltip"`; toggles use `aria-pressed`;
  `Escape` closes any overlay.
- **An animated sequence gets a guided tour**: `skills({ name: "guided-tour" })`.
- **Verify the states, not just the first paint.** Drive every walkthrough state and hover card
  with `browse_frame` `commands`, judge truncation, overlap and contrast there, and say in the
  handoff which states you could not verify. Preview frames only through `browse_frame`: a local dev
  server renders with a different build than the canvas.
- **Fit-to-frame boards.** When frame code scales a board to fit, key the `ResizeObserver` effect to
  whatever can unmount the observed node (for example the active tab) and ignore zero-size
  measurements. Otherwise a tab switch leaves the observer on a detached node that reports width 0,
  and the board renders at `scale(0)`: blank, with no error. Drive a tab away and back to check.

## Size a plan view

For a rollout, roadmap or PR plan that a reviewer uses to finalize work:

- **At most three primitives across all views**, for example phases, then PRs grouped in waves. A
  migration or an open decision is an attribute of a PR, not its own entity.
- **Every mention opens the same detail.** A chip, a table cell, a timeline bar and a list row that
  name one entity open one detail panel, through one function. Never build a second representation
  of the same thing for one view.
- A timeline bar is never wider than its column. Dim with color, not row opacity: sticky columns
  turn translucent under opacity.
- **Size work for agents, not human weeks.** With clear requirements and a way to check the result,
  coding agents finish in a day or two what a human estimate calls weeks: S = hours, M = half a day,
  L = a day, XL = at most two days. Watch how many PRs are open at once (about five per wave, of
  similar size) rather than the total, and count the human decisions left: they set the pace.

## Recaps of finished work

A recap turns a PR, branch, commit or finished task into frames a reviewer can check.

- **Scope it to the real work unit.** Use the diff plus the conversation to separate this task's
  changes (including follow-up fixes, tests and docs) from unrelated work. Skip a recap for a tiny,
  obvious change unless asked.
- **Search for an existing recap first**, then build a short inventory: user-visible states,
  API and schema changes, architecture changes, security boundaries, verification evidence.
- **Frames, as the diff justifies them:** Outcome (what changed, why, status, rollout note);
  Before → After (the real before state, and only the diff-backed delta after); Change map (the
  load-bearing files and how responsibility moved); Data flow after the change; Verification (what
  ran, manual checks, gaps, residual risk). For UI show the entry state, the changed interaction and
  the result; for backend-only work prefer a data-flow frame to invented UI.
- **Derive everything from the diff.** Paths, types, endpoints, fields and before/after behavior
  come from the actual change; short real snippets only where they help; never the whole diff.
  Label inferences.

## Hand it over

Post one comment on the primary frame, pinned to it: the outcome in one sentence, the frames that
need review, any decision you need (as a pinned question thread on the frame it concerns), and the
verification already done. Ask a person a decision on the element it is about, never on a big plan
or status frame as a whole: the server refuses that (`MCP_PERSON_TAG_FRAME_TOO_LARGE`, see
`bloom-mcp`). When no element shows the decision, make a small decision frame that does, the one
screen or state the choice changes in product context with the options side by side, and pin the
question there. In your reply to the person, give the `get_link` URL of the page, the
primary frame and each thread that needs them. Then follow the review loop in `bloom-mcp` until
every thread you opened is answered and resolved. As answers arrive, fold them into one or two
final frames and move the superseded ones aside (`bloom-mcp`, _Keep the page tidy_).

## Examples

- **Good, architecture:** an Overview that separates the agent, the server it calls and the systems
  behind it; one artboard for a concrete request end to end (the exact request, an approval pause,
  the credential boundary, the provider call, the result); an Implementation frame grouped by
  contract, data and policy work; a Verification frame for replay, approval, tenant isolation and
  reuse. One review comment on the Overview names the other frames.
- **Good, UI workflow:** import the current screen from the repository, then show the proposed
  states as separate frames that share the imported components, with system mechanics in their
  own data-flow frame.
- **Bad:** a dense poster of tiny prose, generic boxes, invented UI or unverified file names, or a
  diagram that hides identity and credential boundaries.
