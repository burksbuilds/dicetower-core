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

- The Dice Machine supports several operating modes. In some, the player requests specific dice, and the software commands the Dice Roller and checks that exactly those dice landed. In Passive Mode, it watches the Die Tray and interprets whatever it finds.
- Inference and training come first, using the roughly 1,600 existing die images from staged photos and real rolls through a fake camera that reads files. Passive Mode follows early.
- The minimum interface at the table is a phone-friendly website, hosted on the Dice Machine, for triggering rolls and seeing results.
- Rolling and interpretation work offline. If upload is enabled, results are cached on a best-effort basis for later upload. Updates and new models can require internet access.

### Interpretation

- A Die Interpretation is game-agnostic. Game rules belong in a separate layer.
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

"Play" and "Client" are working names.

```mermaid
flowchart LR
  subgraph machine[Dice Machine]
    IO[Clients] <--> Rules[Plays]
    IO <--> Control[Controller]
    Rules <--> Control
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
| Controller | Queues and carries out Roll Requests, splits a large request across several Rolls, decides when to capture and interpret, compares results with requests, and carries out rerolls. | The only system that commands hardware. Understands only generic requests such as "roll two d20s". Exposes one set of commands and events. |
| Hardware adapters | Drive the camera, lights, and Dice Roller, including a fake camera that reads image files. | Each declares its capabilities, such as whether a Dice Roller can select dice. The Controller accepts only the requests the hardware supports. |
| Clients | The web interface, physical displays, remotes, and contributed add-ons through which people use the Dice Machine. | All use the same commands and events, either directly or through Plays. |
| Plays | Customizable game actions built on the Controller. A Play turns an intent into a generic Roll Request and gives the results their game meaning. For example, "skill check with advantage" requests two d20s and keeps the higher, and "percentile" requests a d10 and a d100 and combines them. A Play may also set confidence thresholds. | Uses the same Controller commands and events as any Client. A few generic Plays, such as a sum, ship with the software. |
| Recorder | Stores records locally and uploads them in the background. | Receives records and corrections from the Controller and never blocks it. |
| Training and evaluation | Manages datasets and labels, trains models, and measures them. | Reads stored records and produces a model bundle. Reuses Vision for evaluation. |
| Updater | Installs software and model bundles. | Replaces a model bundle only between rolls. |

### Shared data

These live in the shared contracts package.

- **Die Interpretation:** position in the Die Tray, candidate die types and values with their confidences, and whether the die is physically invalid, such as cocked.
- **Roll Request:** a generic request for dice to be rolled. It may wait in a queue and may take several Rolls to fulfil.
- **Roll result:** all Die Interpretations for one Roll, plus roll-level problems such as a mismatch with the requested dice. Each result is tied to its Roll Request, if it has one. Failed Rolls that were rerolled stay tied to the request and are left out of the final outcome.
- **Roll record:** the imagery, the Roll result, and the versions of the software, model bundle, and setup used.
- **Correction:** a person's amendment to a roll record, stored separately.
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

1. What counts as one roll, especially in Passive Mode when a player adds, removes, or nudges a single die?
2. Which operating modes exist beyond Passive Mode and Roll Requests? Is Passive Mode itself a Play, and how are Roll Requests queued and split?
3. Are stacked dice, or dice outside the Die Tray, Cocked Dice or a separate outcome? What happens when the landed dice don't match the request?
4. How is accuracy measured, how many samples are needed, and can simulation help?
5. Which vision approach is used, and can one interpretation use several images or cameras?
6. Which language and model runtime are used on the Dice Machine and for training?
7. How do add-ons connect, and who is allowed to send commands on the local network?
8. Does the Controller run on the single-board computer alone, or share work with a microcontroller in the Dice Roller?
9. Which services are used for storage, labeling, and sharing datasets, and is upload off by default?
10. How are software and models released, installed, and updated?
11. What must run on Windows and x86 Linux: the full Dice Machine software, or only training and development?
12. After inference and training, is the proposed build order right?
13. How much does a Play control? Can a Roll Request carry confidence thresholds and reroll policy, or does the Play ask for each reroll itself? What are the names for Plays and Clients?
14. How are dice sets, setup profiles, and hardware capabilities described, and how far can a setup differ before it needs new code or a new model?
