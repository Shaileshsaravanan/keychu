# keychu

keychu is a custom, ultra-low-profile wireless split mechanical keyboard. It is designed to be a highly portable, ergonomic daily driver. Most split keyboards are bulky, wired, or rely on overpriced, and the ones with displays have hard-to-source components like the nice!view display.

keychu is built from the ground up to be ultra-slim and wireless. It runs on rechargeable LiPo batteries over Bluetooth with highly optimized battery life.

## Schematics + PCB

designed using KiCad.

### Keyboard

the kb pcb is designed to be reversible, you need to jump the pads based on which side is being used.

#### Schematic

![keyboard_schematic_image](images/kbschematic.png)

#### PCB

![keyboard_pcb_image](images/kbschematic.png)

### Display

due to global nice!view stock shortages and it being difficult to source, the PCB features a custom-routed breakout board specifically for the ultra-low-power LS011B7DH03 Sharp Memory display.

#### Schematic

![display_schematic_image](images/displayschematic.png)

#### PCB

![display_pcb_image](images/displaypcb.png)

## BOM

you can find the detailed bill of materials [here](bom.md)

## Firmware

keychu runs on ZMK firmware, optimized for ultra-low latency wireless performance and extreme battery life.
