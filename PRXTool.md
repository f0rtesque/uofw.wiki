## Requirements

You will need the latest prxtool version.

Either compile it from https://github.com/pspdev/prxtool/ or get a precompiled binary [here (Windows)](http://www.mirari.fr/Hi6Q).


You will also need the latest 6.60 PSP firmware: http://du01.psp.update.playstation.org/update/psp/image/us/2011_0810_2ca64d59dcf48f45fb99b400a586b395/EBOOT.PBP

And a PSP to decrypt this firmware using PSARDumper: http://www.mediafire.com/?duli222vkej25v5

Install psardumper on your memory stick with the 6.60 update PBP as the "EBOOT.PBP" file on the root of your memory stick, then run psardumper decrypting all, and you will get a new directory at the root of your memory stick containing all the decrypted files.

## How to use PRXTool?

That's quite simple; however, you will have to use a command line:

### On Windows
* Open cmd.exe in the fast execution menu or in C:\Windows\system32
* Type `dir`, and a space, and the full path to where you placed the prxtool.exe file.
* Type: `prxtool.exe -w <file.prx> -o <file.txt>`, replacing <file.prx> and <file.txt> with the PRX file you want to reverse engineer
 
### On Linux
(If you don't know how to use the command line, ask us!)
* In a console, type: `git pull https://github.com/pspdev/prxtool` (you need git)
* Enter the prxtool directory and do the usual `./configure; make; make install`
* Use: `prxtool -w module.prx` to output the assembly to stdout, or `prxtool -w module.prx -o module.txt` to output it to a text file.

## Reading the PRXTool output

Now you should have a prxtool output file, looking like assembly. Great! But what know?
 

Let's see. If you look carefully at your file, you'll see two or three "Sections": .text, containing the module text, which is the executed machine code; .rodata, containing read-only data; .data, containing data which may be modified during the program execution.


Let's first look at the .text section, the most important one. You'll first see headers like that:
```
; Subroutine sceMgr_driver_949CAC22 - Address 0x00000000
; Exported in sceMgr_driver
sceMgr_driver_949CAC22:
```
It represents the beginning of an exported functions, which means this function can called from other modules. These are detected easily because they're stored in a list, in some part of the .rodata section of the module. First line tells the "name" of the function (actually, it's the module name followed by the function's NID — I'll probably explain that in a later section), second one tells the library in which the section was exported (a library is a set of functions and variables inside a module). Third line is just a label, which means the processor can jump here if it encounters a branching or jumping instruction (you'll see later).
```
; Subroutine sub_00000188 - Address 0x00000188
sub_00000188:           ; Refs: 0x0000058C 0x000005D4 0x00000658 0x000006BC
```
This one is quite similar; but it's not an exported function, which means it's only called from the module itself. The function start is determined by the jumps to it with the "jal" instructions, which means if the function is only used as a pointer, or if it's not used, the subroutine start won't be specified. If a part of the .text section seems like it can't be accessed from the previous defined "Subroutine", it probably is a function used only as a pointer.

The "Refs" are the module addresses from where the subroutine (function) is called.


Inside the functions, there are three different elements:
```
loc_00000784:           ; Refs: 0x00000764
```
These are labels, like the sub_* ones, but accessed only from the functions which contains it, and from the addresses listed in "Refs". It's accessed with different instructions than "sub"s (with j or the branching instructions; I'll describe them later).
```
0x00000788: 0x00000000 '....' - nop
```
This is an instruction. First part is its address (compared with the module start address), second part is the 32-bit value describing the instruction (useless, except for fast hexadecimal conversion when a specified number is written in decimal in the instruction description), third part is the string translation of the instruction value (useless), and last one (the - character is just a separator) is the instruction description. I'll describe it later. This one, 'nop', simply does nothing.
 

Then, there are the data sections. These simply contain lines with addresses describing where the data of the line is stored, the data itself, and the string (ASCII) translation of data, with dots for special characters. Then are listed the recognized strings (note it may be uncomplete or wrong: it may contain things which are not stored as strings).