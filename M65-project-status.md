You may also want to visit Xemu's **[github issues page](https://github.com/lgblgblgb/xemu/issues?q=is%3Aissue+label%3AMEGA65+is%3Aopen)**.

Note, **DONE** does not mean that it's 100% complete or 100% bug-free necessarily. It merely means, it's "good enough" to be used, minor issues can still exists. Always read the comments column as well. And remember, even MEGA65 is not "100%" or "ready", Xemu emulation of MEGA65 is certainly the same, or "worse" as it also requires to follow/write the emulation on MEGA65 design changes with very limited human resources to write the emulator. Please note, that this information can be outdated, though I try my best not to forget to update this page regularly.

I may not include every features which are natural to have (to be able to have a working emulator at all for practical reasons), so there can be seemingly "too many" unresolved issues and "MISSING" designations in this table by first glance. For completeness though, I include many "DONE" and "MOSTLY DONE" entires where it's handy to have some comments.

## Feature matrix

<table>
<thead>
<tr><th>Feature</th><th>Status</th><th>Comments</th></tr>
</thead>
<tbody>


<tr><th colspan=3><hr>CPU and MEMORY<hr></th></tr>


<tr><td>Full 65CE02 CPU opcode set </td><td> <b>DONE</b> </td><td> 6502/65C02 (with Z=0) test suite passes, decimal mode test OK (though MEGA65 and Xemu uses NMOS BCD behaviour rather than CMOS), some opcode cycle-time may differ from MEGA65 (on-going changes in MEGA65), RMW opcode behaviour is not CMOS (following the design choice of MEGA65 - helps a lot with C64 compatibility in contrast of a real C65), NMOS opcodes are not supported (neither MEGA65, though an NMOS CPU "persona" is planned), MAP/EOM semantic</td></tr>

<tr><td>MEGA65 32-bit addressing</td><td> <b>DONE</b></td><td><code>OP [ZP],Z</code> format (<code>NOP</code> as prefix), using 4 bytes of ZP locations to form a 32 bit address (actually only 28 bits are used), the extra time needed for this addressing mode is not emulated though</td></tr>

<tr><td>MEGA65 32-bit "Q" register and associated opcodes</td><td><b>MISSING</b></td><td><a href="https://github.com/lgblgblgb/xemu/issues/202">ISSUE-202</a></td></tr>

<tr><td>CPU clock selection</td><td><b>MOSTLY DONE</b></td><td>1/2/3.5/40.5 MHz, clock fine tuning is not supported (but I don't know if it's ever used feature so far)</td></tr>

<tr><td>C64/C65 style memory banking</td><td><b>DONE</b></td><td>C64 memory banking, C65 VIC-III controlled ROM mapping, C65 MAP instructed memory mapping</td></tr>

<tr><td>MEGA65 style memory mapping</td><td><b>MOSTLY DONE</b></td><td>there can be some missing features, like mapping in the the FDC or ethernet buffer into the "legacy" I/O space</td></tr>

<tr><td>Memory</td><td><b>DONE</b></td><td>384K main/fast RAM, "ROM" (RAM for real) write protect via hypervisor, 8M of Attic RAM (aka HyperRAM or slowRAM), the slower timing of Attic RAM is not emulated though</td></tr>

<tr><td>F018 DMAgic</td><td><b>MOSTLY DONE</b></td><td>F018A and F018B mode, MEGA65 extensions (SWAP and MIX is not supported by MEGA65), but lacking MEGA65's line drawing capabilities currently (<a href="https://github.com/lgblgblgb/xemu/issues/198">ISSUE-198</a>)</td></tr>


<tr><th colspan=3><hr>AUDIO<hr></th></tr>
<tr><td colspan=3><i>Note: all audio emulation in Xemu currently affected by the design issue that register change of an audio device (SID, OPL3, audio-DMA) only takes effect on
certain discrete time intervals (about 10-20 msec) thus, for example digi playback using SID is not so much possible (though for that, audio-DMA is much more better choice on MEGA65).</i><br></td></tr>


<tr><td>SID</td><td><b>DONE</b></td><td>four SIDs (at $D400, $D420, $D440, $D460), emulated by 'webSID' (other "heavier" - but more precise - solutions are too heavy for Xemu at the moment ...)</td></tr>

<tr><td>OPL3</td><td><b>DONE</b></td><td>implemented using Nuked-OPL3, note: OPL3 <b>does not work on MEGA65 yet</b> (because of some unknown VHDL issue) but it does work in Xemu</td></tr>

