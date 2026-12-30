# Constitution

Only the project owner changes this document. Agents may propose amendments.

The top two goals come first. Every other rule serves them. Terms follow `GLOSSARY.md`.

## Top goals

1. **Table presence.** The Dice Machine should be fun to interact with at the table. Speed is part of that. Reliability and accuracy are also part of it.
2. **Reliability.** Random crashes or errors ruin the experience. Inaccurate Die Interpretations make the Dice Machine unusable, because people will just roll themselves.

## Rules

1. **Ask before inventing rules.** If a spec does not settle a behavior, interface, or data format, ask the project owner. Small implementation details are the agent's choice; list assumptions in the pull request.
2. **Spec before code.** Every feature starts from an approved spec and a ticket. A spec plans one change and is historical once that change ships. The system overview, glossary, and ADRs describe what is currently true, change together with the code, and outrank an agent's judgment.
3. **One source of truth for shared formats.** Shared formats are versioned and live in one shared contracts package.
4. **Hardware sits behind interfaces.** Camera, lights, Dice Roller, built-in inputs and outputs, and upload target are each swappable by config, and each has a fake. Apart from the camera, each is optional.
5. **Keep the fast path in one process, in memory.** Saving, uploading, and UI updates happen afterward in the background.
6. **Never overwrite observations.** The original image and Die Interpretation stay unchanged. Corrections are separate annotations.
7. **Evaluate honestly.** Use a locked test set of whole images that never enters training. Promote a new model bundle only after it beats or matches the current one.
8. **Support the target platforms.** Support Linux ARM64, Linux x86, and Windows. No OS-specific scripts. The Dice Machine software does not depend on training libraries.
9. **One check command.** One command runs lint, types, and tests. Agents, CI, and local work use it. It is required before merge.
10. **Small reviewable changes.** One ticket per pull request, merged into main before the next builds on it. No stacked pull requests.
11. **Keep bulky and secret material out of git.** No secrets, images, datasets, or trained weights in git.
12. **Report blockers early.**
13. **Background work must not take down the Dice Machine.** Failures in saving, uploading, Clients, or Request Translators must not stop rolling and interpretation.
14. **Work offline.** Rolling and interpretation need no internet connection. The project operates no central service.
15. **Keep interpretation game-agnostic.** A Die Interpretation carries no game meaning. Request Translators add game meaning.
16. **Make problems visible.** Interpretation and validity problems are shown clearly to players. An uncertain value is never presented as a confident result.
