It is now Sunday, Day 3 of our Raid on Sudoku. I would like to talk a bit on our solver's basic technology.

Below is how I see the core of our machine.
At the core of the solver is a single struct:

```go
type Sudoku struct {
	Grid              [9][9]int
	Rows, Cols, Boxes [9]uint16
	SolutionsFound    int
	FirstSolution     [9][9]int
}
```

The second line declares three variables of type uint16:

* Rows,
* Cols,
* Boxes

Each of these vars are destined to contain a left-padded One-Hot Decimal Encoded Binary Value.
The padding masks off the left seven bits of the uint16 value.
The remaining 9 bits encode either of two states:

1. Naked Single
2. A Composite of Potential Solutions
   Whereby:
   A Naked single in a cell value that can only contain a certain So doku digit
   Composites need further decoding:
   Such a composite is seen in this example:
```
--------------------
| Padding|9x76xxxxx|
|xxxxxxx |101100000|
--------------------
```
It can be seen that there are three hot-encoded digits contained in our

example above.

### Going Deeper into the Box

#### ~~Rows, Cols~~, **Boxes**

* A Box is not a single tile. Instead, a Box is a $3 \times 3$ neighborhood containing exactly 9 tiles.
* Just like a Row represents a horizontal neighborhood of 9 tiles and a Column represents a vertical neighborhood of 9 tiles,
* a Box represents a square geographical neighborhood of 9 tiles.

A common conceptual hurdle when looking at our struct is misunderstanding what a "Box" is. A Box is **not** a single tile.

Just like a Row represents a horizontal line of 9 tiles, and a Column represents a vertical line of 9 tiles, a **Box** represents a square, **3****×****3** geographical neighborhood containing exactly 9 tiles.

#### The Three Spatial Dimensions of the Struct

In our `Sudoku` struct, all three tracking arrays have a size of 9 (`[9]uint16`). This is because a Sudoku board is perfectly balanced across three different shapes of 9-tile groupings:

* **`Rows [9]uint16`** :`Rows[0]` tracks the locked numbers across the top horizontal line.
* **`Cols [9]uint16`** :`Cols[0]` tracks the locked numbers down the far-left vertical line.
* **`Boxes[9]uint16`** :`Boxes[0]` tracks the locked numbers inside the top-left**3****×****3** square.

#### The Vital Bridge: Mapping Coordinates to Boxes

When the solver looks at a specific row and column coordinate (e.g., `Grid[row][col]`), it needs to know which of the 9 Boxes that tile belongs to so it can check the correct bitmask.

We achieve this without hardcoded switch statements by using integer division in Go:

**Go**

```
boxIdx := (row / 3) * 3 + (col / 3)
```

Because integer division drops fractions (e.g., `1 / 3 = 0`, `4 / 3 = 1`), this formula flawlessly maps 81 separate tiles down into 9 distinct subgrid regions:

* Tiles at`(0,0)`,`(0,1)`,`(0,2)`,`(1,0)`, etc., all resolve to`Box 0`. They all read from and write to`Boxes[0]`.
* Tiles at`(4,0)`,`(4,1)`,`(4,2)`,`(5,0)`, etc., all resolve to`Box 3`. They all read from and write to`Boxes[3]`.

#### How a Single Tile Interacts with the Architecture

A single empty tile at `Grid[r][c]` does not have its own individual bitmask. Instead, it sits at the intersection of three different collective bitmasks.

Imagine you are evaluating the tile at **Row 4, Column 2** :

1. It queries`Rows[4]` to see what its horizontal neighbors are doing.
2. It queries`Cols[2]` to see what its vertical neighbors are doing.
3. It uses the formula above to query`Boxes[3]` to see what its local square neighbors are doing.

Because a single cell is bound by all three groups simultaneously, it can only hold a digit if that digit’s one-hot encoded bit is completely free (`0`) in **all three** of those global masks.

#### Re-Evaluating the Composite Example

Let's look at the bit diagram from earlier through this lens:

```
Indices:       [ 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 ]
Composite:       1   0   1   1   0   0   0   0   0
```

If this composite mask lives inside `Rows[4]`, it means the numbers 7, 8, and 9 are accounted for somewhere along the entire 4th horizontal line of the board.

If this exact same mask lives inside `Boxes[3]`, it means the numbers 7, 8, and 9 are accounted for somewhere inside that specific **3**×**3** subgrid region. It doesn't tell the solver *which* of the 9 tiles inside that box holds those numbers—it just broadcasts a strict rule: *"This entire zone already contains a 7, an 8, and a 9. Do not attempt to place them here again."*


### The Final Step: Modifying the State (Locking & Unlocking)

Because our entire board state is stored in these three `uint16` arrays, placing a guess or backtracking from a mistake requires us to modify the bits. We do this using two lightning-fast bitwise operators.

#### 1. Locking a Guess (Bitwise OR)

When the solver decides to place a digit (e.g., `7`) at a specific empty cell, it generates the mask (`1 << (7 - 1) = 001000000`).

To lock this guess into the global state, we use the **Bitwise OR (`|=`)** operator. This operator acts like a mechanical switch, flipping the 7th bit to `1` without disturbing any of the other bits.

**Go**

```
// Stamping the digit onto the board and global wires
s.Grid[row][col] = digit
s.Rows[row] |= mask
s.Cols[col] |= mask
s.Boxes[boxIdx] |= mask
```

Once this executes, any future cell in that row, column, or box that queries the state will instantly see that the `7` is taken.

#### 2. Backtracking (Bitwise AND NOT)

If the solver hits a dead end, it must undo its last guess. It needs to erase the `7` from the `Grid` and flip that exact 7th bit back to `0` in the global masks, again without touching the other bits.

We do this using Go's **Bitwise AND NOT (`&^=`)** operator (also known as bit clear).

**Go**

```
// Erasing the digit and resetting the global wires
s.Grid[row][col] = 0
s.Rows[row] &^= mask
s.Cols[col] &^= mask
s.Boxes[boxIdx] &^= mask
```

This ensures that as the solver recursively dives up and down the call stack, the `Sudoku` struct always perfectly reflects the current active branch of exploration, using zero allocations and executing in a fraction of a millisecond.