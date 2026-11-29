# Liquid Home

[![Validate](https://github.com/tech2mar/liquid-home/actions/workflows/validate.yaml/badge.svg)](https://github.com/tech2mar/liquid-home/actions/workflows/validate.yaml)

A dashboard design for Home Assistant: twelve themes, five Bubble Card modules and one example room.

Every tile has the same size. Every tile tells you in one line what the device is doing.

<p>
  <img src="screenshots/room.png" width="32%" alt="A room: lights, blinds, climate, media, doors and sensors">
  <img src="screenshots/ambient-popup.png" width="32%" alt="Pop-up with a light group and its lamps">
  <img src="screenshots/media-popup.png" width="32%" alt="Media pop-up with two tabs and a touchpad remote">
</p>

This is YAML you copy into your own Home Assistant. Nothing runs in the background. You get one finished room and build your other rooms the same way.

## What you get

| File | What it is |
|---|---|
| `themes/liquid-home.yaml` | Twelve themes, each with a light and a dark mode |
| `www/bubble/bubble-modules.yaml` | Five modules for Bubble Card |
| `dashboard/example-room.yaml` | One room, a pop-up for the lamps, a pop-up for TV and speakers |
| `www/liquid-home/` | Background photos |

Themes: Velvet Bordeaux, Velvet Indigo, Home Matte, Terracotta, Nordic, Midnight, Forest, Ocean, Festive Christmas, Festive New Year, Festive Easter, Festive Halloween.

## What you need

- Home Assistant. Tested on 2026.11.3.
- [Bubble Card](https://github.com/Clooos/Bubble-Card)
- [card-mod](https://github.com/thomasloven/lovelace-card-mod)
- [Universal Remote Card](https://github.com/Nerwyn/universal-remote-card), only for the media pop-up

You find all three cards in the Home Assistant Marketplace (the former HACS).

## Install

**1. Themes.** In the Marketplace, add this repository as a custom repository of type *Theme* and install it. Or copy `themes/liquid-home.yaml` to `/config/themes/`.

[![Open this repository in the Marketplace](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=tech2mar&repository=liquid-home&category=theme)

Themes must be switched on in `configuration.yaml`:

```yaml
frontend:
  themes: !include_dir_merge_named themes/
```

Run the action `frontend.reload_themes` and pick a theme in your profile. The screenshots show Velvet Bordeaux, dark.

**2. Modules.** Copy `www/bubble/bubble-modules.yaml` to `/config/www/bubble/`. If you already have a file there, add the five `lh_` entries to it. Reload the browser.

**3. Photos.** Copy `www/liquid-home/` to `/config/www/liquid-home/`. Without them the background is a plain colour.

**4. Example room.**

1. Create a dropdown helper `input_select.media_tab` with the options `TV` and `Speakers`.
2. Create a new dashboard, open the raw configuration editor, paste `dashboard/example-room.yaml`.
3. Replace the entity ids with yours:

| In the example | What it stands for |
|---|---|
| `light.living_room_ceiling` | Main light |
| `light.living_room_ambient` | Light group with the decorative lamps of the room |
| `light.living_room_sideboard`, `light.living_room_floor_lamp`, `light.living_room_shelf` | The lamps in that group |
| `cover.living_room_blind` | Blind or shutter |
| `climate.living_room` | Thermostat |
| `sensor.living_room_temperature` | Temperature sensor |
| `media_player.living_room_tv`, `remote.living_room_tv` | TV and its remote entity |
| `media_player.kitchen_speaker`, `media_player.office_speaker` | Speakers |
| `binary_sensor.patio_door`, `binary_sensor.living_room_presence`, `binary_sensor.living_room_smoke` | Door contact, presence sensor, smoke detector |

## A tile

A tile is a Bubble Card button with three modules:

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

Keep this order.

| Module | What it does |
|---|---|
| `lh_base` | Removes the card frame of the theme, adds the glass effect |
| `lh_tile` | Size, shape and colour of the tile |
| `lh_detail` | Writes the second line |
| `lh_value` | For sensors, instead of `lh_detail`: small name, large value |
| `lh_glass` | Plain glass, used for the tabs in the media pop-up |

`lh_detail` reads the entity and writes the line itself. You do not configure it.

| Device | Second line |
|---|---|
| Light | `78 % · red` or `off · 10 h ago` |
| Light group | `2 of 3 on · 91 %` |
| Blind | `open · for 10 h` |
| Thermostat | `holding 22.5°` |
| TV or speaker | `Netflix · playing · Volume 53 %` |
| Door or window | `closed · for 10 h` |
| Presence | `occupied · for 21 min` |
| Smoke detector | `clear · Battery 100 %` |
| Plug | `on · 12 W` |

If the line is too long, the last part is left out. It is never cut in the middle. The texts are in English.

The colour comes from the state: a lamp shows its own colour, presence is green, an open door, smoke and water are red. A tile only moves while something happens, for example an equaliser while music plays.

## Sizes

One size for each kind of thing. A switch, a slider and a sensor tile are the same box.

| Thing | Size |
|---|---|
| Tile | 72 px high, 1 px border |
| Tab, pop-up header, close button, remote key | 56 px high |
| Corner radius | 20 px |
| Icon circle, icon | 42 px, 24 px |
| Gap | 8 px |
| Name, second line | 15 px semibold, 12.5 px |

## Rules I follow

- Every room has the same order: lights, blinds, climate, media, doors and sensors.
- Every room has one Ambient tile. It is a light group with the small lamps. A tap opens a pop-up with the group and the single lamps.
- A row is always full: two half tiles or one full tile.
- No huge cards. On a phone I want to see the whole room.

## Pop-ups

A tile opens a pop-up by navigating to its hash:

```yaml
tap_action:
  action: navigate
  navigation_path: "#media"
```

The remote in the media pop-up is set up for an Android TV. For another TV, change `platform` and the four app buttons in the `custom:universal-remote-card` block.

## Good to know

- Delete the `icon:` line of a card and the tile uses the icon of the entity.
- If a tile looks wrong, check the module order, then reload the browser without cache.
- The modules run in your browser. They do not create entities or helpers.

## Licence

Themes, modules and the example dashboard: MIT, see [LICENSE](LICENSE). The photos come from Wikimedia Commons and keep their own licences, see [`www/liquid-home/CREDITS.md`](www/liquid-home/CREDITS.md).