<tr><td>Audio-DMA</td><td><b>MOSTLTY DONE</b></td><td>there can be minor issues because of lacking testing material</td></tr>

<tr><td>register driven PCM</td><td><b>MISSING</b></td><td>currently it's not possible to implement because of the current design of the emulator, though for digi playback, audio-DMA is a much better choice</td></tr>

<tr><td>MEGA65 Mixer</td><td><b>MISSING</b></td><td>no Xemu implementation yet (<a href="https://github.com/lgblgblgb/xemu/issues/272">ISSUE-272</a>), though some parametrs can be adjusted manually via Xemu's context menu</td></tr>


<tr><th colspan=3><hr>VIDEO<hr></th></tr>
<tr><td colspan=3><i>Note: video/VIC emulation is scanline based, thus limited in precision. This design choice is more or less a must, as MEGA65 is too fast (by CPU and also by pixel clock of VIC-IV, also overloaded with features for VIC-IV) to have real-time emulation on an average PC with pixel timing accuracy</i><br></td></tr>


<tr><td>Generic VIC features</td><td><b>INCOMPLETE</b></td><td>Scanline-based emulation (it was "full frame in once" theory before which was really bad), no border is emulated, max of 200 lines, max of 640 pixels per scanlines.</td></tr>
<tr><td>VIC-2 features</td><td><b>INCOMPLETE</b></td><td>Things should be more or less OK, however there is no scroll, no border, 38/24 mode, emulation is raster-line based precision only</td></tr>
<tr><td>VIC-X sprites</td><td><b>BAD</b></td><td>Currently sprites cannot be "behind" the gfx/text, and no raster tricks would work at all (like sprite multiplexing, etc)</td></tr>
<tr><td>VIC-3 bitplane modes</td><td><b>INCOMPLETE</b></td><td>Supported (320x200/256 colour mode works with 8 bitplanes), however interlacing etc is not supported, Sprites+bitplane modes are totally untested, bitplane mode with hardware attributes is not supported</td></tr>
<tr><td>VIC-3 other features</td><td><b>PARTLY DONE</b></td><td>No V400, no interlace, no H1280, no screen positioning ... H640 should work (for legacy modes and bitplane modes as well). No HW DAT. Hardware attributes at least in text mode is supported.</td></tr>
<tr><td>VIC-4 16 bit text mode</td><td><b>TODO</b></td><td>Merely enough to show boot logo and KS screen</td></tr>
<tr><td>VIC-4 advanced sprites</td><td><b>TODO</b></td></tr>




<tr><td>4510GS/M65 CPU: 32 bit load/store </td><td> <b>DONE</b></td></tr>
<tr><td>4510GS/M65 CPU: 32 bit far call/return </td><td> <b>TODO</b></td></tr>
<tr><td>C65 MAP support </td><td> <b>DONE</b></td></tr>
<tr><td>M65 MAP extensions </td><td> <b>DONE</b> </td><td> Should be tested, checked</td></tr>
<tr><td>C65 VIC-3 $30 ROM mapping </td><td> <b>DONE</b></td></tr>
<tr><td>M65 hypervisor memory mapping </td><td> <b>DONE</b> </td><td> Hypervisor memory can be only accessed in hypervisor mode even with flat 32 addressing</td></tr>
<tr><td>M65 hypervisor state save/restore </td><td> <b>ALMOST DONE?</b> </td><td> Should be tested, maybe not fully complete!</td></tr>
<tr><td>M65 hypervisor trapping </td><td> <b>MAYBE DONE</b> </td><td> Checking for all possibilities should be done!</td></tr>
<tr><td>M65 boot test (original SD image)</td><td> <b>PASSING</b> </td></tr>
<tr><td>M65 internal 28-bit linear addresses </td><td> <b>DONE</b> </td><td> However it can be optimized later for speed</td></tr>
<tr><td>I/O mapping</td><td><b>INCOMPLETE</b></td><td>No distinct areas in MB=$FF for different I/O modes</td></tr>
<tr><td>Slow RAM area</td><td><b>UNKNOWN</b></td><td>I have not enough information how "ROM/RAM shadowing" works exactly, the current implementation <i>seems</i> allow kickstart to load C65 ROM by itself, and boot into C65 mode though</td></tr>
<tr><td>CPU speed control</td><td><b>MISSING</b></td><td>C65 CPU speed is supported only, with the exception of "average" slow-down for C64 mode</td></tr>
<tr><td>CIA speed/clock</td><td><b>PARTLY DONE</b></td><td>"CIAs" (actually part of 4510) get always ~1MHz clock now, however the the time resolution of timers are only 64usec (one scanline for VIC)</td></tr>
<tr><td>CIA emulation</td><td><b>PRIMITIVE</b></td><td>Only sufficient for IRQ generation (primarily for C64 mode) and KBD scan. CIA-2 supports NMI generation</td></tr>
<tr><td>DMAgic</td><td><b>PARTLY DONE</b></td><td>Supports for M65 full memory map. MIX/SWAP special operations can be wrong! No emulator control over long DMA operation. Unknown, if DMA operation can be "paused" in case of IRQ/NMI/possible hypervisor trap. May affect the C65 emulator as well.</td></tr>
<tr><td>SID/audio</td><td><b>INCOMPLETE</b></td><td>SIDs are emulated with the `webSID` project code base, but sync is totally wrong, so the result is kinda of well ... "interesting"</td></tr>
<tr><td>Ethernet</td><td><b>TODO</b></td><td>Hard to do, or must be done in an OS-specific way, maybe Windows cannot be supported (by me ...)</td></tr>
<tr><td>D81 mounting</td><td><b>DONE/TESTING</b></td></tr>
<tr><td>SD card read access</td><td><b>DONE</b></td><td>However no BUSY-state, it's "ready" with no emulated CPU time passed</td></tr>
<tr><td>SD card write access</td><td><b>TODO</b></td></tr>
<tr><td>F011 (disk) read</td><td><b>WORKS/TESTING</b></td><td>Seems to work in both of C65/M65 emulators</td></tr>
<tr><td>F011 (disk) <b>write</b></td><td><b>PROBLEMS</b></td><td>C65 emulator works, M65 doesn't so much. However the real M65 has issues here as well.</td></tr>

