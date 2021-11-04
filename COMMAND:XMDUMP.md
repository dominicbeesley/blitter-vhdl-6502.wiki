
# *XMDUMP [-8|-16] [\#\<dev\>] \<start\> \<end\>|+\<len\>
-----------------------------------------------

* -8      Force 8 columns output
* -16     Force 16 columns output
* \#\<dev\> Specify device number (Blitter=&D1, Paula=&D0)
        If no device number is specified Blitter/Paula will be selected if present
* \<start\> Start address in JIM memory
* \<end\>   End address
* +\<len\>  Show \<len\> bytes