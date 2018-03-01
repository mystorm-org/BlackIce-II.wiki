
# BlackIce-II Resources

* [BlackIce-II on Github](https://github.com/mystorm-org/BlackIce-II)

    Source code of the hardware, firmware, and examples.
* [BlackIce-II Wiki](Home)

    You're reading it right now!

* [myStorm Forum](https://forum.mystorm.uk)

    A friendly community about your board.

* [Getting started with myStorm BlackIce](https://nanode0000.wordpress.com/2017/08/16/getting-started-with-mystorm-blackice/)

    A very long blog post that 
    discusses design decisions of the original BlackIce board, as well as instructions on how to use. Some things are out of date! For example, you can't
    use the USB2 port (/dev/ttyUSB0) anymore to download an FPGA bitstream. This has to happen over USB1 (/dev/ttyACM0).
    Still, an essential read to understand your board better!

# ICE40 FPGA Resources

* [iCE40 LP/HX/LM Product Page]

    Overview of the full iCE40 product family. Contains lots of resources at the bottom, with data sheets etc.

* [iCE40 LP/HX Family Data Sheet] 

    Description of iCE40 family features, logic blocks, RAMs, PLLs, IOs, pinout etc.

* [iCE40TM LP/HX/LM Family Handbook](http://www.latticesemi.com/view_document?document_id=50497)

    All the gory details of the iCE40.

* [iCE40 Programming and Configuration](http://www.latticesemi.com/view_document?document_id=46502)

    Detailed information about how to download bitstreams into the FPGA over SPI.

* [iCE40 sysCLOCK PLL Design and Usage Guide](http://www.latticesemi.com/view_document?document_id=47778)

    Detailed architecture of the PLLs.

* [Memory Usage Guide for iCE40 Devices](http://www.latticesemi.com/view_document?document_id=47775)

    Detailed information about the capabilities of iCE40 memories, and how to use them in your design.

* [Lattice ICE Technology Library](http://www.latticesemi.com/view_document?document_id=52046)

    Handbook with cell primitives. Check out the Yosys ```ice40/cells_sim.v``` file for Verilog models of the ICE40
    primitives. You can find the location by executing: ```yosys-config --datdir/ice40/cells_sim.v```

    The most useful primitives will be those of the IOs (e.g. SB_IO), RAMs, and PLLs. (Note that some primitives
    may be ```ice40/cells_sim.v``` but as a black box only, without an actual simulation model!)

[iCE40 LP/HX/LM Product Page]: http://www.latticesemi.com/en/Products/FPGAandCPLD/iCE40
[iCE40 LP/HX Family Data Sheet]: http://www.latticesemi.com/view_document?document_id=49312

# STM32L433 Resources

* STM32L433RCT6

    Name of the exact STM32L433 controller that's soldered on your board.

* [STM32L433 Product Page]

    Home page with links to a lot of STM32L433 microcontoller resources

* [STM32L433xx Datasheet]

    PDF with feature list, block diagrams, pinouts, address maps. Not quite the detail of the reference manual, but a good starting point.

* [STM32L4xxxx Reference Manual]

    Large PDF. If you really want to know all the ins and outs of the microcontroller, this is the document to get.

* [GNU ARM Embedded Toolchain]

    When you want to run custom firmware on the microcontroller.

* STM32L433RC Special Pin Assignment: Table starts on page 56 of the [STM32L433xx Datasheet]

    This is important if you want to use special features, such as the QUADSPI interface between the STM32 and the FPGA.
    The STM32L433RC uses a LQFP64 package, as seen in figure 7 on page 57.

* [STM32CubeL4 Development Libraries](http://www.st.com/en/embedded-software/stm32cubel4.html)

    The [firmware](https://github.com/mystorm-org/BlackIce-II/firmware) directory of the BlackIce-II repo should give you
    a good starting point to start developing your own STM32 firmware. But it's only a subset of the humongous amount of 
    driver and example software that's available on the ST website.


[STM32L433 Product Page]: http://www.st.com/content/st_com/en/products/microcontrollers/stm32-32-bit-arm-cortex-mcus/stm32-ultra-low-power-mcus/stm32l4-series/stm32l4x3/stm32l433rc.html
[STM32L433xx Datasheet]: http://www.st.com/content/ccc/resource/technical/document/datasheet/f7/a0/fc/27/24/4e/4f/3f/DM00257192.pdf/files/DM00257192.pdf/jcr:content/translations/en.DM00257192.pdf
[STM32L4xxxx Reference Manual]: http://www.st.com/content/ccc/resource/technical/document/reference_manual/group0/b0/ac/3e/8f/6d/21/47/af/DM00151940/files/DM00151940.pdf/jcr:content/translations/en.DM00151940.pdf
[GNU ARM Embedded Toolchain]: https://developer.arm.com/open-source/gnu-toolchain/gnu-rm/downloads

# Miscellaneous 

* [IS61WV25616EDBLL-10TLI](http://www.issi.com/WW/pdf/61-64WV25616EDBLL.pdf) 512KByte SRAM

    Note: the [board schematic] says IS62WV25616DBLL-10TLI, but this component has been discontinued and replaced by the IS61WV25616EDBLL-10TLI.

* CH340G USB-to-Serial Converter pinout

![CH340G pinout](./assets/CH340G-pinout.gif)

* [SN74CBTLV3257](http://www.ti.com/lit/ds/symlink/sn74cbtlv3257.pdf) 4-Bit Multiplexer/Demultiplexer

    Although not named, you can find this chip in the top right part of the [board schematic], right above the 100 MHz oscillator.

[board schematic]: https://github.com/mystorm-org/BlackIce-II/blob/master/hardware/BlackIce.pdf