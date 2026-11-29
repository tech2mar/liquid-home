# Liquid Home

[![Validate](https://github.com/tech2mar/liquid-home/actions/workflows/validate.yaml/badge.svg)](https://github.com/tech2mar/liquid-home/actions/workflows/validate.yaml)

A dashboard design for Home Assistant. It is a set of themes and a few Bubble Card modules, plus one example room you can copy.

I built it for a house where not everybody wants to deal with Home Assistant. So every room looks the same, every tile has the same size, and a tile tells you in one line what the device is doing.

<p>
  <img src="screenshots/room.png" width="32%" alt="A room: lights, blinds, climate, media, doors and sensors">
  <img src="screenshots/ambient-popup.png" width="32%" alt="Pop-up with a light group and its lamps">
  <img src="screenshots/media-popup.png" width="32%" alt="Media pop-up with two tabs and a touchpad remote">
</p>

## What this is, and what it is not

It is YAML you copy into your own Home Assistant: a theme file, a module file for Bubble Card and an example dashboard. Nothing is installed on your server and nothing runs in the background.

It is not a ready-made dashboard for your house. You get one finished room as a pattern and build your other rooms the same way.

## What is in here

| File | What it is |
|---|---|
| `themes/liquid-home.yaml` | Twelve themes, each with a light and a dark mode |
| `www/bubble/bubble-modules.yaml` | Five modules for Bubble Card |
| `dashboard/example-room.yaml` | One room, a pop-up for the lamps and a pop-up for TV and speakers |
| `www/liquid-home/` | Background photos from Wikimedia Commons, with their sources in `CREDITS.md` |

The themes are called Velvet Bordeaux, Velvet Indigo, Home Matte, Terracotta, Nordic, Midnight, Forest and Ocean. There are four more for the holidays: Festive Christmas, Festive New Year, Festive Easter and Festive Halloween.

## What you need

- Home Assistant. I use 2026.11.3 and have not tried older versions.
- [Bubble Card](https://github.com/Clooos/Bubble-Card)
- [card-mod](https://github.com/thomasloven/lovelace-card-mod). The themes contain a few card-mod rules.
- [Universal Remote Card](https://github.com/Nerwyn/universal-remote-card), only if you want the media pop-up.

All three cards are in the Home Assistant Marketplace (the former HACS).

## Install

### 1. Themes

In the Marketplace, add this repository as a custom repository of type *Theme* and install it.

[![Open this repository in the Marketplace](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=tech2mar&repository=liquid-home&category=theme)

You can also copy `themes/liquid-home.yaml` to `/config/themes/` yourself.

Themes have to be switched on in `configuration.yaml`:

```yaml
frontend:
  themes: !include_dir_merge_named themes/
```

Run the action `frontend.reload_themes` and pick a theme in your user profile. The screenshots show Velvet Bordeaux in dark mode.

### 2. Modules

Copy `www/bubble/bubble-modules.yaml` to `/config/www/bubble/`. That is the file Bubble Card reads its modules from.

If you already have modules of your own in that file, do not overwrite it. Add the five entries that start with `lh_` to your file instead.

Reload the browser afterwards.

### 3. Photos

Copy the folder `www/liquid-home/` to `/config/www/liquid-home/`. You can skip this. The background is then a plain colour.

### 4. The example room

1. Create a dropdown helper called `input_select.media_tab` with the two options `TV` and `Speakers`. You find helpers under Settings, Devices & services, Helpers. The media pop-up uses it to remember which tab is open.
2. Create a new dashboard, open the raw configuration editor and paste the content of `dashboard/example-room.yaml`.
3. Replace the entity ids with yours.

| In the example | What it stands for |
|---|---|
| `light.living_room_ceiling` | The main light |
| `light.living_room_ambient` | A light group with all the decorative lamps of the room |
| `light.living_room_sideboard`, `light.living_room_floor_lamp`, `light.living_room_shelf` | The lamps in that group |
| `cover.living_room_blind` | A blind or shutter |
| `climate.living_room` | The thermostat |
| `sensor.living_room_temperature` | A temperature sensor |
| `media_player.living_room_tv`, `remote.living_room_tv` | The TV and its remote entity |
| `media_player.kitchen_speaker`, `media_player.office_speaker` | Speakers for the second tab |
| `binary_sensor.patio_door`, `binary_sensor.living_room_presence`, `binary_sensor.living_room_smoke` | Door contact, presence sensor, smoke detector |

A light group is made under Settings, Devices & services, Helpers, Group, Light group.

## How a tile works

A tile is a normal Bubble Card button with three modules. You give it an entity, a name and an icon:

```yaml
type: custom:bubble-card
card_type: button
button_type: state
entity: binary_sensor.patio_door
name: Patio door
icon: mdi:door
show_state: true
card_layout: large
grid_options:
  columns: 6
  rows: auto
modules:
  - lh_base
  - lh_tile
  - lh_detail
```

The order of the modules matters. `lh_base` comes first, then `lh_tile`, then `lh_detail`.

| Module | What it does |
|---|---|
| `lh_base` | Removes the card frame of the theme and adds the glass effect |
| `lh_tile` | Shape and size of the tile, and the colour while the device is on |
| `lh_detail` | Writes the second line and picks the colour from the state |
| `lh_value` | Use it instead of `lh_detail` for a sensor: small name, large value |
| `lh_glass` | A plain glass surface, used for the two tabs in the media pop-up |

### The second line

`lh_detail` looks at the entity and decides what to write. You do not configure it. Some examples:

| Device | What the line says |
|---|---|
| Light | `78 % · red`, or `off · 10 h ago` |
| Light group | `2 of 3 on · 91 %` |
| Blind | `open · for 10 h`, `closing …` |
| Thermostat | `holding 22.5°`, `heating to 21°` |
| TV or speaker | `Netflix · playing · Volume 53 %` |
| Door or window | `closed · for 10 h` |
| Presence | `occupied · for 21 min` |
| Smoke detector | `clear · Battery 100 %` |
| Plug | `on · 12 W` |

If there is not enough room, the line gets shorter. A part that does not fit is left out completely, it is never cut in the middle.

The texts are in English only.

### Colour and movement

The tile takes its colour from the state. A lamp shows the colour it is shining in. Presence is green. An open door, smoke and water are red.

A tile only moves while something is happening. A media player that is playing shows an equaliser. Everything else stands still.

## How I build a room

These are my own rules. You do not have to follow them, but the example does.

- Every room has the same order from top to bottom: lights, blinds, climate, media, doors and sensors.
- Every room has one tile called Ambient. It is a light group with all the small lamps. Tapping it opens a pop-up with the group on top and the lamps below.
- A row is always full. Two half tiles or one full tile. Never one half tile with a hole next to it.
- No huge cards. On a phone I want to see the whole room at once.

## Pop-ups

Both pop-ups in the example are Bubble Card pop-ups. They open in the middle of the screen and use the full width on a phone. A tile opens one by navigating to its hash:

```yaml
tap_action:
  action: navigate
  navigation_path: "#media"
```

The media pop-up has two tabs. The first one is a remote with a touchpad. It is set up for an Android TV. For another TV, change `platform` and the four app buttons in the `custom:universal-remote-card` block. The documentation of that card lists what is possible. The second tab has the speakers.

## Sizes

I use one size for each kind of thing. The modules set these sizes, so a switch tile, a slider tile and a sensor tile are exactly the same box.

| Thing | Size |
|---|---|
| Tile | 72 px high, 1 px border |
| Tab, pop-up header, close button, remote key | 56 px high |
| Corner radius | 20 px everywhere |
| Icon circle and icon | 42 px and 24 px |
| Gap between tiles, tabs and keys | 8 px |
| Tile name and second line | 15 px semibold and 12.5 px |

## Good to know

- The example sets an icon on every card. Delete the `icon:` line and the tile uses the icon of the entity.
- A slider tile looks like every other tile. You can still drag across it to dim.
- If a tile looks wrong, check the order of the modules first. Then reload the browser without cache.
- The second line is written by a module in your browser. It does not create any entities or helpers.

## Licence

The themes, the modules and the example dashboard are under the MIT licence, see [LICENSE](LICENSE).

The photos are not mine. They come from Wikimedia Commons and keep their own licences. The list is in [`www/liquid-home/CREDITS.md`](www/liquid-home/CREDITS.md).
