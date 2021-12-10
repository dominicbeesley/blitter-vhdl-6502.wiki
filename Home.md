# Hardware

The "Blitter board" is not solely intended to be used with this firmware. It could be used to try out FPGA designs in any 65xx or 65816 motherboard. For an oversight of the hardware features see [[Mk.3 Hardware Overview]]

# Blitter Board Firmware

The "Blitter board" is a series of boards aimed at the Acorn 8-bit Microcomputer range. The board can replace the CPU in an Acorn 8-bit computer such as the BBC Micro, Electron or Master to provide extra functionality and the ability to use different CPUs in place of the 6502. Though the boards are designed primarily to be use in the Acorn series of computers. However, the Mk.3 board could be used to replace a 6502, 65c02, 65816 in other machines so long as it can be made to physically fit. This site, however, is dedicated to the vhdl firmware for using the board in Acorn 8-bit machines. 

As well as replacing or upgrading the CPU the boards provide a set of enhancements to the machine:

* Blitter - a co-processor which can plot graphics to screen memory very quickly - roughly modelled on the Amiga's Blitter (Agnus)
* Sound chip - an enhanced sound card which provides 4 or more 8 bit PCM channels - roughly modelled on the Amiga's Paula sound chip
* A raster chaser - "Aeris" a co-processor which can update hardware registers at various points on the screen during screen scanning - analogous to but quite different to the Amiga's Copper
* DMA - a pseudo DMA which can be used to rapidly move data in memory or to stream data to or from Hardware

Memory expansion:
* Full Sideways ROM/RAM in various configurations (Flash EEPROM, Fast RAM, Battery Backed RAM)
* Page-Wide expansion (access to all memory and devices using [FRED/JIM](https://raw.githubusercontent.com/dominicbeesley/DataCentre/master/jim-spec-2019.txt) paging)
* For 16/32 bit CPUs a linear address space
* Soft or Hard CPUs with separate configurations
* Alternative CPU's. The main CPU can be replaced with either an FPGA IPCore CPU (T65) or with a plug-in cpu
* Two ROM sets for 16 bit CPUs which can be switched at boot time

This site, as well as documenting the VHDL sources, will document the usage of the [[Blitter Support ROM|BLTUTIL ROM]] which provides various services and extensions to he BBC MOS.