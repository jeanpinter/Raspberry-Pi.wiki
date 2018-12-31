# Raspberry-Pi

This project explores Raspberry Pi. It contains both embedded software and device drivers that I develop on my Raspberry Pi 3 Model B+. Due to lack of data-sheet, although the BCM2837B0 is the chip on this model, _BCM2835 ARM Peripheral_ data-sheet is referenced for this project. However, the physical address used in the programs are correct.

## GpioDirectAccess

This is a stand-alone program which contains utility files that access GPIO registers directly. It is intended to be run on user space.  

## SimpleCharDrv

This file is a template for writing character device driver. It contains the framework of the essential functions needed for a character device driver. 