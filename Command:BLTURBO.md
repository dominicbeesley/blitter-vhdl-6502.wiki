\*BLTURBO [M[-]] [L<pagemask>] [T] [?] (Blitter only)
----------------------------------

- M/M-    Enable/Disable MOS at maximum speed
- L00-LFF The number following L forms a bit mask of pages in RAM that are TURBO'd
- T Throttle the CPU to 2MHz
- ? Query the current BLTURBO settings


BLTURBO copies the contents of (slow) motherboard memory to (fast) Chip RAM and causes the CPU to execute from Chip RAM for these pages.
Care should be taken as any writes to the screen memory area will be intercepted. This operates much like
the \*SHADOW command except it can be tuned on a page by page basis. The actual speed achieved is dependent up on which CPU is running

i.e. BLTURBO L03 will cause pages 0 and 1 (zero page and stack) to be executed from Chip RAM

The format of this command's arguments is likely to change in future to allow:
- speed throttling of ROM's/MOS
- speed throttling of shadow memory

