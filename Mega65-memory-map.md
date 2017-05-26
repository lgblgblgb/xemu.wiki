M65 "internally" (for the programmer too, if linear addressing opcodes are used, DMA, or MAP'ed) uses 28 bit addresses (that is, 256MB of address space). C65 uses 20 bits (1MB of address space), the first 1Mbyte of these areas have the same meaning. The CPU itself (without the "linear addressing trick") can see only 64Kbyte of memory using 16 bit addresses, which content is composed of different memory regions for real, using the MAP opcode, VIC-3 (well, VIC-4) register $30 "mapping bits" and the state of the "C64-style CPU port". The purpose of this page would be to document the exact memory map without too much details (not here at least) on the actual I/O space layout etc. The rule: 256MB must be covered with information exactly :-D

* $0000000 - $0000001 - Same as $00/$01 on C64 (CPU port)
  * FIXME: can DMA access these for reading/writing, or only the CPU (it's interesting question for writing at least)?
  * FIXME: Is VIC-IV is unable to use it (not so much sense ...) for reading or it will access "the RAM behind", as it would be on the C64 (where ugly hacks like sprite-sprite collusion can be used to "read" the memory content "behind" the CPU port itself) ?
* $0000002 - $000FFFF - C64 ~64KB RAM. Zero wait states. VIC-IV can see this.
* $0010000 - $001F7FF - 62KB. C65 2nd 64KB RAM. Zero wait states. VIC-IV can see this.
* $001F800 - $001FFFF - First two 2KB of colour RAM (on C65 that's all). 1 wait state. VIC-IV can see this only for colour information, so don't try putting character sets or bitmap data there.
  * NOTE: On C65 this is the "true" colour RAM (mapped to I/O area as well)
  * NOTE: On M65, it's only the first 2K of a larger colour RAM (see at $FF80000)
  * NOTE/FIXME: On C65 it may be possible to use this area by VIC-III for other purpose than colour RAM if you don't need colour information fetched, etc (it seems, that is not possible with M65 though!)
* $0020000 - $003FFFF - 128KB C65 "ROM". Zero wait states. VIC-IV can't see this. Really a RAM! You can replace the contents.  Think of it as like fastram on an Amiga.
  * NOTE: there is a bit to signal if "ROM" is writeable or not
* $0040000 - $00FFFFF - **UNUSED?**
  * NOTE: on C65 this area can be accessed (MAP'ing, DMA'ing), but there is nothing there too much (? I guess)
  * NOTE: it would be nice to allow to have something here which can used then by "standard C65" stuffs as well, without the M65 specific linear addressing or the "extended MAP" method, that is even usable by "only" C65 software then if run on M65

**End of C65 addressing space**

* $0100000 - $7FFFFFF - **UNUSED?**
* $8000000 - $FEFFFFF - "Slow RAM", 127MB of DDR RAM, well it will be when I get the DDR controller working. VIC-IV can't see this. yet.
* $FF7Exxx VIC-IV CHARROM write area
  * This is a "WOM" (Write-Only memory) like entity, you can write, but can't read (VIC-IV can read, not the CPU)
  * It's the place what VIC-IV reads for real when VIC-II (and III) would read the "character ROM" (and not RAM)
* $FF80000 - $FF8FFFF - 64KB colour RAM. 1 wait state. VIC-IV can see this only for colour information.
  * NOTE: the first 2K of this area is also mapped (for C65) to $001F800 - $001FFFF
  * NOTE: the first 1K is also mapped (for C64) to the usual I/O area place
  * NOTE: the second 1K is also mapped to the "usual" I/O space optionally (on C65) "covering" even the CIAs then (giving 2K of colour RAM from $D800 in the I/O space)
  * FIXME: Other resources mentions "only" 32KB of colour RAM
* $FFBF000 - $FFBFFFF : DEBUG allow writing directly to the bitplane data buffer.  Will be removed in production.
* $FFC00A0 45GS10 slowram wait-states (write-only)
* $FFD0xxx - I/O area for C64 I/O mode
* $FFD1xxx - I/O area for C65 I/O mode
* $FFD2xxx - **UNUSED?** - that is maybe invalid I/O mode
* $FFD3xxx - I/O area for M65 I/O mode
  * NOTE: these areas actually the "classic" I/O areas, can be found on C64 too at $D000. Based on the actual I/O mode, and if enabled at all, the "proper" one can be seen by the CPU at $D000, as it is the case with C64 (and C65) too
* $FFD6000 - $FFD61FF SD-card I/O buffer
  * seems to be always here, while on I/O area can be only found, if mapped
* $FFDE800 - $FFDEFFF Ethernet RX buffer (read only)
* $FFDE800 - $FFDEFFF Ethernet TX buffer (write only)
  * NOTE: shared for RX/TX as RX is read-only and TX is write-only
* $FFF0000 - $FFF0FFF - CPU far call stack (512x8 byte entries)
* $FFF8000 - $FFFBFFF 16KB Kickstart/hypervisor ROM
  * $FFF8000  Hypervisor entry point when $D67F is written
  * NOTE: entering hypervisor mode causes that this memory area is MAPped to the CPU addresses $8000-$BFFF
  * NOTE/FIXME: As far as I know, this memory area cannot be accessed even here at all, if CPU is not in hypervisor mode