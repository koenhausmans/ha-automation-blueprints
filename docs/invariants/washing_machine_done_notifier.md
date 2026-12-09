# Invariants: washing_machine_done_notifier

- `running` turns the `input_boolean` helper on; `done` notifies only while it is on, then turns it off. This gate stops idle dips and restarts from firing a false "done".
- `mode: restart` — a new `running` cancels the notify loop and re-arms the helper.
- The notify loop is `repeat.until` (body runs before `wait` is read). Timeout re-sends; Acknowledge stops and clears the card.
- Acknowledge comes only from the Companion app (`mobile_app_notification_action`, `ACK_<TAG>`), so `notify_service` is a `mobile_app_*` service. `extra_targets` are delivery-only.
- `tag` groups re-sends, derives the action id and is used by `clear_notification`. Use a distinct tag per appliance.
- Self-contained: no sun engine.
