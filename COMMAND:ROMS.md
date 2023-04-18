
# *ROMS [V][A][C][I][X|0|1] (Blitter only)


Show a list of ROMs

* V - Verbose
* A - All - show all ROMs including those not recognised or ignored by the OS
* C - CRC calculate a CRC for each ROM
* I - Ignore the memory inhibit jumper
* X - Show alternate ROM set
* 0 - Show ROM set 0
* 1 - Show ROM set 1

## ROM sets

There are two ROM sets, usually set 0, including the motherboard ROMs at 4..7 is accessed by the T65 core. Set 1 is usually made
available to the hard processor. This can be swapped by the SWROMx jumper.

## Throttle

Certain ROMS may be "throttled" (see [[*BLTURBO|Command:BLTURBO]]). If showing the current ROM map a "T" in the first column indicates that this ROM is currently throttled. A T in the first column when showing the alternate rom set i.e. `\*ROMS X` shows that the ROM slot is configured to be set to throttled at boot.