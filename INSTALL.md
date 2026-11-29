# Install

Five steps. Steps 1 to 3 give you the look, steps 4 and 5 the example room.

## 1. Themes

Add this repository to the Home Assistant Marketplace as a custom repository of type *Theme* and install it. Or copy `themes/liquid-home.yaml` to `/config/themes/` by hand.

Themes must be enabled in `configuration.yaml`:

```yaml
frontend:
  themes: !include_dir_merge_named themes/
```

Run the action `frontend.reload_themes`, then pick a theme in your user profile. The screenshots use **Velvet Bordeaux** in dark mode.

## 2. Cards

Install from the Marketplace:

- Bubble Card
- card-mod
- Universal Remote Card (only needed for the media pop-up)

## 3. Modules

Copy `www/bubble/bubble-modules.yaml` to `/config/www/bubble/`. Bubble Card reads its modules from that file.

If you already have modules there, do not overwrite the file: add the five `lh_…` entries to your own.

Reload the browser afterwards.

## 4. Background photos (optional)

Copy the folder `www/liquid-home/` to `/config/www/liquid-home/`. Without the photos the background stays a plain colour.

## 5. The example room

1. Create a dropdown helper named `input_select.media_tab` with the options `TV` and `Speakers` (Settings → Devices & services → Helpers). The media pop-up uses it to remember the open tab.
2. Create a new dashboard, open the raw configuration editor and paste the contents of `dashboard/example-room.yaml`.
3. Replace the entity ids with your own:

| In the example | What it is |
|---|---|
| `light.living_room_ceiling` | Main light |
| `light.living_room_ambient` | Light group with all decorative lamps of the room |
| `light.living_room_sideboard`, `light.living_room_floor_lamp`, `light.living_room_shelf` | The lamps in that group |
| `cover.living_room_blind` | Blind or shutter |
| `climate.living_room` | Thermostat |
| `sensor.living_room_temperature` | Temperature sensor |
| `media_player.living_room_tv`, `remote.living_room_tv` | TV and its remote entity |
| `media_player.kitchen_speaker`, `media_player.office_speaker` | Speakers for the second tab |
| `binary_sensor.patio_door`, `binary_sensor.living_room_presence`, `binary_sensor.living_room_smoke` | Door contact, presence sensor, smoke detector |

Create the light group under Settings → Devices & services → Helpers → Group → Light group.

## Notes

- **The remote** is set up for an Android TV. For another platform change `platform` and the app buttons in the `custom:universal-remote-card` block; see the documentation of that card.
- **Module order matters:** `lh_base` comes first, then `lh_tile`, then `lh_detail` or `lh_value`.
- **Icons:** the example sets a Material Design icon on each card. You can remove the `icon:` lines to use the icon of the entity instead.
