# Gun Animations — MW2 Xbox 360

This is the gun animation system I use for MW2 Xbox. It works by reading and writing directly into the game's memory to control the weapon state machine rather than relying on GSC functions. This lets you do things that aren't possible through the normal GSC API — insta sprint, always lunge, fake reloads, weapon freeze, etc.

---

## The Basics

Every player has a block of memory called `playerState_s`. It holds everything about that player — position, health, what animation their gun is playing, how long that animation has left, all of it.

On Xbox 360 MW2, player 0's block starts at:
```
0x830CBF80
```
Each player after that is `0x3700` bytes further along. So player 1 is at `0x830CBF80 + 0x3700`, player 2 is `0x830CBF80 + (2 * 0x3700)`, and so on. In GSC:

```gsc
ga_base()
{
    return 0x830CBF80 + (self getEntityNumber() * 0x3700);
}
```

`getEntityNumber()` returns 0 for host, 1 for first client, etc.

---

## The Weapon State Block

At offset `0x01E8` inside `playerState_s` is the weapon state struct. Five integers that control exactly what your gun is doing right now:

```
+0x00  ANIM      — which animation clip is playing
+0x04  TIME      — how long until the animation ends (milliseconds, counts down)
+0x08  DELAY     — delay before the next state kicks in
+0x0C  RESTRICT  — locks out certain inputs during this state
+0x10  STATE     — the actual weapon state enum value
```

Every frame the engine reads `STATE`, ticks `TIME` down, and when it hits zero it moves to the next state. If you're writing to these fields every frame before the engine processes them, you're in control.

---

## States and Anims

`STATE` is just an integer. These are the ones worth knowing:

| Value | What's happening |
|-------|-----------------|
| 0 | Ready — idle, can fire |
| 1 | Raising after weapon swap |
| 4 | Dropping/holstering |
| 6 | Firing |
| 7 | Rechambering (bolt/pump) |
| 8 | Reloading |
| 9 | Reload end |
| 10 | Reload start |
| 13 | Melee wind-up |
| 17 | Melee swing |
| 18 | Melee lunge |
| 23 | Sprint raise |
| 24 | Sprint loop |
| 26 | Stunned start |
| 27 | Stunned loop |
| 28 | Stunned end |
| 29 | NV going on |
| 30 | NV coming off |
| 31 | Alt switch from |
| 32 | Alt switch to |

`ANIM` tells the engine which clip to actually play. Most of the time you set it to match `STATE`, but mismatching them is how you get glitch animations.

| Value | Clip |
|-------|------|
| 0 | Idle |
| 1 | Force idle |
| 2 | Fire |
| 3 | ADS fire |
| 4 | Rechamber |
| 9 | Melee charge/lunge |
| 12 | First raise |
| 13 | Reload |
| 14 | Reload empty |
| 17 | Melee swing |
| 24 | Sprint loop |

---

## Other Useful Offsets

These are other fields inside `playerState_s` that some mods use:

```
+0x000C  pm_flags          movement/physics flags (mantle bit is 0x200)
+0x010C  viewangles        pitch, yaw, roll
+0x01D8  MantleState       fake mantle struct
+0x02C0  adsLerp           ADS fraction (0.0 = hip, 1.0 = full ads)
+0x048C  shellshockIndex   shellshock effect slot
+0x0490  shellshockTime    when shellshock started
+0x0494  shellshockDur     how long it lasts (ms)
```

---

## How Each Mod Actually Works

**Insta Sprint** — every frame check if `STATE == 23` (sprint raise). If it is, write `STATE = 24` and `ANIM = 24`. Skips the raise animation entirely, you're instantly in the sprint loop.

**Insta Shoot** — every frame check if `STATE == 1` (raising). Write `TIME = 0` and `DELAY = 0`. The timer expires immediately so the engine moves to ready state — gun is usable the moment you swap to it.

