The Mk.3 board is intended to provide as many facilities as possible in a form factor that will fit neatly in a BBC Model A/B/B+, Electron or Master 128. It is hoped that it might prove useful in other 6502 computers for general FPGA development.

![Hardware as a png](https://github.com/dominicbeesley/blitter-vhdl-6502/blob/main/doc/mk3-components.png?raw=true)

![Hardware as a png](https://github.com/dominicbeesley/blitter-vhdl-6502/blob/main/doc/mk3-components.avg?raw=true)


# FPGA, 48MHz oscillator, JTAG, Reset FPGA

These form the heart of the board. The FPGA controls all the other resources. If you wish to develop your own Firmware then you will need to program this first. See [[FPGA Development Overview]] for documentation and examples

# Aux Power, Fuse, Voltage Regulators, Power LED

These form the power delivery circuitry. They are always fitted

# Alternate Firmware

Certain larger MAX10 FPGAs allow the loading of dual-boot firmwares. This header can be used to select an alternative firmware

# SD Card

This micro SD slot can be used to access data on an SD card. Currently the Firmware and Support ROM have not been updated to use this.

# Audio

Two channels of stereo sound are output. There are two headers - one is filtered with a simple low-pass filter the other is unfiltered.

# Real Time Clock

This device can be accessed using the i2c bus and can be used for storing and maintaining the time and date. This can be used to extend the operating system in the BBC/Electron to provide services similar to those in the Master Series. The BLTUTIL ROM commands to control this are still under development.

# EEPROM

This device is an i2c serial EEPROM which can be used to store configuration information. This can be used to extend the operating system in the BBC/Electron to provide services similar to those in the Master Series. The BLTUTIL ROM commands to control this are still under development.

The EEPROM is 64kb in side (8KB) this is significantly larger than that available in the Master Series and will allow more data to be stored. See [[EEPROM Memory Map]] for details of where extended data can/should be stored.

# i2c header

External devices may be connected here. 

NOTE: this header is connected direct to FPGA pins and is NOT 5V tolerant. External level shifters must be used with external devices.

# CPU/RPi expansion headers

These headers can be used for User Expansion projects or to take a series of "hard CPU" expansion boards:
* [[65x02, 65816, 6809|CPUEXP:65xx:6x09]]*
* [[68000/68008/68010|CPUEXP:68k]]
* [[8088/8086|CPUEXP:8088:8086]]**
* [[Z80|CPUEXP:Z80]]*
* [[ARM|CPUEXP:ARM]]**
* [[RPi|CPUEXP:RPI]]**

\* Some boards not yet developed but have been proved on the Mk.1/Mk.2 boards
\** Some boards are planned but not yet tested

The expansion headers carry a set of signals from [[multiplexed PORTs|FPGADEV:EXP:PORTS]] to allow more expansion pins than there are available FPGA pins.

# User buttons, Status LEDs

These could be used in Alternate firmwares for simple user interfacing. In the current Firmwares they provide simple debugging facilities.

# Firmware BOOT Config

This header is intended to be used to configure the firmware at boot/reset time. The pins are connected to [[expansion PORT G|FPGADEV:EXP:PORTS]] which is read during reset by the current firmware. They can be used as General I/O in [[Alternate firmwares|FPGA Development Overview]]

# User jumpleads / AUX IO

This header may be used for extra configuration options or to attach flying leads to various devices on a BBC Micro/Electron/Master motherboard.

[[FIRMWARE:AUXIO:Overview]]

# Fast 10ns RAM

This is used to provide the normal ChipRAM which is used by the Firmware's [[Chipset]] or for main memory by [[alternative CPUs|Hard CPUs]]

# SuperCap, Supervisor, Battery Supervisor, Battery Backed RAM

Together these components are used to provide facilities for battery backed RAM. The RAM chip can be up to 1MB in size and used to provide:

* Battery backed sideways RAM
* A persistent RAM disk*

The Battery Backed RAM has a 45ns access time and so is slower than ChipRAM. 

The supervisor chips ensure that during a power down/reset the FPGA and CPU are held in reset to avoid memory corruption.

\* RAM disk not yet implemented in the BLTUTIL ROM.

# Motherboard Config

The Blitter board may be fitted in different computers (in theory any 6502/65816 machine that allows the board to physically fit). However different 65xx series CPUs have slightly different pinouts. These jumpers allow the board to be configured for different machines.

# HDMI

An experimental second FrameBuffer is being developed to allow display on newer HDMI/DVI monitors and to provide extended screen modes with more colours.

# Optional components

Not all of the components are required. Many can be omitted if not needed or on cost grounds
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

Note also that the MAX10 FPGA comes in various grades and sizes which can be interchanged (with a suitable firmware build). The smaller FPGAs will not be able to supply all of the firmware facilities.