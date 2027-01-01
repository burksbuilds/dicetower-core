# Dice Machine software overview

**Status: draft.** Only the [Decided](#decided) section is agreed. Everything under [Proposed](#proposed) is a suggestion for review, and [Open questions](#open-questions) lists what still needs a decision. Build nothing from a proposed or open item. Terms are defined in [`GLOSSARY.md`](../GLOSSARY.md).

## Decided

### Purpose and audience

- A Dice Machine is a dramatic piece of equipment that people use to roll dice at the table during a tabletop game.
- The code and build instructions are open source, so a hobbyist can build one from 3D-printed parts and common components such as single-board computers and RC servos.
- The project owner and agents maintain the code. Others may contribute small add-ons, such as voice control or an external trigger.

### Scope of this repository

- This repository holds composable software for the whole workflow: control and inference on a deployed Dice Machine, plus the logging and training needed to improve the vision model.
- Hardware design lives elsewhere. The software adapts to different hardware, including lenses, cameras, positioning, and triggering.
- The simplest Dice Machine is a camera pointed at dice, with a passive Dice Server that asks for no particular dice. Others add a Dice Roller, screens, Nixie tubes, remotes, or triggers.

### Operation

- A generic Dice Server requests exactly the dice named by the Client. A generic summing Dice Server does the same and sums those values. A passive Dice Server constantly requeues Dice Requests for no dice, with downselect None. Passive Mode is that emergent behavior, and making it work is an early milestone.
- Inference and training come first, using the roughly 1,600 existing die images from staged photos and real rolls through a fake camera that reads files. Passive operation follows early.
- The minimum interface at the table is a phone-friendly website, hosted on the Dice Machine, for triggering rolls and seeing results.
- Rolling and interpretation work offline. If upload is enabled, results are cached on a best-effort basis for later upload. Updates and new models can require internet access.
- No system is called Controller without a modifier. Hardware belongs to either the Roll Controller or the HMI Controller.

### Systems and hardware

- The Roll Controller owns roll hardware: the camera, imaging lights, Tray sensing, clearing, recirculation, and dispensing, including a fake camera that reads files in place of a real camera. It carries out Roll Requests and Interpret Tray commands.
- Inference Vision interprets one still. It owns no hardware. The Roll Controller calls it for live Rolls, and the same Inference Vision runs offline on stored images. During a live Roll, the Roll Controller has exclusive use of Inference Vision.
- Roll Vision is the Roll Controller's frame analysis for motion, settling, and later camera gestures.
- A live Roll keeps one camera stream at the interpretation resolution, with fixed exposure, gain, and white balance. The software accepts any camera. Roll Controller settings include frame size, compression, brightness, white balance, and similar camera controls. Compression is a user choice between image quality and speed.
- The first version uses one camera. One interpretation uses one still under consistent lighting.
- A fake camera is a camera given a sequence of images. Each frame request returns the next image. After the sequence ends, further requests return the last image.
- The HMI Controller owns human-facing hardware, such as screens, status indicators, buttons, microphones, and speakers. Hardware on a separate device, such as a phone, belongs to its Client.
- The Roll Manager owns the Dice Request Queue. It dequeues a Dice Request only when the previous Dice Request is finished and the Roll Controller is Ready. It creates a Roll Request only when the Roll Controller is Ready.
- The Roll Controller is Ready when its hardware and systems are OK, and the Tray area is clear and within the setup pose tolerance, or the Roll Controller can clear the Tray itself. A self-clearing machine checks that the Tray is empty and within pose tolerance after it clears and resets the Tray.
- Each setup has a typical Tray position and a pose tolerance. Empty-Tray Tray Detection is available.
- Several Dice Servers can be active at once. A Dice Server enqueues a Dice Request and receives the Dice Verdict only for its own request. It may look up that request at any time as enqueued, started with the minimum Rolls remaining, waiting on intervention with the intervention kind, completed with a Dice Verdict, or aborted with an explanation.
- A Dice Server may cancel its own Dice Request at any time. It may amend that request only while the request is still queued. There is no reroll-Tray action: a full fresh start is cancel, then a new Dice Request from the Client through the Dice Server.
- Generic, generic summing, and passive Dice Servers ship with the software. A Dice Server may provide configuration and status in the web interface. While a Dice Request is in progress, a Dice Server may take the HMI for a game-specific partial view. Otherwise the Roll Manager shows default progress. After the Dice Verdict, the Dice Server may show the Client Result. A Dice Server may request HMI effects and never controls hardware directly. Intervention, including a physical-help signal from the Roll Controller, outranks those views. Some Clients may themselves be hardware. The HMI Controller enforces a published priority order, and code uses named constants that match that published wording. How Dice Servers are written, installed, and connected remains open.
- Authorized maintenance commands go to the system that owns the job: queue pause and clearing to the Roll Manager, roll-hardware tests to the Roll Controller, and human-interface tests to the HMI Controller.
- When Inference Vision or the Roll Controller is offline or disabled, the Roll Manager stops starting new Rolls, leaves queued Dice Requests waiting, and uses the HMI to say that rolling is unavailable.

### Requests, Rolls, and Verdicts

- A Dice Server turns a Client Request into a Dice Request and turns the returned Dice Verdict into one Client Result. For example, "skill check with advantage" becomes a request for two d20s, and the higher value is returned.
- A parameter travels on a request. A setting is a stored value. Settings hold defaults when a parameter is omitted, and some settings have no matching parameter.
- A Dice Request expresses the quantities wanted, each by Die Type ID or by nonzero Rank, or an empty set when no dice are expected. It may carry parameters for Die Type, Foreign Object, outcome, unknown, cocked block, cocked declare, unattended operation, and downselect. Downselect is one of: None, Keep first seen, or Keep highest certainty.
- A generic Dice Server has a downselect setting that defaults to Keep first seen. A passive Dice Server uses None.
- A Roll Request asks the Roll Controller for one Roll toward the dice still needed, and may carry Die Type and Foreign Object parameters. When an automated dispenser is used, the Roll also carries the expected quantity of each Die Type dispensed, which may differ from the Dice Request. The Roll Controller uses its own Inference Vision defaults when the Roll Request omits those parameters. The Roll Manager uses its own judgment defaults when the Dice Request omits those parameters.
- Interpret Tray asks the Roll Controller for a Roll Result from the current Tray without a physical Roll. It uses the same settle wait and logging path as a Roll Request, with no dispense wait, and returns a Roll Result or an error.
- The Roll Controller returns either a counting Roll Result and the minimum number of Rolls still needed, or an error. The minimum uses Tray capacity and the machine's dice sources. A person may place any number of the dice requested from them. How an impossible remainder is encoded is an implementation detail.
- A Roll counts only when the Tray contains at least one detected die, including a die that is unreadable or cocked. An empty Tray does not complete the Roll. A commanded Roll that finds no dice is a jam. A machine with no Dice Roller waits again after a timeout. Every Inference Vision wait and Roll Vision wait has a timeout. Live Inference Vision calls can be cancelled.
- The Roll Controller decides that the Tray has settled, then Inference Vision interprets one still. Only motion inside the Tray counts, plus motion of the Tray itself when the Tray can move. Settling waits until frame-to-frame motion stops, runs Object Detection, and retries Object Detection once on a later still if in-tray objects are unreadable. After an automated dispense, if fewer objects are present than were dispensed, the Roll Controller waits a configured minimum time from the last moment motion stopped. That clock is consulted only on a shortfall. A spinning die does not extend the delay. Settling may use dispensed quantities and does not wait for a person-placed count. The still used to decide that motion and shortfall are done is the still Inference Vision interprets.
- A debug setting, default off, records a frame when motion is detected and records the previous still when an automatic settle retry runs. Those debug images stay separate from the settled interpretation still.
- The Roll Manager judges each Die Result and applies the downselect method. None keeps every Valid Die Verdict, including Die Types the Dice Request did not name. Keep first seen keeps the earliest Valid Die Verdicts up to the requested quantities. Keep highest certainty keeps the Valid Die Verdicts with the highest Die Outcome probability, up to those quantities.
- A Dice Verdict is grouped by the lines of the Dice Request and contains only Valid Die Verdicts. An Invalid Die cannot fulfil a Dice Request or appear in a Dice Verdict. A Dice Result is the collection of Roll Results produced for that Dice Request. The Dice Server does not receive a second copy of the Dice Result when the request ends.
- Every Dice Request ends as a completed Dice Verdict or as aborted with an explanation. Manual dequeue is an abort and need not be an error.
- The Roll Manager sets no maximum number of Rolls. By default it rejects a Dice Request at enqueue when current sources cannot supply it. Abort Dice Requests When they Become Impossible to Fulfil defaults to true. When that setting is false, the machine pauses as it does for a jam or another error. Logged Roll Results stay unchanged.
- The Roll Controller keeps the live list of Die Types and Ranks that can currently be requested. A Roll Request that can be partly fulfilled still runs. A Roll Request that can fulfil none of the requested dice returns an error.
- Dice sources are loaded dice when the machine can dispense, Tray dice when the machine can recirculate, and dice a person can place. Recirculation is separate from clearing the Tray and from dispensing, and it limits which dice are in the system.

### Interpretation

- A Die Result is game-agnostic. Game meaning is added by Dice Servers.
- Inference Vision reports probabilities. It applies the Die Type and Foreign Object thresholds supplied for that Roll. Detected Object scores sum to at most 100%. Those thresholds stay high enough that two Die Types cannot both qualify. An object that meets neither a Die Type threshold nor the Foreign Object threshold is an Unknown Object.
- Tray Detection runs before Object Detection and returns a Tray position claim from one still. Tray Detection methods and settings are paired: the compiled detection methods are the setting options. A dice-set model stays independent of Tray type.
- On the first pass, Inference Vision reads Die Outcomes only for positively identified Die Types. Every Detected Object keeps its probabilities. Die Results exist only for those positively identified dice. Whether a failed type judgment is also signaled as an error is an implementation detail.
- The Roll Manager applies outcome, cocked, and unknown thresholds and produces Die Verdicts. A Die Verdict is a Valid Die Verdict, an Invalid Die, or an Unreadable Die. A Cocked Die is one kind of Invalid Die. Cocked has a block limit that prevents a Valid Die Verdict and a declare limit that marks a Cocked Die. Only Valid Die Verdicts enter a Dice Verdict.
- An Unreadable Die and an Invalid Die are reported as different outcomes.
- Players should not be shown an uncertain value as if it were a result. How much confidence is required can depend on the game, which trades accuracy against interrupting play for a reroll.
- The stored record keeps the evaluated values, confidences, and other metadata.
- Any interpretation or validity problem is communicated clearly in the web interface, and likely on the Dice Machine itself.
- The first Roll Result omits die orientation. A crop of a Detected Object can be requested later, including an upright crop when the die can be shown upright. Who may request a crop is still open.

### Rolls and results

- A Roll is one occasion on which dice have come to rest. The Tray is the place where they must rest to be valid. An Interpretation is a process, and a Result is its output. A Verdict is the decision after a threshold.
- Roll Interpretation covers one Roll. Tray Detection finds the Tray, Object Detection finds Detected Objects inside and outside the Tray, and Tray Interpretation then reads the dice inside it.
- A Roll Result holds the Detected Objects, a Tray Result, the Tray position claim, the interpretation still's width and height, and a timestamp. The Tray Result holds one Die Result per die read. These carry Inference Vision's probabilities.
- Each Detected Object has a location, an approximate size, whether it is inside the Tray, and a score for each known Die Type and for Foreign Object. Those scores sum to at most 100%. Location and size use normalized coordinates of the interpretation still, from 0 to 1, with origin at the top-left, x increasing right, and y increasing down.
- Detecting objects outside the Tray is optional. Foreign Objects and dice outside the Tray stay with the Roll Result, and the Roll Manager may use them when judging the request.
- By default, Inference Vision reads every positively identified in-tray die as that Die Type and skips Foreign Objects and Unknown Objects. A caller can have selected dice read again, possibly as another Die Type, which supports manual intervention. Labeling an Unknown Object as a Die Type reuses the existing imagery, then Inference Vision reads that die.
- A Die Result holds one assumed Die Type and a reference to its Detected Object. It gives probabilities for that type's Die Outcomes, for cocked, and for unknown, which together sum to 1. Outcomes of other Die Types are not read.
- These probabilities are calibrated estimates, assuming the Die Type is correct. The unknown probability lets Inference Vision say it cannot read a die, as with heavy glare, without inflating the cocked probability.
- The caller chooses how much Inference Vision returns, so live and offline use share one pipeline. Every Die Result includes at least the most likely Die Outcome, cocked, and unknown. Live use is expected to ask for all outcome probabilities.
- A die whose Die Type does not meet the Die Type threshold is not treated as a confident match for that type. Training and evaluation must still verify that a die read as the wrong type yields no confident outcome.
- The cocked probability is always present. A die is a Cocked Die only when that probability meets the declare limit. A cocked probability at or above the block limit prevents a Valid Die Verdict. Any other die that is not accepted is an Unreadable Die.
- A die resting on another die is a Cocked Die. A die beneath it that is seen but too obscured to read is an Unreadable Die.
- Inference Vision is not told which dice are expected, so comparing its output with the request is an independent check.
- Within one Tray, Die Results have a deterministic order. The rule remains open. Candidate orders are top to bottom then left to right, and smallest radius from a chosen center.

### Intervention

- Intervention is resolved at the machine or the web interface. A Dice Request waits only for an Unreadable Die or Unknown Object while unattended operation is off; a jam, clog, escape, or Foreign Object that needs a person; dice that a person must place while unattended operation is off; or a mechanical error, including Inference Vision or the Roll Controller going offline. Cocked Dice and other Invalid Dice do not themselves start a wait.
- Intervention runs as successive checks, and more checks may be added later. Interpretation checks come first: Foreign Objects, Unknown Objects, and Unreadable Dice can always be corrected by labeling, because those objects are in the image. Look again is the picture path for those checks. It is available for Foreign Objects, Unknown Objects, and Unreadable Dice, may be used any number of times, runs Interpret Tray, and compares Valid Die Verdict counts by Die Type and Die Outcome, with no position matching. Unknown Objects, Unreadable Dice, Foreign Objects, Cocked Dice, and other Invalid Dice may disappear or become readable. Look again and Try Again share a hardware button. The HMI makes clear which check is active.
- If Look again loses a previous Valid Die Verdict, the previous version stays current, labeling of the failed latest version is blocked, labeling of the previous version is allowed, Look again and cancel remain allowed, and the UI makes clear that the result got worse. Labeling a worsened image could tempt a person to restore a bumped die's old value. Which image the web UI shows is a Roll Manager UI choice, with only labelable images offered.
- A dispense shortfall is checked only after interpretation checks pass, on both the partial Roll and the recovery Roll. It happens only after an automated non-human dispenser. Labeling cannot correct a shortfall, because the missing dice are not in the image. The HMI tells the person to clear the Tray, optionally place recovered dice, and press Try Again, which runs Interpret Tray. After that recovery Roll is fully judged, comparison uses the Die Type quantities dispensed for that physical Roll. Replace is a soft error: the new Roll still contains every Valid Die Verdict from the partial Roll, and no Die Type exceeds the dispensed quantity, so the person is asked to press Try Again to accept the current dice as the full replacement. Add keeps both Rolls when the two Rolls together do not exceed any dispensed Die Type quantity; a blank Tray means the missing dice were not recovered. Error means any Die Type exceeds the dispensed quantity: cancel, or press Try Again to replace the partial Roll with the new judged Roll, after that Roll's uncertainties are cleared.
- Unattended operation is a Roll Manager setting, default off, and a Dice Request may override it. The UI states the impact: uncertain dice are not confirmed by a person; Unknown Objects and Unreadable Dice cannot become valid; only Valid Die Verdicts fulfil the request; further Rolls continue while dice are still needed and machine sources remain; a positively identified Foreign Object, a jam, clog, or escape, and offline Inference Vision or Roll Controller still stop; a Dice Request whose remaining dice can be supplied only by a person is cancelled. In unattended operation, any path that lets the queue continue dequeuing Dice Requests is taken.
- Manual interventions are kept. Earlier Roll Results stay logged. Record format remains open.

### Dice and models

- Success is measured on one specific set of color-coded, clearly printed polyhedral dice in one specific physical setup. The project publishes a high-quality model for that setup.
- The design stays open to other dice. Others can adapt the model to their own dice or lighting.
- A Die Type has an ID, a fixed set of Die Outcomes numbered from zero, a Rank, a text label for each outcome, and an optional mapping from outcomes to numbers.
- Rank equals the number of Die Outcomes, or is zero for dice whose outcomes are not ordered and equally likely. Recognized Die Types come from the model. The Roll Controller publishes the Die Types and Ranks that can currently be requested. A Dice Request may ask for a specific Die Type or for any die of a given Rank, and cannot ask for Rank zero. A request by Rank may mix types, such as a d10 and a percentile die, so a Dice Server that cares asks by ID.
- Die Results identify Die Outcomes by index only. The mapping is the default numeric meaning, and a Dice Server may override it, for example to count a d10's 0 as 10.
- Both tombstone and pyramid d4 shapes are candidates. The pyramid may replace the tombstone if it proves more reliable. A guided training program for user-supplied dice is a possible long-term goal.

### Performance goals

Accuracy, speed, and dice per roll are flexible goals that trade off against each other, against data collection effort, and against computer cost.

- The aspiration is at least 99.9% of dice confidently and correctly interpreted, and at most 0.01% confidently and incorrectly interpreted.
- Proving higher accuracy needs more samples or simulation. At some point the owner decides whether to accept the measured capability or change something fundamental.
- Dice per roll is a guideline for measuring accuracy and speed. Fewer dice may be faster and more accurate.
- Computer budget follows the other requirements. A Raspberry Pi is the reference for cost and size. The expected output is a menu of common boards with approximate wait times.

### Data and licensing

- The project runs no central service. It publishes a supported workflow built on existing open-source, self-hosted, or hosted services.
- That workflow should suit a home server with a separate GPU workstation. Some builders are expected to keep results only on local storage and train from them later.
- Licensing is flexible, including MIT and AGPL. Favor whichever choice gives the most flexibility and the best tools.

## Proposed

### Systems

```mermaid
flowchart LR
  subgraph machine[Dice Machine]
    C[Clients] <--> S[Dice Servers]
    S -->|Dice Request| M[Roll Manager]
    M -->|Dice Verdict| S
    M -->|Roll Request or Interpret Tray| R[Roll Controller]
    R -->|Roll Result or error| M
    R <--> V[Inference Vision]
    R <--> RH[Roll hardware]
    M <--> H[HMI Controller]
    S <--> H
    R -->|physical help| H
    H <--> HH[Human-facing hardware]
    M --> Rec[Recorder]
    Upd[Updater] --> V
  end
  Rec --> Store[(Storage)]
  Store --> Train[Training and evaluation]
  Train --> Upd
```

| System | Responsibility | Boundary |
| --- | --- | --- |
| Inference Vision | Turns one still into a Roll Result. | Takes one still, Die Type and Foreign Object thresholds, and options for how much to return. Runs Tray Detection, then Object Detection, then Tray Interpretation. Applies those type thresholds. Owns no hardware and knows nothing about modes or games, so it also runs offline on stored images. |
| Roll Controller | Carries out one Roll Request or Interpret Tray command at a time and reports Ready, Roll Results, errors, and requestable dice. | Owns roll hardware, including the camera and imaging lights. Uses Roll Vision for motion and settling. Does not own human-facing hardware. |
| HMI Controller | Drives human-facing hardware and applies the published priority order. | Owns screens, indicators, buttons, microphones, and speakers. |
| Roll Manager | Queues Dice Requests, judges Die Results, downselects, builds each Dice Verdict, and owns unattended operation. | Talks to the Roll Controller with Roll Requests and Interpret Tray, and to the HMI Controller for progress and intervention. |
| Dice Servers | Add game meaning. Generic, summing, and passive servers ship with the software. | Enqueue, look up, cancel, and amend Dice Requests, and turn Dice Verdicts into Client Results. |
| Clients | The web interface, remotes, and contributed add-ons. | Use Dice Servers, or an owning system directly when authorized for maintenance. |
| Hardware adapters | Drive the devices owned by the Roll Controller and the HMI Controller. | Each declares its capabilities. Speech recognition sits beside a microphone and passes on recognized phrases. |
| Recorder | Stores records locally and uploads them in the background. | Receives records and corrections and never blocks rolling. |
| Training and evaluation | Manages datasets and labels, trains models, and measures them. | Reads stored records and produces a model bundle. Reuses Inference Vision for evaluation. |
| Updater | Installs software and model bundles. | Replaces a model bundle only between Dice Requests. Other subsystems may also have settings and updates. |

Resource allocation and process management are undesigned. A System Controller is not part of the overview unless a later decision gives it a job these systems do not already cover.

### Shared data

These live in the shared contracts package.

- **Dice Request:** the dice wanted, or an empty set; optional judgment and unattended-operation parameters; and a downselect method.
- **Roll Request:** the dice still needed for one Roll, optional Die Type and Foreign Object parameters, and, after an automated dispense, the expected quantity of each Die Type.
- **Interpret Tray:** a request for a Roll Result from the current Tray without a physical Roll.
- **Roll Result:** the Detected Objects and their scores, the Tray Result for positively identified dice, the Tray position claim, the interpretation still's width and height, a timestamp, and the probabilities for each read die.
- **Dice Verdict:** Valid Die Verdicts grouped by the lines of the Dice Request.
- **Dice Request state:** enqueued, started with minimum Rolls remaining, waiting on intervention with the intervention kind, completed with a Dice Verdict, or aborted with an explanation.
- **Dice Result:** the collection of Roll Results produced for one Dice Request.
- **Roll record:** the settled interpretation still, every Roll Result, the Dice Request it served if any, and the versions of the software, model bundle, and setup used. Failed and paused requests keep their Roll Results too. Debug settle frames, when recorded, stay separate from that still.
- **Correction:** a person's amendment to a Roll record, stored separately.
- **Dice set:** the Die Types in a set, defined as data.
- **Setup profile:** the camera, lens, geometry, lighting, Dice Roller, Tray Detection method and settings, typical Tray position, and pose tolerance of one Dice Machine.
- **Model bundle:** the models, the dice set and setup they were built for, and their evaluation results.

### Build order

1. Shared data, Inference Vision, and training and evaluation, using existing images through the fake camera.
2. Roll Controller, Roll Manager, and a passive Dice Server with a real camera, a basic web interface, and local recording.
3. Upload and shared dataset management.
4. Measurement on candidate boards.
5. Dice Roller support, named Dice Requests, and further Rolls.

## Open questions

1. How is accuracy measured, how many samples are needed, and can simulation help?
2. Which Inference Vision approach is used?
3. Which language and model runtime are used on the Dice Machine and for training?
4. How do Clients and Dice Servers connect, and who is allowed to send commands on the local network?
5. Does the Roll Controller run on the single-board computer alone, or share work with a microcontroller in the Dice Roller?
6. Which services are used for storage, labeling, and sharing datasets, and is upload off by default?
7. How are software and models released, installed, and updated, including taking Inference Vision or the Roll Controller offline?
8. What must run on Windows and x86 Linux: the full Dice Machine software, or only training and development?
9. After inference and training, is the proposed build order right?
10. How does a Dice Server provide configuration, status, and its own interface once Clients and Dice Servers connect?
11. How are dice sets, setup profiles, and hardware capabilities described, and how far can a setup differ before it needs new code or a new model?
12. Who may request a crop of a Detected Object, and when is that crop taken from memory rather than from storage?
13. What deterministic order should Die Results use within one Tray?
