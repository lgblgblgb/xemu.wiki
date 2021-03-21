# PRG injection

The 'inject prg' feature is designed to quickly load a PRG file as it would be a simple `LOAD` and auto-`RUN` combined. It's can be requested by the command line option `-prg` or via the context-UI-menu.

However this document now is about a special variant of it, designed for software development for MEGA65 using Xemu/MEGA65 emulator. It uses the same command line option (or the context-menu activation), Xemu decides about the "special" format based on the content of the PRG file.

## Format

### Header

To easy emulation task not to invent a totally new code path, this special formatted "fake" PRG file has a very strict construction to be able to be recognized as such. Exactly these two formats are supported only being the first bytes of the file:

`$01 $08 $00 $00 $00 $00 $00 $58 $65 $6d $75 $2f $4d $45 $47 $41 $36 $35`

`$01 $20 $00 $00 $00 $00 $00 $58 $65 $6d $75 $2f $4d $45 $47 $41 $36 $35`

The first version causes RESET into C64 mode, and then process the file, the second for the default C65 mode. Any other file header causes Xemu to treat the PRG file as a straight PRG file (like even a C64 ...), not this special formatted one! The first two bytes of "load address" here is not a real load address any more, just to help to distinguish the mode (C64/C65) needed.

After this header, one or more sections follows, each section has a section header, and at least one (or more) bytes of data for the section. All sections have the very same section header format, however the section header fields can mean different thing for different type of sections.

### Section header

(word = 16 bits long unsigned value, long-word = 28 bits - 4 highest bits are ignored - long unsigned value, both are in C64-native byte order)

| size       | description                                          |
|------------|------------------------------------------------------|
| 4 bytes    | magic bytes, `$58 $65 $6D $75 $21`                   |
| word       | type of the section aka type-ID                      |
| long-word  | length of the section data, **cannot be zero**       |
| long-word  | offset of the section in memory (starting address)   |
| n bytes    | data, size is "length of the section data"           |

Note, that **not all sections uses all the section header fields in the same way or at all**.

Addresses are meant in MEGA65 physical address. Example: $0000D000 does not mean "I/O is mapped there" since that's only a consequence of memory banking already, and not physical addresses.

Note, that memory region `$00020000` - `$0003FFFF` is the ROM. You can overwrite it here, however, your program won't be able to do that! It's your task then, to remove ROM protection if you really want to modify ROM as your own too.

In theory you can also modify any part of MEGA65 memory map, even I/O area with the MEGA65 "high address" location of that regions, if you really want.

Processing of sections are done in order in the file, you can even re-write the same area twice, or more.

### Type of sections

| type-ID | Description|
|---------|------------|
| `$0000` | Run section, specifies address to start execution. Must be the last section! Only the low 16 bits of offset used, and in this very case, the actual mapping of emulated machine **counts**. Length word must be **one** meaning one section data byte which means: zero to disable interrupts before jump, or non-zero to not bother it. Processing of the special-formatted-PRG file is stopped after this section. If offset is zero, no jump will be performed it can be used to denote a "fill/copy memory only" kind of operation without actual execution. Every file must have a type-0 section, at the end. |
| `$0001` | Data, used to put data into memory, "Data" describes the memory layout must be copied into the memory. |
| `$0002` | Initialize memory region (ie: fill) with a byte (described by "data"). Length must be ONE which holds the filler byte. |
