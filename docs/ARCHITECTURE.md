# Architecture

How the game works, read from the scripts. Every claim names the function, frame label or instance
name it comes from; where the scripts do not settle a question, the page says so. Function names are
the ledger's (`docs/CODE-MAP.md` maps each to its file); `matched` means the source in `src/` is
accepted and compiles to the original's code.

## The file

One SWF 9 movie, 700×500 px at 35 fps, 20 frames on the main timeline, 95 AVM1 scripts
(the SWF header; one unit file per script under `src/`). The code lives in three places: the main timeline's frame actions (`frame_<n>_DoAction`),
one init action that defines the game's global functions (`DoInitAction`, the init action of
sprite 150, tag 304, on frame 11 `soundatta`; its functions run with `this` as `_root`), and nine AS2 classes under `__Packages` (`CVector2D`, `CParticle`,
`CSpringConstraint`, `CWheel`, `CParticleEngine`, `CBikeSynchronizer`, `CCamera`, `CBack`, `CMan`).
The rest is frame actions inside sprites, mostly a single `stop()`.

## The main timeline (the state machine of the menus)

| Frame | Label | What its scripts do |
|---|---|---|
| 1 | — | the preloader: `frame_1_DoAction.onEnterFrame` sizes the bar from `getBytesLoaded()`; at 100% it plays from frame 10 |
| 10 | `logo` | `frame_10_DoAction_main` creates the sounds (`intro`, `accSnd`, `accLoop`, `pb`, `cra`) and `lifee = 5`; button 124 (`btn1`) zeroes `tscore`/`mscore`, sets `lvls = 1` and plays from 15 |
| 11 | `soundatta` | `frame_11_DoAction_main` holds; no script jumps here: frame 10 stops (`frame_10_DoAction_main`), and the behaviour check's scripted session reaches 11 with the player's context-menu Forward (`docs/PRESERVATION.md`) |
| 12 | `main` | `frame_12_DoAction_main` sets `lvls = 1`, `scores`, `lifee = 5`, `totascores`; buttons 147 (play, from 15) and 148 (help) sit on 11–12 |
| 13 | `carselection` | `frame_13_DoAction_main` stops every sound; nothing in the scripts writes `jeepselection`, the variable the jeep and tyre sprites read |
| 14 | `help` | `frame_14_DoAction_main` stops every sound; reached from button 148 |
| 15 | `game` | the level: `frame_15_DoAction_main` defines `firebomb` and `setBright`, maps `lvls` to `level`, sends the timeline to `gameover` when `lifee == 0` |
| 16 | `reset` | no script; `nextLevel` and `replay` stop here and go straight back to `game` |
| 17 | `comple` | `frame_17_DoAction_main`: `lvls++`, 100 points to `scorecard` (its writes to `txtlevel` and `txtscore` reach no field: frame 16 removed them), `gamewin` when `lvls == 7`; button 461 restarts through `gameStart` |
| 18 | `level selection` | `frame_18_DoAction.onEnterFrame` unlocks buttons `le1`…`le15` up to `lvls`; each sets `lvls` and calls `gameStart`; the frame places `le1`…`le10` only, so the handlers of `le11`…`le15` never run; no script jumps here (the scripted session uses the context menu) |
| 19 / 20 | `gamewin` / `gameover` | show `mscore` in `txtscore2`; `levelscore` goes to `txtfinalscore`, which no field carries; button 473 (`btn0`) zeroes the scores and returns to frame 10 |

## Boot

The init actions sit on three frames (tag positions from the original): the nine class definitions
on frame 1, before the preloader `frame_1_DoAction_main`; the three `lib_*` registrations
(`lib_forward_wheel_main`, `lib_back_wheel_main`, `lib_man_main`) on frame 10; the game's own
`DoInitAction_main` on frame 11. Button 124 jumps from frame 10 to 15, button 147 from frames 11–12. In the reference runtime
(Ruffle) that jump needs nothing of frame 11: the scripted behaviour session runs the init action's code at tick 1,
as the movie loads, and its checkpoint `start-before-forward` shows course 1 running after button 124 is pressed at
tick 600, before frame 11 is ever shown (`tests/behaviour/checkpoints.json`). How Adobe's Flash Player orders it is not tested. The init
action declares the globals with their first values: `stopSoundFlag = false`,
`zastSoundFlag = true`, `life = 10`, `highQuality = true`, and `bikeSync`, `engine`, `objCamera`,
`back1`, `back2` all `null` until the first level is built.

## The level and the main loop

Frame 15 places the clip `mc_control` (sprite 33) with four clip actions: `onClipEvent(load)` calls
`initLevel`, `onClipEvent(enterFrame)` calls `processGame` (and starts `accSnd` on the up key), and two
`keyDown` handlers call `keyPressed`, which no script defines. Leaving `game` for `reset` and coming back
puts the clip on stage again, so its load handler runs `initLevel` once per attempt. That last step is
standard Flash timeline behaviour; the scripts don't state it.

- `initLevel` sends `mc_level` (sprite 387, labels `level1`…`level6`) to the current `level`, builds
  the physics objects once (`CBikeSynchronizer`, `CParticleEngine`, `CCamera`, two `CBack`), then
  each attempt: three `CParticle`s (back wheel, front wheel, body; mass 3), two wheels, three
  `CSpringConstraint`s, the hit map `mc_level.mc.mc_hit`, and `gameState = 0`.
