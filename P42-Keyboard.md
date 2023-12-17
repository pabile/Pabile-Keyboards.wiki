Pabile 42-Key or _**P42**_ is a 4x10 grid ortholinear keyboard with two rotary encoders. Aside from Pro Micro, P42 was also designed for **Adafruit Feather 32u4 Bluefruit LE** micro controller for wireless/Bluetooth connectivity. [PCB version 1 have error accepting Adafruit Feather 32u4 Bluefruit LE](https://pabileonline.blogspot.com/2020/10/my-experience-with-adafruit-feather.html). Pins have been rerouted in [newer PCBs](https://pabileonline.blogspot.com/2021/01/p42feather.html) to properly work with **_Adafruit Feather 32u4 Bluefruit LE_**.  [More photos are shared here.](https://photos.app.goo.gl/NcJWtpGZqN76djiB9)

<picture>
<img src="https://github.com/pabile/Pabile-Keyboards/blob/main/img/p42-stackedacrylic.jpg" width="600">
</picture>

### P45v5
PCB version 5 supports 2U Space. RAW is connected to LED VCC via jumper. On/Off switch is connected to GND and B-.

<picture>
<img src="https://github.com/pabile/Pabile-Keyboards/blob/main/img/PCB_P42v5_2023-12-17_Top.png" width="600">
</picture>

<picture>
<img src="https://github.com/pabile/Pabile-Keyboards/blob/main/img/PCB_P42v5_2023-12-17_Bottom.png" width="600">
</picture>

# Assembly Guide 

## Parts List

| Qty | Description |
|-----|-------------|
| 1   | P42 PCB |
| 1   | Pro Micro with pin headers |
| 1   | Tact Switch |
| 1   | Resistor SOD-323 |
| 42  | 1N4148 Diode SOD-123 |
| 40  | SK6812 Mini-E RGB LED (older version uses WS2128B) |
| 40  | Kailh CPG151101S11 or compatible sockets |
| 2   | EC11 Rotary Encoders |
| 1   | (optional. ver5 only) 2u PCB Mount Stabilizer |

Optional slide switch may be soldered at the bottom PCB. This switch is connected to the battery input pins of the PCB and are intended for those that will use NRFMICRO or similar controller - not supported in Feather. This switch is not available in older PCB versions.

| Qty | Description |
|-----|-------------|
| 1   | [Slide Switch](https://www.lcsc.com/product-detail/Toggle-Switches_SHOU-HAN-MSK12C02_C431540.html)  |
| 1   | LiPo Battery 401030 (other size may be used) |

# Casing

A bottom cover for the P42 can be downloaded on [thingiverse](https://www.thingiverse.com/thing:4524962). Take note of the Fusion360 backup/archive and drawing (dxf) files that are also available as _thing files_. Aside from the bottom cover, this [3D printed casing](https://www.thingiverse.com/thing:4631730) is also available. Long Pro Micros won't fit with these 3D printed casings though. _M2 screws_ are required.

<picture>
<img src="https://github.com/pabile/Pabile-Keyboards/blob/main/img/p42_casing_v12.png" width="600">
</picture>

Stacked acrylic drawing files are found in this [folder](https://github.com/pabile/Pabile-Keyboards/tree/main/_casings/p42/stacked-acrylic). Assembly will require M2x6mm bolts and stand offs. These drawing are designed for Pro Micros soldered on top of PCB. Minor revision is needed to use with Feather BLE. Stacked acrylic casings can accommodate both standard sized and long Pro Micro.

<picture>
<img src="https://github.com/pabile/Pabile-Keyboards/blob/main/img/p42-stackedacrylic.jpg" width="600">
</picture>

Use [p42-rev1-00-06.dxf](https://github.com/pabile/Pabile-Keyboards/blob/main/_casings/p42/stacked-acrylic/p42-rev1-00-06.dxf) to achieve hidden bolt design like those in above photo. The two plates are glued together with the bolts sunk/flushed. 


### PCB Notes

**P42v3a** - BAT+ is connected to VCC. Controller RAW is null. &ext_power EP_TOG will not work, use physical power switch. **v5** have LED VCC connected on RAW. **v5C-4523** - (unreleased) corrects this issue - option to choose from RAW or VCC via jumpers.