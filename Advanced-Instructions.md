## Instructions which can be written in C

```
movz $reg1, $reg2, $reg3 <=> if (reg3 == 0) reg1 = reg2;
movn $reg1, $reg2, $reg3 <=> if (reg3 != 0) reg1 = reg2;
ext $reg1, $reg2, pos, size
```
This one is a bit tricky: in $reg1 are loaded the bits from the 'pos' to the 'pos + size - 1' offset (bit 0 being the lowest value one) of the value contained in $reg2.

To implement it, use: `reg1 = (reg2 >> pos) & mask;` where 'mask' is an hexadecimal value whose all and only the 'size' lowest bits are set; in example: if size is 4, mask will be 0xF (because 0xF is 1111 in binary); if size is 31, mask will be 0x1FFFFFFF; etc.
Examples:
```
ext $reg1, $reg2, 16, 16 <=> reg1 = (reg2 >> 16) & 0xFFFF;
ext $reg1, $reg2, 0, 4 <=> reg1 = (reg2 >> 0) & 0xF <=> reg1 = reg2 & 0xF;
ins $reg1, $reg2, pos, size
```
This one is like the opposite operation of 'ext': instead of EXTracting bits, it INSerts them. So, it inserts the 'size' lowest bits of $reg2 at the position 'pos' of $reg1 (all the bits from 'pos' to 'pos + size - 1' of $reg1 are emptied before hand).

To implement it, use: `reg1 = (reg1 & ~mask) | ((reg2 << pos) & mask)` where 'mask' is an hexadecimal value whose all and only the bits from the 'pos' to the 'pos + size - 1' offsets are set.

Examples:
```
ins $reg1, $reg2, 16, 8 <=> reg1 = (reg1 & ~0x00FF0000) | ((reg2 << 16) & 0x00FF0000)
                      <=> reg1 = (reg1 & 0xFF00FFFF) | ((reg2 << 16) & 0x00FF0000)
ins $reg1, $zr, 0, 16 <=> reg1 = (reg1 & ~0x0000FFFF) | ((0 << 16) & 0x0000FFFF)
                     <=> reg1 = (reg1 & 0xFFFF0000) <=> reg1 &= 0xFFFF0000
```

```
lwl/lwr $reg1, off($reg2)
```
These instructions are used to read unaligned 32-bit values, when lwr reads from off($reg2) and lwl reads from (off + 3)($reg2); it means it reads an unaligned value at 'off'.

Examples:
```
lwl $t0, 7($a2)
lwr $t0, 4($a2)
```
$t0 will contain the value stored at the unaligned $a2 + 4 offset (it can be in a `__attribute__((packed))` structure or when using the inline version of memcpy/memset on an unaligned offset of a u8 buffer, in example).

Note it can use lwl and then lwr, or lwr and then lwl: the order doesn't matter.
 
```
swl/swr $reg1, off($reg2)
```
Exactly the same as lwl/lwr, but for storing values.

```
break 0x7
```
This instruction can be safely ignored, as it is automatically added by the compiler to make MIPS "crash" (or call the exception handler, whatever) when a division by zero occurs.

## Inline assembly

Note that you should take a look at the include/common/inline.h file in which most of the usual inline assembly instructions are defined.
Otherwise, you can use
```
__asm__()
```
(or just asm(), but this one is deprecated).

Format is `asm("instruction" : return value(s) : argument(s) : clobbered registers)`.

You have to specify special arguments (arguments taken from the C code) with %0 %1 etc. in the "instruction".

The arguments and return value take a format like "type"(variable). type is a special type (described below) and variable is a real C variable or value. Multiple return values and arguments are separated by commas. You don't have to put colons if you don't specify one of the last fields.

The most common return value type is "=r".

For arguments, you'll usually use "r" for an argument, or "ri" for an immediate value.


Examples:
```
asm("move %0, $at" : "=r" (val))
```
It stores the content of $at into "val".
```
asm("move %0, $%1" : "=r" (val) : "ri" (reg))
```
It stores the value of the register #"reg" (0 => $zr, 1 => $at, etc) in the variable "val".