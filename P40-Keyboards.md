There are two variants of the Pabile 40-Key or _**P40**_ keyboards. P40 started with a staggered 4x10 grid also intended to be used with ALPS switches. This is the keyboard that made it to [QMK's configurator](https://config.qmk.fm/#/pabile/p40/LAYOUT_ortho_4x10). This is the version that is [shared here](https://github.com/pabile/Pabile-Keyboards/tree/main/pcb/p40). 

The second variant is in ortholinear. The most recent version of P40 Ortho support hot swap (north facing) switches and per key RGB backlights. Support for ALPS switches were dropped in this version. 

<picture>
<img src="https://github.com/pabile/Pabile-Keyboards/blob/main/img/p40-ortho-005.jpg" width="600">
</picture>

Photo of the bottom PCB with all components installed.

<picture>
<img src="https://github.com/pabile/Pabile-Keyboards/blob/main/img/p40-ortho-pcb-00.jpg" width="600">
</picture>

Another release is a hotswap version of staggered P40. This shares pin outs with the most recent release of P40 with SK6812 LEDs, P40v3.

<picture>
<img src="https://github.com/pabile/Pabile-Keyboards/blob/main/img/p40-stag-05.jpg" width="600">
</picture>


# Assembly Guide

## For P40 Staggered (old)

### Parts List

| Qty | Description |
|-----|-------------|
| 1   | P40 PCB |
| 1   | P40 Top Plate |
| 1   | Pro Micro with pin headers |
| 40  | 1N4148 Diodes THT |
| 40  | MX or Alps compatible switches |
| 40  | (optional) 3mm LEDs |

### Soldering

Pro Micro is oriented as shown below (bottom of PCB facing bottom of Pro Micro):

<picture>
<img src="https://github.com/pabile/Pabile-Keyboards/blob/main/img/p40-stag-0.01.jpg" width="600">
</picture>

## For P40 Ortholinear

### Parts List

| Qty | Description |
|-----|-------------|
| 1   | P40 PCB |
| 1   | Pro Micro with pin headers |
| 40  | 1N4148 SOD-123 Diodes | 
| 40  | Kailh CPG151101S11 or compatible sockets |
| 40  | SK6812 Mini-E RGB LED (older version uses WS2128B) |
| 1   | (optional) 2u PCB Mount Stabilizer |
| 1   | (optional for v3c) [power slide switch](https://www.chinadaier.com/power-slide-switch/) |
| 1   | (optional for v3c) 502248 500mAh LiPo battery |

### Notes

As shown in image below, six pin headers needs to be pushed from its holder as not to hinder with the MX switches. There should be no exposed pins and just enough solder should be applied - else, switches will not seat properly.

<picture>
<img src="https://github.com/pabile/Pabile-Keyboards/blob/main/img/p40-ortho-pcb-01.jpg" width="600">
</picture>

Image below shows a battery connected on P40v3c PCB. 

<picture>
<img src="https://github.com/pabile/Pabile-Keyboards/blob/main/img/p40v3c-battery-connection-s.jpg" width="600">
</picture>

# Casing

Old staggered version may use [this](https://www.thingiverse.com/thing:4064740). [This stacked acrylic casing](https://github.com/pabile/Pabile-Keyboards/tree/main/_casings/p40/stag%20p40sv2) is designed for later version with hotswap sockets.

[This stacked acrylic](https://github.com/pabile/Pabile-Keyboards/tree/main/_casings/p40/ortho/p40v3) casing is designed for ortholinear variant with hotswap sockets. M2 bolts and stand offs are required.

[This](https://www.thingiverse.com/thing:4506900) casing can be printed and are compatible with versions 1 to 3 as long as the short Pro Micros are installed (does not protrude off the PCB).