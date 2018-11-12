- System
  - [Battery](#battery)
  - [Clock](#clock)
  - [CPU](#cpu)
  - [Memory](#memory)
  - [Network](#network)
- sway
  - [Mode](#mode)
  - [Window](#window)
  - [Workspace](#workspace)
- Misc
  - [Custom](#custom)
  - [PulseAudio](#pulseaudio)
  - [Tray](#tray)

***

//TODO: on_click \
//TODO: on_scroll_up \
//TODO: on_scroll_down

## Battery

The `battery` module displays the current capacity and state (eg. charging) of your battery.

### Config

Addressed by `battery`

| option         | typeof  | optional           | default       | description |
| -------------- | ------- |:------------------:| ------------- | ----------- |
| `bat`          | string  | :heavy_check_mark: |               | The battery to monitor, as in `/sys/class/power_supply/` instead of auto detect. |
| `interval`     | integer | :heavy_check_mark: | 60            | The interval in which the information gets polled. |
| `states`       | array   | :heavy_check_mark: |               | A number of battery states which get activated on certain capacity levels.<br>See [States](#module-battery-config-states) |
| `format`       | string  | :heavy_check_mark: | `{capacity}%` | The format, how the time should be displayed. |
| `format-icons` | array   | :heavy_check_mark: |               | Based on the current capacity, the corresponding icon gets selected.<br>The order is *low* to *high*. |
| `max-length`   | integer | :heavy_check_mark: |               | The maximum length in character the module should display. |

#### Format replacements:

| string       | replacement |
| ------------ | ----------- |
| `{capacity}` | Capacity in percentage |
| `{icon}`     | Icon, as defined in `format-icons`. |

<a name="module-battery-config-format-custom"></a>

#### Custom Formats:

The `battery` module allows to define custom formats based on up to two factors. The best fitting format will be selected.

| format                    | description |
| ------------------------- | ----------- |
| `format-<state>`          | With [states](#module-battery-config-states), a custom format can be set depending on the capacity of your battery. |
| `format-<status>`         | With the status, a custom format can be set depending on the status in `/sys/class/power_supply/<bat>/status` (in lowercase). |
| `format-<status>-<state>` | You can also set a custom format depending on both vaules. |

<a name="module-battery-config-states"></a>

#### States:

- Every entry (*state*) consits of a `<name>` (typeof: `string`) and a `<value>` (typeof: `integer`).
  - The state can be adressed as a CSS class in the `style.css`. The name of the CSS class is the `<name>` of the state.
    Each class gets activated when the current capacity is equal or below the configured `<value>`.
  - Also each state can have its own `format`.
    Those con be configured via `format-<name>`.
    Or if you want to differntiate a bit more even as `format-<status>-<state>`. For more information see [custom formats](#module-battery-config-format-custom).

#### Example:
```
"battery": {
    "bat": "BAT2",
    "interval": 60,
    "states": {
        "warning": 30,
        "critical": 15
    },
    "format": "{capacity}% {icon}",
    "format-icons": ["", "", "", "", ""],
    "max-length": 25
}
```

### Style

- `#battery`
- `#battery.<status>`
  - `<status>` is the value of `/sys/class/power_supply/<bat>/status` in lowercase.
- `#battery.<state>`
  - `<state>` can be defined in the `config`. For more information see [`states`](#module-battery-config-states)
- `#battery.<status>.<state>`
  - Combination of both `<status>` and `<state>`.

## Clock

The `clock` module displays the current date and time.

### Config

Addressed by `clock`

| option       | typeof  | optional           | default    | description |
| ------------ | ------- |:------------------:| ---------- | ----------- |
| `interval`   | integer | :heavy_check_mark: | 60         | The interval in which the information gets polled. |
| `format`     | string  | :heavy_check_mark: | `{:%H:%M}` | The format, how the time should be displayed. |
| `max-length` | integer | :heavy_check_mark: |            | The maximum length in character the module should display. |

For valid format options have a look [here](http://www.cplusplus.com/reference/ctime/strftime/).

#### Example:
```
"cpu": {
    "interval": 60,
    "format": "{:%H:%M}",
    "max-length": 25
}
```

### Style

- `#clock`

## CPU

The `cpu` module displays the current cpu utilization.

### Config

Addressed by `cpu`

| option       | typeof  | optional           | default | description |
| ------------ | ------- |:------------------:| ------- | ----------- |
| `interval`   | integer | :heavy_check_mark: | 10      | The interval in which the information gets polled. |
| `format`     | string  | :heavy_check_mark: | `{}`    | The format, how information should be displayed. On `{}` data gets inserted. |
| `max-length` | integer | :heavy_check_mark: |         | The maximum length in character the module should display. |

#### Example:
```
"cpu": {
    "interval": 10,
    "format": "{}% ",
    "max-length": 10
}
```

### Style

- `#cpu`

## Custom

The `custom` module displays the output of a script.

### Config

Addressed by `custom/<name>`

| option        | typeof  | optional           | default | description |
| ------------- | ------- |:------------------:| ------- | ----------- |
| `exec`        | string  |                    |         | The path to the script, which should be executed. |
| `exec-if`     | string  | :heavy_check_mark: |         | TThe path to an script, which determines if the script in `exec` should be executed.<br>`exec` will be executed if the exit code of `exec-if` equals 0. |
| `return-type` | string  | :heavy_check_mark: |         | See [`return-type`](#module-custom-config-return-type) |
| `interval`    | integer | :heavy_check_mark: |         | The interval in which the information gets polled.<br>If no `interval` is defined, it is assumed that the out script loops it self. |
| `format`      | string  | :heavy_check_mark: | `{}`    | The format, how information should be displayed. On `{}` data gets inserted. |
| `max-length`  | integer | :heavy_check_mark: |         | The maximum length in character the module should display. |

<a name="module-custom-config-return-type"></a>

#### Return-Type:

- When `return-type` is set to `json`, Waybar expects the `exec`-script  to output its data in JSON format.
  This should look like this: `{"text": "$text", "tooltip": "$tooltip", "class": "$class"}`
- If nothing or an invalid option is specified Waybar expects i3blocks style output, where values are `newline` separated.
  This should look like this: `$text\n$tooltip\n$class`

`class` is an CSS-class, to apply different styles in `style.css`

#### Example:
```
"custom/spotify": {
    "format": " {}",
    "max-length": 40,
    "interval": 30, // Remove this if your script is endless and write in loop
    "exec": "$HOME/.config/waybar/mediaplayer.sh 2> /dev/null", // Script in resources folder
    "exec-if": "pgrep spotify"
}
```

### Style

- `#custom-<name>`
- `#custom-<name>.<class>`
  - `<class>` can be set by the script. For more information see [`return-type`](#module-custom-config-return-type)

## Memory

The `memory` module displays the current memory utilization.

### Config

Addressed by `memory`

| option       | typeof  | optional           | default | description |
| ------------ | ------- |:------------------:| ------- | ----------- |
| `interval`   | integer | :heavy_check_mark: | 30      | The interval in which the information gets polled. |
| `format`     | string  | :heavy_check_mark: | `{}`    | The format, how information should be displayed. On `{}` data gets inserted. |
| `max-length` | integer | :heavy_check_mark: |         | The maximum length in character the module should display. |

#### Example:
```
"memory": {
    "interval": 30,
    "format": "{}% ",
    "max-length": 10
}
```

### Style

- `#memory`

## Network

The `network` module displays information about the current network connections.

### Config

Addressed by `network`

| option                | typeof  | optional           | default    | description |
| --------------------- | ------- |:------------------:| ---------- | ----------- |
| `interface`           | string  | :heavy_check_mark: |            | Use the defined interface instead of auto detection. |
| `format`              | string  | :heavy_check_mark: | `{ifname}` | The format, how information should be displayed.<br>This format is used when other formats aren't specified. |
| `format-ethernet`     | string  | :heavy_check_mark: |            | This format is used when a ethernet interface is displayed. |
| `format-wifi`         | string  | :heavy_check_mark: |            | This format is used when a wireless interface is displayed. |
| `format-disconnected` | string  | :heavy_check_mark: |            | This format is used when the displayed interface is disconnected. |
| `max-length`          | integer | :heavy_check_mark: |            | The maximum length in character the module should display. |

#### Format replacements:

| string             | replacement |
| ------------------ | ----------- |
| `{ifname}`         | Name of the network interface. |
| `{essid}`          | Name (SSID) of the wireless network. |
| `{signalStrength}` | Signal strenth of the wireless network. |

#### Example:
```
"network" {
    "interface": "wlp2s0",
    "format": "{ifname}",
    "format-wifi": "{essid} ({signalStrength}%) ",
    "format-ethernet": "{ifname} ",
    "format-disconnected": "", //An empty format will hide the module.
    "max-length": 50
}
```

### Style

- `#network`
- `#network.disconnected`

## PulseAudio

The `pulseaudio` module displays the current volume reported by PulseAudio.

Additionally you can control the volume by scrolling *up* or *down* ehile the cursor ist over the module.

### Config

//TODO: Config

### Style

- `#pulseaudio`
- `#pulseaudio.bluetooth`
- `#pulseaudio.muted`

## Mode 

The `mode` module displays the current binding mode of [sway](https://swaywm.org/).

### Config

Addressed by `sway/mode`

| option       | typeof  | optional           | default | description |
| ------------ | ------- |:------------------:| ------- | ----------- |
| `format`     | string  | :heavy_check_mark: | `{}`    | The format, how information should be displayed. On `{}` data gets inserted. |
| `max-length` | integer | :heavy_check_mark: |         | The maximum length in character the module should display. |

#### Example:
```json
"sway/window" {
    "format": " {}",
    "max-length": 50
}
```

### Style

- `#mode`

## Window 

The `window` module displays the title of the currently focused window in [sway](https://swaywm.org/).

### Config

Addressed by `sway/window`

| option       | typeof  | optional           | default | description |
| ------------ | ------- |:------------------:| ------- | ----------- |
| `format`     | string  | :heavy_check_mark: | `{}`    | The format, how information should be displayed. On `{}` data gets inserted. |
| `max-length` | integer | :heavy_check_mark: |         | The maximum length in character the module should display. |

#### Example:
```json
"sway/window" {
    "format": "{}",
    "max-length": 50
}
```

### Style

- `#window`

## Workspace 

//TODO

## Tray

**`tray` is still in beta. There may me bugs. Breaking changed may occur**

//TODO
