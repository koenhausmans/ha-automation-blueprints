# Invariants: switch_light_scenes

Also read `shared_sun_engine.md`.

- `choose:` dispatches on `trigger.id` (`toggle`, `light_on`, `light_off`, `scene_next`, `scene_next2`, `bright_up`, `bright_down`). Keep ids and branches aligned.
- Shelly single push toggles (any on → all off, else on). Hue ON always turns on, OFF always turns off.
- Every off-path (Shelly toggle-off, Hue `off_press`) runs `input_select.select_first`. Turning on keeps the selection.
- Scene cycling advances first (double = one `select_next`, triple = two), then `scene.turn_on` with `{{ states(scene_select) }}`.
- Up/down use `brightness_step_pct` (±step) so HA clamps.
- `mode: parallel` with `max`. `queued` blocks Hue multi-press detection; `restart` cancels in-flight Shelly scene activations.
- Hue ON virtual multi-press is opt-in via the `input_text` helper (`{"a","n","t"}`) and `helper_double_press_delay`:
  - `on_count` parses the helper itself (only `!input` refs) and increments when the previous event was `on_press` within the delay; cap 3.
  - Triple acts immediately; single/double act after the delay, only if the helper's `t` still equals this run's `this_ts`.
  - When enabled, every Hue key stamps the helper first. When the helper is empty, ON acts instantly and nothing touches it.
  - Shelly uses native multi-press and never touches the helper.
- `shelly_device` / `hue_device` are optional (default empty). `shelly_button` subtype varies by model (`button1` vs `button`).
