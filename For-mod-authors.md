# For mod authors

Reference `Keystone.dll`, say that you need it, and register:

```csharp
[assembly: KSPAssemblyDependency("Keystone", 0, 6)]

Mod mod = Kit.Register("Smooth Portraits", "0.1.0", "A line about what the mod does.");
Toggle on = mod.Toggle("on", "Smooth portraits", true, "What the pointer shows when held over it.");
Slider most = mod.Slider("most", "At most", 60f, 10f, 144f, " a second", 0);
Hotkey snap = mod.Hotkey("snap", "Take a picture", KeyCode.P);          // with the game's modifier key, unless told otherwise
mod.Status = () => report;                                              // a few words on how it is doing, kept up to date elsewhere
```

A setting takes what was saved for it the moment it is made, and can be read ever after as its `Value`
(or used directly: a `Toggle` is a `bool`, a `Slider` a `float`). `Changed` on a setting, or on the mod,
tells you when the player moves one. There are six kinds: `Toggle`, `Slider` (dragged, or a number typed
into the box beside it), `Choice` (one of a few named things), `Tint` (a colour: a box that opens a
gradient to click or drag on, with the colour's six hex digits to type), `Hotkey` (a key the player can
change) and `Heading` (a line of words between settings).

## In the list of mods

The window opens on a list of every mod installed. Yours is in the first part, with:

* **a switch**: your mod's own `Toggle` with the key `"on"`. It is that setting itself, not a second one, so
  flicking it in the list is flicking it on your page. To use another toggle, or none, set `mod.Switch`.
