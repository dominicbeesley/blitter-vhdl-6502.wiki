The Mk.3 board is intended to provide as many facilities as possible in a form factor that will fit neatly in a BBC Model A/B/B+, Electron or Master 128.

![Hardware as a png](https://github.com/dominicbeesley/blitter-vhdl-6502/blob/main/doc/mk3-components.png?raw=true)

Not all of the components are required. Many can be omitted if not needed:
* EEPROM
* RTC 
* HDMI
* SDCARD
* Supercap may be omitted if battery backed RAM is not required
* RAM 0-4 parts can be fitted, there is space for 2 more 10ns parts on the reverse
* Flash EEPROM
* Supervisor ICs can be omitted but battery backed RAM may be corrupted on power cycles
* Expansion headers: to fit in an unmodified Electron case these should be omitted
* firmware config may be omitted or fitted with wire links to fit in an Electron case
* user jumpleads can be omitted or fitted with wire links to fit in an Electron case
