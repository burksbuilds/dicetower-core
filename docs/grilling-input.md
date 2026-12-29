# Grilling input

**This file is input for the upcoming `/grill-with-docs` session. It is not a spec, ADR, glossary, architecture, contract, roadmap, or open-questions list.**

Andrew should confirm, reject, or rewrite anything here. Agents must not treat these notes as approved rules.

## Product

Replacement product software for an automatic polyhedral dice tower. Prototypes live in [burksbuilds/dicetower-dev](https://github.com/burksbuilds/dicetower-dev). Latest prototype work is PR #10, stacked on #9, #8, #3, and #2. Read that history for lessons. Do not copy prototype code into this repo unless a later spec says to.

Hardware and firmware live in a separate repo. This repo would own the versioned roller interface contract.

The public repo must not contain personal details, home network hostnames, or credentials. Call the storage server the NAS or upload server.

## Decided by Andrew

- Top goals: table presence and reliability. See `CONSTITUTION.md`.
- Use Matt Pocock's skills toolkit. GitHub Issues is the tracker.
- Agents ask Andrew instead of inventing rules.
- This first pass is documentation and toolkit setup only. No application code, package scaffolding, CI, or GitHub issues yet.

## Seen by Andrew, not formally approved

Constitution rules 1-14 in `CONSTITUTION.md`. Rules 15-16 are additional proposals from the founding brief.

## Context from the founding brief

These items were discussed. They are not specs.

### Packages and platforms

- Python, managed with uv as a workspace.
- Packages discussed: shared contracts (not named `core`), inference/vision, device app, and a separate training package.
- Training would depend on contracts and inference and reuse the same preprocessing. Nothing on the device would depend on training.
- Same device software on a Raspberry Pi 5 8 GB and on Andrew's laptop.
- Each component independently configurable, so a laptop with a fake camera can still upload to the real upload server.
- Tag rolls with the originating device so test uploads can be excluded from training.
- Support Linux ARM64, Linux x86, and Windows.

### Inference and capture

- One inference library taking an in-memory image and returning a structured result.
- Swappable stages: detection, cropping, face reading, invalid-die check. Cropping is its own stage because crop framing affected accuracy.
- Current plan discussed: YOLO detection followed by per-die face reading. YOLO is a current plan, not a constitution rule.
- The same library could run offline for replay or behind a cloud API later.
- Fast path: camera frame in memory through to structured result with models preloaded; publish immediately; then a background worker encodes, saves to a local spool, and uploads with retries.
- Target latency about 1 second on the Pi 5.
- Vision output per die discussed: rank (possibly unknown), position in frame, face value (including unknown), confidence. d10 0 and d100 0 reported as 0; do not combine d10 and d100.
- Separate physical landing failures (stacked, cocked) from interpretation issues (occluded, glare, low confidence).
- Optionally include per-face candidate scores and upright rotation. Optional rank-count hints.
- Initially only seven physical dice: d4, d6, d8, d10, d100, d12, d20.
- One owner of the camera; live view taps that stream. A roll may later hold multiple frames for sequential multi-angle LED capture.
- Fake camera replays files and can simulate motion before a still.

### Controller, UI, logging, models, training

- Controller: a Python state machine separate from the web UI and the motion firmware. OpenPLC is a possible future option behind the hardware interface.
- Passive mode: camera detects motion, then lack of motion, to evaluate a manual hand roll into the tray. Proposed: watch a low-res stream, capture full-res when settled, skip empty trays and duplicates of the last scene.
- Controller exposes one command API and one event stream. The web UI is just a client. Future triggers are adapters. Commands are accepted or rejected; events report what happened. Controller publishes capabilities and state. Start with HTTP plus WebSocket or SSE; no separate broker yet. Commands carry a source and permission level, with rate limiting for untrusted sources.
- Single web UI: home dashboard with recent rolls and a quick way to mark unknown or incorrect readings. Deeper settings for camera and models. Also roll commands, modes, updates, and history.
- Logging: one high-res image per roll plus metadata. Store dice as boxes plus labels; regenerate crops. Upload to the NAS. A labeling tool such as FiftyOne was proposed, not decided. Existing dataset would be imported there.
- Models released as versioned bundles with a manifest. Stored on the NAS, promoted via a pointer, downloaded with checksum and compatibility checks and rollback. MLflow is an optional later tool.
- Training: one command that picks GPU or CPU, run on Andrew's Windows GPU PC. Ends with evaluation and a bundle. Tiny smoke run in CI.
- Updates: tagged releases with rollback rather than pulling latest code.
- Firmware reports hardware revision and firmware version; the controller handles unsupported versions; roll records store those versions. Rig details that affect vision are a config profile here.
- Workflow discussed: GitHub issues with Bug, Task, Feature types; labels for components; milestones for phases. CI on Linux, Windows, and ARM64.

### Roadmap notes

- First milestone discussed: passive mode on the existing lights-and-camera rig around January 20, 2027.
- Next physical roller is further out; only leave the interface for it.
- Order discussed: contracts and interfaces first, then a thin end-to-end slice where the fake camera feeds existing YOLO and face models and the result appears on the dashboard and in the spool. Then the rest of the device side and the server-side dataset and training.
- A 3D synthetic data generator is deferred until after real glare and cocked-die images exist.

### Prototype lessons

- Full-rotation training was needed.
- Face confidence is high even on cocked or stacked dice.
- Reviewed roll crops leaked into training, and crop-level splits put dice from the same photo on both sides.
- No end-to-end or Pi latency benchmark exists.
- Windows/Linux differences and dependency installs caused friction.

## Toolkit conflicts to settle in grilling

Do not silently choose these.

- Toolkit `/to-spec` publishes specs to the issue tracker. The founding brief also asked for an organized SDD repo with specs. Where do approved specs live: GitHub Issues, the repo, or both?
- Toolkit glossary is `GLOSSARY.md` and ADRs are `docs/adr/`. Confirm that layout.
- Founding brief asked for Bug, Task, and Feature issue types plus component labels. Toolkit triage uses category roles `bug` and `enhancement`, plus the five triage labels. How should those vocabularies combine?
- Toolkit `/implement-spec` lands a whole spec on one integration branch. Founding brief proposed one ticket per PR and no stacked PRs.
- Shared contracts package name is still open, except that it should not be named `core`.
- Whether `/setup-matt-pocock-skills` should be re-run with Andrew present. This PR wrote the GitHub tracker config from his instruction and used the setup skill's recommended defaults for triage labels and single-context docs.

## How to start

After this pull request is merged, start a session in this repo and run `/grill-with-docs`. Use this file as input. Do not skip to `/to-spec` until Andrew confirms the grilling session reached a shared understanding.
