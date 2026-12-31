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

- The Roll Controller owns roll hardware: the camera, imaging lights, Tray sensing, clearing, recirculation, and dispensing, including a fake camera that reads files in place of a real camera. It may delegate the camera and imaging lights to Vision when handing images across is too costly.
- Vision is its own system. The Roll Controller calls it for live Rolls, and the same Vision runs offline on stored images. During a live Roll, the Roll Controller has exclusive use of Vision.
- The HMI Controller owns human-facing hardware, such as screens, status indicators, buttons, microphones, and speakers. Hardware on a separate device, such as a phone, belongs to its Client.
- The Roll Manager owns the Dice Request Queue. It dequeues a Dice Request only when the previous Dice Request is finished and the Roll Controller is Ready. It creates a Roll Request only when the Roll Controller is Ready.
- The Roll Controller is Ready when its hardware and systems are OK, and the Tray is empty or the Roll Controller can clear the Tray itself.
- Several Dice Servers can be active at once. A Dice Server enqueues a Dice Request and receives the Dice Verdict only for its own request.
- A Dice Server may provide its own interface. While a Dice Request is in progress, a Dice Server may take the HMI for a game-specific partial view. Otherwise the Roll Manager shows default progress. Intervention, including a physical-help signal from the Roll Controller, outranks those views. After the Dice Verdict, the Dice Server may show the Client Result. The HMI Controller enforces a published priority order, and code uses named constants that match that published wording.
- Authorized maintenance commands go to the system that owns the job: queue pause and clearing to the Roll Manager, roll-hardware tests to the Roll Controller, and human-interface tests to the HMI Controller.
- When Vision or the Roll Controller is offline or disabled, the Roll Manager stops starting new Rolls, leaves queued Dice Requests waiting, and uses the HMI to say that rolling is unavailable.

### Requests, Rolls, and Verdicts

- A Dice Server turns a Client Request into a Dice Request and turns the returned Dice Verdict into one Client Result. For example, "skill check with advantage" becomes a request for two d20s, and the higher value is returned.
- A Dice Request expresses the quantities wanted, each by Die Type ID or by nonzero Rank, or an empty set when no dice are expected. It may carry thresholds for Die Type, outcome, cocked, and unknown. It names one downselect method: None, Keep first seen, or Keep highest certainty.
- A generic Dice Server has a downselect setting that defaults to Keep first seen. A passive Dice Server uses None.
- A Roll Request asks the Roll Controller for one Roll toward the dice still needed, and may carry Die Type thresholds. The Roll Controller uses its own Die Type defaults when the Roll Request omits them. The Roll Manager uses its own judgment defaults when the Dice Request omits those thresholds.
- The Roll Controller returns either a counting Roll Result and the minimum number of Rolls still needed, or an error. The minimum uses Tray capacity and the machine's dice sources. A person may place any number of the dice requested from them. How an impossible remainder is encoded is an implementation detail.
- A Roll counts only when the Tray contains at least one detected die, including a die that is unreadable or cocked. An empty Tray does not complete the Roll. A commanded Roll that finds no dice is a jam. A machine with no Dice Roller waits again after a timeout. Every Vision wait has a timeout.
- The Roll Manager judges each Die Result and applies the downselect method. None keeps every confirming Die Verdict, including Die Types the Dice Request did not name. Keep first seen keeps the earliest confirming dice up to the requested quantities. Keep highest certainty keeps the confirming dice with the highest Die Outcome probability, up to those quantities.
- A Dice Verdict is grouped by the lines of the Dice Request and contains only confirming Die Verdicts. A Dice Result is the collection of Roll Results produced for that Dice Request. The Dice Server does not receive a second copy of the Dice Result when the request ends.
- The Roll Manager sets no maximum number of Rolls. By default it rejects a Dice Request at enqueue when current sources cannot supply it. Abort Dice Requests When they Become Impossible to Fulfil defaults to true. When that setting is false, the machine pauses as it does for a jam or another error. Logged Roll Results stay unchanged.
- The Roll Controller keeps the live list of Die Types and Ranks that can currently be requested. A Roll Request that can be partly fulfilled still runs. A Roll Request that can fulfil none of the requested dice returns an error.
- Dice sources are loaded dice when the machine can dispense, Tray dice when the machine can recirculate, and dice a person can place. Recirculation is separate from clearing the Tray and from dispensing, and it limits which dice are in the system.

