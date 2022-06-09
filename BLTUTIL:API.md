# API

The [[Blitter Support ROM|BLTUTIL ROM]] provides a software API for controlling the memory map and playing sound samples.

# OSWORDS

Note: all the OSWORDS are litte-endian, even on the 6x09. 

TODO: the heap at present is cleared on Break. However, it is intended in future that it be retained either across break. At present because the 6x09 and 6502 use different endianness internally the heap cannot be retained when CPUs are switched but this may change in future. User-mode applications should not rely on the internal structure of the heap as this *will* change.

## OSWORD 7: SOUND

        The MOS OSWORD/BASIC SOUND command is extended as follows:
        Channels between &4000 - &5FFF are intercepted by the blitter sound i.e. add &4000 to normal sound command
        Channels 0..7 are allowed hardware dependent whether 4 or 8 channels are supported
                        where an unsupported channel is used it will not play but will be queued
                        as per usual.
        A sample number can be passed in the high byte of Volume so for full volume, sample #2 pass
                        &02F1 as the volume
        If no sample number is passed (i.e. the top byte of volume is 00 or FF then the sample number as mapped
                        with the \*BLSAMMAP command will be used)
        Sync can be 0..7 instead of 0..3


## OSWORD 99: BLTUTILS

All BLTUTILs control and memory OSWORDs are through a single OSWORD $99 operation codes for different functions
are passed in offset 2 of the memory block:

        A=&99
        +0      Input parameter length
        +1      Output parameter length 
        +2      OP or rom number if < 16

## OSWORD 99, OP < 16 Get ROM/SWRAM ChipRAM base address (Blitter only)

This call returns the base address of the given ROM in chip RAM

        Input
                +2      rom #
                +3      flags

        Input Flags:
                &80     current rom set         The currently in-use rom set will be returned, other wise the map indicate by bit 0
                &40     alternate rom set       The alternate rom set will be returned use with &80, this will return alternate
                &20     ignore mem inhibit      Even if the blitter roms are inhibited this will return the blitter address
                &01     force map 1             Return map 1 regardless off current set

        Output
                +2      Return flags
                +3..4   Chipram page # of rom base

        Return Flags
                &80     Is in flash rom
                &40     Is in a system socket or blitter inhibited or not present
                &20     Blitter has been inhibited
                &01     Map 1


If the blitter is not present or inhibited (and ignore mem inhibit flag is not set) then the page returned will
be &FF80 and the sys flag will be set


## OSWORD 99, OP=&10 Allocate Chip RAM from Heap

Allocate a block of memory from the [[heap|BLTUTIL:Heap]]. Blocks are always allocated as a whole number of pages.

First any previously freed memory will be searched for the smallest block that is large enough to fulfil the request. If no matching block is found then the heap will try to extend downwards, if there is not room then the call will fail and return $FF in the high page number >$FF00. The lower byte of the return value (at offset 3) may indicate the reason for failure. Other failure codes may be added in future.

        Error 
                    0   Blitter/Paula not present
                    1   Out of memory
                    2   Out of free slots
                    3   Bad request (either request too large or 0)

The current implementation allows a maximum of 64 blocks on the heap, this may change in future.

        Input
                +3..4   Number of pages to allocate
        Output
                +3..4   Page number of memory block or $FFxx for fail (see above)

The call may fail if there is not enough free space or the Blitter or Paula can't be found or a zero length block is requested.


## OSWORD 99, OP=&11 Free a block of memory

A previously allocated block will be freed. The block will be returned either to the list of free blocks or merged with
any neighbouring blocks. If the block is at the bottom of the [[heap|BLTUTIL:Heap]] the heap will close up.

        Input
                +3..4   Page number of the block to free.

---move this to a general discussion of the heap
This call will attempt to allocate a block of memory on the heap. The heap is limited to 64 blocks of memory but
can allocate any size block that will fit in memory between the low heap limit and the top of memory.

By default the heap can grow all the way down to the top of the 

# OSWORD 99, OP=&12 Set HEAPBOT (not yet implemented)

The [[heap|BLTUTIL:Heap]] grows downwards from the upper limit (Blitter=1DFFFF, Paul=07FFFF) towards HEAPBOT (default 010000)
This call can be used to set HEAPBOT, if HEAPBOT cannot be moved (i.e. < 01000 or > hardware limit or clashes
with already allocated heap an error will be indicated in the return value)

        Input
                +3..4   new value for HEAPBOT
        Output
                +3      0 for success, -ve for error

