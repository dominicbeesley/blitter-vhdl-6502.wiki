# *BLSOUND [ON|OFF|DETUNE]

Enables the Blitter/Paula [[OSWORD7|BLTUTIL:API#osword-7-sound]]/BASIC extensions to run. Various operating system vectors are trapped
and the User VIA's timer 1 is used

The command must be used *before* any of the [[*BLSAMLD|COMMAND:BLSAMLD]], [[*BLSAMMAP|COMMAND:BLSAMMAP]] and extended SOUND commands are used

NOTE: as of July 2020:
* the ON/OFF/DETUNE options do nothing
* a BREAK or CTL-BREAK will clear the sample table and heap. In future releases this may change.