- `processGame` runs every frame. While `gameState == 0` it adds the frame time to `timeCounter`,
  calls `showTime`, tilts the bike with the arrow keys (`CMan.LEFT_BUTTON` 37, `RIGHT_BUTTON` 39) along
  `calcBikeNVector`, steps `engine.process()`, `bikeSync.process()`, `objCamera.process()` and the two
  parallax layers (whose clips no level has), tests the level clips `s1`…`s20` for the bike's touch (to play
  their `pio` clip once and mark them `bikehit`; no level places a clip of those names), fires on the G and F keys (key codes 71, 70), brings the helicopter in when
  `helicounter` reaches 200, ends the level at `mc_finish`, and calls `loose` when one of the rider clip's three
  points (`h`, `b`, `l`) hits the ground map. The placements put the three points on the top of the bike: `h` just over
  the front wheel, `b` about at the rider's back, `l` just over the back wheel.

`gameState` values, from their writers: 0 playing (`initLevel`, `resume`), 1 lost (`loose`), 2 level
complete (`processGame`), 3 game won (`processGame`), 4 paused (`pauseGame`).

## The physics

A Verlet particle system (`docs/gameplay-cparticleengine.md`): `CParticleEngine.process` measures the
time since the last call and runs up to `maxSteps` (2) fixed steps of `t` (0.02 s), each: forces
(gravity × mass), the wheels' added accelerations, `verlet`, the spring constraints, the wheel
collisions against the hit clip. `CWheel` samples 32 points on its rim against the hit map and pushes
itself out; `CBikeSynchronizer` places the bike and rider clips from the three particles, and spring clips the
movie does not have (`mc_f_spring`, `mc_b_spring`: the bike body, sprite 97, names neither).

## The combat layer

The shots, the helicopter and the bombs live in clip actions on frame 15 and in `processGame`:
`fire`/`resetkfire` rate-limit the gun; shots are `bullet_id` or `rocket_id` clips named
`bullet_id<kval>` and listed in `_root.bulletArray`; `bullet_checker_mc` (sprite 455) tests them
against the boxes and the helicopter; the helicopter (`helicop`, sprite 446) drops `bomb`
(sprite 453), whose hits advance `health_mc` and call `loose` at its frame 4.

## Two layers of state

The scripts keep two of several things: `life` (10, decremented by `loose`) and `lifee` (5, decremented
by the crash clip, tested on frame 15); `level` (up to 10 in `nextLevel`) and `lvls` (1–15 on the
level selection; `gamewin` at 7); `scores` (written to `mc_messageF`, a clip no PlaceObject of the movie places) and `mscore`/`tscore`/`levelscore`.
`processGame` also sets `stargeted = 5` just before testing `stargeted >= 3`, which makes that test always
true. A likely reading is that a bike-physics engine with Russian identifiers (`ugol`, `modul`,
`koeff…`, `mc_fon`) was re-skinned with a second layer of menus, combat and scoring. That reading is
unverified; nothing in the file names an author.

## Unknowns

`keyPressed` and `addLevelScores` are called but defined nowhere in the scripts. `rotates`,
`jeepselection` and `hell` are read and never written. No script jumps to `soundatta`, `main`,
`carselection` or `level selection`; the player's own context menu (Forward, Back), which the game
leaves on, reaches all four. The 19 functions of the init action are split by role across
`core.md`, `audio.md`, `ui.md`, `gameplay-bullet-id.md` and `gameplay-cbikesynchronizer.md`.

## The source and its compiler

Every script is rebuilt from `src/` (95 of 95) and compared with the original's P-code (`build/check.json`).
The compiler is FFDec 26.3.0 with one patch, `tools/ffdec-26.3.0-define-kind-1.patch`, which gives it the
original compiler's choice of function header: `DefineFunction` for a body that calls `eval` or `set`
(`processGame`, `clearStuff`, which read `_root` by name), `DefineFunction2` for one with a parameter, a
register local, a preloadable identifier or an enclosing function (`initLevel` and `calcBikeNVector`: register
locals, no parameter), `DefineFunction` otherwise. The rule reproduces the header of every function the
original defines. `configure.py` fetches the one FFDec source file the patch changes, applies it and loads
the built class beside the released jar.

## Subsystems

- [audio](audio.md) — 6 function(s)
- [core](core.md) — 13 function(s)
- [gameplay/bullet_id](gameplay-bullet-id.md) — 4 function(s)
- [gameplay/cback](gameplay-cback.md) — 4 function(s)
- [gameplay/cbikesynchronizer](gameplay-cbikesynchronizer.md) — 6 function(s)
- [gameplay/ccamera](gameplay-ccamera.md) — 4 function(s)
- [gameplay/cman](gameplay-cman.md) — 12 function(s)
- [gameplay/cparticle](gameplay-cparticle.md) — 3 function(s)
- [gameplay/cparticleengine](gameplay-cparticleengine.md) — 15 function(s)
- [gameplay/cspringconstraint](gameplay-cspringconstraint.md) — 3 function(s)
- [gameplay/cvector2d](gameplay-cvector2d.md) — 20 function(s)
- [gameplay/cwheel](gameplay-cwheel.md) — 10 function(s)
- [gameplay/lib_bike_body](gameplay-lib-bike-body.md) — 9 function(s)
- [gameplay/lib_forward_wheel](gameplay-lib-forward-wheel.md) — 2 function(s)
- [gameplay/lib_man](gameplay-lib-man.md) — 1 function(s)
- [gameplay/rocket_id](gameplay-rocket-id.md) — 2 function(s)
- [gameplay/timeline-1](gameplay-timeline-1.md) — 1 function(s)
- [gameplay/timeline-game](gameplay-timeline-game.md) — 47 function(s)
- [gameplay/timeline-logo](gameplay-timeline-logo.md) — 2 function(s)
- [gameplay/timeline-soundatta](gameplay-timeline-soundatta.md) — 1 function(s)
- [platform](platform.md) — 1 function(s)
- [ui](ui.md) — 36 function(s)
