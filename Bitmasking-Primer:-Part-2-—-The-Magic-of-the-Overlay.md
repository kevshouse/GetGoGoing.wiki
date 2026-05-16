# Bitmasking Primer: Part 2 — The Magic of the Overlay

Be sure to read `BanburismusAndTheOverlays.md` along-side this text!

**Welcome to Part 2**!

Now that we know how to check if a single register has choices left using the `x & (x - 1)` trick, let’s look at the real superpower of bitmasking: **The Overlay**.

1. When you play Sudoku, you look at a cell and check three things at once:
2. What numbers are in this Row?What numbers are in this Column?
3. What numbers are in this 3x3 Box?

If you code this the old-fashioned way, you have to write three different loops to scan the row, column, and box. That forces the computer's CPU to do a lot of repetitive scanning.

Instead, imagine we have three clear plastic sheets (transparencies): one for the row, one for the column, and one for the box. If a number is already taken, we put a red sticker on that number's bit. To find out what numbers are blocked, we just stack all three plastic sheets on top of each other!

In Go, stacking those sheets is done instantly using the **Bitwise OR (|) operator**.

---

### How the CPU Sees the Bitwise OR (|)

The Bitwise OR operator (|) is like a master stencil maker. It looks at two rows of switches and says: *"If a switch is UP (1) in the first row, OR UP (1) in the second row, the final master switch goes UP (1)."*

Let’s look at a 9-bit register for a single cell, where each bit represents a number from 1 to 9:

`[ Bit 9 | Bit 8 | Bit 7 | Bit 6 | Bit 5 | Bit 4 | Bit 3 | Bit 2 | Bit 1 ]`

Imagine our current cell is at Row 0, Column 4, inside Box 1.

* Row 0 Mask: 2 and 5 are already taken $\rightarrow$ 000010010
* Col 4 Mask: 5 and 7 are already taken $\rightarrow$ 001010000
* Box 1 Mask: 1 and 2 are already taken $\rightarrow$ 000000011

Let's stack them up using '|' OR

```
:Plaintext
..000010010  (Row Mask: 2 and 5 are blocked)
| 001010000  (Col Mask: 5 and 7 are blocked)
| 000000011  (Box Mask: 1 and 2 are blocked)001010011  (Master BLOCKED Mask!)
..001010011  (Master BLOCKED Mask!)
```

Look at that! With one quick mash of the switches, the CPU creates a master mask 001010011.

This tells us that numbers 1, 2, 5, and 7 are completely off-limits for this cell. No looping required!

---

### Turning "Blocked" into "Available

**"Knowing what is blocked is cool,** but our Solver needs to know what is **allowed**. We want to find the zeros in our master mask and turn them into ones.

To flip all the bits (turn 0s to 1s and 1s to 0s), we use the **Bitwise NOT** operator.

In Go, the unary NOT operator is written as a caret `(^)`.

If we take our master blocked mask and flip it:

* `^001010011 -> 110101100`

Now, every `1` represents a number that is perfectly safe to use (Numbers 3, 4, 6, 8, and 9)!

*(Tech note: Because Go's `uint16` has 16 bits and we only care about the first 9, we use a bitwise AND with `0x1FF`—which is binary `0000000111111111`—to ignore the unused higher bits).*

---

### Putting it into Go Code

Here is how you can write a clean helper method in `board.go` that gives the Solver a neat little package of all available choices for any cell:

```Go
// GetAvailable returns a bitmask where a 1 means the number is allowed.
func (s *Sudoku) GetAvailable(r, c int) uint16 {
		boxIdx := (r / 3) * 3 + (c / 3)
		// 1. Stack the sheets using Bitwise OR (|)
		blocked := s.Rows[r] | s.Cols[c] | s.Boxes[boxIdx]

		// 2. Flip the bits using NOT (^) and clean up the extra bits using AND (&)
		// 0x1FF is exactly nine 1s in binary (0000000111111111)
		available := (^blocked) & 0x1FF

		return available
		// 1. Stack the sheets using Bitwise OR (|)
		blocked := s.Rows[r] | s.Cols[c] | s.Boxes[boxIdx]

		// 2. Flip the bits using NOT (^) and clean up the extra bits using AND (&)
		// 0x1FF is exactly nine 1s in binary (0000000111111111)
		available := (^blocked) & 0x1FF

		return available
}
```

### Why this is a Game Changer for the Sudoku Problem

By combining Part 1 and Part 2, the solver's workflow for any empty cell becomes incredibly elegant:

1. Call mask := s.GetAvailable(row, col).
2. If mask == 0, turn back! You've hit a dead end.
3. If mask & (mask - 1) == 0, you don't even need to guess or backtrack. There is only one bit set, meaning there is exactly one legal move. Place it immediately!
4. Otherwise, use a quick bit-loop to try the few remaining options

This is how our code avoids scanning thousands of combinations and finishes the puzzle in microseconds!

***
**Part 3** Shows us how to extract the exact Sudoku digit (1–9) out of a single set bit without using a loop