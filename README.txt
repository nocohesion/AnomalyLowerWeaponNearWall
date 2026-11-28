Lower Weapon Near Wall v1.1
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
- Without MCM the defaults are: lower at 1.0 m, raise at 1.25 m.

Uninstall: disable the mod in MO2. No save-game changes.

Troubleshooting: the mod writes lines starting with [LWNW] to the Anomaly log
(appdata/logs/*.log) about once per second while a weapon is equipped.
Set DEBUG = false at the top of lower_weapon_near_wall.script to turn that off.
