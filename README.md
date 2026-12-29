# PCA9635 16-channel 8-bit PWM driver for ESPHome

Custom ESPHome external component for the **NXP PCA9635** 16-channel 8-bit PWM LED driver (I2C).
It is the 8-bit sibling of the PCA9685: 16 channels, 256 steps, fixed ~97 kHz PWM, no prescaler.

## Features

- Hub `pca9635:` with configurable I2C address (default `0x60`).
- `output:` platform `pca9635` exposing each of the 16 channels as a float output (works with
  `light: monochromatic`, `output.set_level`, templates, etc.).
- Each output channel can only be used once (validated at config time).
- Cached PWM values: only changed channels are written to the bus.
- Proper startup: clears `SLEEP`, waits 500 us for the oscillator, sets totem-pole outputs
  (`MODE2 = 0x04`) and enables individual PWM for all 16 channels (`LEDOUT0..3 = 0xAA`).
- I2C errors are reported through the ESPHome component status (`status_comm_check`).

## Installation

```yaml
external_components:
  - source: github://mrangics/pca9635
    components: [pca9635]
```

(or copy `components/pca9635/` into your ESPHome config directory).

## Configuration

```yaml
pca9635:
  id: pca9635_hub
  i2c_id: bus_a
  address: 0x60     # 7-bit address = A6..A0 pins (0x60 = A6 and A5 high)

output:
  - platform: pca9635
    id: pwm_ch0
    pca9635_id: pca9635_hub
    channel: 0      # 0..15
```

All options from [Output](https://esphome.io/components/output/) (`inverted`, `min_power`,
`max_power`, ...) are supported.

### Example: dimmable LED (active low)

```yaml
output:
  - platform: pca9635
    id: led_out
    pca9635_id: pca9635_hub
    channel: 8
    inverted: true

light:
  - platform: monochromatic
    name: "Status LED"
    output: led_out
```

### Example: 0-10 V analog output via PWM + RC filter + op-amp

```yaml
number:
  - platform: template
    name: "Analog Output 1"
    min_value: 0
    max_value: 100
    step: 0.1
    unit_of_measurement: "%"
    optimistic: true
    set_action:
      - output.set_level:
          id: ao1_out
          level: !lambda "return x / 100.0f;"
```

## Changelog

- 2026-12-29: restructured as a standard external component (`components/pca9635/`), modern ESPHome
  codegen (`i2c.new_i2c_component`, `output.sub_float_outputs`, unique channel validation), correct
  `MODE1`/`MODE2`/`LEDOUT` startup, `clamp`/`lroundf` for the 8-bit duty value, cached channel
  values, I2C status checks. Default address corrected to `0x60` (7-bit address equals the A6..A0
  pin levels).
- 2025-12-18: initial version.

## See also

- ESPHome upstream PR for a built-in `pca9635` component:
  https://github.com/esphome/esphome/pull/24958
- NXP PCA9635 datasheet: https://www.nxp.com/docs/en/data-sheet/PCA9635.pdf
