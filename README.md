# Home Assistant config

My Home Assistant configuration: automation blueprints, dashboards, helpers and theme,
installed with [`scripts/ha_install.py`](#install-via-script).

## Blueprints

A set of Home Assistant automation blueprints. The two lighting blueprints share the same
sun-elevation–based brightness engine (sine curve, separate morning/evening minimums,
optional auto-scaling to today's peak sun); the appliance notifier and airco heating
schedule are standalone.

| Blueprint | What it does | Import |
|---|---|---|
| [Motion Light (multi-sensor)](blueprints/lighting/motion_light_multisensor.yaml) | Motion-activated lights for multiple sensors per room, with a cancellable off-delay, periodic brightness refresh while occupied, and optional manual-override protection | [![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2Fkoenhausmans%2Fhome-assistant-config%2Fmaster%2Fblueprints%2Flighting%2Fmotion_light_multisensor.yaml) [raw](https://raw.githubusercontent.com/koenhausmans/home-assistant-config/master/blueprints/lighting/motion_light_multisensor.yaml) |
| [Switch Light + Scenes](blueprints/lighting/switch_light_scenes.yaml) | Lights driven by a Shelly button or Hue / Zigbee2MQTT dimmer: single press toggles, double / triple press cycle scenes, Hue up / down step brightness | [![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2Fkoenhausmans%2Fhome-assistant-config%2Fmaster%2Fblueprints%2Flighting%2Fswitch_light_scenes.yaml) [raw](https://raw.githubusercontent.com/koenhausmans/home-assistant-config/master/blueprints/lighting/switch_light_scenes.yaml) |
| [Appliance done notifier](blueprints/appliances/washing_machine_done_notifier.yaml) | Repeating, acknowledgeable notification when a washing machine, dishwasher or dryer finishes, based on a power sensor | [![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2Fkoenhausmans%2Fhome-assistant-config%2Fmaster%2Fblueprints%2Fappliances%2Fwashing_machine_done_notifier.yaml) [raw](https://raw.githubusercontent.com/koenhausmans/home-assistant-config/master/blueprints/appliances/washing_machine_done_notifier.yaml) |
| [Airco heating schedule](blueprints/climate/airco_heating_schedule.yaml) | Weekly comfort heating with an airco from a Schedule helper, with start thresholds and presence-only or presence-extended blocks | [![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2Fkoenhausmans%2Fhome-assistant-config%2Fmaster%2Fblueprints%2Fclimate%2Fairco_heating_schedule.yaml) [raw](https://raw.githubusercontent.com/koenhausmans/home-assistant-config/master/blueprints/climate/airco_heating_schedule.yaml) |

Click a badge for one-click import. To import manually, go to **Settings → Automations &
Scenes → Blueprints → Import Blueprint** and paste the **raw** URL.

## Repository layout

```
.
├── AGENTS.md                        # guidance for AI agents
├── LICENSE
├── README.md
├── scripts/
│   └── ha_install.py                # install into Home Assistant (uv)
├── dashboards/
│   └── home-bubble.yaml             # ULM-style Bubble Card dashboard
├── helpers/
│   └── rooms.yaml                   # light group + "lights on" sensor per room
├── bubble-modules/
│   └── ulm_icon.yaml                # shared Bubble Card icon style
├── themes/
│   └── ulm-bubble.yaml              # copied to /config/themes by hand
└── blueprints/
    ├── lighting/
    │   ├── motion_light_multisensor.yaml
    │   └── switch_light_scenes.yaml
    ├── appliances/
    │   └── washing_machine_done_notifier.yaml
    └── climate/
        └── airco_heating_schedule.yaml
```

Blueprints are grouped by purpose, not by trigger: motion and switch control both
belong under lighting. All current blueprints are automations, so there is no separate
`automation/` level.

The repository lives at
[github.com/koenhausmans/home-assistant-config](https://github.com/koenhausmans/home-assistant-config).

---

## Motion Light (multi-sensor)

Turns light(s) ON when ANY selected motion sensor detects motion, and OFF (with a 1s
fade) only once ALL of them have been clear for an optional delay. New motion cancels the
pending off. While occupied, brightness is refreshed on a timer — but only on lights that
are already on, and (with the optional helper) both timer refreshes and motion
re-triggers leave lights you haven't manually changed alone.

### Requirements

- A `sun.sun` entity (default in HA).
- For per-room manual-override protection: one `input_number` helper per room.

---

## Switch Light + Scenes

Drives the same lights from a physical button instead of motion. Two hardware families
are supported, and you can use either or both (leave the other device empty):

| Press | Shelly (`single_push` button) | Hue / Zigbee2MQTT dimmer (`action`) |
|---|---|---|
| Single / ON | **Toggle** — off → on at sun-based brightness; on → off | `on_press` → on at sun-based brightness |
| Double | Next scene: advance the input_select, then activate that scene | `on_press` ×2 → next scene *(needs multi-press helper)* |
| Triple | Advance two scenes, then activate the result | `on_press` ×3 → two scenes forward *(needs multi-press helper)* |
| Off | — | `off_press` → off |
| Up / Down | — | `up_press` / `down_press` → step brightness ±step% |

Whenever the lights are turned **off** (Shelly toggle-off or Hue `off_press`), the scene
`input_select` is reset to its **first** option.

- **The Shelly cycles scenes natively** (a single-button Shelly exposes single/double/triple
  push). **The Hue ON key cycles scenes via _virtual_ multi-press** — the dimmer has no
  native double/triple, so presses are counted in software. This is **opt-in**: it only
  activates when you assign the multi-press `input_text` helper below. Leave the helper
  empty and the Hue ON key fires a single press instantly, exactly as before.
- **Multi-press latency:** when the helper is configured, a single and a double ON press
  act only after the configured max-delay window (default 500 ms), since the automation
  must wait to see whether more presses follow. A triple fires immediately on the third
  press. The Shelly is unaffected (its multi-press is native).
- **Brightness stepping is Hue-only** (it has dedicated up/down keys). This mirrors the
  hardware.
- **Sun-tracking refresh while on.** When the lights are on, brightness is re-applied on a
  timer (`brightness_update_interval`, default every 15 min) so it follows the sun through
  the evening. With the optional `input_number` helper assigned, the refresh skips lights
  you've **manually dimmed** (Hue up/down) and lights set by an **active scene**, only
  touching those still at the last automatic value (within `override_tolerance`). Leave the
  helper empty and the refresh repaints every light that is on.
- The scene `input_select`'s options must be scene **entity_ids** (e.g.
  `scene.bedroom_relax`). Cycling selects the next option, then calls `scene.turn_on` on
  that value with the configured `scene_transition` fade (default 1 s; set 0 for an
  instant switch).
- **`shelly_button` subtype gotcha:** the push event's button identifier varies by model.
  Single-channel Shellys are usually `button1`; some report `button`. Set the input to
  match what your device exposes.

### Requirements

- A `sun.sun` entity (default in HA).
- An `input_select` helper whose options are scene entity_ids (e.g.
  `input_select.bedroom_scene_entities`).
- A Shelly button and/or a Hue (MQTT / Zigbee2MQTT) dimmer device.
- *(Optional, for Hue scene cycling)* an `input_text` helper — **one per automation
  instance** — assigned to the multi-press helper input. It stores the last ON event so
  double/triple presses can be detected. Leave it empty to keep the Hue ON key instant
  (single press only).
- *(Optional, for the sun-tracking refresh's manual-override & scene protection)* an
  `input_number` helper — **one per automation instance** — assigned to the
  last-auto-brightness helper input. It stores the last automatic brightness so the timed
  refresh leaves manually-dimmed and scene-lit lights alone. Leave it empty to refresh
  every light that is on.

---

## Appliance done notifier

Watches a power sensor in front of an appliance (washing machine, dishwasher, dryer) and
notifies you when its cycle finishes. A cycle is detected only when the power first rises
above a **running** threshold and then drops below an **idle** threshold, so an idle dip or
a Home Assistant restart never raises a false alarm. Use a **5-minute mean** power sensor
(a statistics sensor) so brief draw fluctuations mid-cycle don't read as "done" — for a
washing machine the idle mean is typically a couple of watts.

The notification is **sticky** and carries an **Acknowledge** button, and **re-popups every
20 minutes** (configurable) until you tap it. Tapping Acknowledge on the phone stops the
loop and clears the card. If a new cycle starts while an alert is still looping, the loop is
cancelled and re-armed automatically (`mode: restart`).

- **The phone target must be a Home Assistant Companion app service** (e.g.
  `notify.mobile_app_pixel`). Only the Companion app emits the
  `mobile_app_notification_action` event that the Acknowledge button uses to stop the loop.
  To find yours, open **Developer Tools → Actions** and type `notify.mobile_app` — it
  autocompletes one service per phone, named after the device you set when installing the
  Companion app (e.g. `notify.mobile_app_koen_iphone`, `notify.mobile_app_galaxy_s24`).
  Paste that value into the **Phone notify service** input. It must be a `mobile_app_*`
  service — WhatsApp, `persistent_notification`, and laptop services can't acknowledge and
  belong in **Extra targets** below.
- **Extra targets** (one notify service per line) mirror the text but can't acknowledge —
  a laptop Companion service, `notify.persistent_notification`, or a **WhatsApp** bridge.
  WhatsApp-to-self works via a delivery-only bridge such as **CallMeBot** (free) or
  **Twilio** exposed as a `notify` service; it has no Acknowledge button, so keep the phone
  Companion app as the primary target.
- Set the **running threshold** comfortably above the **idle threshold**.

### Requirements

- A power sensor for the appliance, ideally a **5-minute mean** statistics sensor.
- One **`input_boolean`** helper (Settings → Devices & Services → Helpers → Toggle),
  assigned to the cycle-in-progress input. It remembers a cycle is running.
- A Home Assistant **Companion app** notify service for the phone (the Acknowledge target).
  Find it under **Developer Tools → Actions** by typing `notify.mobile_app` — pick the
  entry for your phone (e.g. `notify.mobile_app_pixel`).
- *(Optional)* any additional `notify.*` services to mirror the message to.

---

## Airco heating schedule

Heats with an airco on a weekly timetable kept in a Home Assistant **Schedule helper**.
It was built for a Haier unit on the [hOn integration](https://github.com/gvigroux/hon),
but it uses only standard climate actions. Other heating such as Nest / CV is never touched.

| Situation | Airco action |
|---|---|
| Block starts, room below the block's threshold | Heat at the block's setpoint, whether or not anyone is home |
| Block starts, room at/above the threshold | Nothing; heating starts once the room drops below it |
| `presence_only` block, someone home | As above, also when someone arrives during the block |
| `presence_only` block, everyone away beyond the grace period | Off |
| Airco turned off by hand during a block | Stays off until the block ends |
| Block ends while heating, someone home, inside the presence window | Keeps heating at the block's setpoint |
| No block, everyone away beyond the grace period, or outside the window | Off |
| No block, airco off | Left off; presence never starts heating outside a block |
| Airco in cool / dry / fan / auto mode | Left alone |
| Pause on, or heating season off | Heating switched off, automation suspended |
| Home Assistant restart | Current schedule and presence re-evaluated |

- **Block data.** Every schedule block needs additional data `profile: morning`,
  `profile: daytime` or `profile: evening`; the profile selects the setpoint and start
  threshold. Optional keys: `temperature: 21` (own setpoint), `threshold: 18` (own start
  threshold) and `presence_only: true` (only heat while someone is home). A block with an
  unknown profile is skipped and logged in the logbook.
- **Start threshold.** A block only *starts* heating while the room temperature sensor is
  below its threshold (30 °C = always start). Once heating, the airco's own thermostat
  regulates until the block ends, also into an adjoining block. Without a sensor, or while
  it is unavailable, blocks always start.
- **Manual changes.** A temperature you set by hand lasts until the next schedule
  transition. Turning the airco off by hand during a block lasts until the block ends
  (adjoining blocks count as one). A restart, pause off or season on forgets it and
  re-applies the schedule.
- **Presence only extends.** Outside a block, presence keeps heating running that a block
  started; it never starts heating. Unknown or unavailable people never count as home. The
  grace period tolerates short Wi-Fi dropouts.
- **Commands.** Heating starts with `climate.set_hvac_mode: heat` followed by a separate
  `climate.set_temperature`, and stops with `set_hvac_mode: off`. When heating starts,
  swing is set to `off` (if the airco supports it), so the flap keeps the angle set in
  the app or on the remote. Writes are skipped when
  the airco already has the target mode and setpoint. A failed cloud command is not
  retried; the next trigger re-applies the state.

### Example schedule

The schedule this blueprint is used with, with the room threshold read from a Nest
thermostat's temperature sensor:

| Day | Blocks |
|---|---|
| Monday | 06:30–08:30 morning · 18:00–22:30 evening |
| Tuesday | 06:45–08:00 morning |
| Wednesday | 18:00–22:30 evening |
| Thursday | 06:30–08:30 morning · 18:00–22:30 evening |
| Friday | 07:00–08:30 morning · 08:30–17:00 daytime, presence only |
| Saturday | 09:00–17:00 daytime, presence only |
| Sunday | 09:00–18:00 daytime, presence only · 18:00–22:30 evening |

| Profile | Setpoint | Start below | Block data |
|---|---|---|---|
| morning | 16.5 °C | 17 °C | `profile: morning` |
| daytime | 17 °C | 18 °C | `profile: daytime` + `presence_only: true` |
| evening | 19 °C | always (30 °C) | `profile: evening` |

The setpoints look low because the airco measures near the ceiling unit: it heats the room
past its own setpoint. The threshold uses the Nest sensor, which reflects the room.

### App-free presence with OpenWrt

The blueprint only reads **person** entities; the router feeds them through Home
Assistant's **OpenWrt (luci)** integration.

1. On the router (OpenWrt 24.10 and older use `opkg`; newer releases use `apk add`):
   ```sh
   opkg update && opkg install luci-mod-rpc && /etc/init.d/uhttpd restart
   ```
2. **Settings → Devices & Services → Add Integration → OpenWrt (luci)**. Enter the router
   address and the `root` account (the RPC module only accepts root). Turn **SSL** off if
   LuCI is only served over HTTP. Each connected device gets a `device_tracker` entity;
   the router is polled every 30 seconds.
3. Give each phone a **fixed MAC address** on the home Wi-Fi. A fixed private address
   is fine; a rotating one breaks tracking.
4. Assign each phone's tracker to its owner's **person** entity (next to the Companion
   app's GPS tracker, if any) and select the people in the blueprint. Set up tracking
   with all occupants' consent.

**Non-OpenWrt access points.** LuCI only sees clients on the router's own Wi-Fi or in
its ARP table. If the router does DHCP/routing for the access points, phones are seen
via ARP, but departures are detected late because ARP entries go stale. If the access
points do their own NAT, phones are invisible to the router and this setup won't work.

**Dropouts.** The integration marks a device away at the first poll it is missing; the
blueprint's departure grace period (10 min by default) absorbs short Wi-Fi dropouts.

Phone-based presence is imperfect: a phone left at home, asleep or off Wi-Fi gives the
wrong result.

### Requirements

- An airco `climate.*` entity that supports the `heat` and `off` modes.
- A **Schedule** helper (Settings → Devices & Services → Helpers → Schedule) with a
  `profile` in each block's additional data.
- *(Optional)* an indoor temperature **sensor**, for the start thresholds.
- *(Optional)* **person** entities with router-based trackers, for `presence_only` blocks
  and extending heating after a block.
- *(Optional)* an **`input_boolean`** pause toggle and an **`input_boolean`**
  heating-season toggle.

---

## How the sun-based brightness (elevation) system works

Both blueprints compute a turn-on brightness from the sun's current elevation, so the
lights are dim around dawn/dusk and brighter at midday. The math (see the
`target_brightness` template in either YAML):

1. **Read the sun.** Take `sun.sun`'s `elevation`, and its `rising` attribute to decide
   *morning vs evening*. The minimum brightness and the low-elevation threshold are split
   on this — morning and evening can ramp differently
   (`brightness_min_morning` / `brightness_min_evening`,
   `elevation_low_morning` / `elevation_low_evening`).
2. **Normalize.** `frac` is where the current elevation sits within
   `[elevation_low, elevation_high]`, clamped to `0…1`. Below `elevation_low` → `0`
   (minimum brightness); at/above `elevation_high` → `1` (maximum brightness).
3. **Smooth.** A cosine ease — `factor = (1 − cos(frac · π)) / 2` — turns the linear
   fraction into a soft S-curve so brightness eases in and out rather than ramping
   linearly.
4. **Scale.** `brightness = brightness_min + (brightness_max − brightness_min) · factor`,
   rounded and clamped to `1…100 %`.

**Optional: sun-based color temperature.** Enable `dynamic_color` and the lights' color
temperature follows the *same* `factor` curve as brightness — warm when the sun is low,
cool at peak sun — via `color_temp = warm_k + (cool_k − warm_k) · factor`. It's applied on
the same turn-on and timed-refresh as brightness, so color and brightness track together.
This is **opt-in** (default off) and only affects lights that support color temperature;
scene activations and the Hue up/down brightness keys are left untouched.

**Which setting controls what:**

| Setting | Controls |
|---|---|
| `brightness_min_morning` / `brightness_min_evening` | Brightness floor at/below `elevation_low` |
| `brightness_max` | Brightness ceiling at/above `elevation_high` |
| `elevation_low_morning` / `elevation_low_evening` | Sun angle where the ramp *starts* |
| `elevation_high` | Sun angle where the ramp *reaches max* (fixed mode) |
| `auto_elevation_high` | If on, sets the high angle to today's solar-noon elevation (`90 − \|latitude − declination\|`) so midday is full brightness year-round; `elevation_high` is then ignored |
| `dynamic_brightness` / `fixed_brightness` | Turn the whole sun engine off and use a flat brightness instead |
| `dynamic_color` | If on, color temperature also follows the sun (same curve as brightness); off by default |
| `color_temp_warm` / `color_temp_cool` | Color temperature (K) at low sun / high sun — the warm and cool ends of the curve |

### Tuning `elevation_high`

Worth tuning: **`elevation_high`**. Peak sun is very seasonal — in the Netherlands /
Central Europe solar noon is roughly **60° midsummer** but only **~14° midwinter**. With
the default `elevation_high: 40`, a winter noon only reaches `frac ≈ 0.35`, so the light
stays fairly dim even at midday — which may be exactly what you want (dark days → softer
light), or not. For full midday brightness every day year-round, drop `elevation_high` to
around **15** (or enable **auto-scale**, which tracks it for you). The `elevation_low`
default of `0°` means the ramp tracks actual daylight; set it to **−6** to start
brightening during civil twilight.

---

## Install via script

`scripts/ha_install.py` pushes the blueprints, helpers, Bubble Card modules and dashboards
in your local checkout straight into Home Assistant, in that order. It needs
[uv](https://docs.astral.sh/uv/) and a long-lived access token of an admin user
(**Profile → Security**).

```bash
scripts/ha_install.py                   # everything
scripts/ha_install.py blueprints        # only blueprints (also: helpers, modules, dashboards)
scripts/ha_install.py dashboards home-bubble.yaml
scripts/ha_install.py --dry-run         # show what would change
scripts/ha_install.py --reconfigure     # enter URL / token again
```

On first run it asks for the URL and token and stores them in `scripts/.ha-install.env`
(mode 600, gitignored). Blueprints are saved with the same `source_url` as a badge import,
so existing imports are updated in place; affected automations are reloaded afterwards.

Dashboards are storage-mode dashboards: `dashboards/<url-path>.yaml` (the name must contain a
hyphen) holds the dashboard config, with an optional top-level `x-meta:` block
(`title`, `icon`, `show_in_sidebar`, `require_admin`) used when creating it. The repo
version replaces the whole dashboard; when the live config differs, the script shows a
diff and asks before overwriting (`--yes` skips the question).

Helpers in `helpers/*.yaml` are UI helpers created through their config flow
(`<integration>: <type>: [form fields]`, e.g. `group: light:`). They are matched by
integration and name; a changed helper goes through its options flow after a diff and
confirmation. Helpers removed from the repo are never deleted from Home Assistant.

Bubble Card modules in `bubble-modules/<id>.yaml` are written through
[Bubble Card Tools](https://github.com/Clooos/Bubble-Card-Tools), which must be installed.

### Dashboard theme

Themes must be files on Home Assistant, so `themes/ulm-bubble.yaml` is installed by hand:

1. Copy it to `/config/themes/ulm-bubble.yaml` (Samba, File editor or SSH add-on).
2. Make sure `configuration.yaml` loads the folder, then restart once:
   ```yaml
   frontend:
     themes: !include_dir_merge_named themes
   ```
3. After later changes, run the **Frontend: Reload themes** action.

The `home-bubble` dashboard selects the theme itself; Bubble Card v3.4+ is required.

## Optional: update notifications

To get "new version available" notifications for these blueprints, use the
[Blueprints Updater](https://github.com/luuquangvu/blueprints-updater) integration:

1. **Install it through HACS.** Search for *Blueprints Updater*. If it isn't in the
   default store, add `https://github.com/luuquangvu/blueprints-updater` as a custom
   repository with category **Integration**, then download it and restart Home
   Assistant.
2. **Add the integration:** **Settings → Devices & Services → Add Integration →
   Blueprints Updater**, and pick your update options (auto-update, interval, etc.).

No URL needs to be entered manually: the integration automatically detects any blueprint
that carries a `source_url` in its metadata, which Home Assistant records for you when you
import a blueprint from a raw URL above. Detected updates show up as native `update`
entities.

> **Migration from previous URLs:** Home Assistant keys an imported blueprint by its
> `source_url`. The repository is now `home-assistant-config`, previously `ha-automation-blueprints`,
> `ha-smart-lighting-blueprints` and originally `ha-motion-light-multisensor`.
> Blueprints have also moved from the repository root into `blueprints/lighting/`,
> `blueprints/appliances/` and `blueprints/climate/`. If you imported from either previous repository URL
> or a root-level file in the current repository, importing from the links above is
> treated as a *new* blueprint, not an update. Re-import each
> affected blueprint once, point existing automations at the new copy, then remove
> the old copy.

## Versioning

Version = the GitHub release tag, e.g. `v0.2.0`:

```bash
git tag v0.2.0
git push --tags
```

Then publish it as a Release on GitHub.
