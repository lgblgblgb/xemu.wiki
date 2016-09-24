**[Github issues page](https://github.com/lgblgblgb/xemu/issues?q=is%3Aissue+label%3AMEGA65+is%3Aopen)**
**---**
**[[M65 project log]]**

## Hardware emulation features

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
M65 boot test (original SD image)| **PASSING** |
M65 internal 28-bit linear addresses | **DONE** | However it can be optimized later for speed
I/O mapping|**INCOMPLETE**|No distinct areas in MB=$FF for different I/O modes
Slow RAM area|**UNKNOWN**|I have not enough information how "ROM/RAM shadowing" works exactly, the current implementation **seems** allow kickstart to load C65 ROM by itself, and boot into C65 mode though
CPU speed control|**MISSING**|C65 CPU speed is supported only, with the exception of "average" slow-down for C64 mode
CIA speed/clock|**UNKNOWN**|Not enough information what clock "CIA" (actually part of 4510) gets in different CPU clock modes. Also affects the C65 emulator.
CIA emulation|**PRIMITIVE**|Only sufficient for IRQ generation (primarily for C64 mode) and KBD scan, NMI is totally missing for example 
DMAgic|**PARTLY DONE**|Supports for M65 full memory map. MIX/SWAP special operations can be wrong! No emulator control over long DMA operation. Unknown, if DMA operation can be "paused" in case of IRQ/NMI/possible hypervisor trap. May afffect the C65 emulator as well.
SID/audio|**INCOMPLETE**|SIDs are emulated with the `webSID` project code base, but sync is totally wrong, so the result is kinda of well ... "interesting"
Generic VIC features|**INCOMPLETE**|Frame-based emulation, no border is emulated, max of 200 lines, max of 640 pixels per scanlines. Ugly hack for "raster bars" can be seen somewhat with background colour buffer stored
VIC-2 features|**INCOMPLETE**|No MCM, ECM modes, address mapping of 16K VIC bank is incomplete (the "also ROM" banks)
VIC-3 bitplane modes|**INCOMPLETE**|Supported (320*200/256 colour mode works with 8 bitplanes), however interlacing etc is not supported, Sprites+bitplane modes are totally untested, bitplane mode with hardware attributes is not supported
VIC-4 16 bit text mode|**TODO**|Merely enough to show boot logo and KS screen
VIC-4 advanced sprites|**TODO**|
Ethernet|**TODO**|Hard to do, or must be done in an OS-specific way, maybe Windows cannot be supported (by me ...)
D81 mounting|**DONE/TESTING**|
SD card read access|**DONE**|However no BUSY-state, it's "ready" with no emulated CPU time passed
SD card write access|**TODO**|
F011 read|**WORKS/TESTING**|
F011 **write**|**PROBLEMS**|C65 emulator works, M65 doesn't so much. However the real M65 has issues here as well.

## Emulator specific features

Feature    | Status | Comments
-----------|--------|----------


## Compatibility tests

Software   | Status | Comments
-----------|--------|----------
Kickstart booting | **WORKS** | Missing scanline-based and border emulation won't show the "stripped border" though during the SD card init
C65 ROM           | **WORKS** |
Raster65          | **AWFUL**  | Missing scaling/scrolling features, no faster CPU emulation, very slow, etc
GEOS              | **FAILING** |  Hangs on disk I/O even with the C65/M65 specific drivers for KERNAL
Synthmark64       | **WORKS** | However the result may or may not correct even for C64 mode default settings
Bouldermark       | **AWFUL** | Works, but the display is totally wrong, even missing VIC-II features, etc.
