# Raspberry-Pi

This project explores Raspberry Pi. It contains both embedded software and device drivers that I develop on my Raspberry Pi 3 Model B+. Due to lack of data-sheet, although the BCM2837B0 is the chip on this model, _BCM2835 ARM Peripheral_ data-sheet is referenced for this project. However, the physical address used in the programs are correct.

## BCM2837

The I2C subdirectory contains a program that writes to an EEPROM through Broadcom Serial Control via I2C bus. It invokes utility functions in GPIO subdirectory to set GPIO pins to ALT functions.

## GpioDirectAccess

This is a stand-alone program which contains utility files that access GPIO registers directly. It is intended to be run on user space.  

## SimpleCharDrv

These files are templates for writing character device driver. They contain the framework of the essential functions needed to write a character device driver. 