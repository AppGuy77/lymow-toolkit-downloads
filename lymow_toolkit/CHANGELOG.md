Lymow Toolkit v2.15.1

This update brings everything in v2.15.0 and v2.15.1: Fleet Mode lets you choose which mower mows which zone, with a second pass by another mower; the online (Northflank) Toolkit's WiFi camera works away from home; This mow only waits for the zone; labels that still showed in English are translated; and a set of fixes from field reports. It keeps your sign-in, settings, maps, layout and history — just update.


- **Who mows what** — in Fleet Mode, pick the mower for each zone, plus an optional second pass.
- **Event log, All mowers** — every mower's events in one list, each line naming its mower.
- **Online camera** — a Northflank Toolkit's WiFi camera works away from home.
- **This mow only waits for the zone** — no more roll-off from the dock before the blades start.
- **Translations** — no English leftovers, one word for one thing in every language.


## New

- **Fleet Mode: choose which mower mows which zone.** Pick zones on the Fleet map and press Start mow. When another mower's map covers the same lawn, a window asks who mows each zone: the zone's own mower is picked when it is free, a mower that is busy can't be picked, and you can change it. **Then** adds a second pass by another mower over the same ground — for example a Lymow One first, then a Lymow One Plus. The second pass starts the moment the first mower reports that zone finished. It waits while that mower is busy or in its Do Not Disturb hours, and it is dropped, with a line in the event log, if the first mow ends short of the zone or after a day.
- **Event log in Fleet Mode:** a **Show** choice — this tab's mower, or **All mowers** in one list by time, each line starting with the mower's name. A downloaded log is named for the mower whose events it holds.
- **Run online (Northflank): the WiFi camera works away from home.** The picture comes over the mower's own WiFi — straight across your home network when you are home, otherwise over the internet or Lymow's cloud relay — and the camera line says which: **direct**, **internet** or **via cloud**. If the mower moves to 4G, WiFi only stops instead of using it.
- **This mow only waits for the zone.** A change made while the mower is on its dock, leaving it, on a channel or outside every zone is held and goes on once the mower is mowing in one of the mow's zones (pause, change, resume, as before). Like the official app, changes are locked while the mower returns to the dock.
- **The mow % stays on while the mower heads to the dock** in the middle of a mow, as "heading to the dock" — on the dashboard, the readings bar and each Fleet tile.
- **Warnings named,** as the official app names them: blade overheating (blade speed reduced, then restored), a dividing line too close to a no-go zone, and bumper jammed.

## Fixed

- **Labels that still showed in English are translated** in every language, among them 🚜 Fleet Mode, Rollback Version and Chess Board.
- **Each language uses one word for the same thing** across the Toolkit, its help and the wiki, matching the button or status it names — for example the dock, Docking, busy and the headlight window.
- **A Lymow One should no longer drive off the dock before its blades spin up** after a This mow only change made on the dock.
- **Settings → Backup should no longer stop** on a mow record that was left half-written; that record is set aside and logged, and the backup carries on.
- **A saved Fleet Mode event log should be named for the mower whose events it holds** (it could carry another mower's name).
- **Schedule times should match the official app on every firmware**, including after a daylight saving change, and a mower's own time zone keeps its daylight saving whatever the Toolkit's daylight saving setting says.
- **The light window is logged in your local time**, not UTC.
