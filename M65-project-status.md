You may also want to visit Xemu's **[github issues page](https://github.com/lgblgblgb/xemu/issues?q=is%3Aissue+is%3Aopen+label%3Atarget%3AMEGA65)**.

Note, **DONE** does not mean that it's 100% complete or 100% bug-free
necessarily. It merely means, it's "good enough" in most cases, minor issues
can still exists. Always read the comments column as well. And remember, even
MEGA65 is not "100%" or "ready", Xemu emulation of MEGA65 is certainly the
same, or "worse" as it also requires to follow/write the emulation on MEGA65
design changes with very limited human resources to write the emulator. Please
note, that this information can be outdated, though I try my best not to forget
to update this page regularly.

I may not include every features which are natural to have (to be able to have
a working emulator at all for practical reasons), so there can be seemingly
"too many" unresolved issues and "MISSING" designations in this table by first
glance. For completeness though, I include many "DONE" and "MOSTLY DONE"
entries where it's handy to have some comments.

## Feature matrix

<table>
<thead>
<tr><th>Feature</th><th>Status</th><th>Comments</th></tr>
</thead>
<tbody>


<tr><th colspan=3><hr>CPU and MEMORY<hr></th></tr>


<tr><td>Full 65CE02 CPU opcode set + MAP/EOM</td><td><b>DONE</b> </td><td>
6502/65C02 (with Z=0) test suite passes, decimal mode test OK (though MEGA65 and
Xemu uses NMOS BCD behaviour rather than CMOS), some opcode cycle-time may
differ from MEGA65 (on-going changes in MEGA65), RMW opcode behaviour is not
CMOS (following the design choice of MEGA65 - helps a lot with C64 compatibility
in contrast of a real C65).
</td></tr>

<tr><td>NMOS 6510 opcodes</td><td><b>MISSING,<br>NOT-ON-HW</b></td><td>
Note: AFAIK <b>even real MEGA65 does not implement yet</b> the planned "NMOS CPU
persona" mode for better C64 compatibility to be able to execute programs using
"illegal opcodes" of the NMOS 65xx CPUs.
</td></tr>

<tr><td>MEGA65 32-bit addressing</td><td> <b>DONE</b></td><td>
<code> OP [ZP],Z</code> format (must be prefixed with <code>NOP</code>), using
4 bytes of ZP locations to form a 32 bit address (actually only 28 bits are used),
the extra time needed for this addressing mode is not emulated though. Note: the "32-bit"
addressing with 32-bit "Q" opcodes is not this line, but the next.
</td></tr>

<tr><td>MEGA65 32-bit "Q" register and associated opcodes</td><td><b>MISSING,<BR>WIP</b></td><td>
See: <a href="https://github.com/lgblgblgb/xemu/issues/202">ISSUE-202</a>
Detailed status: [[MEGA65 specific opcodes]]
</td></tr>

<tr><td>CPU clock selection</td><td><b>MOSTLY DONE</b></td><td>
1/2/3.5/40.5 MHz, clock fine tuning is not supported (but I don't know if it's
ever used feature so far)
</td></tr>

<tr><td>Timing</td><td><b>EVOLVING</b></td><td>
CPU "cycles per opcode" may not be the same as with real MEGA65 in some cases.
Note, that even a real MEGA65 does not have the notion too much for sub-opcode
timing, ie "when happens read/write during execution of an opcode"
(<a href="https://github.com/lgblgblgb/xemu/issues/303">ISSUE-303</a>).
</td></tr>

<tr><td>C64/C65 style memory banking</td><td><b>DONE</b></td><td>
C64 memory banking, C65 VIC-III controlled ROM mapping, C65 MAP instructed
memory mapping
</td></tr>

<tr><td>MEGA65 style memory mapping</td><td><b>MOSTLY DONE</b></td><td>
there can be some missing features, like mapping in the the FDC or ethernet
buffer into the "legacy" I/O space
</td></tr>

<tr><td>Memory</td><td><b>DONE</b></td><td>
384K main/fast RAM, "ROM" (RAM for real) write protect via hypervisor, 8M of
Attic RAM (aka HyperRAM or slowRAM), the slower timing of Attic RAM is not
emulated though
</td></tr>

