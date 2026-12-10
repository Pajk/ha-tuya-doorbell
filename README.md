# Tuya with doorbell events for `dghsxj` doorbells

Temporary override of the built-in Home Assistant Tuya integration (HA 2026.12.1).

The only change: battery video doorbells of the Tuya `dghsxj` category get the same
`event` entities as `sp` doorbells (doorbell picture and doorbell message), so a ring
can trigger automations.

Upstream change: branch `tuya-dghsxj-doorbell-events` in https://github.com/Pajk/core.
Remove this override once the change is in a Home Assistant release.
