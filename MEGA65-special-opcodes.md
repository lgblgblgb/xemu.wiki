**RESQ** and **RSVQ** opcodes are seems to be **reserved for future use**, and their current behaviour is not defined at all. Otherwise "Q" opcodes operates on **32 bit wide "virtual" register** (**AXYZ**, A being the least significant byte, also called **Q**) and/or memory locations consist of 4 bytes long data. **[...]** and **[...],Z** defines 32 bit addressing (which can be combined for some opcodes with the "**Q**" thing) meaning a zero-page (well, base page) 4 byte long pointer. For "**Q**" + 32 bit addressing, only **[...]** is used not **[...],Z**, since **AXYZ** already uses all available CPU registers, thus it would be problematic to use this construction for anything useful at all.

## NOTES

* these opcodes can be used only if enabled by hypervisor (_$D67D.1_)
* ~these opcodes are unsafe to be used at 1MHz or 2MHz speeds, since atomic execution of prefix+opcodes are **not guaranteed at 6502-timing mode**!~ (this has been changed since then in MEGA65 implementation also in Xemu)
* **FIXME**: what happens if an opcode only supports prefix NEG-NEG but NEG-NEG-NOP is tried to be applied? The whole prefix sequence is ignored, or only the NEG-NEG part is applied?
* It seems for ADCQ/SBCQ, the "D" (decimal flag) is ignored for "Q" data mode, or at least it's a "not defined behaviour". Also it seems there is some oddity with the carry flag (not so clear yet) that carry is set if the unsigned result is greater than $FF, so it's not a real carry in 32-bit sense as "should be" logically?? Probably the opposite on carry flag happens with SBCQ ("borrow"), as with SBC vs ADC on 65xx CPUs.
* Things like "ASLQ" alone means "ASLQ Q" for real, the same way as "ASL A" is usually allowed to be written as only "ASL" by assemblers (though you can write things like ASLQ $nnnn if it's not meant for the accumulator, just for 32 bit data mode the accumulator itself is Q, being AXYZ for real)
* Do not confuse 32 bit addressing (NOP in the prefix, [...] or [...],Z) with 32 bit data (NEG-NEG in prefix, "Q" in name) notions! Though there are some opcodes both can be applied for the same time, though it seems order is important, in this case, only NEG-NEG-NOP is accepted, not the opposite.
* 32 bit addressing uses the "Z" index register, if data is 8 bit (Q opcode). However in case if it's both of 32-bit data (that is, it's a Q-opcode) and 32-bit addressing, this makes no sense, as Z is part of "Q" (AXYZ for real), when it's ignored. UNLESS, if the opcode is RMW (read-modify-write) or LDQ, when it's not a limitation, thus Z is included. (FIXME?)

## The list

About the table:

* **opcode** column: the full opcode with prefix(es). _Assembler writers may want to be sure and warn the user, if the user accidentally creates these sequences, by other means than using the described syntax, which can cause surprising results for them._

* **syntax** column: the recommended assembly syntax. _Note, that things like "ASLQ" (if there is further argument!) may be understood as "ASL Q" as well, just like "ASL" alone can be "ASL A" and vice-versa in many assemblers._

* **Xemu status** column:

  * `MEGA65-RESERVED`: reserved opcode even on MEGA65, not implemented in Xemu either, for sure
  * `MEGA65-ISSUE`: the opcode has problems on MEGA65 or some uncertainity in its behaviour still, not implemented yet in Xemu, because of this
  * `OK`: emulation is implemented in Xemu (in official builds), and - to my best knowledge - there is no issue with the emulated behaviour
  * `WIP`: emulation is work-in-progress and testing in "unofficial" Xemu branches, **probably** does not exist in stable/next Xemu branches/builds.
  * `MAYBE`: emulation is considered complete in at least the "dev" branch but issues can exist still.
  * `-`: empty, there is not work yet, on Xemu side, a TODO item.

