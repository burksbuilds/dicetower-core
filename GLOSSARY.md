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

**Controller**:
The part of a **Dice Machine** that owns its built-in hardware and carries out **Dice Requests**.

**Passive Mode**:
A way of operating a **Dice Machine** that watches the **Tray** for changes and interprets whatever dice it finds, with no expectation of which dice should be there.

### Dice

**Die Type**:
A kind of die that a **Dice Machine** recognizes, with its own set of **Die Outcomes**. A pyramid d4 and a tombstone d4 can be different Die Types.

**Die Outcome**:
One of the possible outcomes of a valid roll of a **Die Type**.
_Avoid_: Die Face, Die Value

**Rank**:
The number of **Die Outcomes** of a **Die Type** when those outcomes are ordered and equally likely, or zero when they are not.

### Interpretation

An Interpretation is a process. A Result is its output.

**Roll**:
One occasion on which dice have come to rest and are observed.
_Avoid_: Tray Roll, Cycle

**Roll Interpretation**:
The process of interpreting one **Roll**, made up of **Object Detection** followed by **Tray Interpretation**.

**Object Detection**:
The process of finding objects inside and outside the **Tray** and judging what each one is.

**Detected Object**:
One object found by **Object Detection**, either a die or a **Foreign Object**.

**Foreign Object**:
A **Detected Object** that is not a die of any known **Die Type**.

**Tray Interpretation**:
The process of performing **Die Interpretation** on the dice found inside the **Tray**.

**Die Interpretation**:
The process of determining the **Die Outcome** of one die, assuming it is of one **Die Type**.

**Roll Result**:
The output of one **Roll Interpretation**: its **Detected Objects** and its **Tray Result**.

**Tray Result**:
The **Die Results** for the dice found inside the **Tray** in one **Roll**.

**Die Result**:
The game-agnostic output of one **Die Interpretation**, before any judgment of whether it is confident enough.

**Unreadable Die**:
A die that likely has a valid **Die Outcome**, which the **Dice Machine** cannot determine with enough confidence.

**Cocked Die**:
A die known to have come to rest in a position with no valid **Die Outcome**, including resting on another die.

### Requests and results

**Client**:
Anything through which people use a **Dice Machine**, such as a web interface, a display, a remote, or a contributed add-on.

**Client Request**:
What a **Client** asks of a **Request Translator**, in the terms of a game or other use, such as "skill check with advantage."
_Avoid_: Game Request

**Client Result**:
The single answer a **Request Translator** returns for a **Client Request**.

**Request Translator**:
The go-between that turns each **Client Request** into **Dice Requests** and their **Dice Results** into one **Client Result**.
_Avoid_: Game rules layer

**Dice Request**:
A generic request to the **Controller** for dice to be rolled.
_Avoid_: Roll Request

**Dice Result**:
The **Die Results** gathered from one or more **Rolls** to answer a **Dice Request**.
