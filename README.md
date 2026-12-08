# k-OS

k-OS is a standalone digital sound instrument. the primary sound qualities i was looking for were experimental, a bit aggressive style edm, taking inspiration from tracks like luvcore dlux and wangan midnight racing by MIDNIGHT CLUB. its intended sound palette combines distorted bass, harsh/resonant leads, noisy textures, and evolving rhythms. 

i built this because i wanted to find edm i liked for a long time, but while many were inspirational, i didn't find many that fit my very specific criteria or taste. 

k-OS is designed around two operating modes, play and generate. play directly triggers notes and manipulates sound using physical controls, whilst generative produces rhythms with controls for changing params (tempo, sound energy, scales, effects, glitch etc).

# schematic

![schematic](images/sch.png)

k-OS is built around an ESP32-S3 microcontroller. it uses two of its pin headers(J1 and J2) to connect the controls and an external PCM5102A DAC module. 

the rotary encoder has integrated push switches and two encoder channels, which allow the mcu to detect rotation direction and movement.

additionally for the physical interface, there are 4 momentary push buttons:

|button | signal | function|
|---|---|---|
|SW1|BTN_PLAY|playback|
|SW2|BTN_TRACK|track selection and control|
|SW3|BTN_MODE|operating mode selection|
|SW4|BTN_STEP|step nav and sequencing|

it uses an external dac module (J3) to convert the digital data into analog audio signal via the I2S interface.

finally, the circuit uses a 3.3V supply for the ESP32-S3 and potentiometer reference voltage.

# pcb

routing took me around 20 minutes, since it was relatively simple. it's definately my favorite part of designing pcbs.

arranged in kicad, unrouted:

![unrouted](images/unrouted.png)

fully routed, 0 errors 0 warnings: 

![routed](images/routed.png)

overlaid with the orph shrine footprint:

![orph](images/orph-ified.png)

3d render:

![3d render](images/3d.png)
