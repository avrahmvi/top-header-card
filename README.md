# 🏷️ Top Header Card

[![hacs_badge](https://img.shields.io/badge/HACS-Custom-orange.svg)](https://github.com/hacs/integration)
[![GitHub Release](https://img.shields.io/github/v/release/avrahmvi/-top-header-card)](https://github.com/avrahmvi/-top-header-card/releases)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

A custom Lovelace card for Home Assistant that replaces the top-of-dashboard heading area with a dynamic greeting, a day/night icon, and a scrollable row of condition-aware badges — all configurable through a built-in visual editor, no YAML required.

![Top Header Card preview](images/card1.png)

## ✨ Features

- **Dynamic heading** — greeting text that changes by time of day (morning / afternoon / evening), or a fixed static title
- **Dynamic icon** — switches automatically between day/night icons based on `sun.sun`, or use a fixed icon
- **Subtitle binding** — display the state of any entity as a subtitle (e.g. a date/time sensor)
- **Background styling** — configurable card background color and opacity
- **Condition-aware badges** — icon-only badges tied to any entity, shown or hidden based on entity state
- **Tap actions** — `more-info`, `toggle`, `navigate`, `url`, or `perform-action` per badge
- **Visual editor** — entities and icons are picked from native Home Assistant pickers, not typed by hand

## 📦 Installation

### HACS (recommended)

1. Go to **HACS → ⋮ (top-right menu) → Custom repositories**
2. Add this repository URL, category: **Dashboard**
3. Find **Top Header Card** in HACS → **Download**
4. Hard-refresh your browser (`Ctrl+Shift+R`)

### Manual

1. Download `top-header-card.js` from the [latest release](https://github.com/avrahmvi/-top-header-card/releases)
2. Copy it to `/config/www/`
3. Go to **Settings → Dashboards → ⋮ → Resources → Add Resource**
   - URL: `/local/top-header-card.js`
   - Resource type: **JavaScript Module**

## 🚀 Usage

Add a card of type **Top Header Card** via the dashboard editor's **Add Card** dialog, or use YAML:

```yaml
type: custom:top-header-card
heading:
  mode: dynamic
  morning: Good morning
  noon: Good afternoon
  evening: Good evening
heading_style: title
icon:
  mode: dynamic
  day: mdi:white-balance-sunny
  night: mdi:moon-waning-crescent
subtitle_entity: sensor.date_time_iso
background:
  color: "#1c1c1c"
  opacity: 100
badges:
  - entity: person.racheli
    icon: mdi:car
    color: red
    condition:
      entity: person.racheli
      state: not_home
    tap_action:
      action: more-info
  - entity: input_boolean.babysitter
    icon: mdi:baby-carriage
    color: amber
    condition:
      entity: input_boolean.babysitter
      state: "on"
    tap_action:
      action: toggle
```
![Top Header Card preview](images/card2.png)
![Top Header Card preview](images/card3.png)
## ⚙️ Configuration options

Everything below can be set in the visual editor; the YAML is shown for reference.

### Layout

| Name | Type | Default | Description |
|---|---|---|---|
| `layout` | string | `classic` | `classic` (heading + badge row) or `columns` (typographic block: kicker, greeting, clock and info cells) |
| `heading.mode` | string | `dynamic` | `static` or `dynamic` (time-based greeting; `{{user}}` = the viewing user's name) |
| `heading.static` / `morning` / `noon` / `evening` | string | — | Heading text |
| `heading_style` | string | `title` | `title` or `subtitle` |
| `icon.mode` | string | `dynamic` | `static` or `dynamic` (day/night from `sun.sun`) |
| `subtitle_entities` | list | `[]` | Entities whose states are shown as the subtitle (`classic`) |
| `kicker` | object | Hebrew date + weekday | Small line above the greeting (`columns`): `entity`, `day_entity`, `enabled` |
| `clock` | object | `sensor.time` | Clock in `columns` layout: `enabled`, `entity` |
| `background.color` | string | `none` | Card background (`none` = transparent, follows the dashboard) |
| `background.opacity` | number | `100` | 0–100 |
| `font_family` | string | — | A Hebrew Google Font (Heebo, Rubik, Assistant, Noto Sans Hebrew…) or any installed font |
| `typography` | object | — | `scale`, `kicker_size`, `emphasis` (`clock` / `greeting` / `balanced`), weights |

### Info cells (`columns` layout)

Up to 9 cells; when there are more than `rotation.visible` (default 3) they rotate every `rotation.interval` seconds (`mode: sequential` or `random`).

| `source` | Shows | Extra fields |
|---|---|---|
| `entity` | An entity's state (and optionally name / last changed) | `entity`, `show`, `round`, `suffix` |
| `count` | How many of the listed entities are active (on, cooling, playing…) | `entities`, `zero_text`, `one_text`, `many_text` (`{n}` = the number) |
| `other_person` | The other person (not the viewing user) and whether they're home | `entities` (empty = all people), `home_text`, `away_text` |
| `persons_home` | Names of everyone home | — |
| `sun_next_setting` | Next sunset time | — |
| `template` | A Jinja template (first line = name, the rest = value) | `template` |

Every cell takes `label`, `empty_text` and an optional `tap_action` (same options as badges). A `count` cell can instead set `tap_off: true`: tapping it turns off every listed entity that is currently active (e.g. "3 lights on" → tap → all off).

```yaml
cells:
  - source: count
    label: מזגנים
    entities: [climate.living, climate.bedroom]
    zero_text: הכל כבוי
    one_text: אחד דולק
    many_text: "{n} דולקים"
    tap_off: true
  - source: other_person
    tap_action:
      action: more-info
```

### Badges

| Name | Type | Description |
|---|---|---|
| `entity` | string | Entity this badge represents |
| `icon_mode` | string | `icon` (pick one), `entity` (the entity's own icon) or `picture` (entity picture, e.g. a person) |
| `icon` / `color` | string | Default icon and color (HA color names or hex) |
| `display` | string | `circle` (icon only) or `pill` (icon + name + state) |
| `show_state` | bool | Show the state under / beside the icon |
| `states` | list | Per-state look: `[{state, icon, color, label}]` – e.g. a different icon when on and when off |
| `condition` | object | Show only when rules match: `match: all/any`, `rules: [{entity, state}]` or location rules |
| `users` | list | Show only to the HA users linked to these people |
| `tap_action` | object | `more-info` / `toggle` / `navigate` / `url` / `perform-action` |
| `badge_style` | object | Card-level: `dot_finish` (`glass` / `tint` / `solid`), `dot_tint` 0–100 |

```yaml
badges:
  - entity: switch.boiler
    icon_mode: icon
    icon: mdi:water-boiler-off
    color: grey
    states:
      - state: "on"
        icon: mdi:water-boiler
        color: orange
        label: דולק
```

## 🔄 Releases

Updates are published via GitHub Releases. HACS will notify you automatically when a new version is available.

## 🐛 Issues & contributions

Found a bug or have an idea? Open an [issue](https://github.com/avrahmvi/-top-header-card/issues) or a pull request.

## 📄 License

MIT
