Lower Weapon Near Wall v1.6
===========================
For STALKER Anomaly with the Monolith engine (made for MT-TEST 2026.11.22).

Automatically lowers your weapon (same as pressing the lower-weapon key, B) when you
are facing a wall / tree / car / any object very close, and raises it again when you
step away or look away. Only what is under the crosshair is checked.

Install (Mod Organizer 2): install the zip like any other mod and enable it.
Optional: Mod Config Menu (MCM) gives you sliders for the distances.

Behavior notes:
- Only a weapon lowered BY THIS MOD is raised again automatically. If you lower it
  yourself with B, it stays lowered until you raise it.
- If you fire, aim, or press B while near a wall, the mod leaves the weapon alone
  until you step away from the wall.
- If you were aiming when the weapon got lowered, it aims again after the weapon is raised
  (aim toggle: always; aim hold: only while you still hold the aim button). Can be
  turned off in MCM ("Keep aiming after raise").
- Re-aiming is instant: the mod presses your aim key, which raises the weapon and aims in one
  step, the same as clicking right mouse yourself.
- If YOU start aiming while facing a wall, the mod will not lower the weapon again (even if you
  lean out and come back) until you stop aiming yourself (click again in toggle mode, release in hold mode).
- MCM option "Never Break Aim" (off by default): when on, the weapon is never lowered while you
  are aiming, even if you started aiming while leaning. It lowers once you stop aiming. When off,
  the behavior is the same as v1.3.
- Bushes/foliage: the ray passes through see-through surfaces (same rule the game's crosshair
  uses), so bush collision areas no longer trigger lowering. MCM: "Ignore bushes and foliage" (on).
- Blacklist: open lower_weapon_near_wall.script and add names to BLACKLIST_MATERIALS or
  BLACKLIST_OBJECTS (take them from the [LWNW] "triggered by:" log lines).
- v1.6: knives, binoculars and grenades are ignored. The lower/raise distance adapts to the weapon
  (pistols lower later; long rifles, snipers and silenced guns lower earlier). MCM slider
  "Weapon length adjustment" scales this (0 = off).
- v1.6: hostile NPCs and monsters never trigger lowering, so you can shoot them point-blank.
  MCM option "Ignore hostile targets" (on).
- v1.6: cheaper checks: the mod skips the wall check while the weapon is busy and checks less
  often when nothing is in front of you.
- Without MCM the defaults are: lower at 1.0 m, raise at 1.25 m.

Uninstall: disable the mod in MO2. No save-game changes.

Troubleshooting: enable "Debug log" in the MCM menu to make the mod print [LWNW] lines to
the console and the Anomaly log (appdata/logs/*.log). It is off by default.
