Welcome to the splitcontroller wiki!

### TODO list

* A schematic drawing of the electronics: I use 1k series resistors between DUE outputs and PS4 controller inputs, as well as a 1k/10uF low-pass filter on the analogue DUE outputs that mimick/generate the joystick signals. 
* The arduino sources definitely need a button-class which includes/modularises the visualisation, toggle behaviour, etc. 
* document the openScad sources, determine ranges for finger-diameter, angles, etc
* extend part list + sourcing

### part list
* for the Arduino control box:
  * Arduino due
  * powerbank 8000mAh with two USB-A outputs
  * two short USB-micro cables, one to power the DUE and one to power the PS4 controller
  * Ps4 controller with joysticks removed and button flex pcb 'patched' using the remap pcb
  * mega protoshield rev3
  * 22 x 1k resistor
  * 4 x 10 uF, 6.3V capacitor
  * acylic glass bottom and top plate
  * 8 x 30 mm hex standoff + 16 x m3x10 screw
  * PS4 controller REMAP pcb 'easy mapper v3'
  * 2 x 12-LED RGB (neopixel style) Ring light

* for the I2C/nunchuck option:
  * 2 x nunchuck controller
  * PCA9540B (SO8 smd)
  * 4 x 4k7 pull-up resistor
  * 2 x molex / JST 4-pin socket
  * 2 x molex / JST 4 pin connector + crimps

* for custom handheld option (2x)
  * set 3d printed parts (top, holder, hand-part)
  * PS4 replacement joystick
  * flexible UTP cable (6 mm ultra flexible, flat) with RJ45 plugs 
  * RJ45 socket
  * two pushbuttons with a very light action. I use 12 x 12 mm size (so larger than the standard 9x9mm)

