Welcome to **uOFW** - the project of reverse engineering the entire PSP kernel. 

## Introduction

Its purpose is to provide an entirely free and open-source PSP firmware, based on the official one, so we can fully understand how the PSP works, and so we can do whatever we want with it.

Our goal is not to improve the current firmware. Instead, we aim to create a 100% vanilla firmware on which some other project could base his work on to make his own modifications.

## Getting Started

### Prerequisites

As the PSP uses a MIPS processor, we reverse engineer code compiled into the MIPS Assembly Language. Check out [this page](https://github.com/uofw/uofw/wiki/MIPS) for useful information about MIPS.

### Get the documentation

A doxygen documentation can be found [right here](http://uofw.github.com/uofw/). It is generated automatically after a change was committed to the _master_ branch.
The documentation is intended for developers using the PSP SCE API.

A general documentation about the PSP system, its hardware components and its system software can be 
found [here](https://github.com/uofw/upspd).

### Contributing to the project

If you wish to contribute to the **uOFW** project, there are some steps to follow.
Note that you don't even need to own a Playstation Portable to work with us.

1. You will need to learn how to reverse a module. Read the [reverse-engineering tutorial](https://github.com/uofw/uofw/wiki/Reverse-engineering-tutorial) at least twice.

2. You need to choose a module (of the PSP FW 6.60) to work on. Be careful to pick a small one if it is your first reverse. See the [current modules status](https://github.com/uofw/uofw/wiki/Current-Modules-Status).

3. You are ready to start reversing! Fork the repo and create your own branch so you can put all your work in it. Don't forget to commit your changes frequently. Do not hesitate to ask us on IRC: #uofw on irc.freenode.net (use [this](http://webchat.freenode.net/) if you don't have an IRC client).

Happy reversing!
