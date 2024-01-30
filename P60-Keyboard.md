Pabile 60-Key is a 5x12 grid ortholinear keyboard powered by RP2040 Pico microcontroller. P60 features one rotary encoder at top right corner, north facing hot swap MX switch sockets and per key RGB backlight. 

![p60](https://github.com/pabile/Pabile-Keyboards/blob/main/img/p60-004.jpg)

## Layouts Supported

![kle](https://github.com/pabile/Pabile-Keyboards/blob/main/img/p60-layout.jpg)
[kle](http://www.keyboard-layout-editor.com/##@_name=P60%3B&@=0,0&=0,1&=0,2&=0,3&=0,4&=0,5&=5,0&=5,1&=5,2&=5,3&=5,4&=5,5&_x:0.5%3B&=0,0%0A%0A%0A1,0%0A%0A%0A%0A%0A%0Ae&=0,1%0A%0A%0A1,0%0A%0A%0A%0A%0A%0Ae%3B&@=1,0&=1,1&=1,2&=1,3&=1,4&=1,5&=6,0&=6,1&=6,2&=6,3&=6,4&=6,5%3B&@=2,0&=2,1&=2,2&=2,3&=2,4&=2,5&=7,1&=7,2&=7,3&=7,4&=7,5&=7,6%3B&@=3,0&=3,1&=3,2&=3,3&=3,4&=3,5&=8,0&=8,1&=8,2&=8,3&=8,4&=8,5%3B&@=4,0&=4,1&=4,2&=4,3&=4,4%0A%0A%0A0,0&=4,5%0A%0A%0A0,0&=9,0%0A%0A%0A0,0&=9,1%0A%0A%0A0,0&=9,2&=9,3&=9,4&=9,5%3B&@_y:0.25&x:4&w:2%3B&=4,4%0A%0A%0A0,1&_w:2%3B&=9,0%0A%0A%0A0,1) 

## Parts

| Description   | Quantity | Remarks |
|---|---|---|
| P60 PCB       | 1 ea     |  [schematics](https://github.com/pabile/Pabile-Keyboards/blob/main/img/P60_Schematic_%206x10%20Matrix_2023-11-13.png) [PCB](https://github.com/pabile/Pabile-Keyboards/tree/main/pcb/P60)       |
| P60 Top Plate | 1 ea     |         |
| RP2040 Pico Microcontroller | 1 ea     | Choose green color with USB C connector |
| CPG151101S11 Kailh Sockets      | Up to 60 ea     | or equivalent |
| 1N4148W Diode | 60 ea     |  SOD-123 or SOD 323       |
| SK6812 MNINI-E LED | 60 ea     |         |
| MX Switches | Up to 60 ea     |         |
| EC11 Rotary Encoder | Up to 1 ea     | 6mm shaft with knob |
| MX Keycaps | Up to 60 ea     |  |
| Stabilizer 2u | Up to 2 ea     | optional |

#PCB 

![p60 pcb top](https://github.com/pabile/Pabile-Keyboards/blob/main/img/P60OS_PCB_top.png)

![p60 pcb bottom](https://github.com/pabile/Pabile-Keyboards/blob/main/img/P60OS_PCB_bottom.png)

Orientation of RGB LEDs rotates per (physical) row - white dot is the GND marker. (First row have LED GND at top left, 2nd have LED GND at bottom right, and so on.) Diode direction all points Up. A pin out connected to GP12 and GND is open for additional peripheral. 


## Casing

### Stacked Acrylic

| Description   | Quantity | Remarks |
|---|---|---|
| Acrylic casing 3mm | 8 ea     | [source](https://github.com/pabile/Pabile-Keyboards/tree/main/_casings/p60)        |
| Stand Off M2x16mm | 8 ea    |  |
| Stand Off M2x8mm | 6 ea     | for PCB |
| Bolt M2x6 | 28 ea     |  |
| USB Cable | 1 ea     |  |
| Bump-ons | 4 ea      | 10mm diameter silicone |

### 3D Printed

[to be updated]

## Firmware

* [Pre-compiled VIAL comptible firmware](https://github.com/pabile/Pabile-Keyboards/tree/main/firmware_precompiled/vial)
* [QMK configuration files](https://github.com/pabile/Pabile-Keyboards/tree/main/qmk_firmware/keyboards/pabile/p60)

## Hardware Availability

* [etsy uk](https://pabilekeyboards.etsy.com/)
* [fb.com/pabilekeyboards/shop](https://fb.com/pabilekeyboards/shop) 
* [lazada.com.ph](https://lazada.com.ph/pabile) 
* [shopee.ph](https://shopee.ph/pabilekeyboards) 