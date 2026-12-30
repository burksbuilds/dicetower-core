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
- The simplest Dice Machine is a camera pointed at dice in Passive Mode. Others add a Dice Roller, screens, Nixie tubes, remotes, or triggers.

### Operation

- The Dice Machine supports several operating modes. In some, the player requests specific dice, and the software commands the Dice Roller and checks that those dice landed. In Passive Mode, it watches the Tray and interprets whatever it finds.
- Inference and training come first, using the roughly 1,600 existing die images from staged photos and real rolls through a fake camera that reads files. Passive Mode follows early.
- The minimum interface at the table is a phone-friendly website, hosted on the Dice Machine, for triggering rolls and seeing results.
- Rolling and interpretation work offline. If upload is enabled, results are cached on a best-effort basis for later upload. Updates and new models can require internet access.

### Requests and control

- A Client sends a Client Request to a Request Translator. The translator turns it into one or more generic Dice Requests and combines their Dice Results into one Client Result. For example, "skill check with advantage" becomes a request for two d20s, and the higher value is returned.
- The Controller fulfils a Dice Request over as many Rolls as needed. This also covers a Dice Roller that cannot select dice and always rolls the same set.
- A Request Translator works with the Die Results in a Dice Result and does not deal with individual Rolls.
- A Dice Request may carry an acceptance threshold, and the Controller supplies a default. An auto-reroll setting tells the Controller whether to reroll on its own or stop for a person to intervene.
- Several Request Translators can be active at once. The Controller queues their Dice Requests and returns each Dice Result only to its requester.
- The Controller owns all hardware built into the Dice Machine and exposes its capabilities. Shared outputs such as screens accept results through the Controller, and inputs such as buttons or microphones produce events that Clients act on. Hardware on a separate device, such as a phone, belongs to its Client.
- A Request Translator can provide its own dedicated interface in the web app.
- Authorized Clients can reach the Controller directly for control and maintenance, such as pausing or clearing the queue and running a test.

### Interpretation

- A Die Result is game-agnostic. Game meaning is added by Request Translators.
- An Unreadable Die and a Cocked Die are reported as different outcomes.
- Players should not be shown an uncertain value as if it were a result. How much confidence is required can depend on the game, which trades accuracy against interrupting play for a reroll.
- The stored record keeps the evaluated values, confidences, and other metadata.
- Any interpretation or validity problem is communicated clearly in the web interface, and likely on the Dice Machine itself.
- Automatic rerolling of Cocked Dice is a setting.

### Rolls and results

- A Roll is one occasion on which dice have come to rest. The Tray is the place where they must rest to be valid. An Interpretation is a process, and a Result is its output.
- Roll Interpretation covers one Roll. Object Detection finds Detected Objects inside and outside the Tray, and Tray Interpretation then reads the dice inside it.
- A Roll Result holds the Detected Objects and a Tray Result, which holds one Die Result per die read. These carry Vision's probabilities before any acceptance threshold. The Controller applies thresholds and decides whether each die is accepted, an Unreadable Die, or a Cocked Die.
- Each Detected Object has a location, an approximate size, whether it is inside the Tray, and a probability for each known Die Type and for Foreign Object. The coordinate system is still open.
- Detecting objects outside the Tray is optional. They stay with the Roll for the Controller and the stored record, and Request Translators do not see them.
- By default, Vision reads every die inside the Tray as its most likely Die Type and skips Foreign Objects. A caller can have selected dice read again, possibly as another Die Type, which supports manual intervention.
- A Die Result holds one assumed Die Type and a reference to its Detected Object. It gives probabilities for that type's Die Outcomes, for cocked, and for unknown, which together sum to 1. Outcomes of other Die Types are not read.
- These probabilities are calibrated estimates, assuming the Die Type is correct. The unknown probability lets Vision say it cannot read a die, as with heavy glare, without inflating the cocked probability.
- Any Die Outcome in a Die Result may carry an orientation, so a person reviewing the die can see it upright.
- The caller chooses how much Vision returns, so live and offline use share one pipeline. Every Die Result includes at least the most likely Die Outcome, cocked, and unknown. Live use is expected to ask for all outcome probabilities and the orientation of the most likely one.
- The Controller checks the Die Type probability and the Die Outcome probability separately, each against its own threshold. This assumes that a die read as the wrong type yields no confident outcome, which training and evaluation must verify.
- The cocked probability is always present so that even a small chance of a Cocked Die can block acceptance. A die is a Cocked Die only when that probability is high enough. Any other die that is not accepted is an Unreadable Die.
- A die resting on another die is a Cocked Die. A die beneath it that is seen but too obscured to read is an Unreadable Die.
- For now, Vision is not told which dice are expected, so comparing its output with the request is an independent check. The final decision waits until it is settled how the Dice Machine knows the dice are ready to interpret.

### Dice and models

