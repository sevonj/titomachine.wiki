# Display_Classic

160x120 color display. This device is compatible with Titokone graphics mode. It has a memory mapped framebuffer, which means that each pixel has a memory address. The first pixel (top left) is located at address 0x2000 (or 8192 in decimal). The three least significant bytes are mapped to the color values: ```0x00000RGB```, so writing ```0x00000F00``` to the framebuffer would result in a red pixel. The framebuffer is both readable and writable, but note that the it only stores the RGB values. The 5 other bytes will be lost. Pixel order is left-to-right, starting from top row.

See the screen test program for an example on how to interact with the display:  
```
screen equ 8192;

color_r dc 0x0f00
color_g dc 0x00f0
color_b dc 0x000f
color_c dc 0x00ff
color_m dc 0x0f0f
color_y dc 0x0ff0
color_bl dc 0x0000
color_w dc 0x0fff

load sp, =screen
sub  sp, =3

load r4, =160
mul  r4, =15

load r1, color_r
call sp, fill
add  sp, r4

load r1, color_g
call sp, fill
add  sp, r4

load r1, color_b
call sp, fill
add  sp, r4

load r1, color_c
call sp, fill
add  sp, r4

load r1, color_m
call sp, fill
add  sp, r4

load r1, color_y
call sp, fill
add  sp, r4

load r1, color_bl
call sp, fill
add  sp, r4

load r1, color_w
call sp, fill


HCF ; Stop

fill load r5, =0
    loop comp r5, r4
        jnles end
        add  r5, =1
        push sp, r1
        jump loop
    end exit sp, =0
```