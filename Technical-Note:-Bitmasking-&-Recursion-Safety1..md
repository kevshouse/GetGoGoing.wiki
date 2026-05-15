Below is the **Technical Note** regarding recursion safety and bitmasking performance, for your project documentation.

---

# Technical Note: Recursion Safety & Bitmasking Performance

### 1. Depth-Limited Recursion

In a standard Sudoku solver, the maximum depth of the recursion tree is fixed at **81 levels** (one for each cell on the $9 \times 9$ grid).

* **Stack Safety:** Modern Go stacks start at **2 KB** and grow dynamically. An 81-level deep recursion is extremely shallow for the Go runtime, which is designed to handle thousands of concurrent goroutines and deep call stacks.
* **Termination Guarantee:** Because we only recurse when moving into an empty cell and the number of cells is finite, the algorithm is mathematically guaranteed to terminate. There is zero risk of an infinite loop or a stack overflow caused by the puzzle dimensions.

### 2. $O(1)$ Constraint Checking (The "Power of 2" Rule)

The primary reason for implementing bitmasking is to keep the computational "work" at each of the 81 levels as light as possible.

* **Traditional Approach:** To check if a number is valid, a solver typically loops through a row, a column, and a $3 \times 3$ box. This results in roughly 27 memory lookups and comparisons per recursion step.
* **Bitmask Approach:** We perform a single bitwise **AND** operation. By checking `(Rows[r] & mask) == 0`, we determine legality in constant time.
* **Memory Efficiency:** Instead of passing large arrays or slices down the stack (which would involve copying data or managing pointers), the solver references the `Sudoku` struct. The only values added to the stack at each level are a few integers (row, column, current index), keeping the memory footprint per call frame negligible.

### 3. The Uniqueness Exit & Pruning

The project requirement states that a valid puzzle must have **exactly one** solution. This requires the solver to potentially explore the entire search space.

* **Exhaustive Search:** Unlike a standard solver that stops at the first result, our "Ground Level" uniqueness logic continues to search for a second solution.
* **Pruning:** Bitmasking allows us to "prune" (cut off) entire branches of the search tree the microsecond they become illegal. This efficiency ensures that searching for a second solution to prove uniqueness does not cause the program to "hang" or exceed the performance limits of the Raid.

---

### Implementation Summary

By utilizing the `Sudoku` struct in `board.go` as a **Finite State Machine**, we ensure that:

1. **Author-of-Validator** initializes the state.
2. **Author-of-Solver** transitions through the search space.
3. **Author-of-Orchestration** reports the final verified outcome.

This architecture ensures high performance and strict adherence to the uniqueness requirement while remaining within the safety limits of the Go execution environment.