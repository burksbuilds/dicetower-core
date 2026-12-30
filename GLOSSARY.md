# Dice Machine

The language for machines that visually interpret rolled dice at a game table, and for the software that improves them.

## Language

**Dice Machine**:
The complete machine at a game table that visually interprets rolled dice and may also roll them. A dice tower is one physical form it can take.

**Dice Roller**:
The mechanism in a **Dice Machine** that physically rolls the dice.

**Die Tray**:
The area of a **Dice Machine** where dice come to rest and are observed.

**Passive Mode**:
A way of operating a **Dice Machine** that watches the **Die Tray** for changes and interprets whatever dice it finds, with no expectation of which dice should be there.

**Die Interpretation**:
The game-agnostic result of visually interpreting one die.

**Unreadable Die**:
A die that likely has a valid value, which the **Dice Machine** cannot determine with enough confidence.

**Cocked Die**:
A die known to have come to rest in a position with no valid value.

**Client**:
Anything through which people use a **Dice Machine**, such as a web interface, a display, a remote, or a contributed add-on.

**Tray Roll**:
The set of dice that has come to rest in a **Die Tray** together.
_Avoid_: Cycle

**Roll Result**:
The combined outcome of one or more **Tray Rolls**.
