**TL;DR** if you're sick with too long tutorials containing non-essential parts and stories mixed in, here is a much shorter and dense tutorial for you, it's not written by me: https://gist.github.com/ricardoquesada/9f6cf7bef3e6952d21ee792524a57aaa (if you're not familiar with the mentioned "competition" on that page, just grab the latest BDF).

## Description of the problems with the ROMs

To be able to use Xemu's MEGA65 emulation, you need the ROM file for it. The current MEGA65 ROM is a well enhanced and bug-fixed version of the original C65 ROM. The original C65 ROM - _unfortunately_, yes it bothers me too - cannot be distributed or shared because of legal reasons. The mentioned MEGA65 enhanced version (often called "closed-ROMs" project in MEGA65 terminology) is still a derived work of the original C65 ROM, thus the same rule applies here. For MEGA65 buyers, the current owner of the original Commodore(TM) rights licenses the ROM, so there is no problem here. However, if you are an emulator user and don't have a MEGA65, it's certainly a problem. Yes, there is an open source ROM project called "Open-ROMs" project but that ROM is far from being used by an average user, and only recommended for people who want to join the free ROM development or other curious minds.

## Your options to have some MEGA65-capable ROM

(_Pro-tip in advance: you may want to check out the last option from this list_)

* If you are a MEGA65 owner, you can use the legally owned copy on your MEGA65's SD-card for example, or other methods (provided filehost access). If this applies to you, your journey ends here, and you don't need to read the rest of this page at all, but you want to jump to the very end of this page instead. **This is the easiest solution but may not apply to you if you haven't bought MEGA65**
* Use the free open-ROMs project, but as I've said above, that is not ready yet for general usage, and also may not be compatible with currently written software for the MEGA65. **This is probably _NOT_ what you want!**
* Use an original C65 ROM, and that's it. Be aware that the original C65 ROM - though works on MEGA65 - is full of bugs, incomplete implementations, massive limitations, lack of MEGA65 new features from BASIC, and so on. It may be worth trying how a real C65 would feel, but not so useful on a longer term other than being curious about the C65. **This is may _NOT_ what you want!**
* Use an original C65 ROM with "patching" it yourself up to the current MEGA65 ROM status, as the patch itself is only the delta, thus it is useless without the original ROM, that is, can be distributed at least. **This is probably what you want**

Surely, the second two options mean, you need the original C65 ROM then.

## Your options to have the original C65 ROM (to be used as-is, or with patching for MEGA65)

* If you have a real Commodore 65, you can dump its ROM ;)
* If you **forget** where your Commodore 65 is (surely you have one!); it's **rumoured** that its ROM dump can also be google'd and found as `911001.bin`. I cannot take any legal responsibility about this action though, also _it's just a rumour_ has something to do with "_Zimmers_".

Assuming you have the mentioned version of the original C65 ROM now. As I've written, you can use as-is, and you can stop here (by jumping to the last section of this page). Though, it's full of bugs, unfinished implementations and limitations and lack of any MEGA65 feature for sure. Many newly written MEGA65 software won't work with it at all. Surely, you can use it to check out how the C65 felt.

If you need the most commonly used MEGA65 ROM then you need to patch this ROM with a binary patch. _Please back up this original C65 ROM though and keep it safe: you may need it in the future to patch it multiple times, you always need this original C65 ROM version to apply newer patches on, as well!_

Yes, this is complicated and annoying, and yes, I'm really sorry to disappoint you. I would be the happiest to be able to include the ROM with Xemu by default, it's not up to me!

## Patching C65 ROM 911001 to become MEGA65 ROM

So you have your C65 ROM version 911001 described in the previous section. If you decide the bare C65 ROM is **_not_** enough (and **this is probably what you want to decide as well**) then you need to patch it with the developments/enhancements done by the MEGA65 team.

To grab the BDF file (the binary patch file) visit this link https://files.mega65.org/ and click on the "Files" button on the top. Look for "BDF" ("C65 ROM diff files") and download the BDF file. If there are multiple ones, you may want the latest, of course.

Now you need the `bspatch` utility.

* DEB based **Linux** distributions (Debian, Ubuntu, ...): `sudo apt install bsdiff`
* **Windows**: https://www.chip.de/downloads/BSPatch_149236388.html
* **Source code**: https://github.com/aburgh/bsdiff

Use the command line (_hey, no need to be afraid; with 8 bit micros you usually use the command line ... unless something like with GEOS_):

`bspatch 911001.bin new-920224.bin 920224.BDF`

where `911001.bin` is the C65 ROM file (thus needed to be in your current directory), and `920224.BDF` here is an example (the exact file name depends on which version you've downloaded) only. If everything goes well, you have a new `new-920224.bin` file now, which is the MEGA65 ROM you get with patching the original `911001.bin` with the binary bs-patch of `920224.BDF`.

(this part of this wiki page is based on the short tutorial at https://gist.github.com/ricardoquesada/9f6cf7bef3e6952d21ee792524a57aaa)

## Finally, how to update the ROM on your emulated SD-card in Xemu

So now you have your ROM of choice you want Xemu to use. Great.

Right click into the running emulator window, select the "SD-card" menu, and the "Update files on the SD image" sub-menu. You will be prompted for the ROM, so you need to select it. Xemu will update the SD-card image for you. At this point, if you encounter any problem after the update, you can try to exit Xemu and re-start, though in newer Xemu versions this _shouldn't_ be an issue.
