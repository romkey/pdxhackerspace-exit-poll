# Setting up Home Assistant

The displays show nothing of their own: every count, list, message and color
is the state of a Home Assistant entity. This page lists the entities each
display reads and shows how to create them.

The entity ids below are the defaults. Each one is a substitution, so a
device config can point at an entity you already have instead; the
substitution names are in [configuration.md](configuration.md).

The YAML here goes in Home Assistant's `configuration.yaml` (or a package
file). The examples have not been run against a live Home Assistant, so
check them in **Developer tools → YAML → Check configuration** before
restarting.

## 1. Add the device

1. Flash the device and let it join Wi-Fi.
2. In Home Assistant, go to **Settings → Devices & services**. The device
   shows up under **Discovered**; choose **Configure** and enter the API
   encryption key from the device's `secrets.yaml` (`api_encryption_key`).
3. Nothing else is needed for the device to read entities. Until Home
   Assistant connects, the LEDs are blue and System Status is 2.

## 2. Counts

Each count is a sensor whose state is a whole number: how many things need
attention. `0` is good (green), anything above `0` is a problem (red), and
`unknown` or `unavailable` shows as `--` on a gray bar.

Sections 1–4, read by `exit-poll.yaml` (N is 1 to 4):

| Entity | Meaning | Shown on |
|--------|---------|----------|
| `sensor.total_section_N_doors_open` | Doors open in section N | Both screens |
| `sensor.total_section_N_doors_unlocked` | Doors unlocked in section N | Both screens |
| `sensor.total_section_N_av_on` | AV equipment on in section N | 320x480 screen; System Status |
| `sensor.total_section_N_water_running` | Water running in section N | 320x480 screen; System Status |

The Bus, read by `exit-poll-extras.yaml` (Guition screen only):

| Entity | Meaning |
|--------|---------|
| `sensor.total_bus_doors_open` | Bus doors open |
| `sensor.total_bus_doors_unlocked` | Bus doors unlocked |

A door open or unlocked anywhere, the Bus included, makes System Status 4
(LEDs red). AV on or water running makes it 3 (LEDs yellow).

One way to make a count is a template sensor over a group or a label. This
counts the open door sensors that carry the label `section_2_doors`:

```yaml
template:
  - sensor:
      - name: "Total Section 2 Doors Open"
        unique_id: total_section_2_doors_open
        state: >
          {{ label_entities('section_2_doors')
             | select('is_state', 'on') | list | count }}
```

For locks, count the ones whose state is `unlocked`:

```yaml
template:
  - sensor:
      - name: "Total Section 2 Doors Unlocked"
        unique_id: total_section_2_doors_unlocked
        state: >
          {{ label_entities('section_2_locks')
             | select('is_state', 'unlocked') | list | count }}
```

The entity id comes from the name: "Total Section 2 Doors Open" becomes
`sensor.total_section_2_doors_open`.

## 3. Issue lists (Guition screen)

Tapping a Doors or Locks bar shows a list of what is open or unlocked. Each
list is a sensor whose state is the text to show. AREA is `section_1` to
`section_4` or `bus`:

| Entity | Shown on tapping |
|--------|------------------|
| `sensor.list_AREA_doors_open` | AREA's Doors bar |
| `sensor.list_AREA_doors_unlocked` | AREA's Locks bar |

The display shows the state as it is, so the sensor also writes the "nothing
open" text. A Home Assistant state holds at most 255 characters.

```yaml
template:
  - sensor:
      - name: "List Section 2 Doors Open"
        unique_id: list_section_2_doors_open
        state: >
          {% set open = label_entities('section_2_doors')
             | select('is_state', 'on')
             | map('state_attr', 'friendly_name') | list %}
          {{ (open | join(', '))[:255] if open else 'All doors closed' }}
```

## 4. Message line (Guition screen)

| Entity | Meaning |
|--------|---------|
| `input_text.exit_poll_message` | The text. Empty shows nothing; a long message scrolls |
| `light.exit_poll_message_background` | Its color is the bar's color. Off: black |
| `light.exit_poll_message_color` | Its color is the text color. Off: blue |

### The text

Create a text helper: **Settings → Devices & services → Helpers → Create
helper → Text**, named `Exit Poll Message`, with the maximum length set to
255. Or in YAML:

```yaml
input_text:
  exit_poll_message:
    name: Exit Poll Message
    max: 255
```

Type a message into the helper, or set it from an automation with the
`input_text.set_value` action.

### The colors

