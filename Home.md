## Pabile Keyboards!

Pabile Keyboards are fully programmable mechanical keyboards and macropads designed for high configurability and modularity. Most units support hot-swappable MX-compatible switches and integrate one or more rotary encoders for additional control.

Pabile Keyboards takes advantage of the open-source keyboard firmwares, primarily Vial-QMK and ZMK.

Vial-QMK provides the most user-friendly configuration workflow through the Vial GUI, enabling real-time keymap editing, macro definition, layer management, and other advanced features without requiring firmware reflashing. Comprehensive functionality is described in the [Vial manual](https://get.vial.today/manual/).

ZMK Firmware enables Bluetooth LE connectivity. Although its GUI configuration tools are still in early development, they already support essential keymap customization and are suitable for typical wireless workflows.

For firmware-level customization or extended feature development, users may compile custom builds using (Vial-)QMK Firmware, referencing [these board definitions and keymaps](https://github.com/pabile/Pabile-Keyboards/tree/main/qmk_firmware/keyboards/pabile). For wireless operation, ZMK-compatible shields and configuration files are available in this [ZMK repository](https://github.com/pabile/Pabile-Keyboards/tree/main/zmk/app/boards/shields).

All Pabile Keyboards are designed and assembled in the Philippines.


## Keyboards and Macro Pads

| Item / Version |                                                              Encoder | MX Hotswap | RGB |       | Controller |
|---|---|---|---|---|---|
| [P60 Keyboard](https://github.com/pabile/Pabile-Keyboards/wiki/P60-Keyboard)  | Up to 1   | Yes | Yes |    | RP2040 Pico |
| [P48 Keyboard](https://pabile.wordpress.com/2025/12/18/pabile-48-key-mechanical-keyboard/)  | Up to 1   | Yes | Yes |    | RP2040 Pico |
| [P45 Keyboard](https://github.com/pabile/Pabile-Keyboards/wiki/P45-Keyboard)    | 1   | Yes | Yes |  [Photos](https://photos.app.goo.gl/VNbTBTBJWnnbAinH7)  | Pro Micro |
| P45v2 Keyboard    | 1   | Yes | Yes |    | RP2040 Zero |
| [P42 Ortholinear](https://github.com/pabile/Pabile-Keyboards/wiki/P42-Keyboard) [Lite](https://pabile.wordpress.com/2025/12/23/pabile-42-key-lite-choc-v1/)    | Up to 2   | Yes | v2+ |  [Photos](https://photos.app.goo.gl/NcJWtpGZqN76djiB9) | Pro Micro / Feather 32U4 |
| P42 Staggered                                                                | Up to 1   | Yes | No  |    | Atmega32U4 |
| [P43 Keyboard](https://github.com/pabile/Pabile-Keyboards/wiki/P43-Keyboard) | No  | Yes | Yes |  [Photos](https://photos.app.goo.gl/vbUMdj54KEcmAFvv6)  | RP2040 Pico |
| [P40v1 Staggered](https://github.com/pabile/Pabile-Keyboards/tree/main/pcb/p40) | No  | No  | No  |  [Photos](https://photos.app.goo.gl/6xHZjM5DsnhwzV3p6) | Pro Micro |
| P40v3 Staggered                                                                 | No  | Yes | Yes |  [Photos](https://photos.app.goo.gl/6xHZjM5DsnhwzV3p6) | Pro Micro |
| [P40v1 Ortholinear](https://github.com/pabile/Pabile-Keyboards/wiki/P40-Keyboards)    | No  | No  | No  |  [Photos](https://photos.app.goo.gl/6xHZjM5DsnhwzV3p6) | Pro Micro |
| P40v2 Ortholinear                                                               | No  | Yes | No  |   | Atmega32U4 |
| [P40v3 Ortholinear](https://github.com/pabile/Pabile-Keyboards/wiki/P40-Keyboards)    | No  | Yes | Yes |  [Photos](https://photos.app.goo.gl/6xHZjM5DsnhwzV3p6) | Pro Micro |
| [P40v4 Ortholinear](https://github.com/pabile/Pabile-Keyboards/wiki/P40-Keyboards)    | No  | Yes | Yes |   | RP2040 Pico |
| [P38v2 Keypad](https://pabileonline.blogspot.com/2023/12/38-key-unibody-split-keyboard.html)    | 2   | Yes | Yes |  | Pro Micro |
| [P38 Keypad](https://pabileonline.blogspot.com/2023/12/38-key-unibody-split-keyboard.html)    | 2   | Yes | Yes |  | RP2040 Zero |
| P37v2 Keypad    | No   | Yes | Yes |  | Pro Micro |
| [P37 Keypad](https://github.com/pabile/Pabile-Keyboards/wiki/P37-Keyboard)    | No   | Yes | Yes |  | RP2040 Zero |
| [P30v2 Keypad](https://github.com/pabile/Pabile-Keyboards/wiki/P30-Keypad)    | No   | Yes | Yes |  | RP2040 Zero |
| [P30 Keypad](https://github.com/pabile/Pabile-Keyboards/wiki/P30-Keypad)    | No   | Yes | Yes |  [Photos](https://photos.app.goo.gl/R3ZBRCTeHRMkTe2N9)  | Pro Micro |
| P20v8 / P17   | Up to 4   | Yes | Yes |  | RP2040 Pico |
| [P20v7 Macropad](https://github.com/pabile/Pabile-Keyboards/wiki/P20-Macropad)  | Up to 4   | Yes | Yes |  [Photos](https://photos.app.goo.gl/ApguJkpue5pcLiNa9) | Pro Micro |
| [P20v6 Macropad](https://github.com/pabile/Pabile-Keyboards/wiki/P20-Macropad)  | Up to 4   | No  | Yes |  [Photos](https://photos.app.goo.gl/ApguJkpue5pcLiNa9) | Pro Micro |
| [P20v5 and below](https://github.com/pabile/Pabile-Keyboards/wiki/P20-Macropad) | Up to 4   | No  | No  |  [Photos](https://photos.app.goo.gl/ApguJkpue5pcLiNa9) | Pro Micro |
| [P20v1](https://github.com/pabile/Pabile-Keyboards/wiki/P20-Macropad)           | 2   | No  | No  |  [Photos](https://photos.app.goo.gl/ApguJkpue5pcLiNa9) | Pro Micro |
| [P18 Macropad](https://github.com/pabile/Pabile-Keyboards/tree/main/pcb/p18)    | 2   | Yes | Yes |   | Pro Micro |
| [P12v2 Macropad](https://github.com/pabile/Pabile-Keyboards/wiki/P12-Macropad)   | Up to 3   | Yes | Yes |   | RP2040 Pico |
| [P12 Macropad](https://github.com/pabile/Pabile-Keyboards/wiki/P12-Macropad)    | Up to 3   | Yes | Yes |  [Photos](https://photos.app.goo.gl/p5q8qHEdS5mUjZWX9) | Pro Micro |
| [P9 Macropad](https://github.com/pabile/Pabile-Keyboards/wiki/P9-Macropad)      | Up to 3   | Yes | Yes |  [Photos](https://photos.app.goo.gl/RfAVnaHXKFZtiGJy8) | Pro Micro |
| P6 Macropad    | Up to 3   | Yes | Yes |  [Photos](https://photos.app.goo.gl/Ykhp94uJLqxe7Byx8) | Pro Micro |
| [P2 Macropad](https://github.com/pabile/Pabile-Keyboards/wiki/P2-Macropad)      | Up to 1   | Yes | Yes |  [Photos](https://photos.app.goo.gl/MaKPjgtoESiagEt8A) | Pro Micro |
| P1 | 1   | NA | NA |  | Pro Micro |
| [STP](https://github.com/pabile/Pabile-Keyboards/wiki/Stabilizer-Test-Pad) | No   | Yes | Yes |  | Pro Micro |
| [OHK](https://pabile.wordpress.com/2025/12/24/pabile-one-handed-keyboard-ohk/) | No   | Yes | Yes |  | Pro Micro |



[More stacked acrylic casing photos](https://photos.app.goo.gl/xKJEP1JkhWzEbJLE7)

## Online stores

[facebook.com](https://fb.com/pabilekeyboards) 
 
[etsy PH](https://pabilekeyboardsph.etsy.com) 
 
[shopee.ph](https://shopee.ph/pabilekeyboards) 