<tr><td>F018 DMAgic</td><td><b>MOSTLY DONE</b></td><td>
F018A and F018B mode, MEGA65 extensions (SWAP and MIX is not supported by
MEGA65), but lacking MEGA65's line drawing capabilities currently
(<a href="https://github.com/lgblgblgb/xemu/issues/198">ISSUE-198</a>)
</td></tr>

<tr><th colspan=3><hr>AUDIO<hr></th></tr>
<tr><td colspan=3>
<i>Note: all audio emulation in Xemu currently affected by the design issue
that register change of an audio device (SID, OPL3, audio-DMA) only takes
effect on certain discrete time intervals (about 10-20 msec) thus, for example
digi playback using SID is not so much possible (though for that, audio-DMA is
much more better choice on MEGA65).</i><br>
</td></tr>


<tr><td>SID</td><td><b>DONE</b></td><td>
four SIDs (at $D400, $D420, $D440, $D460), emulated by 'webSID' (other "heavier"
- but more precise - solutions are too heavy for Xemu at the moment ...)
</td></tr>

<tr><td>OPL3</td><td><b>DONE,<br>NOT-ON-HW</b></td><td>
implemented using Nuked-OPL3, note: OPL3 <b>does not work on MEGA65 yet</b>
(because of some unknown VHDL issue) but it does work in Xemu
</td></tr>

<tr><td>Audio-DMA</td><td><b>MOSTLTY DONE</b></td><td>
there can be minor issues because of lacking testing material
</td></tr>

<tr><td>Register driven PCM</td><td><b>MISSING</b></td><td>
currently it's not possible to implement because of the current design of the
emulator, though for digi playback, audio-DMA is a much better choice
</td></tr>

<tr><td>MEGA65 Mixer</td><td><b>MISSING</b></td><td>
no Xemu implementation yet (<a href="https://github.com/lgblgblgb/xemu/issues/272">ISSUE-272</a>),
though some parametrs can be adjusted manually via Xemu's context menu
</td></tr>


<tr><th colspan=3><hr>VIDEO<hr></th></tr>
<tr><td colspan=3>
<i>Note: video/VIC emulation is scanline based, thus limited in precision. This
design choice is more or less a must, as MEGA65 is too fast (by CPU and also by
pixel clock of VIC-IV, also overloaded with features for VIC-IV) to have
real-time emulation on an average PC with pixel timing accuracy</i>
See the list of <a href="https://github.com/lgblgblgb/xemu/issues?q=is%3Aopen+label%3AVIC-IV+label%3Atarget%3AMEGA65">pending issues</a>.
<br>
</td></tr>


<tr><td>Video standards and screen</td><td><b>DONE</b></td><td>
PAL/NTSC software/user controllable, with/without reduced border,
emulator-specific auto-resize window to avoid non-integer scaling if it's
possible (not in full-screen mode)
</td></tr>

<tr><td>Resolutions</td><td><b>DONE</b></td><td>
H640/H320 (note, the obscure H1280 mode of C65 is not supported by MEGA65
either), V200/V400
</td></tr>

<tr><td>Palettes</td><td><b>DONE</b></td><td>
four of 256-element programmable palettes (C65 supported a single palette), RGB
</td></tr>

<tr><td>VIC-II features</td><td><b>PARTLY DONE</b></td><td>
C65 (VIC-III), MEGA65 (VIC-IV) and Xemu: none of them have full VIC-II
compatibility, as all of these implementations are fundamentally different from
VIC-II. Thus, some can't expect to run very-tech-nature VIC-II demo effects.
Though, MEGA65's and Xemu's VIC-II compatibility in some respects are already
better than C65 ever had (there was not even designed to have full VIC-II
compatibility)
</td></tr>