Home Assistant has no color helper, so each color is a template light: a
light that exists only to hold a color. Its card has the usual color wheel.
The display reads the light's `rgb_color` attribute and ignores its
brightness. Turn a light off to go back to the default color.

Each light keeps its color and on/off state in two helpers, so they survive
a restart:

```yaml
input_text:
  exit_poll_message_background_rgb:
    name: Exit Poll Message Background RGB
  exit_poll_message_color_rgb:
    name: Exit Poll Message Color RGB

input_boolean:
  exit_poll_message_background_on:
    name: Exit Poll Message Background On
  exit_poll_message_color_on:
    name: Exit Poll Message Color On

template:
  - light:
      - name: "Exit Poll Message Background"
        unique_id: exit_poll_message_background
        state: "{{ is_state('input_boolean.exit_poll_message_background_on', 'on') }}"
        rgb: >
          {{ states('input_text.exit_poll_message_background_rgb').split(',')
             | map('int', 0) | list }}
        turn_on:
          - action: input_boolean.turn_on
            target:
              entity_id: input_boolean.exit_poll_message_background_on
        turn_off:
          - action: input_boolean.turn_off
            target:
              entity_id: input_boolean.exit_poll_message_background_on
        set_rgb:
          - action: input_text.set_value
            target:
              entity_id: input_text.exit_poll_message_background_rgb
            data:
              value: "{{ r }},{{ g }},{{ b }}"
          - action: input_boolean.turn_on
            target:
              entity_id: input_boolean.exit_poll_message_background_on

      - name: "Exit Poll Message Color"
        unique_id: exit_poll_message_color
        state: "{{ is_state('input_boolean.exit_poll_message_color_on', 'on') }}"
        rgb: >
          {{ states('input_text.exit_poll_message_color_rgb').split(',')
             | map('int', 0) | list }}
        turn_on:
          - action: input_boolean.turn_on
            target:
              entity_id: input_boolean.exit_poll_message_color_on
        turn_off:
          - action: input_boolean.turn_off
            target:
              entity_id: input_boolean.exit_poll_message_color_on
        set_rgb:
          - action: input_text.set_value
            target:
              entity_id: input_text.exit_poll_message_color_rgb
            data:
              value: "{{ r }},{{ g }},{{ b }}"
          - action: input_boolean.turn_on
            target:
              entity_id: input_boolean.exit_poll_message_color_on
```

After a restart, open each light and pick a color once. An automation can
set message and colors together:

```yaml
- action: input_text.set_value
  target:
    entity_id: input_text.exit_poll_message
  data:
    value: "Open house tonight"
- action: light.turn_on
  target:
    entity_id: light.exit_poll_message_background
  data:
    rgb_color: [255, 170, 0]
```

Any other light works too: point `exit_poll_message_background_entity` or
`exit_poll_message_color_entity` at it and the message follows its color.

## 5. Appliance countdowns

`appliances.yaml` reads one sensor per appliance: the run time remaining, in
seconds.

| Entity | Appliance |
|--------|-----------|
| `sensor.canonical_washer_remaining_seconds` | Washer |
| `sensor.canonical_dryer_remaining_seconds` | Dryer |
| `sensor.canonical_dishwasher_remaining_seconds` | Dishwasher |
| `sensor.canonical_oven_remaining_seconds` | Oven |
| `sensor.canonical_printer_remaining_seconds` | 3D printer |

## 6. What the device gives Home Assistant

An Exit Poll device adds these entities to Home Assistant:

- **System Status**: 0 all good, 1 no Wi-Fi, 2 no Home Assistant, 3 AV on or
  water running, 4 a door open or unlocked.
- **Total doors open**, **Total doors unlocked**, **Total AV on**, **Total
  water running**.
- With `exit-poll-leds.yaml`: an **LEDs** switch, an **LED Manual Override**
  switch and buttons for colors and effects.
- On the Guition display: a **Display Backlight** light.

## 7. If something doesn't show

- **Gray bar with `--`:** the display has no number for that count. Check
  in **Developer tools → States** that the entity exists under exactly the
  id above and that its state is a number.
- **No message or wrong colors:** check that `input_text.exit_poll_message`
  has text, and that the color light is on and shows an `rgb_color`
  attribute.
- **Everything gray:** the display isn't connected to Home Assistant. On the
  Guition display, tap the header for the diagnostics panel, which shows the
  IP address, Wi-Fi and Home Assistant connection.
- **Different entity ids:** set the matching substitution in the device
  config rather than renaming entities; see
  [configuration.md](configuration.md).
