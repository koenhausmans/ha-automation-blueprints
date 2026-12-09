# Invariants: motion_light_multisensor

Also read `shared_sun_engine.md`.

- `mode: restart` — returning motion cancels a pending turn-off.
- The off-delay is the `all_clear` trigger's `for:`. An in-action `delay` gets dropped when `tick` restarts the run; turn-off fades with `transition: 1` for the same reason.
- `all_clear` is a template over all sensors (`expand(...) | selectattr('state','eq','on') | list | count == 0`). A multi-entity state trigger with `for` fires when any one sensor clears.
- `tick` touches only lights already on (`tick_targets`).
- `motion` turns on all off lights; already-on lights manually adjusted beyond `override_tolerance` stay untouched (`motion_targets`, when the `input_number` helper is set).
- Override compares current brightness with the helper's last automatic value. Keep the `override_tolerance` default above 0: `brightness_pct` ↔ 0–255 round-trips drift by ~1.
