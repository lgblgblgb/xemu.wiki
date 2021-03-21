# PRG injection

The 'inject prg' feature is designed to quickly load a PRG file as it would be a simple `LOAD` and auto-`RUN` combined. It's can be requested by the command line option `-prg` or via the context-UI-menu.

However this document now is about a special variant of it, designed for software development for MEGA65 using Xemu/MEGA65 emulator. It uses the same command line option (or the context-menu activation), Xemu decides about the "special" format based on the content of the PRG file.

## Format

### Header

Like a real PRG, the two first bytes should be the load address. In case of the special format, it's restricted to have two different load address, either `$801` to denote that C64 mode is requested, or `$2001` for C65 mode. This is about the same as the normal case of PRG file, the difference is after it. After the two bytes (a word) of "mode selector", there must be 5 bytes of zero. This distinguish a normal PRG file from the special format. After this, one or more **sections** follows, each have its own simple header.

### Section header

| size    | description                                          |
|---------|------------------------------------------------------|
| 4 bytes | magic bytes, the string Xemu! in ASCII               |
| word    | type of the section aka type-ID                      |
| word    | length of the section data                           |
| word    | bank number (ie in this context: 64K block number)   |
| word    | offset of the section                                |
| n bytes | data, size is "length of the section data" **PLUS ONE** (1...65536) |

Data/fill/etc cannot cross 64K boundaries, there must be multiple sections to overcome this limitation. The length information have a shifted meaning, ie `0` length means `1`, and `$FFFF` length means a full 64K (`$10000` bytes). Note, that **not all sections uses all the section header fields in the same way or at all**.

Memory addresses composed from bank number (ie: 64K slice of memory) and offset means the physical memory map of MEGA65. Thus, `bank=0` + `offset $D000` is always RAM, there is no notion that "I/O is mapped there" since that's only a consequence of memory banking already.

Note, that bank 2 and 3 are the ROM. You can overwrite it, however, your program won't be able to do that! It's your task then, to remove ROM protection if you really want to modify ROM as your own too.

In theory you can also modify any part of MEGA65 memory map, even I/O area with the MEGA65 "high address" location of that regions, if you really want.

Processing of sections are done in order in the file, you can even re-write the same area twice, or more.

### Type of sections

| type-ID | Description|
|---------|------------|
| `$0000` | Run section, specifies address to start execution. Must be the last section! Bank is ignored and always zero. Offset is used to jump there. Length word must be zero, ie meaning length of 1. Section data must be a byte: zero to disable interrupts before jump, or non-zero to not bother it. Processing of the special-formatted-PRG file is stopped after this section. If offset is zero, no jump will be performed it can be used to denote a "fill memory only" kind of operation. |
| `$0001` | Data, used to put data into memory, "Data" describes the memory layout must be copied into the memory. |
| `$0002` | Initialize memory region (ie: fill) with a byte (described by "data"). Length must be zero (ie meaning ONE) which holds the filler byte. |
