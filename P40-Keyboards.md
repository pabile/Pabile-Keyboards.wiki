# Pabile 40-key keyboard 

The Pabile P40 is a compact, 40-key custom keyboard platform designed for hobbyists and keyboard enthusiasts. It comes in two layout options: staggered and ortholinear, providing flexibility in typing style and form factor. The P40 has gone through multiple hardware revisions, with continuous improvements in features and ease of assembly. 

## P40 Staggered 

The P40 Staggered features a 4×10 staggered key layout, offering a compact yet familiar typing experience. It is built around a custom PCB designed for MX-compatible switches and powered by a Pro Micro microcontroller. 

* Top Plate: Stainless steel for structural rigidity
* Bottom Enclosure: 3D-printed to allow rapid prototyping and design iteration
	
![p40 staggered](https://github.com/pabile/Pabile-Keyboards/blob/main/img/p40-001.jpg)

## P40 Ortholinear 

### Version 1 
The first P40 Ortho PCB was designed with flexibility in mind: 

* Compatible with MX and ALPS-style switches
* Dedicated pads for 3mm LEDs, enabling optional per-key backlighting
* Powered by a Pro Micro microcontroller, fully compatible with custom firmware such as QMK
* Optional 2U spacebar support with stabilizer mounts for a MIT-style layout

![p40 with alps](https://github.com/pabile/Pabile-Keyboards/blob/main/img/p40-002.jpg)

### Version 2 (Unreleased) 

This version introduced several experimental features and was primarily used as a development platform. It was never publicly released. Key changes: 

* Onboard ATmega32U4 microcontroller (no external controller required)
* Footprints for hotswap MX switch sockets
* Support for up to four EC11 rotary encoders
* Backlight support removed to simplify routing and reduce complexity
* Four breakout pins for RGB lighting or other external add-ons

![atmega32u4](https://github.com/pabile/Pabile-Keyboards/blob/main/img/p40-003.png) 

![up to 4 rotary encoders](https://github.com/pabile/Pabile-Keyboards/blob/main/img/p40-004.png)

### Version 3 

Version 3 reverted to the Pro Micro footprint, allowing support for both standard Pro Micro controllers and NRF52840-based development boards for wireless functionality. 

Notable changes include: 
* Per-key RGB backlighting using SK6812 LEDs
* Mounting holes for hotswap MX switch sockets
* Provisions for a power switch and battery connections
* North-facing switch orientation for improved LED illumination and keycap compatibility

![p40 ortho](https://github.com/pabile/Pabile-Keyboards/blob/main/img/p40-005.jpg)

### Version 4
Version 4 updated the design to use the RP2040 microcontroller in a Raspberry Pi Pico footprint, providing greater processing power and flexibility for advanced firmware features. Aside from this controller change, all other features remain identical to Version 3.


### Resources
#### Assembly guides: 
* [Pre-assembly guide](https://sites.google.com/site/pabile/pre-assembly-guide)
* [Assembly guide for P40 Staggered](https://pabileonline.blogspot.com/2020/02/p40s-v2.html)
* [Assembly guide for P40 Ver 2](https://pabileonline.blogspot.com/2020/11/p40ortho-assembly-guide.html)

Staggered version 

* [Schematics](https://github.com/pabile/Pabile-Keyboards/blob/main/pcb/p40/Schematic_P40-Ver2_2021-06-15.pdf)
* [PCB Gerber Files](https://github.com/pabile/Pabile-Keyboards/blob/main/pcb/p40/Gerber_P40%20Stag%20PCB_V2%20Final.zip)
* [Top Plate Gerber Files](https://github.com/pabile/Pabile-Keyboards/blob/main/pcb/p40/Gerber_P40%20Stag_Top_Plate.zip) 
* [Casing 3D Model (STL)](https://cults3d.com/en/3d-model/gadget/4x10-staggered-mechanical-keyboard-v2)
* [QMK Keyboard Folder](https://github.com/qmk/qmk_firmware/tree/master/keyboards/pabile/p40)
* [Pre-compiled QMK Firmware](https://github.com/pabile/Pabile-Keyboards/tree/main/firmware_precompiled) 

Ortholinear version 
 
* [PCB Ver 1 Gerber Files](https://github.com/pabile/Pabile-Keyboards/blob/main/pcb/p40/Gerber_PCB_P40v1_Ortho_2220.zip) 
* [PCB Ver 1 QMK Keyboard Folder](https://github.com/qmk/qmk_firmware/tree/master/keyboards/pabile/p40_ortho) 
 
* [PCB Ver 2 Schematics](https://github.com/pabile/Pabile-Keyboards/blob/main/pcb/p40/p40o_v2/Schematic_P40-Ver2.pdf) 
* [PCB Ver 2 Gerber Files](https://github.com/pabile/Pabile-Keyboards/blob/main/pcb/p40/p40o_v2/Gerber_P40-Ver2_PCB_P40-Ver2i.zip) 
* [PCB Ver 2 BOM](https://github.com/pabile/Pabile-Keyboards/blob/main/pcb/p40/p40o_v2/BOM_P40-Ver2.csv) 
 
* [PCB Ver 3 Schematics](https://github.com/pabile/Pabile-Keyboards/blob/main/pcb/p40/Schematic_P40_Ortho-v3.pdf) 
* [PCB Ver 3 Casing 3D Model (STL/f3D)](https://cults3d.com/:1645979) 
* [PCB Ver 3 Casing drawing for stacked acrylic](https://github.com/pabile/Pabile-Keyboards/tree/main/_casings/p40/ortho/p40v3) 
 
* [PCB Ver 4 Schematics (Common with P48)](https://github.com/pabile/Pabile-Keyboards/blob/main/pcb/p40/Schematic_7x7-Matrix-Rev1.pdf) 
* PCB Ver 4 Gerber Files
* PCB Ver 4 Casing 3D Model (STL)
* PCB Ver 4 Casing drawing for stacked acrylic