<tr><td>VIC-III bitplanes</td><td><b>MOSTLY DONE</b></td><td>
bitplanes are not so much preferred by MEGA65 (native VIC-IV solutions are
recommended) since bitplanes for a 8 bit system (especially how VIC-III solved
it) is kind of odd thing to do. Some features can be missing from Xemu, but
probably from MEGA65 as well (most notably: H1280 support, combined hardware
attributes with bitplanes, I'm not sure). MEGA65's ability to relocate bitplane
bank (not a C65 feature) is supported.
</td></tr>

<tr><td>VIC-III hardware attributes</td><td><b>MOSTLY DONE</b></td><td>
there can be some missing features especially when combined with some modes
(see above with bitplanes for example)
</td></tr>

<tr><td>Sprites (in general)</td><td><b>MOSTLY DONE</b></td><td>
Sprite collision is partly implemented (cannot generate IRQs, maybe not precise
enough), there is no sprite-overflow to the left from the right when extreme X
coordinates are used
</td></tr>

<tr><td>VIC-IV advanced sprites</td><td><b>DONE</b></td><td>
16 colour sprites, relocatable sprite pointers, sprite Y size enhancements. But
note about the general issue(s) with sprite mentioned at "<i>Sprites (in
general)</i>", above.
</td></tr>

<tr><td>VIC-IV specific video modes</td><td><b>MOSTLY DONE</b></td><td>
16 bit char mode, FCM (full-colour, 256 colours), NCM (nybble-colour, 16
colours) cell modes. There can be several "minor" issues as this is the part of
MEGA65 which is very complex, and hard to emulate especially with good
performance
</td></tr>

<tr><td>VIC-IV RRB</td><td><b>MOSTLY DONE</b></td><td>
RRB = Raster Rewrite Buffer, MEGA65 does not have framebuffer (it's not an
emulator, unlike Xemu, but real hardware) but it does have a single raster
worth of memory which can be used to "jump back" and create interesting effects
with this technique, quite powerfull - hard to emulate well ;)
</td></tr>


<tr><th colspan=3><hr>OTHER HARDWARE ELEMENTS<hr></th></tr>


<tr><td>CIA</td><td><b>PARTLY DONE</b></td><td>
"CIAs" (actually part of 4510 on C65) have a rudimentary Xemu emulation
currently, suitable for running the ROM itself, but may lack advanced features
even compared to a C64 only. Interrupt/timer precision is limited, missing some
MEGA65 extensions of the CIAs. TOD is not writable, always represents the
current system time. Also the timer resolution of CIAs cannot be more precise
than one scanline time.
</td></tr>

<tr><td>MEGA65 RTC, NVRAM</td><td><b>MOSTLY DONE</b></td><td>
NVRAM state is load/saved from/to a file by Xemu on start/exit to keep values.
Currently it's not possible to set RTC, it's always reflects the current system
time.
</td></tr>

<tr><td>Hardware multiplier/divider</td><td><b>DONE</b></td><td>
BASIC65 also uses it to speed up some routines.
</td></tr>

<tr><td>Hardware "FPU" (<b>fixed</b> point unit)</td><td><b>MISSING,<br>NOT-ON-HW</b></td><td>
Note: even on MEGA65 it currently does not work, AFAIK
</td></tr>

<tr><td>Ethernet</td><td><b>OUTDATED AND<br>LINUX ONLY</b></td><td>
MEGA65's Ethernet controller was emulated by Xemu, but it was Linux only (used
Linux specific feature). Also, meanwhile MEGA65 changed the behaviour of the
Ethernet controll in the design, so Xemu's implementation currently does not
reflect how it should work. Should be rewritten for the current behaviour, and
probably trying to support non-Linux OS'es as well
(<a href="https://github.com/lgblgblgb/xemu/issues/242">ISSUE-242</a>).
</td></tr>

<tr><td>MEGA65 SD controller</td><td><b>MOSTLY DONE</b></td><td>
for most uses-cases it works, however it can have its issues especially when
combined with newer Hyppos. Timing is incorrect.
</td></tr>

<tr><td>F011 FDC controller</td><td><b>MOSTLY DONE</b></td><td>
for most uses-cases it works, however it can have its issues especially if a
software want to directly controlling it (bypassing ROM) and depends on
accurate timing and accurate FSM (finite-state-machine) transitions. <b>Bugs</b>:
emulation problem in case of rapid change of active drive (like when copying files/blocks
between disks). <b>Missing</b>: MEGA65-style "HD images", anything over the standard D81
constraints.
</td></tr>

