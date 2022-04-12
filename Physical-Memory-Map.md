"Physical Memory Map"
---------------------

ChipRAM and hardware registers can be accessed using the FRED/JIM paging mechanism on all processors or 
directly by processors that support >64k addressing i.e. 65816, 68008, 68000, etc

The map below shows the memory map that is maintained by the [[Blitter Support Rom|BLTUTIL ROM]]


        00 0000         +-----------------------+----+
                        | BLTURBO shadow memory | B  |see BLTURBO command
        00 8000         +-----------------------+----+
                        | BLUTILS ROM workspace | BP |see below
        00 C000         +-----------------------+----+
                        | BBC B/Elk "Hazel"     | B  |  see HAZEL
        01 0000         +-----------------------+----+
                        |                       |    |
                        | User memory           | BP |
                        |                       |    |
        HEAPBOT         +-----------------------+----+  see HEAP OSWORD, ...
                        |                       |    |
                        | Memory heap           | BP |  Used by various commands to load data
                        |                       |    |  
        HEAPTOP         +-----------------------+----+  see HEAP OSWORD, ...    
                        |                       |    |
                        | Empty (depending on   | B  |
                        |  what ram is fitted)  |    |  
        60 0000 (B)     +-----------------------+----+
                        |                       |    |
                        | Battery backed SWRAM  | B  |
                        |                       |    |  
        80 0000 (B)     +-----------------------+----+
                        |                       |    |
                        | Flash ROM             | B  |
                        |                       |    |  
        90 0000 (B)     +-----------------------+----+
                        |                       |    |
                        | Flash repeats         | B  |
                        |                       |    |  
        C0 0000 (BP)    +-----------------------+----+
                        | RESERVED              |    |
        FA 0000 (BP)    +-----------------------+----+
                        | HDMI memory and       |    |
                        | registers             |    |
        FC 0000 (BP)    +-----------------------+----+
                        | Debug and version     |    |
                        | info                  |    |
        FE FC00 (B)     +-----------------------+----+
                        | Chipset registers     | BP |
        FE FD00 (B)     +-----------------------+----+  
                        | BLANK                 |    |
        FF 0000 (B)     +-----------------------+----+  
                        + BBC Micro main board  | B  |
                        +-----------------------+----+

HEAPTOP may be at:
 - 08 0000 - Paula
 - Top of ChipRAM on Blitter if BB RAM is fitted
 - Top of ChipRAM - 02 0000 if BB RAM is not fitted (rest used for volatile SWRAM) - note: current firmware BB RAM is always present

TODO: Add info on VERSION banks and repeating chipset/version

# Workspaces Quick Overview

The BLTUTIL ROM reserves certain areas for its own use. It is recommended that these memory areas not be used by user applications. Instead the [[Heap|BLTUTIL:Heap]] Management [[OSWORDs|BLTUTIL:API]] should be used.

# [[BLTURBO|Command:BLTURBO]] Workspace
This area is used by the BLTURBO command to provide "fast" shadow memory to faster CPUs using the BLTURBO command. This area should not be used in 8-bit CPUs (65xx, 65816, 6809, Z80, etc). It may be used by 16/32 bit CPUs (68008, 68000, 8086, etc)

In 8 bit processors this memory can be overlaid over the bottom 32k of the 8-bit memory map. This is usually done using the [[*BLTURBO|Command:BLTURBO]] command but can also be controlled direct by poking the [[BLTURBO hardware register|HWREG:BLTURBO]]

# ROM Workspace 
This workspace is maintained by the BLTURBO ROM in the 65xx modes where the BLTURBO ROM is fitted. In 16/32 bit CPU modes this area may be used by user
applications.

These addresses may be changed without notice, they are listed here to aid debugging / development of the BLTUTIL rom.

Addresses not covered in the lists in below in the range 00 8000 - 00 C000 should be considered as being reserved

## HEAP Management
        00 8000..3      CHECKSUM                        ; reserved for checksum
        00 8004..5      HEAPTOP         (pages)         ; memory limit
        00 8006..7      HEAPBOT         (pages)         ; user memory top
        00 8008..9      HEAPLIM         (pages)         ; lower limit for heap
        00 800A..B      HEAPFREE        (pages)         ; first free heap block 


## SOUND sample pointer table

        00 8100..1      Sample 0 start page number
        00 8102..3      Sample 0 length bytes
        00 8104..5      Sample 0 repeat offset bytes
        00 8006         -
        00 8107         Sample 0 flags
                        - $80 present i.e. if not set there's nothing loaded here                       
        ...above repeats for 31 samples
        00 81FF

## SOUND workspace PAGE

        00 8300         SOUND Enabled
        00 8301         --- spare ---
        00 8302         old INSV
        00 8304         old REMV
        00 8306         old CPNV
        00 8308         old BYTEV

        --- see bltutil.inc TODO: update here when bltutil.inc settled --



## SOUND buffers

        00 8400..A7     SOUND BUFFERS

## 65816 native vectors

        00 8FF0..F      65816 NATIVE MODE VECTORS

When the 65816 is in native mode, the boot flag is set and a vector pull occurs it is fetched from 008Fxx. This can be used to add native vectors when running  an unmodified MOS

## HEAP BLOCK

The topmost page of the heap area is reserved to contain heap allocation table entries:
        Blitter=1BFF00, Paula=07FF00

The allocation table is a single page of 64 entries each entry is
        +0      16bit   PageNum
        +2      16bit   Flags | Number of pages
                Flags are in top two bits of Number of pages
        $80     Entry is used
        $40     Entry is a free "hole" in the map