### Interpretation

- A Die Result is game-agnostic. Game meaning is added by Dice Servers.
- Vision reports probabilities. It may apply the Die Type thresholds supplied for that Roll and continue into Die Interpretation. The Roll Result still keeps the probabilities.
- The Roll Manager applies outcome, cocked, and unknown thresholds and produces Die Verdicts. A Die Verdict is a confirmed Die Outcome, a Cocked Die, or an Unreadable Die. Only confirming Die Verdicts enter a Dice Verdict.
- An Unreadable Die and a Cocked Die are reported as different outcomes.
- Players should not be shown an uncertain value as if it were a result. How much confidence is required can depend on the game, which trades accuracy against interrupting play for a reroll.
- The stored record keeps the evaluated values, confidences, and other metadata.
- Any interpretation or validity problem is communicated clearly in the web interface, and likely on the Dice Machine itself.
- The first Roll Result omits die orientation. A crop of a Detected Object can be requested later, including an upright crop when the die can be shown upright. Who may request a crop is still open.

### Rolls and results

- A Roll is one occasion on which dice have come to rest. The Tray is the place where they must rest to be valid. An Interpretation is a process, and a Result is its output. A Verdict is the decision after a threshold.
- Roll Interpretation covers one Roll. Object Detection finds Detected Objects inside and outside the Tray, and Tray Interpretation then reads the dice inside it.
- A Roll Result holds the Detected Objects, a Tray Result, and a timestamp. The Tray Result holds one Die Result per die read. These carry Vision's probabilities.
- Each Detected Object has a location, an approximate size, whether it is inside the Tray, and a probability for each known Die Type and for Foreign Object. The coordinate system is still open.
- Detecting objects outside the Tray is optional. Foreign Objects and dice outside the Tray stay with the Roll Result, and the Roll Manager may use them when judging the request.
- By default, Vision reads every die inside the Tray as its most likely Die Type and skips Foreign Objects. A caller can have selected dice read again, possibly as another Die Type, which supports manual intervention.
- A Die Result holds one assumed Die Type and a reference to its Detected Object. It gives probabilities for that type's Die Outcomes, for cocked, and for unknown, which together sum to 1. Outcomes of other Die Types are not read.
- These probabilities are calibrated estimates, assuming the Die Type is correct. The unknown probability lets Vision say it cannot read a die, as with heavy glare, without inflating the cocked probability.
- The caller chooses how much Vision returns, so live and offline use share one pipeline. Every Die Result includes at least the most likely Die Outcome, cocked, and unknown. Live use is expected to ask for all outcome probabilities.
- A die whose Die Type does not meet the Die Type threshold is not treated as a confident match for that type. Training and evaluation must still verify that a die read as the wrong type yields no confident outcome.
- The cocked probability is always present. A die is a Cocked Die only when that probability is high enough. Any other die that is not accepted is an Unreadable Die.
- A die resting on another die is a Cocked Die. A die beneath it that is seen but too obscured to read is an Unreadable Die.
- For now, Vision is not told which dice are expected, so comparing its output with the request is an independent check. The final decision waits until it is settled how the Dice Machine knows the dice are ready to interpret.
- Within one Tray, Die Results have a deterministic order. The rule is settled with the Vision approach when the order depends on imagery.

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
    M -->|Roll Request| R[Roll Controller]
    R -->|Roll Result or error| M
    R <--> V[Vision]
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
| Vision | Turns imagery of a Roll into a Roll Result. | Takes imagery, Die Type thresholds, and options for how much to return. May apply those Die Type thresholds. Knows nothing about modes or games, so it also runs offline on stored images. |
| Roll Controller | Carries out one Roll Request at a time and reports Ready, Roll Results, errors, and requestable dice. | Owns roll hardware, including the camera by default. Does not own human-facing hardware. |
| HMI Controller | Drives human-facing hardware and applies the published priority order. | Owns screens, indicators, buttons, microphones, and speakers. |
| Roll Manager | Queues Dice Requests, judges Die Results, downselects, and builds each Dice Verdict. | Talks to the Roll Controller with Roll Requests and to the HMI Controller for progress and intervention. |
| Dice Servers | Add game meaning. Generic, summing, and passive servers ship with the software. | Enqueue Dice Requests and turn Dice Verdicts into Client Results. |
| Clients | The web interface, remotes, and contributed add-ons. | Use Dice Servers, or an owning system directly when authorized for maintenance. |
| Hardware adapters | Drive the devices owned by the Roll Controller and the HMI Controller. | Each declares its capabilities. Speech recognition sits beside a microphone and passes on recognized phrases. |
| Recorder | Stores records locally and uploads them in the background. | Receives records and corrections and never blocks rolling. |
| Training and evaluation | Manages datasets and labels, trains models, and measures them. | Reads stored records and produces a model bundle. Reuses Vision for evaluation. |
| Updater | Installs software and model bundles. | Replaces a model bundle only between Dice Requests. Other subsystems may also have settings and updates. |

