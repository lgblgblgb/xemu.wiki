# Xemu snapshot format definition

Xemu snapshot has a "standard skeleton" should be the same for every emulators, but of course it does not mean that a VIC-20 emulator can load a snapshot taken from a C65 :) This "skeleton" format is called "framing", and it divides the file into "blocks". The file itself does not have a "file level" header for identification, but there is a block level value for this. Since the first block of a file must be the "ident block", it almost the same. Other blocks in the snapshot though may vary depending on the emulator saved the snapshot.

Each block has the two parts: header and data. Header is the same structure for all blocks in the file. Interpretation of the data part is up to the emulator target and block purpose though.

## Warnings and definitions

**Definitions**: `BE32` means big-endian 32 bit machine word, so you can imagine `BE16` and `BE64` too. The format uses a fixed endian, to be able to have portable snapshot files between architectures with different byte order.

**Warning**: I am sure, the exact format will change, especially the block data payloads. The current goal is to have some "barely working" snapshot feature without too much precise state save/restore. Later more and more info should be added. Generally, you can't expect the emulator to be able to load snapshot taken with a previous version, since it's in early development stage. Later, the version information can be used to support older (but not very old ...) versions to be handled as well, though, if the format and the emulator is mature enough. 

## Block headers

**All** blocks in the file has the following header:

Header offs | Size | Field | Comments
------------|------|-------|----------
+0 | 8 bytes | block-framing-id | the ASCII values of "XemuSnap" without quotes and NUL terminator
+8 | BE32  | framing-version  | version of framing, must use the current version, in **all** blocks, this version number only changes, if block header specification changes in the future
+12 | BE32 | block-flags | block flags, currently all bits should be zero (in the future bit-0 will signal compressed block payload. loader must refuse block/file with unknown bits (to it) set to '1'
+16 | BE32 | block-version | version of the block data payload interpretation (not the framing) for the given block!
+20 | BE32 | header-size | size of the header of the current block
+24 | BE32 | data-size | size of the data payload of the current block
+28 | ? bytes | block-identify | the identify of the block as ASCII string, without NUL terminator. Its size is calculated with subtracting the fixed size part of the header from the header-size field. This field identifies the purpose of the block.

After the header, data payload follows, in size specified by "data-size" in the header (can be zero, if the block type allows it). The interpretation of data payload is the task of the emulator which uses the given block type, which is identified by the "block-identify" **and** "block-version" fields together. Usually it's expected, that a given block has some well defined (or calculateable, etc) "data-size".

## Block of Ident

There is one strict format level rule though: the first block must be the `Ident block`, to help the emulator to decide if it is its format or not. This block has - of course - the standard block header, with block-identify field with the value of `Ident` (non-NUL terminated ASCII values). The current block-version is zero, and data payload of this block must be:

Size | Field | Comments
-----|-------|----------
BE64 | time | 64 bit Unix timestamp of the creation of the snapshot
? bytes | emulator | the target emulator name, which should use this file, as **NUL-terminated** ASCIIZ string
? bytes | comment  | up to 1024 bytes of **NUL-terminated** UTF-8 ASCIIZ string with any user comment

## Reading blocks

The snapshot file is divided into blocks, no other extra information can be at the end "outside of any block". However, for future purposes, it's supported to append more snapshot files together. That is, in case of an Ident block other than the very first (or at the end of file) the parsing must end, currently.

## 65xx-like CPU state block

Current block-version is 0. Block-ident string is "CPU:65xx". Data payload format is (data-size must reflect the described structure):

type | name | comment
-----|------|-------
byte | cpu  | cpu identifier: 0=NMOS 6502, 1=CMOS 65C02, 2=65CE02/4510
byte | PCL  | low byte of PC value of the CPU
byte | PCH  | high byte of PC value of the CPU
byte | A    | Accumlator of the CPU
byte | X    | X-register of the CPU
byte | Y    | Y-register of the CPU
byte | S    | stack pointer of the CPU
byte | P    | flags of the CPU
byte | IRQ  | IRQ input info
byte | NMI  | NMI input info

If CPU is "2", it continues as:

type | name | comment
-----|------|---------
byte | Z    | Z register
byte | B    | base-page
byte | SPHI | stack-page
byte | noIRQ-MAP  | IRQ is forbidden because of MAP opcode (if non-zero)
byte | noIRQ-CYC1 | IRQ is forbidden because of previous 1 cycle length opcode (if non-zero)

## Memory content block

General purpose memory content block. Data payload is simply two BE32s describing some information (up to the given emulator), then the data bytes. Of course, data-size must reflect the 2xBE32+data size together. Ident string is "MemoryContent". Current version is 0. There can be more memory content blocks in the file.

## Other blocks

Surely, it's not enough to encode the state of an emulator, but other block types are too emulator specific to give a cross-emulation description of them.