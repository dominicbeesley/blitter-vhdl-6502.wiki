# \*BLTURBO [M[-]] [L<pagemask>] [T] [?] [R<n>[X][-][!]] (Blitter only)

- M/M-    Enable/Disable MOS at maximum speed
- L00-LFF The number following L forms a bit mask of pages in RAM that are TURBO'd
- T Throttle the CPU to 2MHz
- ? Query the current BLTURBO settings
- R set per-rom throttling

BLTURBO copies the contents of (slow) motherboard memory to (fast) Chip RAM and causes the CPU to execute from Chip RAM for these pages.
Care should be taken as any writes to the screen memory area will be intercepted. This operates much like
the \*SHADOW command except it can be tuned on a page by page basis. The actual speed achieved is dependent up on which CPU is running

i.e. BLTURBO L03 will cause pages 0 and 1 (zero page and stack) to be executed from Chip RAM

The format of this command's arguments is likely to change in future to allow:
* speed throttling of ROM's/MOS
* speed throttling of shadow memory

## Per-rom throttle

The R action can be used to set certain sideways ROM/RAM slots to be throttled. When a slot is throttled then reads and writes from that ROM slot will occur synchronously with the motherboard phi2 clock at 2MHz. This may be needed for certain ROMs which contain code timing loops for hardware.

The R action should be followed by the hexadecimal (0-F) slot number and optional flags:

* "X" - set the flag in the alternate ROM set i.e. not the current one
* "-" - remove throttling from the ROM
* "!" - write the setting to CMOS configuration so that it will be active at power on/reset/break (note: the "X" flag implies "!")

To review which ROMS are throttled for the current ROM set the `\*BLTURBO ?` shows the currently throttled ROMs

The [[*ROMS|COMMAND:ROMS]] command can be used to discover the currently throttled ROM slots and the configured throttled ROM slots in the alternate ROM set