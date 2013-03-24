Here is the modules list sorted by size. This should help you to pick one to work on it, or to see the project's status.

For a more up-to-date info on modules being worked on, see the [repo's branches](https://github.com/uofw/uofw/branches).

Size is calculated using approximatively the last instruction address which isn't an import.

### Confirmed working modules

* syscon.prx (0x044C8)
* ctrl.prx (0x021A8)
* led.prx (0x00B24)
* systimer.prx (0x0095C)

### Running modules with no issues detected, as far as the modules were tested

* me_wrapper.prx (0x02268)
* codec_01g.prx (0x00C30)

### Running modules with issues

* usersystemlib.prx (0x0091C) - randomly crashing when using the web browser.

### Modules not working at all (crashing during boot or entirely unfunctional)

* iofilemgr.prx (0x05DC4)
* ge.prx (0x05CC8)
* interruptman.prx (0x032B0)
* audio.prx (0x02DDC) - freezes as soon as a sound is played
* exceptionman.prx (0x00C1C)

### Modules being worked on

* power_01g.prx (0x05EE8)
* psheet.prx (0x023C4)
* memlmd_01g.prx (0x01F00)
* libaac.prx (0x01464)
* clockgen.prx (0x006D0)
