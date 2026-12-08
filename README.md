# ZeroNoise

**An automatic setup tuner for Assetto Corsa, driven by simulation.** You drive, it finds what holds the car back, tests setups in a simulation of your car and proposes the fastest one.

## The principle

When you test a setup change by driving, most of what you measure is noise: you braked a bit later, took a kerb differently, the tyres were warmer. One lap tells you very little about the change itself.

ZeroNoise takes that noise out. It builds a simulation of your car from the game's data and your laps. Then it replays exactly the same corners, braking zones and straights with the old setup and the new one. Nothing else changes between the two runs, so the difference comes only from the setup.

Your laps teach the simulation how the car behaves and check the result afterwards. They never decide the setup on their own.

## Download

Get `ZeroNoise-<version>.zip` from the [Releases](../../releases) page. Windows, Assetto Corsa with Custom Shaders Patch.

## How to use it

1. Drag the zip onto Content Manager, or drop the folder into `assettocorsa/apps/lua`. CSP required.
2. In game, open the app, hit **Start recording** and drive 5 minutes.
3. Hit **Analyse now** and stop the car. Nothing is computed while you drive.
4. It shows what's wrong with the car and the change it proposes. Apply it with one click.
5. Drive again: it measures whether the car really got better.

It never changes anything without your click. It backs up your setup, and it doesn't undo your own changes. It aims for the fastest car on your track, three settings at most per step.

**Adjusts:** springs, dampers, packers, anti-roll bars, ride heights, wings, camber, pressures, diff, brake bias, final drive.

**Local web interface:** while the game runs, open `http://127.0.0.1:8477` in your browser for the full picture:
- **What changed:** for every change, what was wrong on your laps, which ideas the simulation tested, what it kept and why, and the effect measured on track afterwards.
- **Try a setup:** sliders to play with any setting and see what the simulation predicts.

It's read-only: it can't change anything in the game. Setups are only applied from the in-game app.

## Technical side

**Model:** 7 degrees of freedom (heave, pitch, roll, 4 wheels), 1 ms steps, deterministic. Each wing is computed from its own height and angle of attack. The data comes from the game, including CSP aero maps and damper tables.

**Calibration**
- Tyre grip per axle is fitted on clean cornering moments.
- The model's balance is set to the one you drove.
- After each change, it learns how strongly the game really reacts.

**Search**
- Every setting is tried over its whole range, alone and in combinations.
- Each candidate is raced on a lap built from your own line: a quasi-steady-state lap sim with aero, braking, traction and drag.
- A change must still hold with a bit more or less grip, downforce, ride height or fuel.

**On-track check:** only the parts of the lap driven both before and after are compared, with statistics (Student's t, Holm correction), so random variation isn't reported as a gain.

**Validation:** checked on a public human driving dataset (BMW Z4 GT3 at Monza, [AssettoCorsaGym](https://huggingface.co/datasets/dasgringuen/assettoCorsaGym), CC BY 4.0).

| | ZeroNoise | Game |
|---|---|---|
| Balance, slow / fast corners | +0.63° / +0.19° | +0.63° / +0.21° |
| Wheel loads | 2.4 to 3.8 % error | |
| Suspension travel | 1.2 to 2.0 mm error | |

**Limits:** tyre temperature and wear, kerbs, gradient and banking are not simulated. That's why it moves in small steps and verifies on track.

## What gets installed, and what it does on your PC

There's an .exe in the package, so here is exactly what it is.

**Where:** everything goes into `assettocorsa/apps/lua/ZeroNoise`. No installer, no admin rights, no Windows service. To uninstall, delete that folder and `%LOCALAPPDATA%\ZeroNoise`.

**The files**
- `ZeroNoise.lua` and `manifest.ini`: the in-game app, a plain-text CSP Lua script you can open and read. It draws the window, reads the car through CSP and applies setups. No physics.
- `service/ZeroNoise.exe`: the simulation. It's written in Python and compiled to a native program with Nuitka, so you don't need Python installed.
- The rest of `service/`: the Python runtime and the open-source libraries it uses (numpy, numba and llvmlite for the maths, uvicorn for the local server). The `.pyd` files are just DLLs made for Python.

**What it does**
- The app starts the .exe when you open it, and it closes with the game.
- It only talks to the app through `127.0.0.1:8477`, refuses anything that doesn't come from your own PC, and never connects to the internet.
- It writes in two places only:
  - `%LOCALAPPDATA%\ZeroNoise`: your history, calibrations and recordings, plus a cache of the compiled solver so it starts fast;
  - your setups folder (`Documents/Assetto Corsa/setups/<car>/<track>`): the `ZeroNoise <car> - <track>` setup, plus a `zeronoise_backup_*` copy before each change.
- It only reads two registry values, to find where Steam and your Documents folder are. It writes nothing there.

**Antivirus:** compiled Python programs are sometimes flagged as a false positive, because the format is less common. Here's the VirusTotal scan of the zip: [link]

## Feedback

This is v1. I'd like real feedback on how it performs in different conditions: other cars, other tracks, other drivers. Open an [issue](../../issues) with the car, the track and, if you can, screenshots of the app.

## License

Free to use. The source code is not public. See [LICENSE](LICENSE).
