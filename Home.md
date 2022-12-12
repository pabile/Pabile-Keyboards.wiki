Welcome to the Pabile Keyboards!

Pabile Keyboards are programmable mechanical keyboards and macro pads. Most of these keyboards features detachable MX compatible switches (hot swap) and typically comes with rotary encoders - some call these _knobs_ or dials. 

Assigning function on each key and/or encoder can easily be done using [VIAL](https://get.vial.today/)'s GUI configurator. Each key is not limited to one function but can be a combination of functions, called macro. Get more information on the Vial GUI and its capabilities through its [manual.](https://get.vial.today/manual/) 

To unlock even more functionality, hardcoding can be done by compiling your custom firmware with [QMK Firmware](https://docs.qmk.fm/) guided by these [configurations](https://github.com/pabile/Pabile-Keyboards/tree/main/qmk_firmware/keyboards/pabile). 

# Keyboards and Macro Pads

| Item | Photos | 
|------|--------|
| [P45 keyboard](https://github.com/pabile/Pabile-Keyboards/wiki/P45-Keyboard) | Photos |
| [P42 Keyboard](https://github.com/pabile/Pabile-Keyboards/wiki/P42-Keyboard) | [Photos](https://photos.app.goo.gl/NcJWtpGZqN76djiB9) |
| [P40 Keyboard](https://github.com/pabile/Pabile-Keyboards/wiki/P40-Keyboards) | [Photos](https://photos.app.goo.gl/6xHZjM5DsnhwzV3p6) |
| [P20 Macropad](https://github.com/pabile/Pabile-Keyboards/wiki/P20-Macropad) | [Photos](https://photos.app.goo.gl/ApguJkpue5pcLiNa9) |
| [P12 Macropad](https://github.com/pabile/Pabile-Keyboards/wiki/P12-Macropad) | [Photos](https://photos.app.goo.gl/p5q8qHEdS5mUjZWX9) |
| [P9 Macropad](https://github.com/pabile/Pabile-Keyboards/wiki/P9-Macropad) | [Photos](https://photos.app.goo.gl/RfAVnaHXKFZtiGJy8) |
| [P2 Macropad](https://github.com/pabile/Pabile-Keyboards/wiki/P2-Macropad) | [Photos](https://photos.app.goo.gl/MaKPjgtoESiagEt8A) |

[More stacked acrylic casing photos](https://photos.app.goo.gl/xKJEP1JkhWzEbJLE7)

## Online stores

[fb.com/pabilekeyboards/shop](https://fb.com/pabilekeyboards/shop) 

[lazada.com.ph](https://lazada.com.ph/pabile) 

[shopee.ph](https://shopee.ph/pabilemariano) 

## Wireless

The [P42](https://github.com/pabile/Pabile-Keyboards/wiki/P42-Keyboard) was designed to accommodate **any** of the two micro controllers - **Pro Micro** or **Adafruit Feather 32u4 Bluefruit LE**. Using **Adafruit Feather 32u4 Bluefruit LE** instead of Pro Micro will give P42 wireless connection through BLE. Test, configurations and modifications can be found [here](https://pabileonline.blogspot.com/2020/10/my-experience-with-adafruit-feather.html).

Bluetooth LE option can be achieved by replacing the Pro Micro with [NRFMICRO](https://github.com/joric/nrfmicro) or [similar products](https://github.com/joric/nrfmicro/wiki/Alternatives). Most, but not all, keyboards and macro pads on this page were tested with NRFMICRO. Aside from additional hardware, hardcoding is required to compile and change configuration of each key. Shared in [this folder](https://github.com/pabile/Pabile-Keyboards/tree/main/zmk/app/boards/shields) are those I recently tested and configured to work with NRFMICRO. 

I have limited knowledge and experience with these controllers and its configurations. Please seek official documentation for guidance. 