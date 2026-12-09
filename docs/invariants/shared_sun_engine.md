# Invariants: shared sun engine

Applies to both lighting blueprints.

- `target_brightness` and `target_color_temp` are duplicated verbatim in both files. Change one, change both.
- Morning vs evening comes from `sun.sun`'s `rising` attribute; min brightness and the low-elevation threshold are split on it.
- The auto-scaled high threshold is `90 - |latitude - declination|` (`zone.home` latitude, day-of-year). With it on, low thresholds must stay ≤ 0°, or the winter span collapses and brightness pins to min.
- `target_color_temp` reuses the brightness `factor` (`warm_k + (cool_k - warm_k) * factor`), so color and brightness follow one curve.
- Color (only when `dynamic_color` is on) is `combine`d into the templated `data:` of the `light.turn_on` calls that set `brightness_pct` — turn-on and tick only. Keep it off `scene.turn_on` and the Hue `brightness_step_pct` keys.