<tr><td>IEC bus and IEC devices</td><td><b>MISSING</b></td><td>
C65 and MEGA65 has IEC bus, you can even hook up 1541, or your SD2IEC, whatever
(note, the internal floppy drive of C65/MEGA65 is <b>not</b> IEC based solution!).
Xemu currently does not even emulate the IEC bus, surely not then devices on IEC bus
</td></tr>

<tr><td>Cartridges</td><td><b>MISSING</b></td><td>
C65 has its own cartridge port, not compatible with C64 at all. MEGA65 changed
that to a C64-compatible cartridge port. Currently there is even not plan Xemu
to support any kind of cartridges though (like CRT files, or whatever). To my
best knowledge, there are no MEGA65 specific cartridges yet, an existing
"soft-cartridge" (ie CRT file or something) must be C64 cartridge, which is
then much better to be used with a C64 emulator, not a MEGA65 emulator
</td></tr>


<tr><th colspan=3><hr>SYSTEM SOFTWARE/FUNCTIONALITY<hr></th></tr>


<tr><td>HYPPO</td><td><b>INCLUDED, WORKS,<br>GETTING OUTDATED</b></td><td>
HYPPO is the "system software" - also known as hypervisor - of MEGA65.
Currently Xemu uses an embedded real MEGA65 Hyppo, since its version is very
much bound to the actual hardware (or emulation of it, in case of Xemu).
There is plan for Xemu to support a much decent HYPPO, however that's a big
task (<a href="https://github.com/lgblgblgb/xemu/issues/140">ISSUE-140</a>).
</td></tr>

<tr><td>FREEZER</td><td><b>MISSING</b></td><td>
Freezer cannot be used inside MEGA65 emulation yet. To remedy the problem,
first, a newer HYPPO must be used, see above. In fact, FREEZER is not so much
useful inside emulation, but still, it's a good measure of emulation quality
if it's able to run (also can be important for the users to have a quick look on
MEGA65 features without a real MEGA65 at all).
</td></tr>

<tr><td>MATRIX MODE</td><td><b>MISSING</b></td><td>
Matrix mode itself is just the "HUD console" itself, for the actual
functionality, it's the debug monitor capabilities, see below.
</td></tr>

<tr><td>DEBUG MONITOR</td><td><b>PARTLY DONE,<br>EVOLVING</b></td><td>
MEGA65 has a serial (over USB) console to be able to used with external
debuggers/monitors. Xemu has similar interface but implemented over TCP/IP
because of the constraint not being a real hardware. This interface lacks some
features and also have various problems currently, unfortunately. Matrix mode
itself is just a "HUD console" to access that (command line driven) interface
without any client attached as a debugger.
</td></tr>


<tr><th colspan=3><hr>EMULATED INPUT DEVICES<hr></th></tr>


<tr><td>Keyboard</td><td><b>DONE,<br>KEYMAP DIFFICULTIES</b></td><td>
It's very hard to create a positional based (which Xemu depends on) universal
keymap which is great for everybody, especially for even accounting different
platforms and special keyboards, like some Macs does not have INSERT key, etc ...
</td></tr>

<tr><td>Mouse</td><td><b>DONE</b></td><td>
Emulated via the SID as should be. Normally Xemu does not emulate a mouse, you
have to enable "mouse grab mode", then you can enter into the grab/emulation
mode with left clicking into the emulator window. It has been done this way
because of user complains that accidentallty clicking into the emulator window
causes to enter "grab mode".
</td></tr>

<tr><td>Joystick</td><td><b>DONE,<br>ONE JOY ONLY</b></td><td>
Joystick is emulated via numeric keypad, or using an USB attached game
controller / joystick. Currently there is not possible to emulate two joysticks
at once, like with two USB game controller attached (or using two different
controls of the same controller). Of course it's still possible to set which
joystick port is used.
</td></tr>

<tr><td>Lightpen</td><td><b>??</b></td><td>
Place holder, I have to look after the status, even I can't remember :-O Note,
on the MEGAphone, lightpen would mean the touch screen. Surely Xemu currently
does not emulate different MEGA65 "flavours" (like the desktop one vs the
MEGAphone) but at some point in the future, it can be a new Xemu feature as
they have slight differences.
</td></tr>


