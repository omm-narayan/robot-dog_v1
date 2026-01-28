## Hardware

* ESP32
* IMU (not implemented)
* 12 servos TowerPro MG90D
* Two 18650

## Software

* Arduino IDE compatible

## How to

### Calibrate servos (create `servoMainProfile`)

* Print servo_calib tool and install servo into it: circle plate with dots, 10deg each from 0 to 180.
* use tools/servoCalib.ino and connect servo to GPIO 14.
* open Arduino IDE Serial Monitor and input `1500` (press Enter) — this is servo middle and it should point to the center dot.
* decrease value to find `minAngle` and `degMin`:

  * start with `800` and decrease until servo stops moving
  * return back one step to the last working value
    example: 790 moved, 780 moved, 760 stopped → use 780
* do the same for `maxAngle` and `degMax`:

  * start from `2100` and increase until servo stops moving
  * step back to the last working value
* now we know servo limits (library + servo combo).
* input values until you find proper positions for deg30, deg50...deg130, deg150.

### Legs

#### Assembling

* to assemble legs correctly print leg_calib tools/templates:

  * one as-is and one mirrored for the other side (Beta and Gamma angles)
  * also print Alpha angle tool
* power up servos and connect ESP32 to your computer, open Serial Monitor.
* input `set servo_to_calib` to set all servos into expected tool position.
* assemble legs as close as possible to the tool reference angles (90deg, 45deg, 90deg).

#### Calibration

* repeat steps 2–3 of Legs -> Assembling instruction.
* input `set help` to see the list of available commands.
* we are interested in `XX_HAL_trim_xxxx`, for example:

  * `LF_HAL_trim_alpha`
    where `LF` = left front leg, and `alpha` = angle name
* put Alpha leg tool on top of the servo:

  * tool surface should align near-perfectly with servo body
* if not aligned, use trim command:

  * `set XX_HAL_trim_alpha value_in_deg`
    example: `set LF_HAL_trim_alpha -3`
* trim values should be small — large offsets usually mean re-assembly is needed.
* using Beta and Gamma tools, calibrate/trim the other servos the same way.