* **a line under its name**: `mod.Status`, a `Func<string>` asked about once a frame while the list shows (so
  hand back words kept up to date elsewhere, as a readout already is). Say what the mod is doing ("2 engines
  are leaving smoke") or why it cannot ("needs Volumetric Explosions 0.4"). Without one, or while it gives
  nothing, the list says whether the mod's settings are as installed, or how many the player has changed
  (`mod.Changes`).
* **its page**: your settings and `Panel`, and under them what the list knows of the mod: from CKAN's
  record, your `.version` file, your library. Ship a `.version` file (KSP-AVC's form) with a `URL` for its
  copy online and a `GITHUB` block, and players who allow it see when a newer version is out. A release you mark a
  pre-release on GitHub is offered as one (after 0.12.0, not yet released): on your page only, after the player has
  been told it may have bugs, and never by **Update all**. What is new in a release is said in a few words on your
  page and in the list: write them in its notes on GitHub as a line of its own, `<!-- keystone: Smoke that rolls over the pad -->`,
  which GitHub's page does not show, and put it last (Keystones before 0.13.0 show it as a line of the notes; of
  several such lines the last is used, so an example in a sentence above it is not taken). Without
  it, the release's title is used if it says more than your mod's name and version, else only a **Details** link to
  the release. The tags in your
  mod's `.netkan` file decide which headings it is under when the list is shown by tag (after 0.11.1, not yet released;
  for mods CKAN installed). [CKAN's page of them](https://github.com/KSP-CKAN/CKAN/wiki/Suggested-Tags) says what each
  is for; one that is not on that page is a heading too, as you write it.

## Keys

`mod.Hotkey(key, label, KeyCode, modifier = true, hint)` is a key the player can change on your page: one
key, alone or with the game's modifier key (Option on a Mac, Alt elsewhere, or whatever the game's own
settings make it). Ask it in `Update`: `Pressed` is true in the frame it goes down, `Held` while it is down.
Neither is ever true while the player is typing (in this window or in one of the game's own boxes) or is
choosing a key. A key bound with the modifier answers only with it held, and one bound without only without,
so K and Option-K can be two things. `Shown` is the key in words ("Option K"), for your hints; a key that
two settings share is marked on both pages. Saved as `modifier+K`, `K` or `None`.

## What there is

The number after `"Keystone"` in the dependency is the least version the mod can do with: `0, 1` for the
window and the settings, `0, 2` for the lens, `0, 3` for boxes that can be typed in and the gradient,
`0, 4` for the film, `0, 5` for what engines burn and where their nozzles are, `0, 6` for `Status`, `Switch`,
`Changes` and `Hotkey`, `0, 7` for the weather, `0, 9` for `Motion` and `Readback`, `0, 10` for `Sounds`, `0, 11` for
`Advanced` and `Simple`. A mod built against an older Keystone loads on a newer one unchanged. To use something newer
than your dependency asks for, call it from a method of its own, not inlined, inside a `try`: on an older Keystone that
call alone fails, and the rest goes on.

```csharp
static void Fine(Mod page, bool fine) { try { if (fine) Advanced(page); else Simple(page); } catch (Exception) { } }
[MethodImpl(MethodImplOptions.NoInlining)] static void Advanced(Mod page) => page.Advanced();
[MethodImpl(MethodImplOptions.NoInlining)] static void Simple(Mod page) => page.Simple();
```

| | |
| --- | --- |
| `Kit.Register(name, version, about)` | a mod says it is here; gives back its `Mod` |
| `mod.Toggle / Slider / Choice / Tint / Hotkey / Heading` | a setting on its page |
| `mod.Advanced()`, `mod.Simple()` | (0.11.0) the settings added after `Advanced()` are fine details, shown on the page only in its Advanced view, until `Simple()`. Put each just after the setting it refines. Every setting is kept, put in a set and shared in a code alike |
| `mod.Panel = () => { ... }` | more for the page, drawn by the mod itself with the game's `GUILayout` |
| `mod.Status`, `mod.Switch`, `mod.Changes` | its line and its switch in the list of mods; how many settings the player has changed |
| `mod.Kept(key)`, `mod.Keep(key, text)` | other text worth keeping in the same file (a list the mod draws itself) |
| `mod.Changed`, `setting.Changed` | the player changed something |
| `Host.Swatch`, `Host.Pick`, `Host.Mixer`, `Host.Row`, `Host.Rich`, `Host.Small`, `Host.Plain` | what the window is drawn with, for a `Panel`: a patch of colour, one that can be clicked, the gradient a colour is chosen on, a labelled slider, and the window's ways of writing |
| `Host.Typed(name, text, width, out entered, out mine)` | a box to type in. Give it a name that begins with `Host.TypedName`, and the game's own keys are held off while it has the keyboard |
| `Hotkey.Typing` | whether the player is typing anywhere just now |
| `Reach.Field / Method / Call<T>` | the game's non-public members, looked up once; missing ones are reported in the log once and come back as nothing, so a mod can go without instead of failing every frame |
| `Kit.Log(who, text)` | a line in the game's log with the mod's name in front |
| `Lens.Best`, `Look` | the lens (see [The lens](The-lens)): `Lens.Best?.Use(camera, look)` every frame while it is wanted, `Off()` when it is not |
| `Film.Ask`, `Grade` | the film (see [The film](The-film)): `Film.Ask("My mod", grade)` every frame while it is wanted |
| `Engines.Burns(engine, partName)` | what a rocket engine is taken as burning (`Fuel`: kerosene, hydrogen, methane, storable, solid, mono, reactor, or none for jets, ion engines and anything unknown): by a config's `ENGINE_FLAMES { ENGINE { part = ...; flame = ... } }`, else by its propellants and, for the game's one rocket fuel, by which engine it is |
| `Engines.Mouth(part, nozzle, all, guess, out radius, out rim)` | where the mouth of one nozzle really is (`rim` metres along `nozzle.forward` from its thrust transform, which is not at the bell's rim) and how wide, measured from the part's own model; `Engines.Guess(engine, share)` is a radius from the thrust where it cannot be measured |
| `Engines.Running(engine)` | how hard it is burning, 0 to 1: how much it burns of what it could, not how hard it pushes (a vacuum engine in thick air pushes little and burns as much as ever) |
| `Engines.Flame(fuel, radius)` | how long such a nozzle's flame is at full burn in thick air, metres |
| `Listing.All`, `Listed` | every mod installed, as the list shows it: name, version, maker, addresses, needs, folders, libraries |
| `Meter.Best`, `Meter.Loaded` | what each mod costs (see [What each mod costs](What-each-mod-costs)) |
| `Motion.Now`, `CarryWith(vessel, point)`, `TurnWith(vessel, rotation)`, `AheadOf(vessel)`, `FrameAhead`, `RideWithFrame(transform)`, `KeepCamera()` | where Smooth Running draws each frame at its own moment: between the game's physics steps every craft in physics, and the camera, is carried on to where it has got to, just before the cameras draw, and put back after. A thing your mod places riding with a craft from the craft's physics position (its root part, its centre of mass) during drawing is drawn where `CarryWith` puts it, or it falls behind by up to a step's travel; one hung from a part's model rides along by itself. Something moved every frame that goes with the game's moving frame and not with the world is carried by `FrameAhead` if given once to `RideWithFrame`; a camera your mod holds still in the world is left so after `KeepCamera()` each frame. Outside drawing nothing is carried and every call gives back what it is given. Used by Volumetric Explosions (flames and young smoke), Fragmentation (its bits) and Cinema Camera (its camera standing on the ground) |
| `new Readback(width, height, floats)`, `Ask(picture, x, y, w, h, tag)`, `Take(out tag)`, `Bytes`, `Pixel(i)`, `Later`, `Way`, `Free()` | a small picture read back from the graphics card without the game waiting for it: by Unity's asynchronous read where the card has one (Direct3D, Metal), on OpenGL by Volumetric Explosions' library when it is installed, else at once as `ReadPixels` reads (then `Later` is false: ask only as often as you must). `Ask` is cheap where reads come back later; `Take` says when an answer has come back (a few frames on), with the `tag` given to its `Ask`. Up to 64 KB a read, eight such reads at once in the library. A read at once waits for the card to finish everything it was given (measured: 7-8 ms a frame on the whole, 35 ms at worst, every fourth frame) |
| `Water.HeightAt(world)`, `Water.Depth(body, world)`, `Water.Provider` (`IWater`) | where the water stands, for every mod: a sea mod with waves of its own sets itself as `Provider` (Natural Ocean does), and the others ask here (a splash, a wreck sinking, drops off a wave): its waves where it draws them, the game's own flat sea where none is installed |
| `mod.Faster(setting, value)` | what one of your settings is to be when the player presses "Set for speed" on Keystone's page (as the setting writes it to its file: `"False"`, `"lower"`, `"0.6"`): only for what costs the most and loses the least |
| `Names.Of(object)`, `Names.Is(camera, name)`, `Names.CameraNamed(name)` | an object's name and the cameras by name without garbage: Unity makes a new string each time a name is asked for and a new array each time `Camera.allCameras` is, which in every camera's callbacks every frame adds up for the collector; here each name is asked once and kept (a name changed later is not seen) |
| `Weather.At(body, lat, lon, ut)`, `Wind`, `Cloud`, `Cells`, `Shade`, `Flashed`, `Recent` | the weather, as a weather mod (`Weather.Provider`) says it is: the clouds in three layers (kind, cover, base, top, how wet), rain, snow, storms, fog, dust, how far one can see, the wind and its gusts, the storm cells near a place, the pattern of the clouds at a point, how the clouds dim the sun and the sky (`WeatherShade`: the sun's direct light that gets through, the sky's light against a clear sky's, how grey it is, and `SunDimmed`, set where the weather mod dims the sun itself as it draws clouds of its own, so that a light mod counts the dimming but does not apply it twice), and each flash of lightning. Any thread may ask; with no weather mod installed every answer is a still, clear day |
| `Sounds.Get(mod, name, then)`, `Stream`, `Ready`, `Names`, `Has` | recorded sounds a mod carries in one packed file of its own, `PluginData/sounds.pack` (made by the workspace's `tools/sounds/pack.py`), for recordings whose licence lets a mod play them but not hand them out as sound files. Each is read when first asked for, one a frame (Unity unpacks a sound on the game's thread as it hands it over, about half a millisecond for each second of it), handed to `then` when it is in, and kept for the rest of the game; `Ready` gives it once it is in. `Stream` is for a long loop that one source plays at a time (rain all round, the sea): kept packed and unpacked as it plays, read in about 2 ms; a second source starting the same one stops the first. With no pack, `then(null)`: the mod plays its own |
| `new Sheet(title, width, height, draw)`, `Open`, `Shade`, `Closed` | (0, 10) a window of the mod's own beside Keystone's, for more than a page holds: drawn as Keystone's is (the game's look, at the size the player has set for its interface, darker behind as `Shade` says), carried by its top edge, kept on the screen, with a close mark; while the pointer is over it a click or the wheel is for it, not the camera. It goes with the scene it was opened in. `draw` is given the room inside, from 0, 0, to draw in with GUI or GUILayout. Natural Weather's weather centre is one |
