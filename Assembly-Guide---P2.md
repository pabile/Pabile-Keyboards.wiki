## Parts List
| Qty | Description |
| --- | ----------- |
| 1   | [P2 PCB](https://github.com/pabile/pee-two/tree/main/pcb) |
| 1   | Pro Micro with pin headers   |
| 2   | Kailh CPG151101S11 or compatible sockets |
| 1   | EC11 Rotary Encoder with knob |
| 2   | SK6812 RGB LED |
| up to 2 | MX compatible switches with keycaps |
| 1   | USB Cable |

## Required tools
<ul>
    <li>Solder iron and solder wire</li>
    <li>Flush cutter</li>
    <li>Electrical tape</li>
    <li>optional third (helping) hand and/or small clamps</li>
</ul>

## Preparations
Cut the pin header provided with the Pro Micro to 3 with each header having 4 pins. 

<picture>
    <img src="">
</picture>

To test Pro Micro, flashing this [pre-compiled firmware](https://github.com/pabile/Pabile-Keyboards/blob/main/firmware_precompiled/vial/pabile_p2_vial.hex). Then short either of these pins:

<picture>
    <img src="">
</picture>

These should register as numbers 1 and 2.