Resource allocation and process management are undesigned. A System Controller is not part of the overview unless a later decision gives it a job these systems do not already cover.

### Shared data

These live in the shared contracts package.

- **Dice Request:** the dice wanted, or an empty set; optional thresholds; and a downselect method.
- **Roll Request:** the dice still needed for one Roll, and optional Die Type thresholds.
- **Roll Result:** the Detected Objects, the Tray Result, a timestamp, and the probabilities for each die.
- **Dice Verdict:** confirming Die Verdicts grouped by the lines of the Dice Request.
- **Dice Result:** the collection of Roll Results produced for one Dice Request.
- **Roll record:** the imagery, every Roll Result, the Dice Request it served if any, and the versions of the software, model bundle, and setup used. Failed and paused requests keep their Roll Results too.
- **Correction:** a person's amendment to a Roll record, stored separately.
- **Dice set:** the Die Types in a set, defined as data.
- **Setup profile:** the camera, lens, geometry, lighting, and Dice Roller of one Dice Machine.
- **Model bundle:** the models, the dice set and setup they were built for, and their evaluation results.

### Build order

1. Shared data, Vision, and training and evaluation, using existing images through the fake camera.
2. Roll Controller, Roll Manager, and a passive Dice Server with a real camera, a basic web interface, and local recording.
3. Upload and shared dataset management.
4. Measurement on candidate boards.
5. Dice Roller support, named Dice Requests, and further Rolls.

## Open questions

1. How is accuracy measured, how many samples are needed, and can simulation help?
2. Which vision approach is used, can one interpretation use several images or cameras, who decides the dice are ready, and should Vision ever receive the expected dice?
3. Which language and model runtime are used on the Dice Machine and for training?
4. How do Clients and Dice Servers connect, and who is allowed to send commands on the local network?
5. Does the Roll Controller run on the single-board computer alone, or share work with a microcontroller in the Dice Roller?
6. Which services are used for storage, labeling, and sharing datasets, and is upload off by default?
7. How are software and models released, installed, and updated, including taking Vision or the Roll Controller offline?
8. What must run on Windows and x86 Linux: the full Dice Machine software, or only training and development?
9. After inference and training, is the proposed build order right?
10. What does human intervention look like, and how does a Dice Server provide its own interface?
11. How are dice sets, setup profiles, and hardware capabilities described, and how far can a setup differ before it needs new code or a new model?
12. Who may request a crop of a Detected Object, and when is that crop taken from memory rather than from storage?
13. What deterministic order should Die Results use within one Tray?
