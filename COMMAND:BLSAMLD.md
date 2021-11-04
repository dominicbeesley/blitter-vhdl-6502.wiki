# *BLSAMLD \<filename\> \<SN\> [reploffs]
------------------------------------

* SN      - sample slot number in hex 0..1F
* reploffs- repeat offset in hex, the sample will repeat continuously from this point to its end once it has reached its end

Loads a sample (max. size 64k) into a sample slot. First if there is already a sample in this slot it will be freed from
the heap then the file will be checked for size and a new allocation made on the heap if possible and the sample will be 
loaded.

The sound system expects samples for instruments to be recorded at middle C at a sample rate of 8372 which for a middle
C note should repeat every 32 samples at the fundamental middle C frequency making it easy to specify repeat offsets.

It is often worthwhile for bass instruments to sample at a double sample rate and add 48 (an octave) to the SOUND pitch
to avoid aliasing.