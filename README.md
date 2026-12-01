!RECOMMENDED SETTINGS FOR THE SMOOTHEST EXPERIENCE!
<img width="812" height="380" alt="Screenshot_20261201_072604" src="https://github.com/user-attachments/assets/2da2c70b-7afd-4b4f-9a00-831dc7fda9cc" />


https://github.com/user-attachments/assets/11d44caa-1f08-4c93-8a19-e9453edbc1ef

# AnomalyLowerWeaponNearWall
Simple configurable mod that uses the games own lower/raise function to lower your weapon when close to a wall/surface and raises it when you step away or look another way. The lowering and raising distances are configurable in MCM.

xray-monolith Modded Exes Required
 !THIS IS TOTALLY VIBECODED, I HAVE NO MODDING EXPERINCE! 

I only post this because maybe someone makes a better version of it with their talent or just use it as a Weapon Cover Tilt Alternative. in EFT when you get too close to a wall the weapon lowers like when you press B in Anomaly, i was just playing a lot of EFT and after i come back to the zone i just noticed this and decided i give it a go.  This was my first time using Claude too so i was just testing things and it did it with a video i sent it mimicking the mod with pressing B manually while getting close to a Tree and without me asking for it gave me MCM settings and all the other things that it really scared me how it just created the mod with 2 prompts. I'm posting what it tell me so maybe anyone experienced shine a light about workings of this mod.

"The Monolith engine casts a ray from the crosshair every frame, and level.get_target_dist() reads how far away the thing you're facing is. Only that one ray is checked.
Under 1.0 m, the mod calls game.actor_lower_weapon(true)
Past 1.25 m, or when you look at open space, it raises the weapon again.
The two distances differ so the weapon doesn't flicker at the edge.

It only raises a weapon that it lowered itself. If you lower it with B, it stays lowered until you raise it.
If you fire, aim or press B while near a wall, it stops interfering until you step away, so you can still shoot at close range.
It waits for the weapon to be idle before acting, so it won't interrupt a reload or a weapon swap.
It ignores the floor at your feet, so crouching or going prone doesn't count as a wall. This can be turned off.
Foliage and other see-through geometry doesn't trigger it, because the engine's ray passes through it.

What the MCM options do;

Ignore Ground: If you disable this, when you crawl and look down on the ground it lowers your weapon like when you get too close to a wall.

Ignore bushes and foliage: The mod had a small bug that it got triggered inside some bushes this option fixes this and only here for debugging reasons.

Debug Log: Off by default, creates a debug file and give some feedback on the console if you enable.

Keep Aiming after raise: Doesn't break your aim when the mod activates so you don't need to aim again after a lean it immediately starts aiming so the mod doesn't fell like a chore and keeps the gameplay smooth.

Never Break Aim: The lowering mechanic works in two different ways, if you disable this option and you trigger the mod by getting close to a surface while already aiming your aim breakes and your gun is lowered, this also happens when you start aiming while leaning and get back to cover. But yo do not need to right click again after leaving cover if the "Keep Aiming after raise" option is enabled.

the other way is that when the mod is activated and you aim your gun, it aims but the difference is this aim never breakes even if you turn around or lean and get close to a wall again. 

Enabling this option makes that your aim is never disabled by the mod until you stop aiming and only then the mod lowers your gun.

I play with Never Break Aim disabled for immersion reasons and being able to choose when to keep aiming and when your guy stop aiming after getting back from a lean is cool.

This might feel inconsistent for some people so enabling it might be good for you. 


v1.4

    Re-aim is now instant. The mod presses your aim key, which raises the weapon and
    aims in one step, the same as right-clicking yourself. If that doesn't work within
    half a second, it falls back to a normal raise followed by aiming.

    While waiting to re-aim, the mod checks every frame instead of every 0.05 seconds.

    Aim lock: if you start aiming while facing a wall, the weapon will not be lowered
    again, even if you lean out and come back, until you stop aiming yourself
    (click again in toggle aim mode, release in hold aim mode).
    ""THIS MEANS IF YOU START AIMING WHILE MOD IS ACTIVE YOUR AIM NEVER BREAKS BUT
    WHEN YOU START AIMING WHILE LEANING FROM A COVER IT STOPS AIMING AND LOWERS YOUR WEAPON
    NEVER BREAK AIM OPTION MAKES THAT IT ALWAYS KEEP YOU AIMING NO MATTER WHERE YOU STARTED AIMING""

    Pressing aim no longer makes the mod ignore the wall until you step away. The aim
    lock replaces that. Firing or pressing B still does.

    New MCM option "Never Break Aim" (off by default). When on, the weapon is never
    lowered while you are aiming, even if you started aiming while leaning or from a
    distance. It lowers again once you stop aiming.

    With "Never Break Aim" off, the aim lock behavior above still applies.
    
v1.5.1
 
    Bush and Console Log Spam Fix.
    Hopefully it's not gonna trigger inside bushes.
    Now it has MCM option to enable debugging and its no longer on by default.
    The Bush Fix has an MCM option and its on by default and only here for debugging.

    !USE THE SETTINGS IN THE IMAGE FOR THE BEST EXPERIENCE (AT LEAST FOR KNOW, FEATURES NEED MORE TESTING)!
