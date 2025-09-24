## Binary and Hexadecimal Number Systems

### What Are These Number Systems?
- **Decimal (Base 10)**: Everyday numbers (0–9), e.g., 173.
- **Binary (Base 2)**: Computer language using 0s and 1s, e.g., 10101101.
- **Hexadecimal (Base 16)**: Compact binary representation using 0–9 and A–F (A=10, B=11, ..., F=15), e.g., 0xAD.

### Key Terms
- **Bit**: A single 0 or 1.
- **Byte**: 8 bits, e.g., 10101101.
- **Nibble**: 4 bits, matches one hex digit, e.g., 1010 = A.
- **Base**: Number of digits in a system (2 for binary, 10 for decimal, 16 for hex).

### Why Are They Important?
Computers use **binary** for electrical signals (on/off). **Hexadecimal** makes binary easier to read and write, used in memory addresses, programming, and networking.

### Conversion Methods

#### 1. Decimal to Binary (Divide by 2)
- Divide the number by 2, note the remainder (0 or 1).
- Repeat until the quotient is 0.
- Read remainders **bottom to top**.

**Example: 45₁₀ to binary**  
- 45 ÷ 2 = 22, remainder **1**  
- 22 ÷ 2 = 11, remainder **0**  
- 11 ÷ 2 = 5, remainder **1**  
- 5 ÷ 2 = 2, remainder **1**  
- 2 ÷ 2 = 1, remainder **0**  
- 1 ÷ 2 = 0, remainder **1**  
- Result (bottom to top): **101101₂**

#### 2. Binary to Decimal (Add Powers of 2)
- Each bit represents a power of 2 (2⁰, 2¹, 2², ...).
- Multiply each 1 by its power of 2 and sum.

**Example: 101101₂ to decimal**  
- 1·2⁵ (32) + 0·2⁴ (0) + 1·2³ (8) + 1·2² (4) + 0·2¹ (0) + 1·2⁰ (1)  
- = 32 + 8 + 4 + 1 = **45₁₀**

#### 3. Binary to Hexadecimal (Group by 4 Bits)
- Group bits into sets of 4 (nibbles) from the right.
- Convert each nibble to a hex digit (0–9, A–F).

**Example: 10101101₂ to hex**  
- Group: **1010 1101**  
- 1010 = 10 = **A**, 1101 = 13 = **D**  
- Result: **0xAD**

#### 4. Hexadecimal to Binary
- Replace each hex digit with its 4-bit binary equivalent.

**Example: 0x2F to binary**  
- 2 = 0010, F = 1111  
- Result: **00101111₂**

#### 5. Decimal to Hexadecimal (Divide by 16)
- Divide by 16, note remainders (0–15, where 10=A, ..., 15=F).
- Read remainders **bottom to top**.

**Example: 250₁₀ to hex**  
- 250 ÷ 16 = 15, remainder **10 (A)**  
- 15 ÷ 16 = 0, remainder **15 (F)**  
- Result: **0xFA**

#### 6. Hexadecimal to Decimal
- Multiply each hex digit by the corresponding power of 16 and sum.

**Example: 0xFA to decimal**  
- F·16¹ + A·16⁰ = 15·16 + 10·1 = 240 + 10 = **250₁₀**

### Tips
- **Zero-padding**: Add leading zeros to fit sizes (e.g., 1011₂ → 00001011₂ for 8 bits).
- **Notation**: Use prefixes: `0b` for binary, `0x` for hex, no prefix for decimal.
- **Verify**: Use a second method (e.g., binary → hex → decimal) to check results.

### Example Conversions
1. **173₁₀ to binary and hex**  
   - Binary: 10101101₂  
   - Hex: 0xAD  

2. **0b11010110 to decimal and hex**  
   - Decimal: 128 + 64 + 16 + 4 + 2 = 214₁₀  
   - Hex: 1101 0110 = 0xD6  

3. **0x3F to binary and decimal**  
   - Binary: 00111111₂  
   - Decimal: 63₁₀

---