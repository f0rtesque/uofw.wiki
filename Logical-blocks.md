## Conditions

Now, let me present you new important instructions: branching instructions! They're a bit like the 'j' instruction, the different being that they only jump if a condition is true. They also have a delay slot.

Here is the list:
```
beq $reg1, $reg2, loc: jumps to loc if $reg1 is EQual to $reg2 ($reg1 == $reg2)
bne $reg1, $reg2, loc: jumps to loc if $reg1 is Not Equal to $reg2 ($reg1 != $reg2)
blez $reg1, loc: jumps to loc if $reg1 is Less than or Equal to Zero ($reg1 <= 0)
bgez $reg1, loc: jumps to loc if $reg1 is Greater than or Equal to Zero ($reg1 >= 0)
bgtz $reg1, loc: jumps to loc if $reg1 is Greater Than Zero ($reg1 > 0)
bltz $reg1, loc: jumps to loc if $reg1 is Less Than Zero ($reg1 < 0)
```
There are also PRXTool macros:
```
beqz $reg1, loc <=> beq $reg1, $zr, loc
bnez $reg1, loc <=> bne $reg1, $zr, loc
```
There are also the same instructions, but with a 'l' at the end: it means that the instruction in the delay slot will ONLY be executed if the condition is true, before jumping. In example:
```
    beqzl $a0, loc_a
    li $a0, 1
loc_a:
    ...
```
Is the same as the C code: `if (a0 == 0) a0 = 1`, whereas if it used 'beqz', $a0 would've been set to 1 all the time.

Note the conditions are evaluated BEFORE the delay slot: the tested $a0 is the one before running the delay slot instruction `li $a0, 1`.
 
This sounds quite easy, but actually, the hard part is guessing C code without 'goto's!

So, let's take an example:
```
    beqzl $a0, loc_A
    li $a1, 3
    <some code>
    li $a1, 3
loc_A:
```
Let's think about it. If $a0 is equal to 0, it sets $a1 to 3 and goes directly to loc_A. And if it isn't equal to 0, it will execute <some code> and then set $a1 to 3.

So, the closest C code we could make out of this without using GOTOs would be:
```
if (a0 == 0)
    a1 = 3;
else
{
    <some code>
    a1 = 3;
}
```
But, look! It sets a1 to 3 in both case, before leaving the 'if {} else {}' part. So instead of putting this code twice, we can just do:
```
if (a0 == 0)
    ;
else
{
    <some code>
}
a1 = 3;
```
Ugh! That looks ugly! How to fix that? Well, let's see, if a0 is equal to 0, it doesn't do anything; otherwise, it executes <some code>.... Yes, that means that if a0 is NOT EQUAL to 0, it will execute <some code>! So here is the "final" code (not really final because register names shouldn't stay in the code):
```
if (a0 != 0)
{
    <some code>
}
a1 = 3;
```
Simpler than the original code, isn't it? You'll see, you'll use that sort of reasoning all the time.

Also, let me tell you some condition rules which will probably be very useful:
```
!(cond1 && cond2) <=> (!cond1 || !cond2)
!(cond1 || cond2) <=> (!cond1 && !cond2)
!(a > b) <=> a <= b
!(a >= b) <=> a < b<
!(a < b) <=> a >= b
!(a <= b) <=> a > b
a < b <=> b > a (try to keep the constant value at the right)
```

## Loops

These are this sort of things:
```
    li $a0, 0
loc_A:
    <some code>
    sltiu $v0, $a0, 16
    bnez $v0, loc_A
    addiu $a0, $a0, 1
```
Let's think about it a bit. `sltiu $v0, $a0, 16` means `v0 = (a0 < 16)` and `bnez $v0, loc_A` checks if `v0 != 0`, which is equivalent to: `a0 < 16`.
So, if $a0 is less than 16 (before it is incremented), it returns back to loc_A. Yes, that's it, it's a loop! And it looks like this:
```
a0 = 0;
do
{
    <some code>
    int cond = a0 < 16;
    a0++;
} while (cond != 0);
```
Ugh! That temporary 'cond' variable is ugly. We just need to check the a0 value before it is incremented... Yes, we can use (a0++): it gives out the a0 value before incrementing it.
So we have:
```
a0 = 0;
do
{
    <some code>
} while ((a0++) < 16);
```
I don't really like "do {} while"s, because they're quite unclear to me, and I think I'm not the only one. Since a0 is clearly less than 16 when the loop is first ran, this is the same as:
```
a0 = 0;
while ((a0++) < 16)
{
    <some code>
}
```
Oh but, look! We have an initialization, a condition, and an incrementation... That's it, we can even use a 'for'!
```
for (a0 = 0; a0 < 16; a0++)
{
    <some code>
}
```
Now, let's see an example where the 'while' really should be used:
```
    jal myFunc
    li $a0, 1
    beqz $v0, loc_B
    nop
loc_A:
    <some code>
    jal myFunc
    li $a0, 1
    bnez $v0, loc_A
    nop
loc_B:
```
Let's see, the loop part (loc_A) is:
```
do
{
    <some code>
} while (myFunc(1) != 0);
```
We can certainly not replace this with a 'while', even for style: myFunc is executed only after the loop content has been executed.

When we add the beginning of the assembly, it gives out:
```
if (myFunc(1) != 0)
{
    do
    {
        <some code>
    } while (myFunc(1) != 0);
}
```
Oh, but look! We test the same condition before entering the loop, and before repeating it. That's equivalent of a 'while' loop!

So, here is the final code:
```
while (myFunc(1) != 0)
{
    <some code>
}
```