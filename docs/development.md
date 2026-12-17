# Development notes

What HAP and Apple Home do in practice, learned while building the profiles. Read this
before adding or changing a service on a profile.

## Releasing

- Commit straight to `main` as `vX.Y.Z: <profile> — <change>`, bumping `version` in
  `manifest.json`. No git tags.
- A code change needs a full HA restart; a reload doesn't re-import the module.
- The setup PIN in the `HomeKit Grouped Bridge ready` log line changes on every start
  (pyhap doesn't persist it). That's normal: pairings live in
  `<config>/homekit_grouped.state` (`paired_clients`).

## Changing an accessory that is already paired

Apple Home caches each accessory's service graph. Churn can corrupt that cache and force a
re-pair of the whole bridge, which loses rooms, Display As and notification settings.

- **Append a new service last** in `_setup_services`. pyhap assigns IIDs in order of
  addition, so anything inserted earlier shifts every later IID.
- **Gate it behind an opt-in option that defaults to off**, wired in all three places:
  `const.py` (`CONF_*`), `_DEVICE_SCHEMA` in `__init__.py` (`vol.Optional`, `cv.boolean`)
  and the overrides dict in `bridge.py`. Missing any one drops the option silently.
- Link it with `add_linked_service` when it belongs to the primary service.
- **Check after the restart** in `homekit_grouped.state`: `config_version` up by 1,
  `paired_clients` unchanged (`accessories_hash` changes). Wiped `paired_clients` means it
  went wrong.
- Add or remove once. Add/remove/re-add thrash is what corrupted the cache before.
- **Never swap a service's type in place** (same IID position): MotionSensor → Doorbell
  made every accessory on the bridge "Not Responding". Reverting, restarting and
  force-quitting Home recovered it. To change a type, append the new service, restart, and
  remove the old one on a later restart, or do it only on accessories nobody has paired.

## What Apple Home renders

- **Call `self.set_primary_service(<main service>)` in every profile.** Without it, strict
  sub-services such as FilterMaintenance silently don't render; Lightbulb, LightSensor and
  Switch render either way. The accessory category only picks the tile icon.
- FilterMaintenance needs `FilterChangeIndication` and must not carry `ConfiguredName`;
  either mistake makes iOS drop the service silently. It shows as a row on the purifier
  card ("Change Soon" / "Good"), with no tile badge.
- Optional characteristics added to another service may not render at all: Apple Home
  ignores GarageDoorOpener's `LockCurrentState` / `LockTargetState`. When a control must
  show, use a service type already seen to render here: Switch, Lightbulb, MotionSensor,
  ContactSensor, Valve.
- **The Valve `SetDuration` slider snaps to 5-minute steps** whatever `minStep` or
  `ValveType` says (all four types tested, and `minStep` is in the served schema). Siri,
  automations and writes from HA keep 1-minute resolution, so keep `minStep: 60`. No other
  HAP service has SetDuration / RemainingDuration, so there's no other shape with a
  countdown. Don't retest this.
- pyhap property keys are camelCase: `minStep`, `minValue`, `maxValue`. Only `Permissions`
  is PascalCase.
