# Bitmasking Primer: Part 3 — Extracting the Digit Without Loops

### **WelcWelcome to Part 3**!

* In Part 1, we learned how to find out if a cell has exactly**one** secret option left using x & (x - 1) == 0.
* In Part 2, we learned how to find all allowed choices at once using the Bitwise OR (`|`) overlay.

**Now,** imagine your solver has checked a cell and found that there is only one valid number left to place. The master mask looks like this:

`000010000`

As humans looking at our bitmask contract, we know that the 5th bit being UP means the answer is **5** . But how does the computer convert that lonely `1` back into the integer `5` so we can write it into `s.Grid[r][c]`?

The old-fashioned way is to write a loop that shifts the bits to the right one by one, counting how many times we shift until the `1` drops off the edge. But loops take time! Let’s look at how the computer can extract that exact digit instantly, using zero loops.

---


```
    0 0 0 1 0 0 0 0
          └──┬──┘
             Our 1 is sitting on top of 4 trailing zeros!
```


| Target Digit | Bitmask (Binary) | Trailing Zeros   | The Secret Formula |
| ------------ | ---------------- | ---------------- | ------------------ |
| 1            | 000000001        | 0 trailing zeros | 0+1= 1             |
| 2            | 000000010        | 1 trailing zero  | 1+1= 2             |
| 5            | 000010000        | 4 trailing zeros | 4+1= 5             |
| 9            | 100000000        | 8 trailing zeros | 8+1= 9             |


`Look at the maths!`

* Because computer positions always start counting at`0`, **the number of trailing zeros is always exactly one less than our Sudoku digit** .
* If we can count the trailing zeros, we can find our Sudoku digit instantly by just adding`1`.

---

### How the Hardware Does It Instantly



**You might think**, *"Don't we need a loop to count those zeros anyway?"* For a human, yes. **But inside the computer's CPU chip**, the engineers built a special physical highway (a hardware instruction) specifically designed to count trailing zeros in a single heartbeat. It doesn't step through the bits; it checks them all simultaneously using tiny electrical pathways. *(Author's Notes: No it is really fairy tale Magic, lots of little Shoe Maker Elves do it all)*

In modern computers, this instruction is often called **`TZCNT`** (Trailing Zero Count).

---

### Using Go’s Built-In Superpower

Go gives us direct access to this hardware superpower through a built-in package called **`math/bits`** .

Because our contract in `board.go` uses `uint16` for our masks, we can use the function **`bits.TrailingZeros16()`** .

Here is how you can write this into your `solver.go` or `board.go` logic without a single `for` loop:

```go
package main

import "math/bits"

// GetDigitFromMask converts a single-bit mask into a Sudoku number (1-9).
// CRITICAL: Only call this if you are certain exactly ONE bit is set!
func GetDigitFromMask(mask uint16) int {
	// The CPU counts the trailing zeros instantly using its hardware highway
	zeros := bits.TrailingZeros16(mask)

	// Since 0 trailing zeros means digit 1, we add 1 to get our Sudoku number
	return zeros + 1
}
```

### The Ultimate Combined Solver Trick

Now our team has all three pieces of the puzzle! Look at how incredibly simple and fast your solver's decision-making becomes when processing a cell:

```Go
// Calculate what numbers are allowed in this position
available := s.GetAvailable(row, col)

if available == 0 {
    return false // Dead end, time to backtrack!
}

// Check if there is EXACTLY one choice left (The Part 1 Trick!)
if (available & (available - 1)) == 0 {
    // No looping, no guessing. Extract the digit and place it!
    uniqueDigit := GetDigitFromMask(available)
    s.Set(row, col, uniqueDigit)
  
    // Move onto the next cell confidently...
}
```

**By teaching the computer to look at the trailing zeros**, our code skips the slow "guessing games" that make standard Sudoku solvers struggle, giving our team a massive competitive edge for the weekend Raid! Q: *"Are there many other teams in this competition?"*
