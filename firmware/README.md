# The Firmware

Open this folder using PlatformIO in Visual Studio Code (or VSCodium). Ensure you have the Adafruit GFX Library and Adafruit SSD1306 libraries installed (these should install automatically from the platformio.ini file on first opening).

### IMPORTANT: 
- To ensure proper **temperature** calculations, you need to measure the exact resistance of `R8`, `R9`, `R10` and `R11` and add these values to the marked sections in the `coolant_monitor.h` file.
- To ensure proper **pressure** calculations, you need to measure the exact resistance of `R19` and `R20` and add these values to the marked sections in the `coolant_monitor.h` file.
- To ensure proper **battery voltage** calculations, you need to measure the exact resistance of `R3` and `R4` and add these values to the marked sections in the `coolant_monitor.h` file.
- To ensure proper **voltage** calculations for pressure sensors and thermistors, you need to measure the 5V rail output from the voltage converter while the board is powered by the car. This value should be placed in `SENSOR_SUPPLY_VOLTAGE` in the `coolant_monitor.h` file.

For example, if you measured a resistance of 13.9K on the coolant high side resistor, change the line:
- `#define COOL_THERMISTOR_RESISTOR_REFERENCE_HIGH 15020.0` to `#define COOL_THERMISTOR_RESISTOR_REFERENCE_HIGH 13900.0`

You must add the `.0` at the end as the value must be reported as a float.

### Building

Build this by pressing the checkmark in the bottom left of the VS Code window, and then upload it to the Teensy using the onboard micro-USB port by pressing the right hand arrow in VS Code.

![PlatformIO Button Locations](../images/tutorial_images/platformio_buttons_location.png)

(Better tutorial to follow :) )