<tr><th colspan=3><hr>EMULATOR-SPECIFIC FEATURES<hr></th></tr>


<tr><td>Command line</td><td><b>DONE</b></td><td>Command-line framework is
implemented on project level
</td></tr>

<tr><td>Config file</td><td><b>DONE,<br>NO SAVE</b></td><td>Xemu can use config
file for default values (same as with the command line), though currently you
must edit such a file by hand, and you can't save a config file from the
emulator itself to store the current settings as a config file.
</td></tr>

<tr><td>Snapshot</td><td><b>BAD, OUTDATED</b></td><td>
Snapshot framework on project level, hw emu components have savers/loaders.
However currently the MEGA65 emulator inside the Xemu projects superseeded the
state info saving code almost everywhere, thus cannot be expected at the moment
that it works at all. Currently there are no plans to fix this, till Xemu
emulation of MEGA65 becomes about feature complete and some work can be done on
a relative stable state then. On the long term, I am not sure if I even want
this, as MEGA65's FREEZER makes that possible to save state of the machine, and
with furute Xemu support, it's even possible - in theory - to exchange saved
states between a real machine and the emulator.
</td></tr>

<tr><td>Screenshot</td><td><b>DONE</b></td><td>
Screenshots are saved into PNG format files. The PNG files themselves are
stored in the Xemu "system folder" in sub-directory "screenshosts".
</td></tr>

<tr><td>GUI menu / dialog boxes</td><td><b>DONE</b></td><td>
On Mac, and Windows native GUI is used (though for Mac users, it can be
"strange" to have context menu not the usual global one), for Linux/UNIX the
GTK3 based one is suggested. Xemu uses an abstraction layer for simple GUI
elements, and "backends" implement the low-level features. See "EMULATOR
PLATFORMS" chapter above for possible platform specific problems.
</td></tr>

<tr><td>Included ROM</td><td><b>IMPOSSIBLE</b></td><td>
Though it would be nice to have ROM included for "instant install" emulator
experience, this is <b>impossible</b> because of legal problems with the
copyrighted ROM image. I would love to make the life simple to include it,
but it simply cannot be done, unfortunately.
</td></tr>


<tr><th colspan=3><hr>EMULATOR PLATFORMS<hr></th></tr>


<tr><td>Linux/UNIX</td><td><b>WORKS</b></td><td>
The main platform I use for evelopment (Linux, though it should be OK on other
UNIX-like systems as well, at least FreeBSD has been tried). Xemu can utilize
GTK3 as UI elements on this platform. It's said it's also OK on Rapsberry-Pi,
though the performance can be a bottleneck there.
</td></tr>

<tr><td>Windows</td><td><b>WORKS</b></td><td>
There can be some issues, but nothing show stopper to my best knowledge. For
windows, even a version is provided with an Installer.
</td></tr>

<tr><td>Mac</td><td><b>WORKS</b></td><td>
Xemu on Mac lacks some UI capabilities currently, namely no 'tick marks' and
lack of save dialog support
(<a href="https://github.com/lgblgblgb/xemu/issues/227">ISSUE-227</a>). For
Mac, even a version is provided as a DMG file.
</td></tr>

<tr><td>HTML/JS (in browser)</td><td><b>NOT WORKING</b></td><td>
With <code>emscripten</code>, it's possible to compile Xemu to be able run
inside a web browser. In theory. The current state of MEGA65 emulation required
some hacks which breaks the support, and even if it works, it's questionable
that the emulation is usable at all
</td></tr>

</tbody>
</table>

## Compatibility tests

You may want to check out the very current status <b><a href="https://github.com/lgblgblgb/xemu/issues?q=is%3Aopen+label%3Acompatibility-example+label%3Atarget%3AMEGA65">HERE</a></b>.

This section below is especially a "TODO" kind of place :)

<table>
<thead>
<tr><th>Software</th><th>Status</th><th>Comments</th></tr>
</thead>
<tbody>

<tr><td>MEGA65 HYPPO      </td><td> <b>WORKS</b> </td><td>though currently a quite old HYPPO is used with Xemu</td></tr>
<tr><td>C65-ROM           </td><td> <b>WORKS</b> </td><td>no known issues</td></tr>

</tbody>
</table>
