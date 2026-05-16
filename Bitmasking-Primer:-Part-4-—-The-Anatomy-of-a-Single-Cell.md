# Bitmasking Primer: Part 4 — The Anatomy of a Single Cell

To help our team fully grasp how a single cell (or "tile") records and holds its data, we have to look at its **dual identity** .

In our architecture, a single cell doesn't just store a number in a grid box. It has a split personality: one side is for **humans** (the visual number), and the other side is for the **CPU** (the bitwise switches).

Here is how you can explain exactly how a single cell's data is recorded, written as a simple, visual guide.

---

### 1. The Dual-Identity of a Tile

Imagine every cell on our Sudoku board is a small electronic box. Inside this box, there are two separate compartments used to record data:

* **The Display Window (`s.Grid`):** This is a standard integer drawer. If we put a`5` in it, it holds the actual number`5`. This drawer is completely inert; it doesn't do any math. We only use it at the very end to print the board out for the user.
* **The Wire Connections (`Rows`, `Cols`, `Boxes`):** A single cell does not live in a vacuum. It is physically wired to three master switchboards. When you drop a number into a cell, it pulls three invisible strings that flip the corresponding switches on its**Row** panel, its**Column** panel, and its**3x3 Box** panel.

---

### 2. A Deep Dive Into a Single Record Event

Let’s trace exactly what happens inside the computer when we want to record the number **`7`** at coordinate **Row 4, Column 2** .

#### Step A: The Human View (Writing to the Grid)

First, we put the number into the visual 2D array drawer:

**Go**

```
s.Grid[4][2] = 7
```

Now the board remembers that Row 4, Column 2 has a 7. But if the solver wants to know if a 7 is taken later, scanning this grid requires a slow loop. This is where the bitmask recording takes over.

#### Step B: Locating the Box Connection

The computer needs to know which 3x3 box this cell is wired to. Using our standard formula:

**Go**

```
boxIdx := (4 / 3) * 3 + (2 / 3)  // "(1) * 3 + (0) = Box 3"

```

The cell discovers it is connected to **Box 3** .

#### Step C: Forging the "7" Electronic Key

We create a bitmask specifically for the number 7. We take the binary number `1` and shift it left **$7 - 1 = 6$** times:

**Go**

```
mask := uint16(1 << 6) // Binary: 001000000
```

This binary string is our "key". It has a `1` sitting exactly at the 7th switch position, and zeros everywhere else.

#### Step D: Flipping the Three Switches

Now, we stamp this electronic key onto the three global registers using the **Bitwise OR (`|=`)** operator.

**Plaintext**

```
  s.Rows[4]  |= 001000000  (Flips the 7th switch UP for Row 4)
  s.Cols[2]  |= 001000000  (Flips the 7th switch UP for Col 2)
  s.Boxes[3] |= 001000000  (Flips the 7th switch UP for Box 3)
```

---

### 3. Reading the Cell Back (How the Solver Explores It)

Because we recorded the data this way, look at how beautiful it is when the solver visits this cell later. Instead of looking inside the cell's physical drawer, it just looks at the wires attached to it.

To check if our cell is empty and see what can fit inside it, the solver runs:

**Go**

```
blocked := s.Rows[4] | s.Cols[2] | s.Boxes[3]
```

Because our recording step turned the 7th bit UP on all three wires, the `blocked` mask will instantly have a `1` at the 7th position.

When we flip it to find out what is allowed:

**Go**

```
available := (^blocked) & 0x1FF
```

The 7th bit flips to `0`, automatically telling the solver: *"You cannot put a 7 here. It's already recorded on this cell's network!"*

---

### Summary 

> "Think of a cell not as an isolated box holding an integer, but as an intersection point. Recording data on a tile means we save the number in a 2D array so we can see it, but we also immediately broadcast it to its Row, Column, and Box bitmasks. The tile's data is literally alive across the entire data structure simultaneously."
