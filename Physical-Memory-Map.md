"Physical Memory Map"
---------------------

ChipRAM and hardware registers can be accessed using the FRED/JIM paging mechanism on all processors or 
directly by processors that support >64k addressing i.e. 65816, 68008, 68000, etc

The map below shows the memory map that is maintained by the [[Blitter Support Rom]]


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
        HEAPTOP         |                       |    |  
        1C 0000 (B)     +-----------------------+----+  see HEAP OSWORD, ...    
        08 0000 (P)     |                       |    |
                        | SWRAM                 | B  |  
                        |                       |    |  
        20 0000 (B)     +-----------------------+----+
                        |                       |    |
                        | RAM repeats           | B  |
                        |                       |    |  
        80 0000 (B)     +-----------------------+----+
                        |                       |    |
                        | Flash ROM             | B  |
                        |                       |    |  
        90 0000 (B)     +-----------------------+----+
                        |                       |    |
                        | Flash repeats         | B  |
                        |                       |    |  
        FE 0000 (BP)    +-----------------------+----+
                        | BLANK                 |    |
        FE FC00 (B)     +-----------------------+----+
                        | Chipset registers     | BP |
        FE FD00 (B)     +-----------------------+----+  
                        | BLANK                 |    |
        FF 0000 (B)     +-----------------------+----+  
                        + BBC Micro main board  | B  |
                        +-----------------------+----+