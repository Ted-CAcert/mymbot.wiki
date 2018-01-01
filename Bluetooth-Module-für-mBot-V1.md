# Bluetooth Module für mBot V1
This page describes the communication module used to remote control the mBot via a Bluetooth enabled smartphone, similar to the [mBot-2.4G-Wireless-Serial](mBot-2.4G-Wireless-Serial), which does the same using RF instead of Bluetooth. 

The Module uses the BLE (Bluetooth Low Energy) protocol to communicate, which is included in the Bluetooth V4.0 specification. 

Note that this device is different from the "Me Bluetooth Modul (Dual Mode) V1", which can be connected to the mBot using the RJ25 sockets. I don't know that one yet, so I can't say much about differences or common things.

## Hardware

The device consists mainly of a [ELET114A module](http://wiki.sunfounder.cc/images/f/f1/ELET114A_Datasheet_v1.0.pdf), which itself seems to be based on a [NUC100 microcontroller from Nuvoton](https://www.nuvoton.com/resource-files/DS_NUC100_120_Series_EN_V1.00.pdf) (ARM Cortex M0 - core) and a [Cypress CYW20710A1KUBXG Bluetooth Transceiver](http://www.cypress.com/file/298116/download) to do the Bluetooth communication.

## BLE Details

Found some basics about working with BLE on Linux at the [RPi Bluetooth LE page](https://elinux.org/RPi_Bluetooth_LE)

Discovery with `sudo hcitool lescan` worked as described there, the devicename returned is "Makeblock_LE"

### Primary Services

The `primary` command returns this services:

 * attr handle: 0x0001, end grp handle: 0x0007 uuid: 00001800-0000-1000-8000-00805f9b34fb
 * attr handle: 0x0008, end grp handle: 0x000b uuid: 00001801-0000-1000-8000-00805f9b34fb
 * attr handle: 0x000c, end grp handle: 0x0010 uuid: 0000ffe1-0000-1000-8000-00805f9b34fb
 * attr handle: 0x0013, end grp handle: 0xffff uuid: 0000ffe4-0000-1000-8000-00805f9b34fb

### Characteristics

The `characteristics` command returns this characteristics:

