# Joy-Con rumble under Autorun: Freedom Fighters gets its console haptics back

Freedom Fighters (the 32-bit Steam release from 2020) now rumbles on the Switch under [Autorun](https://github.com/autorunhq/autorun) (test-build-4), and it rumbles the way the PS2 version did. Shots, hits, deaths and nearby explosions each come through the Joy-Cons as HD rumble. The game goes quiet when paused or loading.

It needed two things Autorun doesn't have yet:

1. **A rumble path.** In test-build-4, `XInputSetState` reaches the runtime as `nx_xinput_set_state_unix`, which is a stub ("Rumble is not sent yet"). That stub also calls `get_state`, which marks the pad as polled by XInput and turns off the pad-to-keyboard mapping. So a game that sends rumble loses its controls.
2. **Rumble triggers.** The PC port of Freedom Fighters never calls `XInputSetState`. The console haptics engine is still in `Freedom.Exe`, but its motor outputs are empty stubs and no gameplay code starts an effect.

This post explains how both were solved, so the method can be reused for other games. Nothing here changes the game's files: the runtime gets a small patch, and one DLL goes in the game folder.

## Result

| In the game | What you feel | Effect used |
|---|---|---|
| Firing your weapon (yours only, not enemies') | short kick on the big motor | 1 |
| Taking a hit | a jolt sized to the damage; small hits add up until they reach 2 % of health | 3, scaled 0.45 to 1.0 |
| A hit of 20 % of health or more | heavy thump on both motors | 2 |
| Dying | heavy thump, then a low, long rumble 0.15 s later | 2, then 10 |
| Explosion near you, or a camera shake | slow swell that fades with distance (nothing past about 4000 units) | 6, scaled by strength |
| Paused, loading, frozen frame | silence; anything that happens then is dropped, not played later | |

The effect numbers are the game's own (see Step 3). The event-to-effect mapping is a best guess: the PC manual and the PS2/Xbox manuals only have a VIBRATION on/off option. It was tested on a Switch OLED, and in play it feels right.

## How it fits together

```
Freedom.Exe --(hooks)--> xinput9_1_0.dll (game folder) --XInputSetState--> xinput1_4 (Autorun)
            --> wine-nx-runtime.nro: nx_xinput_set_state_unix (patched) --> libnx HD rumble --> Joy-Cons
```

### Step 1: runtime patch (XInputSetState → HD rumble)

The first instruction of `nx_xinput_set_state_unix` now branches to a small helper (700 bytes) placed in unused space in the NRO. The helper:

- Uses player 1 only. It drives the attached Joy-Cons (handheld) if present, otherwise player 1's controller (Joy-Con pair, Pro Controller or a single Joy-Con).
- Sends the big motor (`wLeftMotorSpeed`) to the low band at 160 Hz and the small motor (`wRightMotorSpeed`) to the high band at 320 Hz. Amplitude is `speed / 65535`, and both Joy-Cons get the same value.
- Skips any value that equals the last one sent.
- Never reads the pad and never touches the XInput last-poll time, so the key mapping keeps working.
- Only uses libnx functions the runtime already links through SDL's Switch driver: `hidGetNpadStyleSet`, `hidInitializeVibrationDevices` and `hidSendVibrationValues`.

**Gotcha:** the npad service isn't set up in a process until its first `XInputGetState` or until the runtime's pad mapper runs. Before that, `hidGetNpadStyleSet` returns 0 for every player and nothing vibrates. The first build failed silently because of this. The fix is for the helper to call `padConfigureInput(1, 0x1f)` once itself when both style sets read 0.

Before it went on the card, the helper was run from the built NRO in an AArch64 interpreter against a Python model: 12,086 random calls, all matching. On the console every send returns rc 0. For upstream, the same logic would fit in `horizon-wine/source/xinput_unix.c`.

<details><summary>Offsets (test-build-4 wine-nx-runtime.nro)</summary>

- `nx_xinput_set_state_unix` 0x3cfdc0, `get_state_unix` 0x3cfd90 (body 0x3cfa70, last-poll store 0x28aeec8)
- unix function tables 0x22b5320 (xinput1_3/1_4) and 0x22b5310 (wow64)
- libnx: `hidGetNpadStyleSet` 0x16108e0, `hidInitializeVibrationDevices` 0x1611420, `hidSendVibrationValues` 0x1611830, `padConfigureInput` 0x1620100
- runtime log 0x377b50, which prints `[RUMBLE] init ...` / `[RUMBLE] send ...` lines to `switch/wine/logs/<exe>.log`

</details>

### Step 2: a proxy `xinput9_1_0.dll` in the game folder

Freedom Fighters imports `xinput9_1_0.dll`, and the replacement DLL is 1 KB:

- `XInputGetState` is its own code and always returns `ERROR_DEVICE_NOT_CONNECTED` (0x48F), so Autorun keeps mapping the pad to keyboard keys.
- `XInputSetState` is a forwarder to `xinput1_4.XInputSetState`, which is the patched path from Step 1.

A game that already calls `XInputSetState` only needs these first two steps.

### Step 3: run the game's own haptics engine

`Freedom.Exe` still contains the console class `ZHapticsBase`. It holds 11 effects, each with two channels (A = big motor, B = small motor). Every channel has an attack/decay/sustain/release envelope. Up to 5 effects play at once, and they are mixed by taking the loudest value per motor. The effect table was read by running the game's own setup function in a 32-bit harness.

The DLL starts a thread that ticks every 10 ms with its own `ZHapticsBase` object. On each tick it plays any pending effects, evaluates and mixes them, and converts the result to motor speeds. It then calls the engine's cleanup and sends the speeds when they change. Things found along the way:

- **Cleanup must be called.** Without it the 5 slots fill up and rumble stops after 5 effects.
- **The PC build never applies an effect's scale.** It stores it, but the motor outputs ignore it, so the DLL multiplies both channels by the scale itself.
- **Pause and stalls have to be detected.** The engine's frame time is 0 while paused, and a stalled game clock means loading. In both cases the DLL sends 0 and drops queued events.

### Step 4: hook real game events

All hooks are installed in `DllMain`, before any game code runs. Four are vtable slot writes (plain data writes), and one is a 9-byte `jmp` at the start of the explosion function, followed by `FlushInstructionCache`. Patching before any of that code has run is what makes this safe under the x86 emulation layer. `DllMain` first checks the exe's PE timestamp, the bytes of every function it uses, and that each vtable slot still holds its stock function. If anything differs, it patches nothing and starts no thread.

| Hook | Used for |
|---|---|
| Weapon "fire one shot" virtual | find the weapon's owner through the engine's handle table; if it is the player, queue a shot |
| Player `GetPosition` virtual (called every frame) | compare health with the last frame: a drop becomes a damage fraction, and crossing to 0 is a death |
| Player destructor | forget the player object (level change) |
| Camera message handler, shake message | if the shake amplitude rose, use the game's own strength and delay |
| `CExplode::Explode` | distance from the explosion to the player gives strength `min(1, (4000 - d) / 3500)` |

When an explosion and a camera shake arrive together, the stronger one is used. A second explosion within 0.4 s only plays if it is clearly stronger.

<details><summary>Addresses (Freedom.Exe, Steam 2020 build, PE timestamp 0x6012de4b, image base 0x400000)</summary>

- `ZHapticsBase` vtable 0x67c15c: init 0x43d390, PlayEffect 0x43d980 (thiscall id, delay s, scale), evaluate 0x43d0f0, mix 0x43cfc0, cleanup 0x43d020
- engine root global 0x70039c: clock at +0x30 (1/1024 s), frame time at +0x48 (0 when paused), object manager at +0x9b (vt+0x58 = handle → object)
- `ZItemWeapon` vtable 0x6872ac, slot 0x390 = fire one shot; owner handle at +0x64; no-fire flag byte 0x6ff988
- `ZFFHERO` vtable 0x6ac060: slot 0x84 GetPosition, slot 0x210 deleting destructor; health float +0x7ff, max +0x7fb
- `ZFFCamera1` vtable 0x6b4be8, slot 0x44 message handler; shake message id +0x59a, amplitude +0x4be, delay +0x4c6
- `CExplode::Explode` 0x5833e0 (prologue `55 8B EC 81 EC F8 00 00 00`), geometry at +0x44 (vt+0x84 = position)

</details>

## Testing before anything touched the SD card

There's no compiler on the build PC, so both the DLL and the patch are hand-assembled in Python, and every piece was checked on a PC first:

- **The DLL** was tested in a 32-bit harness that maps the real `Freedom.Exe` and the DLL at a base it didn't ask for, so every relocation is exercised, with fake imports. A script played 1,510 ticks by calling the hooks through the patched vtables on fake player, weapon, camera and explosion objects. It covered shots by the player, enemies and nobody; small and large hits; healing; death; the player being destroyed and replaced; rising, falling and negative shakes; near and far explosions; pause; frozen frames; a missing engine; failed sends; and 8 shots in a row. A reference model drove its own `ZHapticsBase` through the same game functions, and all 373 rumble sends and the status writes matched exactly.
- **The negative cases** (wrong DLL reason, wrong timestamp, a changed function, a changed vtable slot) patched nothing and started no thread.
- **The real Windows loader** loads it relocated, and `XInputGetState` returns 0x48F.

The DLL also writes a small status file every 5 s with counters per hook (shots, hits, deaths, shake amplitudes, explosion distances). One play session gives the numbers needed for tuning.

## Reusing this for another game

1. **Rumble path:** Step 1 is done once for every game. Per game, check which XInput DLL it imports and drop in the proxy from Step 2 under that name.
2. **Console engine:** search the exe for leftover haptics code (RTTI or strings such as `Haptics`, `Rumble`, `Vibration`, `VibrationMode`). If it's there, run its setup in a harness to read the effects; if not, design your own envelopes.
3. **Events:** find the hooks. Good places are the weapon's fire function, a per-frame player virtual for health, the player destructor, the camera shake handler and the explosion function.
4. **Hook DLL:** install everything in `DllMain`, guard it with exact byte checks, and tick a 10 ms thread that is silent when paused or stalled.
5. **Tests:** prove it on a PC with the real exe before copying anything to the card, then tune from the status file.

## Limitations

- The mapping is a best guess, because no console build was available to read the original triggers.
- It only works with the Steam 2020 `Freedom.Exe`; any other build makes the DLL do nothing.
- Melee, landing and mounted guns don't rumble yet.
- It covers player 1 only.

## Legal notes

- **Independent work.** This is independent interoperability work, done to make the PC release of the game work with Switch controllers. It isn't affiliated with, endorsed by or supported by IO Interactive, Nintendo, Valve, Sony, Microsoft or the Autorun project.
- **What the repo contains.** Only this write-up. There's no game code, game assets or game files; no patched binaries; and no firmware, keys or system files. Nothing here bypasses copy protection or DRM, and nothing here helps anyone run a game they don't own. To use the method you need your own legally obtained copy of the game.
- **Addresses and offsets.** They're facts about where things are in the program, included only so others can check the method and reuse it for interoperability. No code from the game is reproduced, apart from the standard 9-byte function prologue that the hook replaces.
- **Autorun's licence.** Autorun is licensed under LGPL-2.1. The runtime patch was applied to a personal copy and isn't distributed here.
- **Trademarks.** Freedom Fighters, Nintendo Switch, Joy-Con, Steam, PlayStation 2, Xbox and Windows are trademarks of their respective owners. They're named here only to describe compatibility.
- **No warranty.** Everything is provided as is. Modifying console software is at your own risk.

## Credits

- **Autorun** ([autorunhq/autorun](https://github.com/autorunhq/autorun)) and its developers: the Wine-based runtime that runs Windows games on the Switch. All of this builds on it, and the runtime part is a small local patch to its test-build-4 build.
- Idea, hardware testing and direction: [maxpain40k](https://github.com/maxpain40k)
- Reverse engineering, the runtime patch, the hook DLL, the test harnesses and this write-up: Claude (Anthropic), working in Claude Code (Claude Opus 5.5)
- Thanks to IO Interactive for leaving the console haptics engine in the PC build.