- Success is measured on one specific set of color-coded, clearly printed polyhedral dice in one specific physical setup. The project publishes a high-quality model for that setup.
- The design stays open to other dice. Others can adapt the model to their own dice or lighting.
- A Die Type has an ID, a fixed set of Die Outcomes numbered from zero, a Rank, a text label for each outcome, and an optional mapping from outcomes to numbers.
- Rank equals the number of Die Outcomes, or is zero for dice whose outcomes are not ordered and equally likely. The Controller publishes the available Die Types. A Dice Request may ask for a specific Die Type or for any die of a given Rank, and cannot ask for Rank zero. A request by Rank may mix types, such as a d10 and a percentile die, so a Request Translator that cares asks by ID.
- Die Results identify Die Outcomes by index only. The mapping is the default numeric meaning, and a Request Translator may override it, for example to count a d10's 0 as 10.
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
    C[Clients] <--> T[Request Translators]
    C <-.->|control and maintenance| Control[Controller]
    T <--> Control
    Control <--> HW[Hardware adapters]
    HW --> Vision[Vision]
    Vision --> Control
    Control --> Rec[Recorder]
    Upd[Updater] --> Vision
  end
  Rec --> Store[(Storage)]
  Store --> Train[Training and evaluation]
  Train --> Upd
```

| System | Responsibility | Boundary |
| --- | --- | --- |
| Vision | Turns imagery of a Roll into a Roll Result. | Takes imagery and options for how much to return. Applies no acceptance threshold. Knows nothing about cameras, modes, or games, so it also runs offline on stored images. |
| Controller | Queues Dice Requests in arrival order, plans Rolls, decides when to capture and interpret, applies thresholds, and handles rerolls. | The only system that commands built-in hardware. Exposes one set of commands and events. |
| Hardware adapters | Drive the camera, lights, Dice Roller, and built-in inputs and outputs, including a fake camera that reads image files. | Each declares its capabilities, such as whether a Dice Roller can select dice. Speech recognition sits beside a microphone and passes on recognized phrases. |
| Request Translators | Add game meaning. A few generic ones, such as a sum, ship with the software. | Use the same Controller commands and events as any Client. |
| Clients | The web interface, remotes, and contributed add-ons. | Use Request Translators, or the Controller directly when authorized. |
| Recorder | Stores records locally and uploads them in the background. | Receives records and corrections from the Controller and never blocks it. |
| Training and evaluation | Manages datasets and labels, trains models, and measures them. | Reads stored records and produces a model bundle. Reuses Vision for evaluation. |
| Updater | Installs software and model bundles. | Replaces a model bundle only between Dice Requests. |

### Shared data

These live in the shared contracts package.

- **Dice Request:** the dice wanted, an optional acceptance threshold, and reroll settings.
- **Dice Result:** the accepted Die Results for a Dice Request, plus any unresolved problems.
- **Roll record:** the imagery, every Roll Result, the Dice Request it served if any, and the versions of the software, model bundle, and setup used. Rerolled Rolls are recorded too.
- **Correction:** a person's amendment to a Roll record, stored separately.
- **Dice set:** the Die Types in a set, defined as data.
- **Setup profile:** the camera, lens, geometry, lighting, and Dice Roller of one Dice Machine.
- **Model bundle:** the models, the dice set and setup they were built for, and their evaluation results.

### Build order

1. Shared data, Vision, and training and evaluation, using existing images through the fake camera.
2. Controller in Passive Mode with a real camera, a basic web interface, and local recording.
3. Upload and shared dataset management.
4. Measurement on candidate boards.
5. Dice Roller support, Dice Requests, and rerolling.

## Open questions

1. What counts as a new Roll in Passive Mode when a player adds, removes, or nudges a single die, and how do results reach Clients? The intended direction is that significantly moved dice act as a Dice Request.
2. Which operating modes exist beyond Passive Mode and Dice Requests? When one die in a Roll fails, do the other dice in it still count?
3. What happens when the landed dice don't match the request, and how are dice outside the Tray used?
4. How is accuracy measured, how many samples are needed, and can simulation help?
5. Which vision approach is used, can one interpretation use several images or cameras, who decides the dice are ready, and should Vision ever receive the expected dice?
6. Which language and model runtime are used on the Dice Machine and for training?
7. How do Clients and Request Translators connect, how is shared output hardware arbitrated, and who is allowed to send commands on the local network?
8. Does the Controller run on the single-board computer alone, or share work with a microcontroller in the Dice Roller?
9. Which services are used for storage, labeling, and sharing datasets, and is upload off by default?
10. How are software and models released, installed, and updated?
11. What must run on Windows and x86 Linux: the full Dice Machine software, or only training and development?
12. After inference and training, is the proposed build order right?
13. Are reroll settings separate for Unreadable Dice and Cocked Dice? What does human intervention look like, and how does a Request Translator provide its own interface?
14. How are dice sets, setup profiles, and hardware capabilities described, and how far can a setup differ before it needs new code or a new model?