<tr><th colspan=3><hr>Emulator specific features<hr></th></tr>

<tr><td>Command line </td><td> <b>DONE</b> </td><td> Command-line framework is implemented on project level</td></tr>
<tr><td>Config file </td><td> <b>TODO</b> </td><td> Supporting configuration file is possible now with the command line interface's parser, but some developments are needed ...</td></tr>
<tr><td>Snapshot </td><td> <b>WORKS, INACCURATE</b> </td><td> Snapshot framework on project level, hw emu components have savers/loaders</td></tr>
<tr><td>OSD </td><td> <b>TODO</b> </td><td> There is some OSD-specific feature in Xemu, but not used currently at all</td></tr>
<tr><td>JS/HTML target </td><td> <b>PRE-ALPHA</b> </td><td> Able to compile things for the "web" instead of native app. Cannot be done without hacks in the source. Maybe not every emulators will support this ever (eg M65 emulator needs just too big data structures for this, C65 emulator would be OK)</td></tr>
<tr><td>Native GUI elements </td><td> <b>TODO</b> </td><td> For at least file selector boxes, native host OS GUI window should be used. It's done in the already merged Xep128 (ep128 target) but not for OSX (Linux, using GTK3 and Windows native UI). Not used in Xemu yet, other than the Xep128 target.</td></tr>
<tr><td>Emulator menu system </td><td> <b>TODO</b> </td><td> Maybe via OSD-stuff or such (other than the file selector?) in the future.</td></tr>

</tbody>
</table>

## Compatibility tests

<table>
<thead>
	<tr><th>Feature</th><th>Status</th><th>Comments</th></tr>
</thead>
<tbody>
<tr><td>Kickstart booting </td><td> <b>WORKS</b> </td><td> Missing scanline-based and border emulation won't show the "stripped border" though during the SD card init</td></tr>
<tr><td>C65 ROM           </td><td> <b>WORKS</b> </td></tr>
<tr><td>Raster65          </td><td> <b>AWFUL</b>  </td><td> Missing scaling/scrolling features, no faster CPU emulation, very slow, etc</td></tr>
<tr><td>GEOS              </td><td> <b>FAILING</b> </td><td>  Hangs on disk I/O even with the C65/M65 specific drivers for KERNAL</td></tr>
<tr><td>Synthmark64       </td><td> <b>WORKS</b> </td><td> However the result may or may not correct even for C64 mode default settings</td></tr>
<tr><td>Bouldermark       </td><td> <b>MOSTLY OK</b> </td><td> Works, but missing fine scroll VIC-II feature makes scrolling ugly</td></tr>

</tbody>
</table>
