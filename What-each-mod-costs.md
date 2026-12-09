# What each mod costs

The window's page **What each mod costs** (at the foot of the list of mods) shows how much of each frame
every mod takes on the game's main thread, and what each loaded from its folder. Asked for as: "be able to
see data about how much processing power, and other data about how much mods are using. And not just
Keystone mods, but other mods too."

## How the time is measured

The game itself has no way of saying which mod spent a frame's time: Unity's own timers (its profiler and
its samplers) are only there in a development build of a game, and the game is not one. So the time is
taken the way a profiler for mods takes it: every method of every mod that the game or Unity calls from
outside the mod is wrapped, while measuring is switched on, in a stopwatch.

* What is wrapped: each mod's Unity messages (`Update`, `LateUpdate`, `FixedUpdate`, `OnGUI`, and the
  cameras' `OnPreCull`, `OnPreRender`, `OnPostRender`, `OnRenderImage` and the rest), part and vessel
  modules' `OnUpdate`, `OnFixedUpdate` and `OnLateUpdate`, its coroutines, whatever it has hung on Unity's
  camera events or on another mod's events, and the patches it has put into the game with Harmony.
* Whose time it is: a stack of what is running. When a wrapped method of one mod begins inside another
  mod's, the outer one's clock stops until the inner one ends: each mod is charged with its own work only.
* What one wrapped call costs is measured when measuring begins (a method that does nothing, timed bare and
  wrapped, forty thousand times each); the part of it that falls inside the stopwatch is taken off each
  mod's figure, and the whole of it, times the calls a frame, is shown as what the measuring itself costs.
* Figures are averages over the last three seconds (180 frames), with the worst single frame.

The wrapping is done with the Harmony mod, by Keystone's companion `KeystoneCosts.dll`, which the game
loads only where Harmony (HarmonyKSP) is installed: Keystone itself never needs Harmony, and the page says
so where it is missing. Nothing is wrapped until the player switches measuring on, and switching it off,
or closing the window, takes every wrapper away again.

**It could end the game on Windows** (until 2026-11-30; mended after 0.11.1, not yet released). Mods keep calls to
each other in static fields, and the meter times the methods it finds there. Some of the calls kept there lead to
methods made while the game runs, which stand in no library's table of methods and so have no number in it. There are
two kinds: the short ways to a private field that Harmony makes (Smooth Running and Warm Start keep some), and the
calls into a mod's own native library (Volumetric Explosions keeps five). Asked for the code of such a method, as the
meter asks of each one first, Mono reads the table one row before its first, and its own check of that stops the game
on the spot, with nothing in the log (found in the memory dumps of two such ends: `method_body_object_construct`, row
-1; which calls they are, by having the meter name them). Now a method with no number in its library's table is not
asked: the meter was turned on again in the two situations in which it had ended the game, and measured in both.

## What it leaves out

* **Other threads.** Only the main thread is timed. A mod that does its heavy work on threads of its own
  (Volumetric Explosions works its smoke out on one, and in a library of C) shows only what it does on the
  main thread. Calls of wrapped methods that come on other threads are counted, not timed.
* **The graphics card.** What a mod's shaders cost the graphics card cannot be told from the processor.
* **Work done for a mod by the game.** Physics for a mod's parts, drawing its models: the game's.
* **Work of a mod called from inside the game's own code** by some route other than the ones above (a
  method of a mod's part module that the game calls directly, say) is counted to whoever called the game.
* **Memory a mod makes for itself** while it runs: textures, buffers, lists. Where the runtime can say how
  much each thread has made, the page shows managed memory made a frame per mod. The game's runtime (Mono,
  in Unity 2019.4) cannot; since 0.9.0 the page counts it roughly instead, from how much the heap grows
  while each mod's methods run (as the game's own meter does): the heap grows a block at a time, so a call is
  charged a block now and then and most calls nothing, which over the window's frames adds up fairly for a mod
  that makes much and is rough for one that makes little; what a collection gives back is left out. At the pad
  (2026-10-18) the mods measured made some 12 KB a frame of the 79 the heap grew by: Scatterer 7, Natural Weather
  2.8, Natural Ocean 1.2. (The collector itself is incremental in KSP 1.12.5: it ends a collection inside an
  ordinary frame, about 10 ms longer than the rest, every dozen seconds.)

## What each mod loaded

Under the times, with nothing switched on: what each mod loaded through the game from its own folder
(pictures, models, sounds), counted from the game's own database, with the memory Unity says each takes
(Unity answers that question in the game even though its profiler is not there); where it gives no answer,
an estimate from the thing's size and form.

## How far it was checked

On a Mac, in the development build, with the test rocket on the launch pad and the window open
(2026-10-09):

* What the game offers without wrapping anything: Unity's samplers exist but read nought (the game is not a
  development build and has no profiler), and the runtime has no count of memory made per thread. So the
  stopwatches are the only way, and memory made per mod is not shown.
* Setting it up: 393 methods of 20 mods wrapped (two or three could not be), in 0.6 to 1.1 seconds, during
  which the game holds still.
* Against something known: Keystone was made busy on purpose for 2.00 ms of every frame; its figure rose
  from 0.10 to 2.09 ms. Busy for 5.00 ms, it read 5.09. Both within a few hundredths of a millisecond.
* What the measuring costs: one wrapped call, timed bare and wrapped forty thousand times, costs 0.04 to
  0.06 microseconds more; on the pad about 220 wrapped calls are made a frame, about 0.01 ms in all. To
  check that against the frame itself, 2000 idle components were added (2000 more wrapped calls a frame):
  the frame took no longer with them wrapped (16.6 ms) than unwrapped (17.5 ms). Frames timed with
  measuring on and off differ by no more than the scene's own wander from one five-second stretch to the
  next (16.5 to 20.5 ms with nothing changed), so the frame rate shows no cost that can be told apart.
* What it found on the pad, for the record: Natural Light 1.2 to 1.3 ms a frame, Scatterer 0.34, Smooth
  Portraits 0.35, TUFX 0.31, Kerbal Skins 0.24, EVE 0.14 to 0.19, Keystone 0.09 (with its window open),
  AI Bridge 0.05 to 0.10, Volumetric Explosions 0.03 (its main thread only: no explosion going), Waterfall
  0.04, Engine Flames 0.02 to 0.04; everything else under 0.01. All the mods together: about 2.9 ms of a
  16.6 ms frame.

Not checked: Windows and Linux; a scene with many part modules of mods (a big craft with Waterfall on every
engine); the measuring left on through a scene change (it stops when the window closes, and scene changes
are made with the window shut).

## Keystone's own (2026-10-18)

Timed with a stopwatch inside Keystone (the development build's `Host.Own`), at the pad with the test rocket, Natural Light
asking for its look every frame (Mac, OpenGL): with the window shut, 40 to 50 µs a frame, its update 10 µs and the film's
work 30 to 40 µs; open on the list or the keys, the window's drawing 30 µs more (called twice a frame, laying out and
painting). Since 0.9.0 the window is drawn from a component of its own, switched on only while the window is open: shut,
nothing of it is called at all (before, the game called a shut window for every event of its interface, to say it had
nothing to draw, which Unity's work for each component that draws comes with). And the film, through TUFX, is given a
look only when it changes (the same asked for every frame: given 3 times in 178 frames at the pad), the game's main
camera and the list of cameras looked for once a second and twice a second rather than every frame. Still unexplained:
some 30 µs of the film's step in a frame where it gives nothing (to be looked into).
