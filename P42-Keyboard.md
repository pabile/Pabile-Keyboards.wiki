Pabile 42-Key or _**P42**_ is a 4x10 grid ortholinear keyboard with two rotary encoders. It feathers north facing switches on hot swap sockets with per-key RGB backlights. Aside from Pro Micro, this was designed for **Adafruit Feather 32u4 Bluefruit LE** micro controller for wireless/Bluetooth connectivity. [PCB version 1 have error accepting Adafruit Feather 32u4 Bluefruit LE](https://pabileonline.blogspot.com/2020/10/my-experience-with-adafruit-feather.html). Pins have been rerouted in [newer PCBs](https://pabileonline.blogspot.com/2021/01/p42feather.html) to properly work with **_Adafruit Feather 32u4 Bluefruit LE_**. 

<picture>
<img src="https://github.com/pabile/Pabile-Keyboards/blob/main/img/p42-featherble-01.jpg" width="300">
</picture>

Locally released _**P42s**_ only comes with Pro Micros and currently in stacked acrylic casings. [More photos are shared here.](https://photos.app.goo.gl/NcJWtpGZqN76djiB9)

<picture>
<img src="https://github.com/pabile/Pabile-Keyboards/blob/main/img/p42-stackedacrylic.jpg" width="600">
</picture>

# Assembly Guide 

P42 PCBs are typically released with SMD components already soldered. Users are left in soldering the encoders and the controller. 

## Parts List

| Qty | Description |
|-----|-------------|
| 1   | P42 PCB |
| 1   | Pro Micro with pin headers |
| 1   | Tact Switch |
| 1   | Resistor SOD-123 |
| 42  | 1N4148 Diode SOD-323 |
| 40  | SK6812 Mini-E RGB LED (older version uses WS2128B) |
| 40  | Kailh CPG151101S11 or compatible sockets |
| 2   | EC11 Rotary Encoders |

Optional slide switch may be soldered at the bottom PCB. This switch is connected to the battery input pins of the PCB and are intended for those that will use NRFMICRO or similar controller. (This switch is not available in older PCB versions.)

| Qty | Description |
|-----|-------------|
| 1   | [Slide Switch](https://www.lcsc.com/product-detail/Toggle-Switches_SHOU-HAN-MSK12C02_C431540.html)  |
| 1   | LiPo Battery 401030 (other size may be used) |

<picture>
<img src="https://github.com/pabile/Pabile-Keyboards/blob/main/img/p42-pcb-bottom.png">
</picture>

# Casing

When choosing [3D printed casing](https://www.thingiverse.com/thing:4631730) for this keyboard, and since the Pro Micro can be positioned on either top or bottom, take note of the USB port outlet on the designs. It is also important to note that long Pro Micros won't fit with these 3D printed casings. Choose p42ble-ctrl-cover.stl if will use Feather BLE.

<picture>
<img src="https://github.com/pabile/Pabile-Keyboards/blob/main/img/p42_casing_v12.png" width="600">
</picture>

Stacked acrylic drawing files are found in this [folder](https://github.com/pabile/Pabile-Keyboards/tree/main/_casings/p42/stacked-acrylic). Assembly will require M2x6mm bolts and stand offs. These drawing are designed for Pro Micros soldered on top of PCB. Minor revision is needed to use with Feather BLE. Stacked acrylic casings can accommodate both standard sized and long Pro Micro.

Use [p42-rev1-00-06.dxf](https://github.com/pabile/Pabile-Keyboards/blob/main/_casings/p42/stacked-acrylic/p42-rev1-00-06.dxf) to achieve hidden bolt design like those in above photo. The two plates are glued together with the bolts sunk/flushed. 