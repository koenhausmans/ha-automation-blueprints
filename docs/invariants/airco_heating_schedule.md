# Invariants: airco_heating_schedule

- Start with `set_hvac_mode: heat`, then a separate `set_temperature` (hOn ignores `hvac_mode` there; `climate.turn_on` resumes the old mode). Stop with `set_hvac_mode: off`.
- Right after starting heat, `set_swing_mode: off` — only if `off` is in `swing_modes` and swing isn't already off. Leave swing alone on a running airco; not configurable.
- Act only when the airco is `heat` or `off`. Pause / season-off switch off only from `heat`.
- Outside a block, heat only continues (already heating, someone home, inside window); presence never starts it. Inside a block, `presence_only: true` heats only while someone is home (`arrive` stays a trigger). Unknown/unavailable people count as away.
- The threshold (block `threshold` → profile input) gates starting only; once heating, it continues, also into an adjoining block. Unavailable/unset sensor counts as cold. `room_cold` duplicates the threshold lookup because trigger templates can't use `variables:`.
- `manual_off` (airco `off` with `last_changed` after the schedule's) blocks restarting until the block ends; adjoining blocks share one `on` period. `pause_off`, `season_on` and `start` ignore it.
- Write the setpoint only inside a block, on a transition or when heating starts. A transition = on/off or a change in `profile`, `temperature`, `threshold` or `presence_only`.
- Setpoint/threshold: block attribute → profile input (morning, daytime, evening). No setpoint helpers, no presence setpoint.
- Departure grace is the `leave` trigger's `for:`, mirrored in `someone_home`.
- Compare before writing; no retries (hOn is cloud-based and lags).
- Write only the selected airco entity — never Nest / CV.
- `mode: queued`; `restart` could cut between the mode and temperature calls.
