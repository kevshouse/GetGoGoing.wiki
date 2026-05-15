# RFC: Sudoku Solver Architecture & Bitmasking Contract
## Status: Proposed

### Authors: Kevin Anderson

### Stakeholders: Author-of-Orchestration, Author-of-Validator

1. **What: The Shared Data Structure**
   To ensure we can all work on the same board state without synchronization issues, we will use a single struct. This combines the visible grid with "invisible" bitmasks for speed.

```Go
type Sudoku struct {
Grid           [9][9]int
Rows           [9]uint16 // Bitmasks for 1-9 in each row
Cols           [9]uint16 // Bitmasks for 1-9 in each column
Boxes          [9]uint16 // Bitmasks for 1-9 in each 3x3 box
SolutionsFound int       // For the uniqueness requirement
FirstSolution  [9][9]int // Storage to print if unique
}
```

2. **How: The "Power of 2" Rule (Bitmasking)**
   I utilised bits to track "presence" rather than "attack" (as seen in my N-Queens).
   This allows us to avoid expensive loops when checking if a number is legal.
   
   * Every number (1–9) is treated as a unique bit position in a 16-bit integer:
   
   * The Formula: `mask := 1 << (number - 1)`
   
   * The Logic: Number `5` becomes `1 << 4`, resulting in binary `000010000`.

3. **Why: Performance & The Uniqueness Constraint**
   Instant Validation: 

   To check if a number is valid, we simply perform a bitwise AND. If `(Rows[r] & mask) == 0`, the number is safe. 
   
   * Baking in Uniqueness: Because these bitwise operations are nearly instantaneous, the solver can explore the entire possibility tree to ensure exactly one solution exists without exceeding the project's time limits. 
   
   * Efficient Backtracking: Toggling a number "off" during recursion is a simple bitwise clear: `Rows[r] &= ^mask`.

1. The **"Contract": Roles & Dependencies**
   
   * **Author-of-Validator:** Owner of the Initial State. When parsing the CLI strings, this role is responsible for populating the`Rows`,`Cols`, and`Boxes` bitmasks. If a bit is already set (duplicate number in input), they must trigger the "Error" immediately.
   
   * **Author-of-Orchestration:** Owner of the Data Flow. This role manages the `Sudoku` struct, ensuring it is passed from the Validator to the Solver, and eventually to the printer.
   
   * **Author-of-Solver:** Primary Consumer. The solver relies on the pre-populated bitmasks to navigate the search tree. It increments `SolutionsFound` to satisfy the "single solution only" requirement. 
   
   * **Shared Helper:** The Box Map
   Both the Author-of-Validator and Author-of-Solver must use the same calculation to identify the 3×3 box index (0–8):`boxIndex := (row / 3) * 3 + (col / 3)`

#### Final Compliance Note: 
By using this "Power of 2" contract, we eliminate the need for nested for loops inside our `IsValid` checks, moving from O(N) to O(1) for every validation call.
