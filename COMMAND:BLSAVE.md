# *BLSAVE \<filename\> \[#\<dev\>\] \<save addr\> \<end addr+1\>|\<length\>

Load a file into ChipRAM / physical address space

 * \<dev\> - if specified the JIM device with the given hex id will be selected, if not the Blitter/Paula will be selected as appropriate or an error reported if no Blitter/Paula
 * \<load addr\> - if specified the file will be loaded at this address, if not the bottom 24 bits of the file stamp load address will be used

