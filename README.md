# Liquid Home

A calm, glass-style dashboard design for Home Assistant: twelve themes and a small set of Bubble Card modules that turn plain tiles into tiles that tell you what a device is doing.

<p>
  <img src="screenshots/room.png" width="32%" alt="A room view: lights, blinds, climate, media, doors and sensors">
  <img src="screenshots/ambient-popup.png" width="32%" alt="Ambient pop-up with the light group and its lamps">
  <img src="screenshots/media-popup.png" width="32%" alt="Media pop-up with tabs and a touchpad remote">
</p>

It is built for the whole household, including the people who never open the Home Assistant settings. Every room looks the same, every tile fits on one line, and nothing moves unless something is actually happening.

## What you get

| Part | File | What it does |
|---|---|---|
| Themes | `themes/liquid-home.yaml` | Twelve themes, each with a light and a dark mode |
| Modules | `www/bubble/bubble-modules.yaml` | Five Bubble Card modules that style the tiles and write the detail line |
| Example | `dashboard/example-room.yaml` | One complete room, an ambient pop-up and a media pop-up with a touchpad remote |
| Photos | `www/liquid-home/` | Background photos from Wikimedia Commons, see `CREDITS.md` in that folder |

**Themes:** Velvet Bordeaux, Velvet Indigo, Home Matte, Terracotta, Nordic, Midnight, Forest, Ocean, and four seasonal ones: Festive Christmas, Festive New Year, Festive Easter, Festive Halloween.

**Modules:**

| Module | Purpose |
|---|---|
| `lh_base` | Base for every card: hides the theme's card shell, adds the glass blur and soft highlights |
| `lh_tile` | The tile itself: glass, one fixed size for every button type, colour while on |
| `lh_detail` | The detail line and the state colour, worked out from the entity |
| `lh_value` | Sensor tile: small name, large value |
| `lh_glass` | Plain glass surface, used for the tab buttons |

## How the tiles work

A tile is an ordinary Bubble Card button with three modules. You give it an entity and a name, the module does the rest:

```yaml
type: custom:bubble-card
card_type: button
button_type: state
entity: binary_sensor.patio_door
name: Patio door
icon: mdi:door
show_state: true
card_layout: large
modules:
  - lh_base
  - lh_tile
  - lh_detail
```

- **One line of detail.** `lh_detail` looks at the entity and writes what matters: `off · 10 h ago`, `2 of 3 on · 89 %`, `holding 22.5°`, `clear · Battery 100 %`. Parts that do not fit are dropped, never cut off.
- **Colour follows the state.** A light takes the colour it is shining in, presence turns green, an open door or smoke turns red.
- **Movement only while something happens.** A playing media player shows an equaliser across the tile. A tile that is idle stands still.

## Sizes

One value per thing. The modules and the example enforce them, so a switch, a slider and a sensor tile are exactly the same box.

| Thing | Size |
|---|---|
| Tile | 72 px high, 1 px border |
| Control (tab, pop-up header, close button, remote key) | 56 px high |
| Corner radius of every surface | 20 px |
| Icon circle / icon | 42 px / 24 px |
| Gap between tiles, tabs and keys | 8 px |
| Tile title / detail line | 15 px semibold / 12.5 px |

## Design rules

- **Every room is built the same way,** top to bottom: lights, blinds, climate, media, doors and sensors.
- **One Ambient tile per room.** All decorative lamps of a room form one light group. Tapping the tile opens a pop-up with the group on top and the single lamps below. Sliding on the tile dims the group directly.
- **Pop-ups open in the centre** of the screen and use the full width on a phone.
- **Rows are always full.** Two half tiles or one full tile, never a single half tile with a hole next to it.
- **No oversized cards.** On a phone the overview matters more than a single large card.

## Install

The themes install through the Home Assistant Marketplace (formerly HACS): add this repository as a custom repository of type *Theme*.

[![Open this repository in the Marketplace](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=tech2mar&repository=liquid-home&category=theme)

Modules, photos and the example dashboard are copied by hand. The steps are in [INSTALL.md](INSTALL.md).

## Requirements

- Home Assistant (tested on 2026.11.3)
- From the Marketplace: [Bubble Card](https://github.com/Clooos/Bubble-Card) and [card-mod](https://github.com/thomasloven/lovelace-card-mod)
- Only for the media pop-up: [Universal Remote Card](https://github.com/Nerwyn/universal-remote-card)

## Licence

Themes, modules and the example dashboard: MIT, see [LICENSE](LICENSE). The photos keep their own licences, listed in [`www/liquid-home/CREDITS.md`](www/liquid-home/CREDITS.md).
