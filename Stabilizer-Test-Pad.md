The **Stabilizer Test Pad** (STP), also referred to as _Only Stabs_, is a dedicated platform for testing PCB-mounted MX stabilizers. 
 
It is designed to verify stabilizer fit, alignment, and smoothness before final keyboard assembly. The STP can also function as a macro pad when paired with a controller that uses a Pro Micro–compatible footprint, and it supports common keyboard firmware such as QMK and VIAL. 
 
![fully assembled](https://github.com/pabile/Pabile-Keyboards/blob/main/img/stp-assembled.jpg)

## Specifications 
* Compatibility: PCB mount MX stabilizers (both clip-on and screw-in types); MX compatible switches; Kailh CPG151101S or compatible socket; Pro Micro or similar footprints 
* PCB Dimension: 119mm x 59mm x 1.6mm FR4  
* Supports: 5x 2.0u and 1x 6.0u stabilizers 

## Checklist to build a Macro Pad
* 1x Stabilizer Test Pad PCB
* 4x M2x6mm bolt
* 4x M2x4mm bolt
* 4x M2x8mm stand-off
* Rubber bumpons
 
* 6x Kailh CPG151101S or compatible socket
* 6x SK6812-mini-e LED
* 1x Pro Micro microcontroller (ATMEGA32U4, RP2040 or NRF52840)
* 5x 2U PCB mount MX stabilizer
* 1x 6.25U PCB mount MX stabilizer
* 6x MX compatible switches
* Set of compatible keycaps
 
* Casing set 
    * Bottom cover: 3MM acrylic sheet; M2 bolt and stand off set (4x each)
    * 3D Printed Casing: 4x M2x6mm self tapping screw

 

## PCB

![top](https://github.com/pabile/Pabile-Keyboards/blob/main/img/stp_top.png)
 
![bottom](https://github.com/pabile/Pabile-Keyboards/blob/main/img/stp_bottom.png)
 
![LED GND orientation](https://github.com/pabile/Pabile-Keyboards/blob/main/img/stp-gnd-loc.png)
 
![keycap size guide](https://github.com/pabile/Pabile-Keyboards/blob/main/img/stp-keycap-guide.jpg)

## Resources
* [Pre-Assembly Guide](https://sites.google.com/site/pabile/pre-assembly-guide) 
* [PCB Schematics](https://github.com/pabile/Pabile-Keyboards/blob/main/pcb/stp/Schematic_Stabilizer-Tester-Pad.pdf) 
* [QMK-Vial Configuration Files](https://github.com/pabile/Pabile-Keyboards/tree/main/qmk_firmware/keyboards/pabile/stp)
* [QMK-Vial Compatible Firmware for RP2040](https://github.com/pabile/Pabile-Keyboards/blob/main/firmware_precompiled/vial/pabile_stp_vial.uf2)




