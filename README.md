# Clack Reader v4
 ESPHome component for Clack WS PI (disc valve) Ecosoft LESS and WS1 valves.
 
 Features:
 - Salt level detection from M5stack TOF (time of flight) sensor
 - AQMOS chlorinator module control using a relay
 - Recognition of softener steps via INA3221 power measurement
 - Measurement of water flow rate (L/min or gal/min) and softener capacity remaining (m<sup>3</sup> or gal) by reading the Clack flowmeter

## Versions / Branches
- **main**: Clack WS PI valve (DiscValve) (ECOSOFT LESS-10 / 15 / 20 from AQMOS)
- **ws1**: Clack WS1 valve (CM(x) from AQMOS)
- **ws1_usa**: Clack WS1 valve with gallons and inches (US version)
- **ws1_no_tof**: Clack WS1 valve without the TOF sensor code (in case of TOF failure/damaged by water)

The WS1 USA package uses ESPHome's pulse meter and the external VL53L1X component; it does not require the old `water_flow_gallons.h` or `tof_vl53l1x.h` headers.
There have been some bigger updates to the latest code: added L/min and alarm, also lovelace Home Assistant menu has been updated.

Remark2: 6 august 2024: Added history regeneration and test button motor pulse to step through regeneration (with time delays stil working between steps)

Remark3: 17 august 2024: Added more options to show the regeneration cycle. Pre fill (dry salt tank) and Post fill (wet salt tank)
Both with or without the 2nd backwash programmed  (between brine and rinse)

      # Pre fill no 2nd Backwash  : FILL/SERVICE/BACKWASH/BRINE/RINSE
      # Pre fill 2nd Backwash     : FILL/SERVICE/BACKWASH/BRINE/BACKWASH2/RINSE
      # Post fill no 2nd Backwash : BACKWASH/BRINE/RINSE/FILL
      # Post fill 2nd Backwash   : BACKWASH/BRINE/BACKWASH2/RINSE/FILL   

## English:
[README](/readme/clack_explanation_en.md)

Help: Please open a issue on this git project.

![Example](/readme/pcb_transp.png)

## WS1 USA diagnostics and calibration

- The **Last motor pulse timeout** diagnostic reports a missed motor pulse. Timeouts remain warnings: the existing cycle continues as before.
- If saved cycle flags indicate that a cycle was active at restart, the reader reports `Interrupted` and retains its regeneration block. Check the physical valve before using the regeneration stop button to clear it. A sudden power loss can occur before flags are saved.
- The salt sensor fault diagnostic indicates invalid, unavailable, or stale range readings. Invalid readings do not replace the last valid salt level.
- For flow calibration, stop the flow and wait for the flow rate to report zero (up to 30 seconds), press **Start flow calibration**, measure a known volume of water, enter it in **Calibration volume**, wait for flow to report zero again, and press **Finish flow calibration**. Regeneration cancels an active calibration.
- When the tank is actually full or empty, use the corresponding salt-distance calibration button. Check that the other distance setting is already valid.
- The **Softener events** entity reports regeneration, leakage, motor-timeout, salt-fill, and resin-cleaning events. A cycle that reaches the end after a motor timeout reports `regeneration_unconfirmed`, not `regeneration_completed`; the valve should be inspected.
- `.tds.yaml` is optional and disabled by default. To use it, include the package and define `tds_one_wire_pin`, `tds_adc_pin`, and `tds_temperature_address` for the installed hardware. Validate the TDS reading against a calibrated meter.
- For local development, use local package includes as shown below; the remote package option fetches upstream and does not include local edits. CI compiles both TOF variants.


## Setup
When delivered the Clack reader has already the correct code on the Atom S3 esp.
If needed, there can be downloaded new firmware to the Atom.

***
It is important to connect the TOF sensor to the 4p grove connector near the Atom S3. This needs to be done, before powering the PCB, otherwise the Atom will be in a reboot loop, and no wifi hotspot will be available to connect to.

