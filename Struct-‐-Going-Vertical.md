### **The Vertical Slice: Understanding Cols [9]uint16**

Just as Rows tracks the horizontal layout, **Cols maps the vertical axis of the board**.

In your 2D grid array, coordinates are written as Grid[row][col]. The index c of your Cols[c] array directly matches that second coordinate.

* Cols[0] is the master switchboard for the far-left vertical column.  
* Cols[8] is the master switchboard for the far-right vertical column.

---

### **How a Column Mask Accumulates Data**

Every single one of the 9 entries in the Cols array is an isolated uint16 register. When your program looks at Cols\[2\], it is looking at a collective vertical memory state.

Let's look at Column 2 on a board. It passes through 9 different rows:

* Grid[0][2] (Top row, Column 2)  
* Grid[1][2] (Second row, Column 2)  
* ...  
* Grid[8][2] (Bottom row, Column 2)

If our solver places a number in *any* of those 9 vertical tiles, they call s.Cols\[2\] |= mask.

Because it uses the **bitwise OR (|=), the column register doesn't care *which* row** the number came from. It only cares that **the digit now exists somewhere along that vertical line.**

---

### **The Anatomy of a Column Composite**

Let's look at your One-Hot encoded binary example specifically inside Cols[2]:

```t  
Bits:       [ 16-10 (Padding) |  9 |  8 |  7 |  6 |  5 |  4 |  3 |  2 |  1 ]  
Cols[2]:       0000000           1    0    1    1    0    0    0    0    0
```
If Cols[2]contains this exact composite value, it is broadcasting a strict rule to the solver:

* The 9th, 7th, and 6th bits are **UP (1)**.  
* This means the digits **9, 7, and 6** have already been used somewhere in Column 2.

When the solver lands on an empty cell at Grid[5][2] (Row 5, Column 2), it will query s.Cols[2]. Even if Row 5 itself is completely empty, the solver will see that Cols[2] has the 6, 7, and 9 bits set. The solver instantly knows: *"I am forbidden from placing a 6, 7, or 9 here because someone directly above or below me in this column already claimed them."*

---

### **The Structural Symmetry**

This reveals the perfect balance of our struct design:

| Field | Array Index Represents | Traverses Across | Matches Grid Coordinate |
| :---- | :---- | :---- | :---- |
| Rows[r] | A horizontal stripe | Columns 0 through 8 | Grid[r][x] |
| Cols[c] | A vertical stripe | Rows 0 through 8 | Grid[x][c] |
| Boxes[b] | A 3x3 square region | Multiple local rows & columns | b \= (r/3)\*3 \+ (c/3) |

By focusing on the column field this way, one can see how it acts as a vertical gravity well—any number dropped into a column pulls the corresponding switch down through the entire vertical axis of the puzzle.