* "**A**" (**address**) column:

  * `16`: standard 6502-like addressing with various addressing modes, indicated by "syntax" field, the resulted 16 bit address is routed through the normal CPU address translation
  * `32`: MEGA65-specific 32-bit (28 for real ...) base page (ZP) "pointer", with or without the "Z" register, the resulted 32 bit address is physical address and **not** routed through any address translation

* "**D**" (**data**) column:

  * `RQ`: _**R**ead **Q**uad_, opcode reads 32-bit data quantity
  * `WQ`: _**W**rite **Q**uad_, opcode writes 32-bit data quantity
  * `MQ`: _**M**odify **Q**uad_, opcode is a 32-bit **RMW** (_**r**ead-**m**odify-**w**rite_) opcode, reading (then modifying, without affecting the Q-register) and writing back
  * `rb`: _**R**ead **B**yte_, opcode reads 8-bit data quantity
  * `wb`: _**W**rite **B**yte_, opcode writes 8 bit data quantity
  * `Q`: _**Q**-resister_, opcode does not operate on memory but only on the 32-bit "Q" register (AXYZ) for real


| opcode     | syntax            | Xemu status     | A| D| comments   |
|------------|-------------------|-----------------|--|--|------------|
|   `424201` | `RESQ ($nn,X)`    | MEGA65-RESERVED | -| -| -          |
|   `424205` | `ORQ  $nn`        | WIP             |16|RQ|            |
|   `424206` | `ASLQ $nn`        | -               |16|MQ|            |
|   `42420A` | `ASLQ`            | -               | -| Q|            |
|   `42420D` | `ORQ  $nnnn`      | -               |16|RQ|            |
|   `42420E` | `ASLQ $nnnn`      | -               |16|MQ|            |
|   `424211` | `RESQ ($nn),Y`    | MEGA65-RESERVED | -| -| -          |
|   `424212` | `ORQ  ($nn)`      | -               |16|RQ|            |
| `4242EA12` | `ORQ  [$nn]`      | -               |32|RQ|            |
|     `EA12` | `ORA  [$nn],Z`    | OK              |32|rb|            |
|   `424215` | `RESQ $nn,X`      | MEGA65-RESERVED | -| -| -          |
|   `424216` | `ASLQ $nn,X`      | -               |16|MQ|            |
|   `424219` | `RESQ $nnnn,Y`    | MEGA65-RESERVED | -| -| -          |
|   `42421A` | `INQ`             | MAYBE           | -| Q|            |
|   `42421D` | `RESQ $nnnn,X`    | MEGA65-RESERVED | -| -| -          |
|   `42421E` | `ASLQ $nnnn,X`    | -               |16|MQ|            |
|   `424221` | `RESQ ($nn,X)`    | MEGA65-RESERVED | -| -| -          |
|   `424224` | `BITQ $nn`        | -               |16|RQ|            |
|   `424225` | `ANDQ $nn`        | -               |16|RQ|            |
|   `424226` | `ROLQ $nn`        | -               |16|MQ|            |
|   `42422A` | `ROLQ`            | -               | -| Q|            |
|   `42422C` | `BITQ $nnnn`      | -               |16|RQ|            |
|   `42422D` | `ANDQ $nnnn`      | -               |16|RQ|            |
|   `42422E` | `ROLQ $nnnn`      | -               |16|MQ|            |
|   `424231` | `RESQ ($nn),Y`    | MEGA65-RESERVED | -| -| -          |
|   `424232` | `ANDQ ($nn)`      | -               |16|RQ|            |
| `4242EA32` | `ANDQ [$nn]`      | -               |32|RQ|            |
|     `EA32` | `AND  [$nn],Z`    | OK              |32|rb|            |
|   `424234` | `RESQ $nn,X`      | MEGA65-RESERVED | -| -| -          |
|   `424235` | `RESQ $nn,X`      | MEGA65-RESERVED | -| -| -          |
|   `424236` | `ROLQ $nn,X`      | -               |16|MQ|            |
|   `424239` | `RESQ $nnnn,Y`    | MEGA65-RESERVED | -| -| -          |
|   `42423A` | `DEQ`             | MAYBE           | -| Q|            |
|   `42423C` | `RESQ $nnnn,X`    | MEGA65-RESERVED | -| -| -          |
|   `42423D` | `RESQ $nnnn,X`    | MEGA65-RESERVED | -| -| -          |
|   `42423E` | `ROLQ $nnnn,X`    | -               |16|MQ|            |
|   `424241` | `RESQ ($nn,X)`    | MEGA65-RESERVED | -| -| -          |
|   `424243` | `ASRQ`            | -               | -| Q|            |
|   `424244` | `ASRQ $nn`        | -               |16|MQ|            |
|   `424245` | `EORQ $nn`        | -               |16|RQ|            |
|   `424246` | `LSRQ $nn`        | -               |16|MQ|            |
|   `42424A` | `LSRQ`            | -               | -| Q|            |
|   `42424D` | `EORQ $nnnn`      | -               |16|RQ|            |
|   `42424E` | `LSRQ $nnnn`      | -               |16|MQ|            |
|   `424251` | `RESQ ($nn),Y`    | MEGA65-RESERVED | -| -| -          |
|   `424252` | `EORQ ($nn)`      | -               |16|RQ|            |
| `4242EA52` | `EORQ [$nn]`      | -               |32|RQ|            |
|     `EA52` | `EOR  [$nn],Z`    | OK              |32|rb|            |
|   `424254` | `ASRQ $nn,X`      | -               |16|MQ|            |
|   `424255` | `RESQ $nn,X`      | MEGA65-RESERVED | -| -| -          |
|   `424256` | `LSRQ $nn,X`      | -               |16|MQ|            |
|   `424259` | `RESQ $nnnn,Y`    | MEGA65-RESERVED | -| -| -          |
|   `42425D` | `RESQ $nnnn,X`    | MEGA65-RESERVED | -| -| -          |
|   `42425E` | `LSRQ $nnnn,X`    | -               |16|MQ|            |
|   `424261` | `RESQ ($nn,X)`    | MEGA65-RESERVED | -| -| -          |
|   `424265` | `ADCQ $nn`        | -               |16|RQ|            |
|   `424266` | `RORQ $nn`        | -               |16|MQ|            |
|   `42426A` | `RORQ`            | -               | -| Q|            |
|   `42426D` | `ADCQ $nnnn`      | -               |16|RQ|            |
|   `42426E` | `RORQ $nnnn`      | -               |16|MQ|            |
|   `424271` | `RESQ ($nn),Y`    | MEGA65-RESERVED | -| -| -          |
|   `424272` | `ADCQ ($nn)`      | -               |16|RQ|            |
| `4242EA72` | `ADCQ [$nn]`      | -               |32|RQ|            |
|     `EA72` | `ADC  [$nn],Z`    | OK              |32|rb|            |
|   `424275` | `RESQ $nn,X`      | MEGA65-RESERVED | -| -| -          |
|   `424276` | `RORQ $nn,X`      | -               |16|MQ|            |
|   `424279` | `RESQ $nnnn,Y`    | MEGA65-RESERVED | -| -| -          |
|   `42427D` | `RESQ $nnnn,X`    | MEGA65-RESERVED | -| -| -          |
|   `42427E` | `RORQ $nnnn,X`    | -               |16|MQ|            |
|   `424281` | `RSVQ ($nn,X)`    | MEGA65-RESERVED | -| -| -          |
|   `424282` | `RSVQ ($nn,SP),Y` | MEGA65-RESERVED | -| -| -          |
|   `424285` | `STQ  $nn`        | -               |16|WQ|            |
|   `42428D` | `STQ  $nnnn`      | -               |16|WQ|            |
|   `424291` | `RSVQ ($nn),Y`    | MEGA65-RESERVED | -| -| -          |
|   `424292` | `STQ  ($nn)`      | -               |16|WQ|            |
| `4242EA92` | `STQ  [$nn]`      | -               |32|WQ|            |
|     `EA92` | `STA  [$nn],Z`    | OK              |32|wb|            |
|   `424295` | `RSVQ $nn,X`      | MEGA65-RESERVED | -| -| -          |
|   `424299` | `RSVQ $nnnn,Y`    | MEGA65-RESERVED | -| -| -          |
|   `42429D` | `RSVQ $nnnn,X`    | MEGA65-RESERVED | -| -| -          |
|   `4242A1` | `RSVQ ($nn,X)`    | MEGA65-RESERVED | -| -| -          |
|   `4242A5` | `LDQ  $nn`        | WIP             |16|RQ|            |
|   `4242AD` | `LDQ  $nnnn`      | WIP             |16|RQ|            |
|   `4242B1` | `LDQ  ($nn),Y`    | -               |16|RQ|            |
|   `4242B2` | `LDQ  ($nn)`      | -               |16|RQ|            |
| `4242EAB2` | `LDQ  [$nn]`      | -               |32|RQ|            |
|     `EAB2` | `LDA  [$nn],Z`    | OK              |32|rb|            |
|   `4242B5` | `LDQ  $nn,X`      | -               |16|RQ|            |
|   `4242B9` | `LDQ  $nnnn,Y`    | -               |16|RQ|            |
|   `4242BD` | `LDQ  $nnnn,X`    | -               |16|RQ|            |
|   `4242C1` | `RSVQ ($nn,X)`    | MEGA65-RESERVED | -| -| -          |
|   `4242C5` | `CMPQ $nn`        | -               |16|RQ|            |
|   `4242C6` | `DEQ  $nn`        | -               |16|MQ|            |
|   `4242CD` | `CMPQ $nnnn`      | -               |16|RQ|            |
|   `4242CE` | `DEQ  $nnnn`      | -               |16|MQ|            |
|   `4242D1` | `RSVQ ($nn),Y`    | MEGA65-RESERVED | -| -| -          |
|   `4242D2` | `CMPQ ($nn)`      | -               |16|RQ|            |
| `4242EAD2` | `CMPQ [$nn]`      | -               |32|RQ|            |
|     `EAD2` | `CMP  [$nn],Z`    | OK              |32|rb|            |
|   `4242D5` | `RSVQ $nn,X`      | MEGA65-RESERVED | -| -| -          |
|   `4242D6` | `DEQ  $nn,X`      | -               |16|MQ|            |
|   `4242D9` | `RSVQ $nnnn,Y`    | MEGA65-RESERVED | -| -| -          |
|   `4242DD` | `RSVQ $nnnn,X`    | MEGA65-RESERVED | -| -| -          |
|   `4242DE` | `DEQ  $nnnn,X`    | -               |16|MQ|            |
|   `4242E1` | `RSVQ ($nn,X)`    | MEGA65-RESERVED | -| -| -          |
|   `4242E2` | `LDQ  ($nn,SP),Y` | -               |16|RQ|            |
|   `4242E5` | `SBCQ $nn`        | -               |16|RQ|            |
|   `4242E6` | `INQ  $nn`        | -               |16|MQ|            |
|   `4242ED` | `SBCQ $nnnn`      | -               |16|RQ|            |
|   `4242EE` | `INQ  $nnnn`      | -               |16|MQ|            |
|   `4242F1` | `RSVQ ($nn),Y`    | MEGA65-RESERVED | -| -| -          |
|   `4242F2` | `SBCQ ($nn)`      | -               |16|RQ|            |
| `4242EAF2` | `SBCQ [$nn]`      | -               |32|RQ|            |
|     `EAF2` | `SBC  [$nn],Z`    | OK              |32|rb|            |
|   `4242F5` | `RSVQ $nn,X`      | MEGA65-RESERVED | -| -| -          |
|   `4242F6` | `INQ  $nn,X`      | -               |16|MQ|            |
|   `4242F9` | `RSVQ $nnnn,Y`    | MEGA65-RESERVED | -| -| -          |
|   `4242FD` | `RSVQ $nnnn,X`    | MEGA65-RESERVED | -| -| -          |
|   `4242FE` | `INQ  $nnnn,X`    | -               |16|MQ|            |