```
substitutions:
  # General substitutions:
  name: clack
  friendly_name: Clack
  device_description: "Esphome component for Clack WS1 softener with TOF sensor saltlevel detection"
  timezone: "Europe/Amsterdam"
  # Interval substitutions:
  salt_level_update_interval: 30s
  watermeter_update_interval: 600s # 10 minutes
  tank_percentage_update_interval: 600s
  clack_height_update_interval: 600s

### The WS1 USA package currently includes English labels.
### ESP32-Atom-s3 is a M5STACK Atom s3 lite
### tof1 is a VL53L0X M5stack. Distance measure up to 2 mtr. I2C grove cable max 5 mtr length
### tof2 is a VL53L1X M5stack (ToF4M). Distance measure up to 4 mtr. I2C grove cable max 2 mtr length

packages:
  remote_package:
    url: https://github.com/fonske/clack-reader-v4
    ref: ws1_usa
    refresh: 0s
    files: [ 
      esphome/clack_ws1_usa/.clack-base.yaml,
#      esphome/clack_ws1_usa/.tof1.yaml,
      esphome/clack_ws1_usa/.tof2.yaml,
      esphome/clack_ws1_usa/.clack-optional.yaml,
      esphome/clack_ws1_usa/.clack-labels-en.yaml,
      esphome/clack_ws1_usa/board-esp32-atom-s3.yaml,
    ]

### for developing/testing, uncomment local includes and comment out above remote_package packages part.
#packages:
##  substitutions: !include clack_ws1_usa/.clack-labels-en.yaml
#  device_base1:  !include clack_ws1_usa/board-esp32-atom-s3.yaml
#  device_base2:  !include clack_ws1_usa/.clack-base.yaml
##  device_base3: !include clack_ws1_usa/.tof1.yaml
#  device_base3:  !include clack_ws1_usa/.tof2.yaml
#  device_base4:  !include clack_ws1_usa/.clack-optional.yaml

time:
  - platform: sntp
    id: sntp_time
    timezone: ${timezone}
    # Enable this with your own NTP server if your device is on a no internet IOT lan. 
    #servers: 192.168.X.X
#    servers:
#     - 0.pool.ntp.org
#     - 1.pool.ntp.org
#     - 2.pool.ntp.org   

wifi:
  ssid: !secret wifi_ssid
  password: !secret wifi_password
  fast_connect: true
  power_save_mode: light
  # Enable fallback hotspot (captive portal) in case wifi connection fails
  ap:
    ssid: "${name}"
    password: !secret clack_ap_password
    ap_timeout: 15s

# Protect the API and native OTA with the same ESPHome encryption key.
api:
  encryption:
    key: !secret clack_api_key

ota:
  platform: esphome
  encryption:

# Enable captive portal
captive_portal:
  
# Enable logger
logger:
  baud_rate: 0
  logs:
    esp32.preferences: DEBUG
    sensor: DEBUG
    text_sensor: DEBUG
    binary_sensor: DEBUG
    switch: DEBUG
    button: DEBUG
    number: DEBUG
    component: ERROR

# Enable Web server.
web_server:
  port: 80
  ota: false
  auth:
    type: digest
    username: !secret clack_web_username
    password: !secret clack_web_password
```

## Installation
You will first need to do a manual installation by putting the clack.yaml file into your ESPHome folder then using the modern format in ESPHome to get a local copy of the firmware and finally use https://web.esphome.io/ to install over USB.
The WS1 USA package uses ESPHome's pulse meter and external VL53L1X component; no custom headers are needed.
Add `wifi_ssid`, `wifi_password`, `clack_ap_password`, `clack_api_key`, `clack_web_username`, and `clack_web_password` to your private ESPHome secrets file. The API key must be an ESPHome-compatible encryption key and must also be supplied to Home Assistant. Do not commit credentials; an ignore rule does not protect a file already tracked by Git.

### Method
Download a copy of this code and place it in your ESPHome folder. Configure `clack.yaml` and the private `secrets.yaml` for your device.

From your ESPHome dashboard, create a local copy of the clack firmware (bin file) by clicking the three dots > Install > Manual Download > Modern Format

To set the board into flash mode, hold the button on the left of the USB port while plugging in the USB cable that is connected to your desktop machine.

Navigate to https://web.esphome.io/ in a compatible browser (Chrome, Edge etc.) and click "Connect". Select the corresponding COM Port and click connect again. 

When the board has connected, click "install" and select the firmware that you have created, this will erase the board and write the new firmware.

When the firmware has been written to the board you will need to unplug and reconnect the USB cable.

After that you can upload firmwares using WIFI without repeating this process

[!["Buy Me A Coffee"](https://www.buymeacoffee.com/assets/img/custom_images/orange_img.png)](https://www.buymeacoffee.com/ebbenberg)
