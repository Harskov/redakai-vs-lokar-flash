# CBack

A scrolling background layer made of two clips; `initLevel` creates two (`back1` for the grass, `back2` for the hills) with scale factors 1 and 2, and processGame moves both with the level's `_x`. No level holds the grass or hill clips (sprites 159 and 358, the backgrounds, name none of their children), so neither layer has a clip to move.

**Prototype.** `class CBack` (no base class); `static var SCREEN_WIDTH = 500`; instance fields `mc1`, `mc2`, `scaleFactor`, written by `init`.

| Method | Accepted | Callers (confirmed in the scripts) |
|---|---|---|
| `CBack()` | yes | initLevel (`back1`, `back2`) |
| `init(mc1_, mc2_, scaleFactor_)` | yes | initLevel |
| `process(levelX)` | yes | processGame (`back1.process(mc_level.mc._x)`, `back2.…`) |
