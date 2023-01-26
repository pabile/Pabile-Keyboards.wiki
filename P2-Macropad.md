Pabile 2-Key aka _**P2**_ aka _**Pee-Two**_ is a 2-key macro pad. P2 features hot swap switch sockets, RGB backlights and an optional rotary encoder. PCB gerber files can be found at [https://github.com/pabile/pee-two](https://github.com/pabile/pee-two) and updated configuration files are shared here: [https://github.com/pabile/Pabile-Keyboards](https://github.com/pabile/Pabile-Keyboards). [More photos here](https://photos.app.goo.gl/MaKPjgtoESiagEt8A).

<picture>
<img src="https://github.com/pabile/pee-two/raw/2e16d40bc188a089ef017f76e408057dc2d90b49/img/_DSC8363-sm.jpg" width="600">
</picture>

# Assembly Guide

## Parts List
| Qty | Description |
| --- | ----------- |
| 1   | [P2 PCB](https://github.com/pabile/pee-two/tree/main/pcb) |
| 1   | Pro Micro with pin headers   |
| 2   | Kailh CPG151101S11 or compatible sockets |
| up to 1   | EC11 Rotary Encoder with knob |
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
<img src="https://github.com/pabile/Pabile-Keyboards/blob/main/img/p2-pcb-003.jpg" width="600">
</picture>

To test Pro Micro, flashing this [pre-compiled firmware](https://github.com/pabile/Pabile-Keyboards/blob/main/firmware_precompiled/vial/pabile_p2_vial.hex). Short either of these pins: D3 and D7; or D2 and D7 - these should register as numbers 1 and 2.

Ground pin for the RGB LED is located at the top right most pin when looking at the bottom of PCB. 

<picture>
    <img src="https://github.com/pabile/Pabile-Keyboards/blob/main/img/p2-pcb-bottom.png">
</picture>


## Soldering
<ol>
    <li>
        Seat and solder switch sockets and RGB LEDs to PCB
    </li>
    <li>
        Seat and solder pin headers to the PCB 
    </li>
    <li>
        Optional: seat and solder EC11 encoder to the PCB
    </li>
	<li>
	    Apply electrical tape on the bottom of the PCB to prevent short circuit with the Pro Micro 
	</li>
    <li>
        Seat and solder Pro Micro to the PCB. Top of Pro Micro is facing bottom of PCB. 
    </li>
	<li>
	    Trim excess pins at the bottom of the Pro Micro
	</li>
</ol>
<picture>
    <img src="https://github.com/pabile/Pabile-Keyboards/blob/main/img/p2-pcb-008.jpg">
</picture>
		
# Casing

The 3D printed casing in [this link](https://www.thingiverse.com/thing:5142409) is intended for this Pro Micro. Adjustment on the USB port side is needed if using other Pro Micro.

<picture>
    <img src="https://github.com/pabile/pee-two/blob/main/img/promicro-typec-sm.jpg" width="300">
</picture>

### **P2 Blade** was released on January 2023. 

<picture>
<img src="https://github.com/pabile/Pabile-Keyboards/blob/main/img/p2-blade-08.jpg" width="600">
</picture>
