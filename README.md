# Energy Gauge Bundle Card

> [!TIP]
> **Canonical docs: [cards.flixlix.com/energy-gauge-bundle-card](https://cards.flixlix.com/energy-gauge-bundle-card).** Installation, every option and copy-paste examples live there. This README is the offline copy.

![Energy Gauge Bundle Card](https://github.com/flixlix/energy-gauge-bundle-card/assets/61006057/f18357b2-e42e-4a98-b429-ad44f18399ab)

A gauge for Home Assistant that shows, over the period selected on your dashboard:

- **Autarky** — the share of your home's consumption that did not come from the grid
- **Self-consumption** — the share of your solar production that was not exported

It takes the grid, solar and battery sources from your Energy dashboard, so there are no entities to set up. It follows Home Assistant's energy date selection and [Energy Period Selector Plus](https://cards.flixlix.com/energy-period-selector-plus), and shows today on a dashboard without one.

## Installation

Needs Home Assistant 2025.10 or newer, and an Energy dashboard with the grid and solar panels or a battery.

### Marketplace or HACS (from its link)

This card is **not yet in the default catalog**: install it from its link. The button opens it in your Home Assistant, in the Marketplace on 2026.11 and newer or in HACS before that.

[![Open your Home Assistant instance and open a repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=flixlix&repository=energy-gauge-bundle-card&category=plugin)

**Marketplace (Home Assistant 2026.11 and newer):** go to **Settings → Marketplace**, select **Add from link**, enter `https://github.com/flixlix/energy-gauge-bundle-card`, then open **Energy Gauge Bundle Card** and select **Install**.

**HACS (Home Assistant 2026.10 and older):**

1. In Home Assistant, open **HACS**.
2. Click the **⋮** menu in the top-right → **Custom repositories**.
3. Add the repository URL `https://github.com/flixlix/energy-gauge-bundle-card` with category **Dashboard**, then click **Add**.
4. Search for **Energy Gauge Bundle Card** in HACS and click **Download**.
5. Reload the dashboard / clear browser cache.

<details>
<summary>Manual install</summary>

1. Download `energy-gauge-bundle-card.js` from the [latest release](https://github.com/flixlix/energy-gauge-bundle-card/releases/latest) and copy it into your `config/www/` directory.
2. Add the resource in **Settings → Dashboards → ⋮ → Resources**:
   - URL: `/local/energy-gauge-bundle-card.js`
   - Type: **JavaScript Module**
3. Reload the dashboard / clear browser cache.

If you configure resources via YAML instead, add to `configuration.yaml`:

```yaml
lovelace:
  resources:
    - url: /local/energy-gauge-bundle-card.js
      type: module
```

</details>

## Configuration

Only the type is required, and the card has a visual editor.

```yaml
type: custom:energy-gauge-bundle-card
```

| Option                | Type    | Default                                      | Description                                                                                                                                                         |
| --------------------- | ------- | -------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `gauge_type`          | string  | `autarky`                                    | What to show: `autarky`, the share of home consumption that did not come from the grid, or `self_consumption`, the share of solar production that was not exported. |
| `title`               | string  | —                                            | Card title.                                                                                                                                                         |
| `needle`              | boolean | true for autarky, false for self_consumption | A needle over the coloured thresholds, or a bar in the colour of the threshold reached.                                                                             |
| `min`                 | number  | `0`                                          | Start of the scale.                                                                                                                                                 |
| `max`                 | number  | `100`                                        | End of the scale.                                                                                                                                                   |
| `decimals`            | number  | `1`                                          | Most decimals shown.                                                                                                                                                |
| `unit_of_measurement` | string  | `%`                                          | Unit after the value.                                                                                                                                               |
| `collection_key`      | string  | —                                            | The energy date picker to follow, when it isn't the dashboard's own. Same value as on the picker, for example `energy_second_home`.                                 |

### Name, tooltip and tap

| Option         | Type    | Default                      | Description                                                          |
| -------------- | ------- | ---------------------------- | -------------------------------------------------------------------- |
| `name`         | string  | the gauge type, translated   | Text under the gauge.                                                |
| `tooltip`      | string  | Home Assistant's explanation | Text shown when hovering the info icon.                              |
| `show.name`    | boolean | `true`                       | Show the name.                                                       |
| `show.tooltip` | boolean | `true`                       | Show the info icon and its tooltip.                                  |
| `entity`       | string  | —                            | Entity whose details open on a tap. The gauge never reads its value. |
| `clickable`    | boolean | `false`                      | Open the details of `entity` on a tap.                               |

### Colour thresholds

The value from which each colour applies. Setting `severity` replaces all the defaults.

| Option            | Type   | Default | Description                                                                                |
| ----------------- | ------ | ------- | ------------------------------------------------------------------------------------------ |
| `severity.green`  | number | `70`    | Green from this value.                                                                     |
| `severity.yellow` | number | `30`    | Yellow from this value.                                                                    |
| `severity.red`    | number | `0`     | Red from this value.                                                                       |
| `severity.normal` | number | —       | The theme's info colour from this value. It is also the colour below the lowest threshold. |

### Example

```yaml
type: custom:energy-gauge-bundle-card
gauge_type: self_consumption
needle: true
decimals: 0
show:
  tooltip: false
severity:
  green: 80
  yellow: 50
  red: 0
```

## License

This card is released under the [MIT License](LICENSE).
