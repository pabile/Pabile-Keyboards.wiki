Notes. Tips. To do.

# Pro Micro

Micro controller pin holes on _newer_ released PCBs have bigger hole, 1.4mm. This will enable use of [below product](https://www.diykeyboards.com/parts/product/single-row-40pin-2-54mm-round-female-sip-socket-pin-header) to properly sit with minimal addition to height. One disadvantage of using these sockets is that 0.5mm pins/wires are needed - pin headers that comes with the Pro Micro will not fit.

<picture>
<img src="https://github.com/pabile/Pabile-Keyboards/blob/main/img/sip_socket_female_01.jpg" width="300">
</picture>
<picture>
<img src="https://github.com/pabile/Pabile-Keyboards/blob/main/img/sip_socket_female_02.jpg" width="300">
</picture>
<picture>
<img src="https://github.com/pabile/Pabile-Keyboards/blob/main/img/sip_socket_female_03.jpg" width="300">
</picture> 

# Rotary Encoders and Knobs

When choosing rotary encoders, choose those with a body dimension of less than 14mm square. There are older ALPS encoders where sides of base body exceeds 14mm. These encoders will not fit inside the top plate unless modified. 

<picture>
<img src="https://imgur.com/8E1Cf7W.jpg" width="300">
</picture>


<picture>
<img src="https://i.imgur.com/69N0DXC.jpg" width="300">
</picture>

Longer shafts may be used - 15mm shaft length are common on macropads released in Pabile stores. The disadvantage of short shaft length is that some knobs will touch the body and will prevent press function of the encoder to work. A work around is filling the shaft with enough crumpled paper to prevent the 'skirt' of the knob to touch the body or until the press function registers.

# ZMK 
to test: 
* check if [joric's erase_flash.uf2](https://github.com/joric/nrfmicro/releases/download/1.4/erase_flash.uf2) will erase saved profiles 

# To Do
[Open Steno Project](https://www.openstenoproject.org/demo/)