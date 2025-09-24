## Part 2: Bitwise Operators, Shifts, and Masks

### What Are Bitwise Operators?
Bitwise operators manipulate individual **bits** of numbers. They’re used for tasks like setting permissions, extracting data, or optimizing code.

### Key Terms
- **LSB/MSB**: Least Significant Bit (rightmost, bit 0), Most Significant Bit (leftmost, bit 7 for a byte).
- **Mask**: A binary pattern to isolate or modify specific bits.
- **Flags**: Bits representing settings (e.g., READ, WRITE, EXEC).

### Bitwise Operators

#### Truth Tables
For bits A and B:

| A | B | AND (&) | OR (|) | XOR (^) | NOT (~A) |
|---|---|---------|--------|---------|----------|
| 0 | 0 |   0     |   0    |   0     |    1     |
| 0 | 1 |   0     |   1    |   1     |    1     |
| 1 | 0 |   0     |   1    |   1     |    0     |
| 1 | 1 |   1     |   1    |   0     |    0     |

- **AND (&)**: 1 if **both** bits are 1.
- **OR (|)**: 1 if **at least one** bit is 1.
- **XOR (^)**: 1 if bits are **different**.
- **NOT (~)**: Flips bits (0→1, 1→0).

#### Example (Using Bytes)
- **A = 0x6D = 01101101₂** (109)  
- **B = 0x53 = 01010011₂** (83)  

1. **AND (A & B)**:  
   ```
   01101101
   & 01010011
   ------------
     01000001 = 0x41 (65)
   ```

2. **OR (A | B)**:  
   ```
   01101101
   | 01010011
   ------------
     01111111 = 0x7F (127)
   ```

3. **XOR (A ^ B)**:  
   ```
   01101101
   ^ 01010011
   ------------
     00111110 = 0x3E (62)
   ```

4. **NOT (~A)**:  
   ```
   ~01101101 = 10010010 = 0x92 (146)
   ```
   **Note**: NOT depends on bit width (e.g., 8-bit vs 16-bit).

### Shift Operators
Shifts move bits left or right, multiplying or dividing by powers of 2.

- **Left Shift (<<)**: Moves bits left, adds 0s on the right (multiplies by 2ⁿ).  
  - Example: `0x1A = 00011010₂ (26) << 3 = 11010000₂ = 0xD0 (208)`.  

- **Right Shift (>>)**: Moves bits right, divides by 2ⁿ.  
  - **Logical**: Adds 0s on the left (unsigned numbers).  
  - **Arithmetic**: Copies the sign bit (signed numbers).  
  - Example: `0x1A = 00011010₂ (26) >> 2 = 00000110₂ = 0x06 (6)`.

### Masks: Manipulating Specific Bits
Masks isolate or modify bits, often for **flags** (e.g., permissions: READ=bit 0, WRITE=bit 1, EXEC=bit 2).

**Example: flags = 0b00000101 (READ and EXEC active)**

1. **Test a Bit**: Check if a bit is 1.  
   - Test READ (bit 0): `flags & (1 << 0) = 00000101 & 00000001 = 00000001` (non-zero, READ is active).

2. **Set a Bit**: Turn a bit on using OR.  
   - Set WRITE (bit 1): `flags |= (1 << 1)` → `00000101 | 00000010 = 00000111`.

3. **Clear a Bit**: Turn a bit off using AND and NOT.  
   - Clear EXEC (bit 2): `flags &= ~(1 << 2)` → `00000111 & 11111011 = 00000011`.

4. **Toggle a Bit**: Flip a bit using XOR.  
   - Toggle READ (bit 0): `flags ^= (1 << 0)` → `00000011 ^ 00000001 = 00000010`.

#### Extracting a Field (Multiple Bits)
To get bits 2–4 from `x = 0b10101101`:  
- Mask: `0b00011100` (1s for bits 2–4).  
- `x & mask = 10101101 & 00011100 = 00001100`.  
- Shift right: `00001100 >> 2 = 00000011` (3 in decimal).

### Networking Preview
Masks are used in IP addressing. Example:  
- **/26 mask** (255.255.255.192 = `11111111.11111111.11111111.11000000`) means 26 network bits, 6 host bits (2⁶ − 2 = 62 usable hosts).

### Example Exercises
1. **0xF0 & 0x3C**  
   - `11110000 & 00111100 = 00110000 = 0x30`

2. **0b01011010 ^ 0b00110011**  
   - `01011010 ^ 00110011 = 01101001 = 0x69`

3. **x = 0b00011010, x<<2 and x>>3**  
   - `x << 2 = 01101000 = 0x68`  
   - `x >> 3 = 00000011 = 0x03`

4. **Set bits 0 and 3 in flags = 0b00000000**  
   - `flags |= (1<<0) | (1<<3) = 00001001`

### Common Mistakes
- Mixing logical operators (&&, ||) with bitwise (&, |).
- Forgetting bit width for NOT (e.g., 8-bit vs 16-bit).
- Misaligning bits when converting to hex.
- Confusing logical vs arithmetic right shifts for signed numbers.

### Why This Matters
- **Programming**: Bitwise operations manage flags, optimize code, or interface with hardware.
- **Networking**: Masks define subnets and IP ranges.
- **Efficiency**: Bit operations are faster than arithmetic for some tasks.

### Practice Tips
- Memorize truth tables for AND, OR, XOR, NOT.
- Practice setting, clearing, and toggling bits.
- Try extracting multi-bit fields.
- Create a cheat sheet with operator rules and examples.

---

## Cheat Sheet
- **Decimal ↔ Binary**: Divide by 2 (remainders) / Sum powers of 2.
- **Binary ↔ Hex**: Group by 4 bits / Convert each hex digit to 4 bits.
- **Decimal ↔ Hex**: Divide by 16 / Sum powers of 16.
- **Bitwise AND (&)**: 1 if both bits are 1.
- **Bitwise OR (|)**: 1 if at least one bit is 1.
- **Bitwise XOR (^)**: 1 if bits are different.
- **Bitwise NOT (~)**: Flip all bits (check width).
- **Left Shift (<<)**: Multiply by 2ⁿ.
- **Right Shift (>>)**: Divide by 2ⁿ (logical or arithmetic).
- **Test Bit k**: `(x & (1<<k)) != 0`
- **Set Bit k**: `x |= (1<<k)`
- **Clear Bit k**: `x &= ~(1<<k)`
- **Toggle Bit k**: `x ^= (1<<k)`
- **Extract Field [s..e]**: `((x >> s) & ((1 << (e-s+1)) - 1))`