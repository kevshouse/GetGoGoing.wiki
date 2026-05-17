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
____________________
| Padding|9x76xxxxx| 	  
|xxxxxxx |101100000|
--------------------
```
It can be seen that there are three hot-encoded digits contained in our
example above.

### Going Deeper into the Box

Of 	Rows, Cols, **Boxes**

1. A Box is not a single tile. Instead, a Box is a $3 \times 3$ neighborhood containing exactly 9 tiles. Just like a Row represents a horizontal neighborhood of 9 tiles and a Column represents a vertical neighborhood of 9 tiles, a Box represents a square geographical neighborhood of 9 tiles.

Here is the exact contrast between how Rows, Cols, and Boxes map to the physical board.

The Three Spatial Dimensions of the StructIn our Sudoku struct,

- all three tracking arrays have a size of 9 ([9]uint16). This is because a Sudoku board is perfectly balanced across three different shapes of 9-tile groupings:**Rows** [9]uint16: Element Rows[0] tracks all 9 tiles on the top horizontal line.**Cols** [9]uint16: Element Cols[0] tracks all 9 tiles on the far-left vertical line.**Boxes**[9]uint16: Element Boxes[0] tracks all 9 tiles inside the top-left $3 \times 3$ square.

### How a Single Tile Interacts with the Architecture


***A single tile at Grid[r][c] does not have its own individual bitmask!***

**Instead**, it sits at the intersection of three different collective bitmasks:
Imagine you are looking at the tile at Row 4, Column 2.

- We check Rows[4] to see what its horizontal neighbors are doing.
- We check Cols[2] to see what its vertical neighbors are doing.
- We check Boxes[3] to see what its local square neighbors are doing.

***Because a single cell is bound by all three groups simultaneously,***

- it can only hold a digit if that digit’s bit is free (0) in all three global masks.

### Re-Evaluating our Composite Example


**Let's look** at the bit diagram through this corrected lens:

```
PlaintextIndices:     [ 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 ]
Composite:              1   0   1   1   0   0   0   0   0
```

* If this composite mask lives inside Rows[4], it means the numbers 7, 8, and 9 are accounted for somewhere along the entire 4th horizontal line of the board.

- Or if this exact same mask lives inside Boxes[3], it means the numbers 7, 8, and 9 are accounted for somewhere inside that specific 3x3 subgrid region.
  - It doesn't tell you which of the 9 tiles inside that box holds those numbers
- it just broadcasts to the solver: "This entire 3x3 zone already contains a 7, an 8, and a 9. Do not attempt to place them here again.
  
_**This is exactly why the index formula`boxIdx := (row / 3) * 3 + (col / 3)` is the vital bridge in our board.go contract.**_
- It maps 81 separate tiles down into 9 distinct subgrid regions:
- Tiles at (0,0), (0,1), (0,2), (1,0), etc., all resolve to Box 0.
  - They all read from and write to Boxes[0].
- Tiles at (4,0), (4,1), (4,2), (5,0), etc., all resolve to Box 3.
  - They all read from and write to Boxes[3].

Does visualizing the Boxes array as 9 geographical square zones (rather than individual tiles) make the relationship between IsSafe(), Set(), and Clear() click into place?