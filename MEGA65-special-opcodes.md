**RESQ** and **RSVQ** opcodes are seems to be **reserved for future use**, and their current behaviour is not defined at all. Otherwise "Q" opcodes operates on **32 bit wide "virtual" register** (**AXYZ**, A being the least significant byte, also called **Q**) and/or memory locations consist of 4 bytes long data. **[...]** and **[...],Z** defines 32 bit addressing (which can be combined for some opcodes with the "**Q**" thing) meaning a zero-page (well, base page) 4 byte long pointer. For "**Q**" + 32 bit addressing, only **[...]** is used not **[...],Z**, since **AXYZ** already uses all available CPU registers, thus it would be problematic to use this construction for anything useful at all.

## NOTES

* these opcodes can be used only if enabled by hypervisor (_$D67D.1_)
* ~these opcodes are unsafe to be used at 1MHz or 2MHz speeds, since atomic execution of prefix+opcodes are **not guaranteed at 6502-timing mode**!~ (this has been changed since then in MEGA65 implementation also in Xemu)
* **FIXME**: what happens if an opcode only supports prefix NEG-NEG but NEG-NEG-NOP is tried to be applied? The whole prefix sequence is ignored, or only the NEG-NEG part is applied?
* It seems for ADC/SBC, the "D" (decimal flag) is ignored for "Q" data mode, or at least it's a "not defined behaviour"
* Things like "ASLQ" alone means "ASLQ Q" for real, the same way as "ASL A" is usually allowed to be written as only "ASL" by assemblers (though you can write things like ASL $nnnn if it's not meant for the accumulator, just for 32 bit data mode the accumulator itself is Q, being AXYZ for real)
* Do not confuse 32 bit addressing (NOP in the prefix, [...] or [...],Z) with 32 bit data (NEG-NEG in prefix, "Q" in name) notions! Though there are some opcodes both can be applied for the same time, though it seems order is important, in this case, only NEG-NEG-NOP is accepted, not the opposite.

## The list (with comments and Xemu status - not in public branch yet!)

      424201   RESQ ($nn,X)		MEGA65-RESERVED

      424205   ORQ  $nn			implemented, TEST-IT

      424206   ASLQ $nn

      42420A   ASLQ

      42420D   ORQ  $nnnn

      42420E   ASLQ $nnnn

      424211   RESQ ($nn),Y		MEGA65-RESERVED

      424212   ORQ  ($nn)
    4242EA12   ORQ  [$nn]
        EA12   ORA  [$nn],Z		implemented

      424215   RESQ $nn,X		MEGA65-RESERVED

      424216   ASLQ $nn,X

      424219   RESQ $nnnn,Y		MEGA65-RESERVED

      42421A   INQ			implemented, TEST-IT

      42421D   RESQ $nnnn,X		MEGA65-RESERVED

      42421E   ASLQ $nnnn,X

      424221   RESQ ($nn,X)		MEGA65-RESERVED

      424224   BITQ $nn

      424225   ANDQ $nn

      424226   ROLQ $nn

      42422A   ROLQ

      42422C   BITQ $nnnn

      42422D   ANDQ $nnnn

      42422E   ROLQ $nnnn

      424231   RESQ ($nn),Y		MEGA65-RESERVED

      424232   ANDQ ($nn)
    4242EA32   ANDQ [$nn]
        EA32   AND  [$nn],Z		implemented

      424234   RESQ $nn,X		MEGA65-RESERVED

      424235   RESQ $nn,X		MEGA65-RESERVED

      424236   ROLQ $nn,X

      424239   RESQ $nnnn,Y		MEGA65-RESERVED

      42423A   DEQ			implemented, TEST-IT

      42423C   RESQ $nnnn,X		MEGA65-RESERVED

      42423D   RESQ $nnnn,X		MEGA65-RESERVED

      42423E   ROLQ $nnnn,X

      424241   RESQ ($nn,X)		MEGA65-RESERVED

      424243   ASRQ

      424244   ASRQ $nn

      424245   EORQ $nn

      424246   LSRQ $nn

      42424A   LSRQ

      42424D   EORQ $nnnn

      42424E   LSRQ $nnnn

      424251   RESQ ($nn),Y		MEGA65-RESERVED

      424252   EORQ ($nn)
    4242EA52   EORQ [$nn]
        EA52   EOR  [$nn],Z		implemented

      424254   ASRQ $nn,X

      424255   RESQ $nn,X		MEGA65-RESERVED

      424256   LSRQ $nn,X

      424259   RESQ $nnnn,Y		MEGA65-RESERVED

      42425D   RESQ $nnnn,X		MEGA65-RESERVED

      42425E   LSRQ $nnnn,X

      424261   RESQ ($nn,X)		MEGA65-RESERVED

      424265   ADCQ $nn

      424266   RORQ $nn

      42426A   RORQ

      42426D   ADCQ $nnnn

      42426E   RORQ $nnnn

      424271   RESQ ($nn),Y		MEGA65-RESERVED

      424272   ADCQ ($nn)
    4242EA72   ADCQ [$nn]
        EA72   ADC  [$nn],Z		implemented

      424275   RESQ $nn,X		MEGA65-RESERVED

      424276   RORQ $nn,X

      424279   RESQ $nnnn,Y		MEGA65-RESERVED

      42427D   RESQ $nnnn,X		MEGA65-RESERVED

      42427E   RORQ $nnnn,X

      424281   RSVQ ($nn,X)		MEGA65-RESERVED

      424282   RSVQ ($nn,SP),Y		MEGA65-RESERVED

      424285   STQ  $nn

      42428D   STQ  $nnnn

      424291   RSVQ ($nn),Y		MEGA65-RESERVED

      424292   STQ  ($nn)
    4242EA92   STQ  [$nn]
        EA92   STA  [$nn],Z		implemented

      424295   RSVQ $nn,X		MEGA65-RESERVED

      424299   RSVQ $nnnn,Y		MEGA65-RESERVED

      42429D   RSVQ $nnnn,X		MEGA65-RESERVED

      4242A1   RSVQ ($nn,X)		MEGA65-RESERVED

      4242A5   LDQ  $nn

      4242AD   LDQ  $nnnn

      4242B1   LDQ  ($nn),Y

      4242B2   LDQ  ($nn)
    4242EAB2   LDQ  [$nn]
        EAB2   LDA  [$nn],Z		implemented

      4242B5   LDQ  $nn,X

      4242B9   LDQ  $nnnn,Y

      4242BD   LDQ  $nnnn,X

      4242C1   RSVQ ($nn,X)		MEGA65-RESERVED

      4242C5   CMPQ $nn

      4242C6   DEQ  $nn

      4242CD   CMPQ $nnnn

      4242CE   DEQ  $nnnn

      4242D1   RSVQ ($nn),Y		MEGA65-RESERVED

      4242D2   CMPQ ($nn)
    4242EAD2   CMPQ [$nn]
        EAD2   CMP  [$nn],Z		implemented

      4242D5   RSVQ $nn,X		MEGA65-RESERVED

      4242D6   DEQ  $nn,X

      4242D9   RSVQ $nnnn,Y		MEGA65-RESERVED

      4242DD   RSVQ $nnnn,X		MEGA65-RESERVED

      4242DE   DEQ  $nnnn,X

      4242E1   RSVQ ($nn,X)		MEGA65-RESERVED

      4242E2   LDQ  ($nn,SP),Y

      4242E5   SBCQ $nn

      4242E6   INQ  $nn

      4242ED   SBCQ $nnnn

      4242EE   INQ  $nnnn

      4242F1   RSVQ ($nn),Y		MEGA65-RESERVED

      4242F2   SBCQ ($nn)
    4242EAF2   SBCQ [$nn]
        EAF2   SBC  [$nn],Z		implemented

      4242F5   RSVQ $nn,X		MEGA65-RESERVED

      4242F6   INQ  $nn,X

      4242F9   RSVQ $nnnn,Y		MEGA65-RESERVED

      4242FD   RSVQ $nnnn,X		MEGA65-RESERVED

      4242FE   INQ  $nnnn,X


| opcode | syntax | status | comments |
|--------|--------|--------|----------|
|   `424201` | `RESQ ($nn,X)`    | MEGA65-RESERVED | |
|   `424205` | `ORQ  $nn`        | implemented, TEST-IT | |
|   `424206` | `ASLQ $nn`        | - | |
|   `42420A` | `ASLQ`            | - | |
|   `42420D` | `ORQ  $nnnn`      | - | |
|   `42420E` | `ASLQ $nnnn`      | - | |
|   `424211` | `RESQ ($nn),Y`    | MEGA65-RESERVED | |
|   `424212` | `ORQ  ($nn)`      | - | |
| `4242EA12` | `ORQ  [$nn]`      | - | |
|     `EA12` | `ORA  [$nn],Z`    | implemented | |
|   `424215` | `RESQ $nn,X`      | MEGA65-RESERVED | |
|   `424216` | `ASLQ $nn,X`      | - | |
|   `424219` | `RESQ $nnnn,Y`    | MEGA65-RESERVED | |
|   `42421A` | `INQ`            | implemented, TEST-IT | |
|   `42421D` | `RESQ $nnnn,X`    | MEGA65-RESERVED | |
|   `42421E` | `ASLQ $nnnn,X`    | - | |
|   `424221` | `RESQ ($nn,X)`    | MEGA65-RESERVED | |
|   `424224` | `BITQ $nn`        | - | |
|   `424225` | `ANDQ $nn`        | - | |
|   `424226` | `ROLQ $nn`        | - | |
|   `42422A` | `ROLQ`            | - | |
|   `42422C` | `BITQ $nnnn`      | - | |
|   `42422D` | `ANDQ $nnnn`      | - | |
|   `42422E` | `ROLQ $nnnn`      | - | |
|   `424231` | `RESQ ($nn),Y`    | MEGA65-RESERVED | |
|   `424232` | `ANDQ ($nn)`      | - | |
| `4242EA32` | `ANDQ [$nn]`      | - | |
|     `EA32` | `AND  [$nn],Z`    | implemented | |
|   `424234` | `RESQ $nn,X`      | MEGA65-RESERVED | |
|   `424235` | `RESQ $nn,X`      | MEGA65-RESERVED | |
|   `424236` | `ROLQ $nn,X`      | - | |
|   `424239` | `RESQ $nnnn,Y`    | MEGA65-RESERVED | |
|   `42423A` | `DEQ`            | implemented, TEST-IT | |
|   `42423C` | `RESQ $nnnn,X`    | MEGA65-RESERVED | |
|   `42423D` | `RESQ $nnnn,X`    | MEGA65-RESERVED | |
|   `42423E` | `ROLQ $nnnn,X`    | - | |
|   `424241` | `RESQ ($nn,X)`    | MEGA65-RESERVED | |
|   `424243` | `ASRQ`            | - | |
|   `424244` | `ASRQ $nn`        | - | |
|   `424245` | `EORQ $nn`        | - | |
|   `424246` | `LSRQ $nn`        | - | |
|   `42424A` | `LSRQ`            | - | |
|   `42424D` | `EORQ $nnnn`      | - | |
|   `42424E` | `LSRQ $nnnn`      | - | |
|   `424251` | `RESQ ($nn),Y`    | MEGA65-RESERVED | |
|   `424252` | `EORQ ($nn)`      | - | |
| `4242EA52` | `EORQ [$nn]`      | - | |
|     `EA52` | `EOR  [$nn],Z`    | implemented | |
|   `424254` | `ASRQ $nn,X`      | - | |
|   `424255` | `RESQ $nn,X`      | MEGA65-RESERVED | |
|   `424256` | `LSRQ $nn,X`      | - | |
|   `424259` | `RESQ $nnnn,Y`    | MEGA65-RESERVED | |
|   `42425D` | `RESQ $nnnn,X`    | MEGA65-RESERVED | |
|   `42425E` | `LSRQ $nnnn,X`    | - | |
|   `424261` | `RESQ ($nn,X)`    | MEGA65-RESERVED | |
|   `424265` | `ADCQ $nn`        | - | |
|   `424266` | `RORQ $nn`        | - | |
|   `42426A` | `RORQ`            | - | |
|   `42426D` | `ADCQ $nnnn`      | - | |
|   `42426E` | `RORQ $nnnn`      | - | |
|   `424271` | `RESQ ($nn),Y`    | MEGA65-RESERVED | |
|   `424272` | `ADCQ ($nn)`      | - | |
| `4242EA72` | `ADCQ [$nn]`      | - | |
|     `EA72` | `ADC  [$nn],Z`    | implemented | |
|   `424275` | `RESQ $nn,X`      | MEGA65-RESERVED | |
|   `424276` | `RORQ $nn,X`      | - | |
|   `424279` | `RESQ $nnnn,Y`    | MEGA65-RESERVED | |
|   `42427D` | `RESQ $nnnn,X`    | MEGA65-RESERVED | |
|   `42427E` | `RORQ $nnnn,X`    | - | |
|   `424281` | `RSVQ ($nn,X)`    | MEGA65-RESERVED | |
|   `424282` | `RSVQ ($nn,SP),Y` | MEGA65-RESERVED | |
|   `424285` | `STQ  $nn`        | - | |
|   `42428D` | `STQ  $nnnn`      | - | |
|   `424291` | `RSVQ ($nn),Y`    | MEGA65-RESERVED | |
|   `424292` | `STQ  ($nn)`      | - | |
| `4242EA92` | `STQ  [$nn]`      | - | |
|     `EA92` | `STA  [$nn],Z`    | implemented | |
|   `424295` | `RSVQ $nn,X`      | MEGA65-RESERVED | |
|   `424299` | `RSVQ $nnnn,Y`    | MEGA65-RESERVED | |
|   `42429D` | `RSVQ $nnnn,X`    | MEGA65-RESERVED | |
|   `4242A1` | `RSVQ ($nn,X)`    | MEGA65-RESERVED | |
|   `4242A5` | `LDQ  $nn`        | - | |
|   `4242AD` | `LDQ  $nnnn`      | - | |
|   `4242B1` | `LDQ  ($nn),Y`    | - | |
|   `4242B2` | `LDQ  ($nn)`      | - | |
| `4242EAB2` | `LDQ  [$nn]`      | - | |
|     `EAB2` | `LDA  [$nn],Z`    | implemented | |
|   `4242B5` | `LDQ  $nn,X`      | - | |
|   `4242B9` | `LDQ  $nnnn,Y`    | - | |
|   `4242BD` | `LDQ  $nnnn,X`    | - | |
|   `4242C1` | `RSVQ ($nn,X)`    | MEGA65-RESERVED | |
|   `4242C5` | `CMPQ $nn`        | - | |
|   `4242C6` | `DEQ  $nn`        | - | |
|   `4242CD` | `CMPQ $nnnn`      | - | |
|   `4242CE` | `DEQ  $nnnn`      | - | |
|   `4242D1` | `RSVQ ($nn),Y`    | MEGA65-RESERVED | |
|   `4242D2` | `CMPQ ($nn)`      | - | |
| `4242EAD2` | `CMPQ [$nn]`      | - | |
|     `EAD2` | `CMP  [$nn],Z`    | implemented | |
|   `4242D5` | `RSVQ $nn,X`      | MEGA65-RESERVED | |
|   `4242D6` | `DEQ  $nn,X`      | - | |
|   `4242D9` | `RSVQ $nnnn,Y`    | MEGA65-RESERVED | |
|   `4242DD` | `RSVQ $nnnn,X`    | MEGA65-RESERVED | |
|   `4242DE` | `DEQ  $nnnn,X`    | - | |
|   `4242E1` | `RSVQ ($nn,X)`    | MEGA65-RESERVED | |
|   `4242E2` | `LDQ  ($nn,SP),Y` | - | |
|   `4242E5` | `SBCQ $nn`        | - | |
|   `4242E6` | `INQ  $nn`        | - | |
|   `4242ED` | `SBCQ $nnnn`      | - | |
|   `4242EE` | `INQ  $nnnn`      | - | |
|   `4242F1` | `RSVQ ($nn),Y`    | MEGA65-RESERVED | |
|   `4242F2` | `SBCQ ($nn)`      | - | |
| `4242EAF2` | `SBCQ [$nn]`      | - | |
|     `EAF2` | `SBC  [$nn],Z`    | implemented | |
|   `4242F5` | `RSVQ $nn,X`      | MEGA65-RESERVED | |
|   `4242F6` | `INQ  $nn,X`      | - | |
|   `4242F9` | `RSVQ $nnnn,Y`    | MEGA65-RESERVED | |
|   `4242FD` | `RSVQ $nnnn,X`    | MEGA65-RESERVED | |
|   `4242FE` | `INQ  $nnnn,X`    | - | |
