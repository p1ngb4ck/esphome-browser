# esphome-browser

## Purpose
`browser`: a web browser on an ESP32-P4 display. A server on the network runs a full browser in a VNC or SPICE
session; the device shows it through `remote_desktop`, with keyboard, mouse and touch as on a desktop. Rendering
the web stays on the server, the device stays responsive.

## How it works
`browser.open` connects `remote_desktop` (esphome-remote-desktop) to the browser server as a remote desktop session
of its own; `browser.close` ends only that session. `remote_desktop` draws the session into an LVGL canvas
(`video_output` of `lvgl`) and sends the keys and pointer of the HID devices and the touchscreen back to the server.
The server is any machine that runs a browser in a VNC or SPICE session.

## Quick start
Chips: ESP32-P4

Needs: [esphome-remote-desktop](https://github.com/p1ngb4ck/esphome-remote-desktop),
[esphome-mipi-display](https://github.com/p1ngb4ck/esphome-mipi-display),
[esphome-hid](https://github.com/p1ngb4ck/esphome-hid),
[esphome-storage-drivers](https://github.com/p1ngb4ck/esphome-storage-drivers) (`esp_ldo`)

```yaml
external_components:
  - source: github://p1ngb4ck/esphome-browser@main
    components: [browser]
  - {source: github://p1ngb4ck/esphome-remote-desktop@main, components: [remote_desktop]}
  - {source: github://p1ngb4ck/esphome-mipi-display@main, components: [display, lvgl, mipi, mipi_dsi]}
  - {source: github://p1ngb4ck/esphome-hid@main, components: [hid]}
  - {source: github://p1ngb4ck/esphome-storage-drivers@main, components: [esp_ldo]}
esp_ldo: [{channel: 3, voltage: 2.5V}]
ethernet:
  type: IP101
  mdc_pin: GPIO31
  mdio_pin: GPIO52
  power_pin: GPIO51
  phy_addr: 1
  clk: {pin: GPIO50, mode: CLK_EXT_IN}
display:
  - {platform: mipi_dsi, id: dsi_display, model: JC1060P470, enable_pin: GPIO22}
hid:
lvgl:
  id: lvgl_main
  displays: [dsi_display]
  video_output: {canvases: [video_canvas]}
  widgets:
    - canvas: {id: video_canvas, width: 1024, height: 600, external_buffer: true}
remote_desktop:
  lvgl_id: lvgl_main
browser:
  host: browser-server.local
```

Use your board's pins and display model. Open it with the action `browser.open`. The server is any machine that runs
a browser in a VNC or SPICE session (e.g. a container with a browser and a VNC server). Keyboards and mice: `hid_ids`
of `remote_desktop`.

## Main options
| Option | What it does | Default |
|---|---|---|
| [`host`][o-browser] | the browser server | required |
| [`port`][o-browser] | its VNC / SPICE port | `5900` |
| [`protocol`][o-browser] | `vnc`, `spice` or `auto` (probe) | `auto` |
| [`password`][o-browser] | the session password | `""` |
| [`remote_desktop_id`][o-browser] | the `remote_desktop` that shows the browser | the only one |
| [`browser.open` / `browser.close`][o-actions] | open / end its own session; condition `browser.is_open` | - |

[o-browser]: CONFIGURATION.md#browser
[o-actions]: CONFIGURATION.md#actions-and-condition

## Catalog
Components (folder on `main` - options):
- [`browser`](https://github.com/p1ngb4ck/esphome-browser/tree/main/components/browser) -
  [browser][o-browser], [actions and condition][o-actions]

Branches:
- [main](https://github.com/p1ngb4ck/esphome-browser/tree/main) (the whole topic)
- [pr/browser](https://github.com/p1ngb4ck/esphome-browser/tree/pr/browser)

Needed topic repos:
- [esphome-remote-desktop](https://github.com/p1ngb4ck/esphome-remote-desktop): `remote_desktop` (the VNC / SPICE
  client that shows the browser).
- [esphome-mipi-display](https://github.com/p1ngb4ck/esphome-mipi-display): `display`, `lvgl`, `mipi`, `mipi_dsi`.
- [esphome-hid](https://github.com/p1ngb4ck/esphome-hid): `hid` (remote_desktop includes its HID input).
- [esphome-storage-drivers](https://github.com/p1ngb4ck/esphome-storage-drivers): `esp_ldo` (with `mipi_dsi`).
- Optional, for remote_desktop's `connections_file` and its select:
  [esphome-storage-interface](https://github.com/p1ngb4ck/esphome-storage-interface) (`storage`),
  [esphome-usb-host](https://github.com/p1ngb4ck/esphome-usb-host) (`usb_host`, USB keyboards and mice),
  [esphome-esp32-platform](https://github.com/p1ngb4ck/esphome-esp32-platform) (`esp32`).

All topics together: `github://p1ngb4ck/esphome@dev`.

---

# Detailed version

`browser`: a web browser on the ESP32-P4 display. A server on the network runs a full browser and offers it over VNC
or SPICE; the device shows it through `remote_desktop` (esphome-remote-desktop) - keyboard, mouse and touch work as
on a desktop. The heavy part (rendering the web) stays on the server, the device stays responsive.

Base: ESPHome `dev` at `994a87176f`.

## Examples

```yaml
external_components:
  - source: github://p1ngb4ck/esphome-browser@main
    components: [browser]
  - {source: github://p1ngb4ck/esphome-remote-desktop@main, components: [remote_desktop]}
  - {source: github://p1ngb4ck/esphome-mipi-display@main, components: [display, lvgl, mipi, mipi_dsi]}
  - {source: github://p1ngb4ck/esphome-hid@main, components: [hid]}

remote_desktop:
  id: rdp
  lvgl_id: lvgl_main
  hid_ids: [keyboard, mouse]
  touchscreen_id: touch

browser:
  host: browser-server.local
  port: 5900

button:
  - platform: template
    name: Open browser
    on_press:
      - browser.open:
```

`lvgl_main`, `keyboard`, `mouse` and `touch` are the ids of your `lvgl`, HID and touchscreen config; the display,
`lvgl` (with `video_output` and an `external_buffer` canvas), `hid:` and network setup remote_desktop needs is in
the Quick start above. Display, lvgl, mipi and mipi_dsi come from
[esphome-mipi-display](https://github.com/p1ngb4ck/esphome-mipi-display), `hid` from
[esphome-hid](https://github.com/p1ngb4ck/esphome-hid); USB keyboards and mice need `usb_host`
([esphome-usb-host](https://github.com/p1ngb4ck/esphome-usb-host)).

The server is any machine that runs a browser in a VNC or SPICE session (for example a container with a browser
and a VNC server).

## More

**[CONFIGURATION.md](CONFIGURATION.md)**: every option and action.

## Branches

One branch per change; `main` contains every branch. Base: ESPHome `dev` at `994a87176f`.

- `pr/browser`: `browser`: a browser served over VNC / SPICE, opened through remote_desktop (`browser.open` /
  `close` / `is_open`); needs `pr/remote-desktop`
  ([esphome-remote-desktop](https://github.com/p1ngb4ck/esphome-remote-desktop)); chips P4.

All topics together: `github://p1ngb4ck/esphome@dev`. `external_components` replaces components only; the ESPHome
core of the build host stays as installed.

## License

- ESPHome's own files, also where this repository changes them: the [ESPHome License](LICENSE) (MIT for the Python
  code and everything else, GPLv3 for the C++ runtime files).
- New files written for this repository (new components, their code, tests and documentation): MIT,
  [LICENSE-MIT](LICENSE-MIT).

## Thanks

Everyone this project builds on: [ATTRIBUTIONS.md](https://github.com/p1ngb4ck/esphome/blob/dev/ATTRIBUTIONS.md).

## Branch structure

Every branch holds only this topic's components in `components/` (for `external_components`); the ESPHome core and every other component come from the installed ESPHome or from the topic repos named above. Each `pr/` branch holds one part of this topic and says in its `BRANCH.md` what it is based on.
`main` holds all of them.

| Branch | Based on |
|---|---|
| `pr/browser` | `pr/remote-desktop` of p1ngb4ck/esphome-remote-desktop |
