# Dice Machine

The language for machines that visually interpret rolled dice at a game table, and for the software that improves them.

## Language

### Machine

**Dice Machine**:
The complete machine at a game table that visually interprets rolled dice and may also roll them. A dice tower is one physical form it can take.

**Dice Roller**:
The mechanism in a **Dice Machine** that physically rolls the dice.

**Tray**:
The area of a **Dice Machine** where dice must come to rest to be valid.
_Avoid_: Die Tray

**Roll Controller**:
The part of a **Dice Machine** that owns roll hardware and carries out one **Roll Request** or **Interpret Tray** command at a time.
_Avoid_: Controller

**HMI Controller**:
The part of a **Dice Machine** that owns hardware used to interact with people, such as screens, indicators, buttons, microphones, and speakers.
_Avoid_: Controller

**Roll Manager**:
The part of a **Dice Machine** that turns a **Dice Request** into a **Dice Verdict** through successive **Roll Requests** and, when needed, **Interpret Tray**.

**Inference Vision**:
The part of a **Dice Machine** that interprets one still: **Tray Detection**, then **Object Detection**, then **Tray Interpretation**.
_Avoid_: Vision

**Roll Vision**:
The **Roll Controller** frame analysis that watches motion and settling, and may later recognize camera gestures.

**Passive Mode**:
Emergent behavior in which a **Dice Machine** interprets whatever dice come to rest, with no expectation of which dice should be there. A passive **Dice Server** produces it by repeatedly submitting an empty **Dice Request**.

### Dice

**Die Type**:
A kind of die that a **Dice Machine** recognizes, with its own set of **Die Outcomes**. A pyramid d4 and a tombstone d4 can be different Die Types.

**Die Outcome**:
One of the possible outcomes of a valid roll of a **Die Type**.
_Avoid_: Die Face, Die Value

**Rank**:
The number of **Die Outcomes** of a **Die Type** when those outcomes are ordered and equally likely, or zero when they are not.

### Interpretation

An Interpretation is a process. A Result is its output. A Verdict is a decision made by applying a threshold to a Result.

**Roll**:
One occasion on which dice have come to rest and are observed.
_Avoid_: Tray Roll, Cycle

**Roll Interpretation**:
The process of interpreting one **Roll**, made up of **Tray Detection**, then **Object Detection**, then **Tray Interpretation**.

**Tray Detection**:
The process of determining the position of the **Tray** in one still.

**Object Detection**:
The process of finding objects inside and outside the **Tray** and judging what each one is.

**Detected Object**:
One object found by **Object Detection**: a die of a known **Die Type**, a **Foreign Object**, or an **Unknown Object**.

**Foreign Object**:
A **Detected Object** that is not a die of any known **Die Type**.

**Unknown Object**:
A **Detected Object** that meets neither a **Die Type** threshold nor the **Foreign Object** threshold.

**Tray Interpretation**:
The process of performing **Die Interpretation** on the dice found inside the **Tray**.

**Die Interpretation**:
The process of determining the **Die Outcome** of one die, assuming it is of one **Die Type**.

**Roll Result**:
The output of one **Roll Interpretation**: its **Detected Objects**, its **Tray Result**, and a timestamp.

**Tray Result**:
The **Die Results** for the dice found inside the **Tray** in one **Roll**.

**Die Result**:
The game-agnostic output of one **Die Interpretation**, before any judgment of whether it is confident enough.

**Die Verdict**:
The threshold decision for one die: a **Valid Die Verdict**, an **Invalid Die**, or an **Unreadable Die**.

**Valid Die Verdict**:
A **Die Verdict** that is a confirmed **Die Outcome**. It is the only kind of **Die Verdict** that may appear in a **Dice Verdict**.

**Roll Verdict**:
A **Roll Result** after thresholds have turned its **Die Results** into **Die Verdicts**.

**Unreadable Die**:
A die that likely has a valid **Die Outcome**, which the **Dice Machine** cannot determine with enough confidence.

**Invalid Die**:
A die that cannot fulfil a **Dice Request** or appear in a **Dice Verdict**.

**Cocked Die**:
One kind of **Invalid Die**: a die known to have come to rest in a position with no valid **Die Outcome**, including resting on another die.

### Requests and results

**Client**:
Anything through which people use a **Dice Machine**, such as a web interface, a display, a remote, or a contributed add-on.

**Client Request**:
What a **Client** asks of a **Dice Server**, in the terms of a game or other use, such as "skill check with advantage."
_Avoid_: Game Request

**Client Result**:
The single answer a **Dice Server** returns for a **Client Request**.

**Dice Server**:
The go-between that turns each **Client Request** into a **Dice Request** and the resulting **Dice Verdict** into one **Client Result**.
_Avoid_: Request Translator, Game rules layer

**Dice Request**:
A request to the **Roll Manager** for a set of dice, named by **Die Type** or **Rank**, or for no particular dice.
_Avoid_: Roll Request

**Roll Request**:
A request to the **Roll Controller** to perform one **Roll** toward the dice still needed.

**Interpret Tray**:
A request to the **Roll Controller** to produce a **Roll Result** from the current **Tray** without a physical **Roll**.

**Dice Result**:
The collection of **Roll Results** produced to fulfil one **Dice Request**.

**Dice Verdict**:
The **Valid Die Verdicts** a **Roll Manager** accepts for one **Dice Request**, grouped by the lines of that request.
