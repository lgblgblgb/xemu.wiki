**[Github issues page](https://github.com/lgblgblgb/xemu/issues?q=is%3Aissue+label%3AMEGA65+is%3Aopen)**

Feature    | Status | Comments
-----------|--------|----------
**HARDWARE FEATURES**||
Full 65CE02 CPU opcode set | **DONE** | 6502/65C02 (with Z=0) test suite passes, decimal mode test OK
4510/C65 CPU, MAP/EOM over 65CE02 features | **DONE**
4510GS/M65 CPU: 32 bit load/store | **DONE**
4510GS/M65 CPU: 32 bit far call/return | **TODO**
C65 MAP support | **DONE**
M65 MAP extensions | **DONE** | Should be tested, checked
C65 VIC-3 $30 ROM mapping | **DONE**
M65 hypervisor memory mapping | **DONE** | Hypervisor memory can be only accessed in hypervisor mode even with flat 32 addressing
M65 hypervisor state save/restore | **ALMOST DONE?** | Should be tested, maybe not fully complete!
M65 hypervisor trapping | **MAYBE DONE** | Checking for all possibilities should be done!
M65 boot test (original SD image)| **PASSING** | Though some minor issues with charrom load
M65 internal 28-bit linear addresses | **DONE**
I/O mapping|**INCOMPLETE**|No distinct areas in MB=$FF for different I/O modes
Slow RAM area|**UNKNOWN**|I have not enough information how "ROM/RAM shadowing" works exactly, the current implementation **seems** allow kickstart to load C65 ROM by itself, and boot into C65 mode though
CPU speed control|**MISSING**|C65 CPU speed is supported only, with the exception of "average" slow-down for C64 mode
CIA speed/clock|**UNKNOWN**|Not enough information what clock "CIA" (actually part of 4510) gets in different CPU clock modes. Also affects the C65 emulator.
CIA emulation|**PRIMITIVE**|Only sufficient for IRQ generation (primarily for C64 mode) and KBD scan, NMI is totally missing for example 
DMAgic|**PARTLY DONE**|Supports for M65 full memory map. MIX/SWAP special operations can be wrong! No emulator control over long DMA operation. Unknown, if DMA operation can be "paused" in case of IRQ/NMI/possible hypervisor trap. May afffect the C65 emulator as well.
SID/audio|**INCOMPLETE**|SIDs are emulated with the `webSID` project code base, but sync is totally wrong, so the result is kinda of well ... "interesting"
Generic VIC features|**INCOMPLETE**|Frame-based emulation, no border is emulated, max of 200 lines, max of 640 pixels per scanlines
VIC-2 features|**INCOMPLETE**|No MCM, ECM modes, address mapping of 16K VIC bank is incomplete (the "also ROM" banks)
VIC-3 bitplane modes|**INCOMPLETE**|Supported (320*200/256 colour mode works with 8 bitplanes), however interlacing etc is not supported, Sprites+bitplane modes are totally untested, bitplane mode with hardware attributes is not supported
VIC-4 16 bit text mode|**TODO**|Currently only a hack exists to "skip" every second bytes
VIC-4 advanced sprites|**TODO**|
Ethernet|**TODO**|
D81 mounting|**TODO**|
SD card read access|**DONE**|
SD card write access|**TODO**|
F011 read|**HACKY**|Only the C65 emulator does yet, no SWAP bit (do we really need this?)
F011 **write**|**HACKY**|Only the C65 emulator, more tests needed as well to see if it's correct (no D81 corruption). Currently even real M65 has problems with this, my work on C65 seems to be about working!
