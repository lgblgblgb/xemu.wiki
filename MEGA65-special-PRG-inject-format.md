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
| word    | length of the section data **- 1**                   |
| word    | bank number (ie in this context: 64K block number)   |
| word    | offset of the section                                |
| n bytes | data, size is "length of the section data" (1...65536) |

As we can see, data cannot cross 64K boundaries, there must be multiple sections to overcome this limitation. The length information have a shifted meaning, ie `0` length means `1`, and `$FFFF` length means a full 64K (`$10000` bytes). Note, that **not all sections uses all the section header fields in the same way or at all**.

### Type of sections

| type-ID | Description|
|---------|------------|
| `$0000` | Run section, specifies address to start execution. Must be the last section! Bank is ignored and always zero. Offset is used to jump there. Section data is ignored. Processing of the special-formatted-PRG file is stopped after this section |
| `$0001` | Data, used to fill memory |
