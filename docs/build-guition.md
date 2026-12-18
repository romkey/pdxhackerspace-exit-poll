# Build guide: Guition 5" Exit Poll

Firmware: [`examples/guition-8048s550.yaml`](../examples/guition-8048s550.yaml).

## Parts

- Guition ESP32-S3-8048S550C (JC8048W550C), 5" 800x480, with its IO cable.
- LED bar ([`pcb/ledbar/`](../pcb/ledbar/)): 8x WS2812B, 1x 470 Ω
  resistor, 1x 4-pin socket. Or any 8-LED WS2812 strip.
- 3 wires (5V, GND, data).
- USB-C cable and 5 V supply, 1 A or more.
- Case: **TODO**. `case/` fits the 4" Hosyond board only; there is no
  Guition case yet.

## 1. Build the LED bar

1. Solder D1–D8 (WS2812B). Match the pin 1 mark on each LED to the
   footprint.
2. Solder R1 (470 Ω).
3. Solder J1 (4-pin socket).
4. Check for shorts between +5V and GND.

J1 pins:

| Pin | Signal |
|-----|--------|
| 1 | unused |
| 2 | data in (through R1 to D1) |
| 3 | +5V |
| 4 | GND |

## 2. Wire the LEDs to the Guition

1. Find GPIO18 on the board's IO header (look at the silkscreen). The
   example uses GPIO18 but nobody has checked it against the header yet.
   If GPIO18 isn't on the header, pick a free pin and change
   `exit_poll_leds_pin`.
2. Wire:

   | Guition | LED bar J1 |
   |---------|------------|
   | GPIO18 | 2 (data) |
   | 5V | 3 |
   | GND | 4 |

3. Don't use these pins: GPIO2 (backlight), GPIO19/20 (touch I2C),
   GPIO43/44 (USB serial), or any RGB panel pin (see the example).

## 3. Firmware

1. `cp examples/secrets.yaml.example examples/secrets.yaml` and fill in
   Wi-Fi and API keys.
2. `docker compose run --rm esphome compile examples/guition-8048s550.yaml`.
3. Plug in the board over USB-C (it goes through a CH340 serial chip).
4. First flash: https://web.esphome.io, using the `.bin` from step 2.
   After that, update over the air.
5. Adopt the device in Home Assistant (ESPHome integration).

## 4. Check it

1. The screen comes up in portrait and shows the clock in a blue header
   above six areas (sections 1-4, Back Yard and Bus) of colored bars.
2. Touch responds: tapping a Doors or Locks bar shows its list at the top.
   Tapping the header shows diagnostics, including the IP address.
3. The LEDs turn green once Home Assistant connects. Orange means no
   Wi-Fi, blue means no Home Assistant.
4. In HA, the **Display Backlight** light dims the screen.

## 5. Case and mounting

TODO: no Guition case exists yet. Until there is one, a new case needs
to:

- hold the board by its corner screw holes
- cut out the screen's active area, in portrait
- leave room for the IO cable and a slot for the LED bar
- have a USB-C opening on the bottom
- reuse the box's wall-hanging keyholes from `case/exit-poll.scad`
