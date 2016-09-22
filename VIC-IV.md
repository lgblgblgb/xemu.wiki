https://github.com/MEGA65/mega65-core/blob/master/doc/viciv-modes.md

It seems, since M65 have wider range of settings and in many cases more "precise" values, some of the usual VIC-II (and VIC-III) registers are "virtual" one in a manner, that writing them causes to "compose" the VIC-IV register settings maybe even more than only a one to set the "computed" value. It can cause problems if you also use custom VIC-IV settings, as writing these registers may override various other registers. The documentation also name as "hot registers". Care should be taken to write these, as this causes multiple VIC-IV registers to change:

$D011, $D016, $D018, $D031 and the VIC-II bank bits of $DD00.