Pabile 20-key or _**P20**_ was initially designed for ALPS switches and rotary encoder. You can find more details of this version [here](https://pabileonline.blogspot.com/2020/01/pabile20.html) and PCB fabrication files [here](https://github.com/pabile/Pabile-Keyboards/tree/main/pcb/p20). 

<picture>
<img src="https://github.com/pabile/Pabile-Keyboards/blob/main/img/p20v1-000.jpg" width="600">
</picture>

P17 was released together with P20v8 version. Both uses RP2040 Pico micro-controller. A supposedly minor adjustment on P20v8iii went chaotic that a separate configuration is needed to make a firmware fully functional. Take note of version numbers at back of PCB when choosing firmware - P20v8 is not interchangeable with P20v8iii and vice versa.

As of 20221026, _**ver6**_ and _**ver7**_ are available and out in the market. _**ver6**_ PCBs supports multiple layouts but will require switches to be soldered. _**ver7**_ on the other hand, have limited layout options but supports hot swap switches. [More photos here](https://photos.app.goo.gl/ApguJkpue5pcLiNa9).

| Version | Encoder | Hot swap | RGB Backlight | ALPS Switch Support | Layout |
|---|---|---|---|---|---|
| P17     | Up to 4 | Yes      | Yes           | No  | Fixed Numpad |
| P20v8   | Up to 4 | Yes      | Yes           | No  | Fixed Grid |
| P20v7   | At least 1, up to 4 | Yes      | Yes           | No  | Fixed |
| P20v6   | Up to 4             | No        | Yes           | Yes | Grid / Numpad |
| P20v5   | Up to 4             | No      | No            | Yes |  Grid / Numpad |
| P20v1   | 2                   | No       | No            | Yes | Grid / Numpad |

# Assembly Guide for P20 Macropad
This guide is intended for P20 with PCB version 6. Older versions may follow [this guide](https://pabileonline.blogspot.com/2020/01/pabile20.html).

## Parts List

| Qty | Description |
| --- | ----------- |
| 1   | P20 PCB     |
| 1   | P20 Top Plate |
| 1   | Pro Micro with pin headers |
| 1   | Tact switch |
| 20  | Diodes (either THT or SOD-123 package) |
| 16  | SK6812 RGB LEDs |
| up to 20 | MX compatible switches |
| up to 4 | EC11 Rotary Encoders |
| up to 3 | Set of 2u PCB mount stabilizer |
| 1 set | Compatible keycaps and knobs |

Additional component for P20v7 PCB
| Qty | Description |
| --- | ----------- |
| up to 19 | Kailh CPG151101S11 or compatible sockets |

P20v7 is fixed with its full grid layout. Stabilizers are not required for P20v7.

## Required tools
<ul>
<li>Solder iron and solder wire</li>
<li>Flush cutter</li>
<li>Electrical tape</li>
<li>Tweezers</li>
</ul>

## Preparations
There are at least 24 layouts that can be set for P20v6 PCB. It is important that the final layout be decided since all components are soldered. Changing the layout afterwards will require removable/desolder of Pro Micro and other components. 



## Soldering
<ol>
<li>Seat and solder diodes to PCB</li>
<li>Seat and solder RGB LEDs to PCB. GND is position on the top right most pad for P20v6. For P20v7, GND position is marked with a dot.</li>
<li>For P20v7, seat and solder switch sockets to PCB. Hard press may be required to properly seat these sockets - lay the PCB on a flat and stable surface before pressing to avoid damaged on the PCB. Ignore this step for older PCB versions.</li>
<li>Seat and solder pin headers to PCB.</li>
<li>Seat and solder EC11 encoders to the PCB. For the encoder that seats on the side of the Pro Micro, it is advisable to trim its pins by at least 1mm so that it will not protrude and cause short circuit with the Pro Micro USB port. For P20v7, jump to step 8.</li>
<li>If using stabilizers, seat stabilizers to its position/s.</li>
<li>Seat switches to the top plate. Then seat/position on to the PCB. Firm but gentle press may be required to properly seat the switches' pins to the PCB.</li>
<li>Solder switches</li>
<li>Apply tape on the exposed pins on the Pro Micro area to prevent short circuit.</li>
<li>Seat and solder Pro Micro. Trim excess pins on the bottom of the Pro Micro.</li>
</ol>

# Firmware

QMK Firmware files [shared here](https://drive.google.com/drive/folders/11YnErqXW6FQpccOG4MnyntGbpcSuCIfS) are VIAL compatible. Use below guide when choosing firmware on your P20:
<ul>
<li>pabile_p20_ver1_vial.hex - for PCB version 1 </li>
<li>pabile_p20_ver2_vial.hex - for PCB version 2 with mono color LED. Actual PCB version ranges from 2 to 4 (iirc). </li>
<li>pabile_p20_ver2_vial_rgb.hex - for PCB version 2 with RGB LED. Actual PCB version ranges from 5 to 6 (iirc). </li>
<li>pabile_p20_ver2_p20v7.hex - for PCB version 7 </li>
</ul>


# Casing

3D design files for PCB v6 and older are available in the [_casings folder](https://github.com/pabile/Pabile-Keyboards/tree/main/_casings/p20). Each 3D printed casings will require at least 4pcs M2x6mm screws. 

Stacked acrylic casings will require M2 bolts and stand offs. There are also two versions of the top most sheet: one for those with 4 encoders; and, open top version for all others. 

<picture>
<img src="https://github.com/pabile/Pabile-Keyboards/blob/main/img/p20-acrylic-weather.jpg" width="600">
</picture>

Shown below are set of P20s. First two on the left are P20v6 - one in 3D printed casing and the other in stacked acrylic. Right most one is a P20v7 in stacked acrylic with a ~7 degree angle.

<picture>
<img src="https://github.com/pabile/Pabile-Keyboards/blob/main/img/p20-comparison.jpg" width="600">
</picture>

P20v7 DIY kits comes with a bottom cover to make a <i>skeleton</i> kit. Drawings for the stacked acrylic casing to be uploaded. 

<picture>
<img src="https://github.com/pabile/Pabile-Keyboards/blob/main/img/p20v7-pcb-diy-kit.jpg" width="600">
</picture>