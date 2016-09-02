# Download Xemu

Currently, you should better build Xemu by yourself. More about this: [[Source]]

If it's not an option, you can try (probably outdated) bintray.com deployments of Travis builds:

https://bintray.com/lgblgblgb/generic/xemu

Note, that Win32/Win64/OSX builds are done on Travis, and I can't even test them if they work (I have no Windows and not OSX). Though they seem to build at least ...

## Emulation target specific other downloads

* Seems to be working SD-card image for Mega65 emulation: https://raw.githubusercontent.com/lgblgblgb/xemu/gh-pages/files/sd-card-image-for-xemu-xmega65.img.gz
  * Note: you must gunzip it, and rename as `mega65.img`
  * Note: this image won't work with a real M65, the included BIT-stream file is just a zero sized stub
* Commodore-65 system ROM (also for Mega65): http://www.zimmers.net/anonftp/pub/cbm/firmware/computers/c65/910111.bin
  * Note: you need to rename it as `c65-system.rom` for Xemu (for Mega65 **on the SD-card** different name is needed)
  * Note: for Mega65, you need to have that file with different name on the - emulated - SD-card!!