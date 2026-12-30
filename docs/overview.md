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

- The Dice Machine supports several operating modes. In some, the player requests specific dice, and the software commands the Dice Roller and checks that those dice landed. In Passive Mode, it watches the Die Tray and interprets whatever it finds.
- Inference and training come first, using the roughly 1,600 existing die images from staged photos and real rolls through a fake camera that reads files. Passive Mode follows early.
- The minimum interface at the table is a phone-friendly website, hosted on the Dice Machine, for triggering rolls and seeing results.
- Rolling and interpretation work offline. If upload is enabled, results are cached on a best-effort basis for later upload. Updates and new models can require internet access.

### Requests and control

- A Client sends a Client Request to a Request Translator. The translator turns it into one or more generic Roll Requests and combines their Roll Results into one Client Result. For example, "skill check with advantage" becomes a request for two d20s, and the higher value is returned.
- The Controller fulfils a Roll Request over as many Tray Rolls as needed. This also covers a Dice Roller that cannot select dice and always rolls the same set.
- A Request Translator works with the Die Interpretations in a Roll Result and does not deal with individual Tray Rolls.
- A Roll Request may carry an acceptance threshold, and the Controller supplies a default. An auto-reroll setting tells the Controller whether to reroll on its own or stop for a person to intervene.
- Several Request Translators can be active at once. The Controller queues their Roll Requests and returns each Roll Result only to its requester.
- The Controller owns all hardware built into the Dice Machine and exposes its capabilities. Shared outputs such as screens accept results through the Controller, and inputs such as buttons or microphones produce events that Clients act on. Hardware on a separate device, such as a phone, belongs to its Client.
- A Request Translator can provide its own dedicated interface in the web app.
- Authorized Clients can reach the Controller directly for control and maintenance, such as pausing or clearing the queue and running a test.

### Interpretation

- A Die Interpretation is game-agnostic. Game meaning is added by Request Translators.
- An Unreadable Die and a Cocked Die are reported as different outcomes.
- Players should not be shown an uncertain value as if it were a result. How much confidence is required can depend on the game, which trades accuracy against interrupting play for a reroll.
- The stored record keeps the evaluated values, confidences, and other metadata.
- Any interpretation or validity problem is communicated clearly in the web interface, and likely on the Dice Machine itself.
- Automatic rerolling of Cocked Dice is a setting.

### Dice and models

- Success is measured on one specific set of color-coded, clearly printed polyhedral dice in one specific physical setup. The project publishes a high-quality model for that setup.
- The design stays open to other dice. Others can adapt the model to their own dice or lighting.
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
| Vision | Turns imagery of the Die Tray into Die Interpretations. | Takes imagery and an optional list of expected dice. Reports every detected die with its candidate values and confidences, and applies no acceptance threshold. Knows nothing about cameras, modes, or games, so it also runs offline on stored images. |
| Controller | Queues Roll Requests in arrival order, plans Tray Rolls, decides when to capture and interpret, applies thresholds, and handles rerolls. | The only system that commands built-in hardware. Exposes one set of commands and events. |
| Hardware adapters | Drive the camera, lights, Dice Roller, and built-in inputs and outputs, including a fake camera that reads image files. | Each declares its capabilities, such as whether a Dice Roller can select dice. Speech recognition sits beside a microphone and passes on recognized phrases. |
| Request Translators | Add game meaning. A few generic ones, such as a sum, ship with the software. | Use the same Controller commands and events as any Client. |
| Clients | The web interface, remotes, and contributed add-ons. | Use Request Translators, or the Controller directly when authorized. |
| Recorder | Stores records locally and uploads them in the background. | Receives records and corrections from the Controller and never blocks it. |
| Training and evaluation | Manages datasets and labels, trains models, and measures them. | Reads stored records and produces a model bundle. Reuses Vision for evaluation. |
| Updater | Installs software and model bundles. | Replaces a model bundle only between Roll Requests. |

### Shared data

These live in the shared contracts package.

- **Die Interpretation:** position in the Die Tray, candidate die types and values with their confidences, and whether the die is physically invalid, such as cocked.
- **Roll Request:** the dice wanted, an optional acceptance threshold, and reroll settings.
- **Roll Result:** the accepted Die Interpretations for a Roll Request, plus any unresolved problems.
- **Tray Roll record:** the imagery, every Die Interpretation, the Roll Request it served if any, and the versions of the software, model bundle, and setup used. Rerolled Tray Rolls are recorded too.
- **Correction:** a person's amendment to a Tray Roll record, stored separately.
- **Dice set:** the die types in a set and the values each can show, defined as data.
- **Setup profile:** the camera, lens, geometry, lighting, and Dice Roller of one Dice Machine.
- **Model bundle:** the models, the dice set and setup they were built for, and their evaluation results.

### Build order

1. Shared data, Vision, and training and evaluation, using existing images through the fake camera.
2. Controller in Passive Mode with a real camera, a basic web interface, and local recording.
3. Upload and shared dataset management.
4. Measurement on candidate boards.
5. Dice Roller support, Roll Requests, and rerolling.

## Open questions

1. What counts as a new Tray Roll in Passive Mode when a player adds, removes, or nudges a single die, and how do results reach Clients when there is no Roll Request?
2. Which operating modes exist beyond Passive Mode and Roll Requests? When one die in a Tray Roll fails, do the other dice in it still count?
3. Are stacked dice, or dice outside the Die Tray, Cocked Dice or a separate outcome? What happens when the landed dice don't match the request?
4. How is accuracy measured, how many samples are needed, and can simulation help?
5. Which vision approach is used, and can one interpretation use several images or cameras?
6. Which language and model runtime are used on the Dice Machine and for training?
7. How do Clients and Request Translators connect, how is shared output hardware arbitrated, and who is allowed to send commands on the local network?
8. Does the Controller run on the single-board computer alone, or share work with a microcontroller in the Dice Roller?
9. Which services are used for storage, labeling, and sharing datasets, and is upload off by default?
10. How are software and models released, installed, and updated?
11. What must run on Windows and x86 Linux: the full Dice Machine software, or only training and development?
12. After inference and training, is the proposed build order right?
13. Are reroll settings separate for Unreadable Dice and Cocked Dice? What does human intervention look like, and how does a Request Translator provide its own interface?
14. How are dice sets, setup profiles, and hardware capabilities described, and how far can a setup differ before it needs new code or a new model?
