# **Bitmasking Primer: Part 1 — Counting the Bits**

When we look at a variable like a uint16 in Go, human eyes see a number like 18 or 16. The computer only sees a row of switches (bits).

In our Sudoku solver, we want to know two things constantly:

1. Is an option ***completely blocked?*** (All bits are 0)  
2. Is there **only one possible number left** for this cell? (Exactly **one** bit is 1)

To find out if a register has *more than one bit set*, we use a beautiful piece of binary arithmetic: **x & (x \- 1\)**.

---

### **The Power of 2 Rule (Single Bits)**

If a number has **exactly one bit set**, it is a power of 2.

Let's look at the binary for the decimal number 16 (which represents the digit 5 in our Sudoku contract):

* 16 in binary -> 00010000

Now, let's subtract 1 from it. In binary, subtracting 1 flips the lowest set bit to 0 and turns all the trailing zeros into 1s:

* 15 in binary -> 00001111

If we perform a bitwise **AND (&)** between 16 and 15, look at what happens:

```Plaintext  
   00010000  (16)  
 & 00001111  (15)  
  -----------  
    00000000  (0)
```
Because the 1 bits never line up, the result is exactly **0**.

💡 **Rule:** If x & (x \- 1\) \== 0 (and x > 0), then x has **exactly one** bit set.

---

### **The "More Than One Bit" Scenario**

Now let's see what happens if a cell has *multiple options left*—for example, it could be a 2 or a 5\.

* Bit 2 is `2....(00000010)`  
* Bit 5 is `16...(00010000)`  
* Combined, the register value is `18...(00010010)`.

Let’s apply the exact same formula, subtracting 1 from 18:

* 18 in binary -> 00010010  
* 17 in binary -> 00010001

Now we perform the bitwise **AND (&)**:

```Plaintext  
   00010010  (18)  
 & 00010001  (17)  
  -----------  
    00010000  (16)
```
The result is **16 (not zero\!)**.

By subtracting 1, we only flipped the *lowest* bit. The higher bit (16) remained completely untouched, so the bitwise AND preserved it.

---

### **How to use this in Go**

You can give your team this concrete helper pattern to show how this translates directly into code:

```Go  
func HasMultipleChoices(mask uint16) bool {  
    if mask \== 0 {  
        return false // No choices left (dead end)  
    }  
    // If the AND operation doesn't clear the register,   
    // there was more than one bit alive.  
    return (mask & (mask \- 1)) \!= 0  
}
```

### **Why this matters for Sudoku**

If your solver calculates the available numbers for a cell and HasMultipleChoices(mask) returns false, it means we have found a **"Naked Single"** (Stay Calm, we're artists!) —a cell with only one mathematical possibility. You can immediately fill that cell in without doing any guessing or deep backtracking recursion.

---

Part 2 of this primer, will show how to extract the *exact* Sudoku digit (1–9) out of a single set bit without using a loop, or would you prefer to cover how to combine row, column, and box masks using bitwise OR?

