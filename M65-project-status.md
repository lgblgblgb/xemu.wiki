Feature    | Status | Comments
-----------|--------|----------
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
M65 internal 28-bit linear addresses | **DONE**
I/O mapping|**INCOMPLETE**|No distinct areas in MB=$FF for different I/O modes
Slow RAM area|**UNKNOWN**|I have not enough information how "ROM/RAM shadowing" works exactly, the current implementation **seems** allow kickstart to load C65 ROM by itself, and boot into C65 mode though
CPU speed control|**MISSING**|C65 CPU speed is supported only, with the exception of "average" slow-down for C64 mode
CIA speed/clock|**UNKNOWN**|Not enough information what clock "CIA" (actually part of 4510) gets in different CPU clock modes. Also affects the C65 emulator.
DMAgic|**PARTLY DONE**|Supports for M65 full memory map. MIX/SWAP special operations can be wrong! No emulator control over long DMA operation. Unknown, if DMA operation can be "paused" in case of IRQ/NMI/possible hypervisor trap. May afffect the C65 emulator as well.