**Always Lunge** — every frame check if `STATE == 13` (melee init). Write `ANIM = 9` (melee charge). Forces the lunge clip to play instead of the normal stab every single time you knife.

**Insta Pump** — every frame check if `STATE == 6` (firing). Write `ANIM = 4` (rechamber), then immediately write `STATE = 7` then `STATE = 0`. Collapses the entire rechamber sequence into one frame.

**Always Zoomload** — during reload states, write `1.0` to offset `+0x02C0` (adsLerp) every frame. This keeps the ADS fraction pinned at max so your scope stays up while reloading.

**Weapon Freeze** — at activation, read whatever `STATE` and `ANIM` currently are. Then every frame write them back along with `TIME = 9999` and `DELAY = 9999`. Since TIME never reaches zero the engine never transitions and the animation is stuck.

**Fake animations (one-shots)** — just write the state you want, matching anim, `TIME = 0`, `DELAY = 0`. Engine picks it up next frame and plays it. Dead simple.

---

## Making Your Own

It's always the same pattern. Get the address, read if you need to, write what you want.

```gsc
ws = self ga_ws(); // shorthand for ga_base() + 0x01E8

state = ReadInt(ws + 0x10);
anim  = ReadInt(ws + 0x00);

WriteInt(ws + 0x10, YOUR_STATE);
WriteInt(ws + 0x00, YOUR_ANIM);
WriteInt(ws + 0x04, 0);   // TIME = 0 for instant
WriteInt(ws + 0x08, 0);   // clear delay
```

### Toggle

```gsc
myModToggle()
{
    if(isDefined(self.pers["my_mod"]))
    {
        self.pers["my_mod"] = undefined;
        self notify("stop_my_mod");
        self iPrintln("My Mod: ^1OFF");
    }
    else
    {
        self.pers["my_mod"] = true;
        self thread myModLoop();
        self iPrintln("My Mod: ^2ON");
    }
}

myModLoop()
{
    self endon("disconnect");
    self endon("stop_my_mod");
    for(;;)
    {
        waitframe();
        ws    = self ga_ws();
        state = ReadInt(ws + 0x10);

        if(state == 8) // while reloading
        {
            WriteInt(ws + 0x10, 0); // snap to ready
            WriteInt(ws + 0x00, 0); // idle anim
            WriteInt(ws + 0x04, 0);
        }
    }
}
```

### One-Shot

```gsc
myOneShot()
{
    ws = self ga_ws();
    WriteInt(ws + 0x10, STATE);
    WriteInt(ws + 0x00, ANIM);
    WriteInt(ws + 0x04, 0);
    WriteInt(ws + 0x08, 0);
}
```

### Button Bind (outside menu)

```gsc
myBindListen()
{
    self endon("disconnect");
    self notifyonplayercommand("my_press", "+actionslot 1");
    for(;;)
    {
        self waittill("my_press");
        if(self.menu["isOpen"]) continue;
        self thread myModToggle();
    }
}
```

---

## Things to Know

**Use `waitframe()` not `wait 0.05`** — the engine runs at roughly 16ms per frame. `wait 0.05` is 50ms, meaning the engine processes state 3 times between your writes. `waitframe()` runs every frame so your overrides actually stick.

**TIME controls everything** — `0` means instant transition, `9999` means never transitions (frozen). You can also set it to a specific ms value to control exactly how long something takes.

**Mismatching STATE and ANIM** — the engine runs input/movement logic off `STATE` but plays the visual clip from `ANIM`. Set them to different values for glitch animations that aren't possible any other way.

**Use `self.pers` for toggle state** — `self.pers["key"]` persists across deaths and respawns. `self.key` doesn't. If you store toggle state in `self.key` it'll reset every time the player dies.

**Xbox 360 MW2 only** — `0x830CBF80` and the `0x3700` stride are specific to this game on this platform. PS3 and PC have completely different addresses. You'd need to find the equivalent base and offsets through memory dumping or a structs file for whatever you're targeting.
