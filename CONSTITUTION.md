# Constitution

Draft for review. Only the project owner changes this document. Agents may propose amendments.

The top two goals come first. Every other rule serves them.

## Top goals

Decided by the project owner.

1. **Table presence.** The machine should be fun to interact with at the table. Speed is part of that. Reliability and accuracy are also part of it.
2. **Reliability.** Random crashes or errors ruin the experience. Inaccurate readings make the device unusable, because people will just roll themselves.

## Proposed rules

These rules are proposals. The project owner has seen most of them and has not formally approved them. Items marked **Proposed addition** were not in that earlier list.

1. **Ask before inventing rules.** If a spec does not settle a behavior, interface, or data format, ask the project owner. Small implementation details are the agent's choice; list assumptions in the pull request.
2. **Spec before code.** Every feature starts from an approved spec and a ticket. Spec and code change together. Specs and ADRs are required and outrank an agent's judgment.
3. **One source of truth for shared formats.** Shared formats are versioned and live in one shared contracts package.
4. **Hardware sits behind interfaces.** Camera, lights, roller, and upload target are each swappable by config, and each has a fake.
5. **Keep the fast path in one process, in memory.** Saving, uploading, and UI updates happen afterward in the background.
6. **Vision only reports.** Vision reports dice, including invalid or unknown dice. Re-roll decisions belong to the controller.
7. **Never overwrite observations.** The original image and prediction stay unchanged. Corrections are separate annotations.
8. **Evaluate honestly.** Use a locked test set of whole images that never enters training. Promote a new model bundle only after it beats or matches the current one.
9. **Support the target platforms.** Support Linux ARM64, Linux x86, and Windows. No OS-specific scripts. The device package does not depend on training libraries.
10. **One check command.** One command runs lint, types, and tests. Agents, CI, and local work use it. It is required before merge.
11. **Small reviewable changes.** One ticket per pull request, merged into main before the next builds on it. No stacked pull requests.
12. **Keep bulky and secret material out of git.** No secrets, images, datasets, or trained weights in git.
13. **Report blockers early.**
14. **Only the project owner changes the constitution.** Agents may propose amendments.
15. **Proposed addition: unknown over a guess.** An uncertain reading is reported as unknown rather than guessed.
16. **Proposed addition: background work must not take down rolling.** Failures in saving, uploading, or the UI must not stop rolling.

Linter-enforceable details and changeable choices such as a detector family stay out of this constitution.
