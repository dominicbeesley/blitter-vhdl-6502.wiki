# *BLSAVE \<filename\> \[#\<dev\>\] \<save addr\> \<end addr+1\>|\<length\>

Load a file into ChipRAM / physical address space

 * \<dev\> - if specified the JIM device with the given hex id will be selected, if not the Blitter/Paula will be selected as appropriate or an error reported if no Blitter/Paula
 * \<save addr\> - the file will be saved from this address
 * \<end addr\> - the file will be saved up to, but not including, this address
 * \<length\> - the file will be this length

