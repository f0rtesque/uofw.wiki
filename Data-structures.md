Global values are quite simple: they're always specified as "Data ref" in PRXTool's output.

Let's just take an example:
```
; Data ref 0x0000BAFC ... 0x00000000 0x00000000 0x00000000 0x00000000
    0x00000000: 0x3C050001 '...<' - lui        $a1, 0x1
; Data ref 0x0000BAFC ... 0x00000000 0x00000000 0x00000000 0x00000000
    0x00000004: 0x24A5BAFC '...$' - addiu      $a1, $a1, -17668
```
PRXTool always says us that it accesses data, which is at 0xBAFC (0x10000 - 17668). So that's it, we now have a pointer to some memory area.

Now, what this address contains is unknown, and depends on the algorithm it uses with that address. Here, we can see that it only loads the address in $a1, so it loads a pointer to this area, whereas in example, if it used "lw"/"sw"/..., it means it accesses a normal global variable. So, in this case, it either uses a data buffer/array, a structure or a pointer (if it needs, in example, to pass it to a function).

Let's take an example with a 32-bit variable:
```
    0x00000000: 0x3C020001 '...<' - lui        $v0, 0x1
; Data ref 0x00015480 ... 0x00000000 0x0001088C 0x00015C88 0x00000001
    0x00000004: 0x8C425480 '.TB.' - lw         $v0, 21632($v0)
```
Is the code for: `v0 = g_15480;` where the value is defined as: `s32 g_15480;` (or u32) outside any function.

Here is an example for a string:
```
    0x00000000: 0x3C070001 '...<' - lui        $a3, 0x1
; Data ref 0x00014D78 "hello"
    0x00000004: 0x24E54D78 'xM.$' - addiu      $a0, $a3, 19832
    0x00000008: 0x0C00124C 'L...' - jal        myFunc
    0x0000000C: 0x00000000 '....' - nop
```
Is the code for: `myFunc(g_14D78);` where g_14D78 is defined as: `s8 g_14D78 = "hello";`.


Note that some global values are initialized, and some are not: you can check if some values are defined after the "Data ref" address: if there is something, it means the variable is initialized. Note that the number of displayed bytes may be wrong (it always displays four 32-bit values for number values or the end of the string if it detects the value as a string). Check the value size depending of the context.
You can also specify the constant values (they're in .rodata at the end of the PRXTool output) in the code itself. In example, in my previous example, it's better to use: `myFunc("hello")`, so we don't have to define the string.


Now, about structures... They're quite tricky. Let's take an example:
```
struct MyStruct {
    s32 a;
    s8 *b;
    s8 c[10];
    s32 *d;
};
```
First, what's the size of MyStruct? You should be able to answer that. The size of 'a' is 4, the size of 'b' is 4 (it's a pointer and the PSP is a 32-bit architecture, so memory is accessed over 32bits, which is 4 bytes), the size of 'c' is 10 (it's an array, so the characters are stored in the structure itself!), and the size of 'd' is 4 (pointer). So, the size of the structure is 4 + 4 + 10 + 4 = 22. Or probably 24, because the 'd' variable will be 4 bytes-aligned, which means it will act as if 'c' had a size of 12. That's not important anyway, if you make the array bigger than it really is, as soon as you use correct offsets.

Now, imagine this case:
```
struct MyStruct str; // str is at address 0x00001234
```
The address of 'a' is 0x1234, the address of 'b' is 0x1238, the address of 'c' is 0x123C, the address of 'd' is 0x1248 (0x123C + 12 because of the alignment).

So, if we do this:
```
; Data ref 0x00001234
    lui $a3, 0x0
; Data ref 0x00001234
    addiu $a0, $a3, 4660 # 0x1234
    lw $v0, 4($a0)
```
$v0 will contain the value stored at the address $a0 + 4, so the value at 0x00001238, which is str.b. So the code would be: v0 = str.b.

Note that for optimization, it may use directly, if the structure is used only once in the function:
```
; Data ref 0x00001238
    lui $a3, 0x0
; Data ref 0x00001238
    lw $v0, 0($a3)
```
So you have to try guessing what contains a structure; most of the time, as soon as it loads a pointer and accesses variables at a constant offset (in our example, offset is 4), it means it uses a structure; you'll have to guess the structure size and also, guess when a variable is accessed at the middle of a global structure, but directly with it's offset (by not using a pointer, and doing like the second version of the example).