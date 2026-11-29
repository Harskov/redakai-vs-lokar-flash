# audio

Music and sound effects. The music is the `Sound` object `intro`, playing the library sound `bat_sound` with 9999 loops: `frame_10_DoAction_main` starts it, and `frame_15_DoAction_main` starts it again after `stopAllSounds()`, at volume 90. The init action also addresses two looping clips, `mc_sloop` and `mc_sloop_zast`, switched by frame (2 playing, 3 silent), gated by `stopSoundFlag` and chosen by `zastSoundFlag` (set on the menus by `newGame`, cleared in play by `gameStart`); no PlaceObject of the movie names a clip so and no script creates one, so those frame changes reach nothing. The effects are `Sound` objects made on frames 10 and 15.

## Functions

- `updateSoundLoop` (matched) — unless muted (stopSoundFlag), sends the loop clip zastSoundFlag selects (mc_sloop_zast or mc_sloop) to frame 2 and the other to frame 3; neither clip is in the movie; called by gameStart and newGame
- `soundOff` (matched) — sets stopSoundFlag and sends the loop clip in use to frame 3, a clip the movie does not have; no script calls it
- `soundOn` (matched) — clears stopSoundFlag and sends the loop clip in use back to frame 2, a clip the movie does not have; no script calls it
- `playSnd` (matched) — plays a library sound once by its linkage name from a new Sound on this timeline; loose plays lib_snd_fail, a name the file does not export
- `frame_10_DoAction_main` (matched) — the logo frame: Sound objects intro (bat_sound, looped), accSnd, accLoop, pb (play bg1), cra (crashbike); scorecard, scorecard2, levelscore 0, lifee 5
- `frame_15_DoAction_main` (matched) — the game frame: defines firebomb and setBright, restarts intro, loops btnon at volume 5, maps lvls to level, gameover when lifee is 0

## Not known

- `soundOn` and `soundOff` have no caller in the scripts.
- `lib_snd_fail`, `play bg1` and `crashbike` are not among the file's 22 export names, so those `attachSound` calls may attach nothing; the behaviour renders record no sound, so they do not settle it.
- `zast` may be Russian for a title screen (заставка); a reading, not evidence.

## Evidence

- export names `bat_sound`, `accSnd`, `accLoop`, `btnon`, `intro`, `helicop_snd` (the original's ExportAssets)
- `intro.attachSound("bat_sound")` and `_root.intro.start(0, 9999)` in `frame_10_DoAction_main`; `stopAllSounds()`, `_root.intro.start(0, 9999)` and `intro.setVolume(90)` in `frame_15_DoAction_main`
- `mc_sloop.gotoAndStop(2|3)` in `updateSoundLoop`, `soundOn`, `soundOff`, `initLevel`, `resume`, `pauseGame`, `loose`, `processGame`; no PlaceObject of the movie names a clip `mc_sloop` or `mc_sloop_zast`
- `attachSound` calls in `frame_10_DoAction_main`, `frame_15_DoAction_main`, `playSnd`
