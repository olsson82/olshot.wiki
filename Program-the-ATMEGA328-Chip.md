On the PCB there is an ATMega328p-AU chip.

You need to use an USBASP for ISP programmer like [this one](https://www.amazon.com/KeeYees-Downloader-Programmer-Adapter-Microcontroller/dp/B0885RKVMC/ref=sr_1_52?crid=3U7M07EIC83D3&keywords=arduino+spi+programmer&qid=1675585226&sprefix=arduino+spi+prog%2Caps%2C190&sr=8-52)
Pins on the programmer need to be:
1. MOSI
2. 5V
3. X (Not in use)
4. X (Not in use)
5. RESET
6. X (Not in use)
7. SCK
8. X (Not in use)
9. MISO
10. Ground

**Never use external power when the SPI programmer is connected!! The SPI Programmer will give power to the target board it self.**

## Add MiniCore to Arduino Software
First step is to go in to File and Settings, and under Additional boards manager URLS add following: https://mcudude.github.io/MiniCore/package_MCUdude_MiniCore_index.json

Also check that upload is checked under **Show verbose output during**

Next go in to Boards Manager and search for **MiniCore by MCUdude** and install it.

## Importaint about the main unit.

![IMG_3314](https://github.com/olsson82/olshot/assets/122672087/fff6954e-4afa-4e4d-83a1-ee7156934162)

The Pins J6, J7 and J8 needs to be unconnected during programming the bootloader and uploading the code to the chip. This is because of the sd card reader. If you have them connected you will get **Not in sync**

When you have done the programming, you can connect them (Both pins on J6 needs to connect togeter, the same on J7 and J8)


## Burn the bootloader
To use the chip you first need to burn the bootloader. Plug in the cable from ISP programmer to the pcb board.

Select **Atmega328** that you will find under **Tools > Board > Minicore** in the menu.

You will get some new settings in tools menu. This is how they should be setup:

* **BOD: BOD2.7V**
* **Bootloader: Yes (Uart0)**
* **Clock: External 16MHz**
* **EEPROM: EEPROM reatined**
* **Compiler LTO: LTO Disabled**
* **Variant: 328P/328PA**

In **Tools > Programmer** select **USBasp**

Then you selecet Burn Bootloader in the Tools Menu.

## Upload software to chip
When you upload software it's mutch simpler. 

Under **Boards** in Tools menu select **Arduino Nano** And the programmer needs to be **USBasp**

To upload the code then you use **Upload Using Programmer** Insted of ordinary upload.