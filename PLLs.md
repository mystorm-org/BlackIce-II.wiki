
# Introduction

The BlackIce-II board has a 100 MHz oscillator that feeds straight into the FPGA.

Very often, we want to run part or all of our logic at different clock speed.

This is where PLLs (Phase Locked Loop) enter the picture. It's a fundamental building block, present
is most chips of some complexity, that can be configured to generate a clock with a wide
range of frequencies.

The ICE40 HX4K FPGA on your board has 2 such PLLs.


