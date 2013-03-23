## Stack and calling/returning from functions

The $sp register contains an address, which is the top of the stack; it's an address in the RAM which allows you to store values, when you need to store big values that can't fit in the registers (an array, structure, ..) or when you need to pass a pointer to a function ("register pointers" don't and can't exist!).

So, you have this $sp address. What know? That's it, it's a stack, so you have to place data above it, somewhere which isn't used yet. Since the stack is "reversed" (the bottom of the stack is at the highest address), we have to decrease the $sp value to access an unused memory space (and of course, to increase it with the same value at the end of the function, or otherwise the calling function won't read the correct values from its own stack part!). This is why you see, at the beginning and the end of most functions:
```
addiu      $sp, $sp, -16
addiu      $sp, $sp, 16
```
So that's it, this function, in example, allocates a stack of size 16.

The stack is mostly used to restore the registers whose value must be saved when a function is called (check register list): the functions which use these registers (or call other functions, which will indirectly modify $ra) will backup the used registers at the beginning of the function and restore them at its end. In example, you can have:
```
addiu      $sp, $sp, -16
sw         $ra, 0($sp)
<function contents>
lw         $ra, 0($sp)
jr         $ra
addiu      $sp, $sp, 16
```
Note that these function may not be next to each other or at the very start/end of the functions all the time.

So, "what to do to RE this in a function", you may wonder. The answer is: do nothing, just ignore them. You just have to see the difference between when it just backups registers (which will be handled by the compiler, so we don't have to do it in C code) and when it stores real values in the stack! For this, check if the registers were modified before being stored into the stack.
 

Second part of functions is arguments and return values.

The arguments are simply stored in $a0, $a1, $a2, $a3, $t0, $t1, $t2 and $t3, in this order. In example, if I call:
```
myFunc(1, 2, 3, 4);
```
It will become the assembly:
```
li $a0, 1
li $a1, 2
li $a2, 3
jal myFunc
li $a3, 4
```
When more than 8 arguments are passed, they're put at the top of the stack. If a function does `addiu $sp, $sp, -16` and then accesses 16($sp) or higher, it means it accesses the caller function's stack, so it will be the 9th argument.

If a 64-bit value is passed to a function, it will use $a(X) for the lowest 32-bits and $a(X+1) for the highest 32-bits, where X is an even number (that way, some register arguments aren't even used because the 64-bit value needs to be "aligned" to the next register). In example, if a function takes the arguments (u64 a, u32 b, u64 c), $a0 will contain the lowest 32-bits of 'a', $a1 will contain its highest 32-bits, $a2 will contain 'b', $a3 will be unused, $t0 will contain the lowest 32-bits of 'c', and $t1 will contain the highest 32-bits of 'c' (note this is very rare).

 
Return values are stored in $v0 and $v1. Most of the time, just $v0 is used, and $v1 is actually used to store the higher 32-bits of a 64-bit value which is returned. In example:
```
u64 myNumber(u32 num)
{
    return (num << 32) | num;
}
```
Will become something like this in assembly:
```
myNumber:
    move $v0, $a0
    jr $ra
    move $v1, $a0
```
And if something does this:
```
otherFunction(myNumber(412));
```
It will do like, in assembly:
```
jal myNumber
li $a0, 412
move $a0, $v0
jal otherFunction
move $a1, $v1
```

Note that if the function returns a float value, it'll be stored in $fpr00 instead of $v0.

## Examples

Now, time for exercises!

First, one whose I will give the answer (try to guess what's the result before reading the answer):
```
sceSysconSetHRPowerCallback:
    0x00001EB8: 0x27BDFFF0 '...'' - addiu      $sp, $sp, -16
    0x00001EBC: 0xAFBF0000 '....' - sw         $ra, 0($sp)
    0x00001EC0: 0x0C00089F '....' - jal        sub_0000227C
    0x00001EC4: 0x24060008 '...$' - li         $a2, 8
    0x00001EC8: 0x8FBF0000 '....' - lw         $ra, 0($sp)
    0x00001ECC: 0x03E00008 '....' - jr         $ra
    0x00001ED0: 0x27BD0010 '...'' - addiu      $sp, $sp, 16
```
Let's see.. we will just ignore the 2 instructions at the beginning and the 3 instructions at the end, because it just backups and restores the $ra value. So, we now just have:
```
jal        sub_0000227C
li         $a2, 8
```
Wait... It just uses $a2 to pass arguments to sub_0000227C?!? It's not possible for this register to be used later in the function, because anyway, all the $a*, $t* and $v* register values are considered as lost as long as a function is called. So, there must be some $a0 and $a1.. Oh but wait!

We're at the start of a function, right? So, maybe $a0 and $a1 were two arguments passed to sceSysconSetHRPowerCallback!

Also, $v0 isn't modified, so the value returned by sub_0000227C may be returned by sceSysconSetHRPowerCallback. If you don't know whether a function returns a value or not, make it return a value, so it can't hurt, whereas making it return nothing whereas it actually returned something can make the modules calling this function get incorrect results for the return value.

So, here is the solution:
```
s32 sceSysconSetHRPowerCallback(s32 arg0, s32 arg1)
{
    return sub_0000227C(arg0, arg1, 8);
}
```
We don't know what's the type of arg0, arg1 and the return value, but that's not important anyway: it's smaller than an int, so an int is okay.
 
Here is another example, try to do it yourself!
```
sceSysconBatteryGetFullCap:
    0x00003CB0: 0x27BDFFF0 '...'' - addiu      $sp, $sp, -16
    0x00003CB4: 0x00802821 '!(..' - move       $a1, $a0
    0x00003CB8: 0xAFBF0000 '....' - sw         $ra, 0($sp)
    0x00003CBC: 0x0C000F8E '....' - jal        sub_00003E38
    0x00003CC0: 0x24040067 'g..$' - li         $a0, 103
    0x00003CC4: 0x8FBF0000 '....' - lw         $ra, 0($sp)
    0x00003CC8: 0x03E00008 '....' - jr         $ra
    0x00003CCC: 0x27BD0010 '...'' - addiu      $sp, $sp, 16
```
And a last example I this time invented, just to make you practice other instructions:
```
myFunc:
    andi $a0, $a0, 0xFF
    lui $v0, 0xFFFF
    or $v0, $v0, 0xFF
    nor $v0, $v0
    and $a1, $a1, $v0
    or $v0, $a0, $a1
    sltiu $a2, $a2, 1
    sll $a2, $a2, 16
    jr $ra
    or $v0, $v0, $a2
```
Note: `sltiu $a2, $a2, 1` is equivalent to `$a2 = ((unsigned int)$a2 < 1)` and hence `$a2 = ($a2 == 0)`

Good luck!
 
If you don't know how to RE these functions, are blocked, or want us to check your result, contact us!