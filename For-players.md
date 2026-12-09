# For players

* **Install:** copy the `Keystone` folder into `GameData`, next to the mod that needs it. One copy serves
  every mod that uses it.
* **The window** opens from the keystone button on the game's toolbar, or with the modifier key and K
  (Option-K on a Mac, Alt-K elsewhere), in every scene. The key can be changed on Keystone's own page.
  Drag it by its top edge. While the pointer is over it, a click or the wheel is the window's and does not
  reach the game under it. (Until 0.7.2 the window blinked for as long as it was dragged, and a turn of the
  wheel over it zoomed the camera as well as scrolling the list: both put right, and tried with the pointer.)
* **Its size** (since 0.9.0): the three grey lines in its lower right corner are a grip. Drag them to make the window
  wider (380 to 960 points, and never past the screen's edge) and its list or page taller. Where it is and how large is
  kept in `GameData/Keystone/PluginData/window.cfg` when you let go, and the window opens so the next time; delete that
  file for the size it comes with.

## The list of mods

The window opens on a list of every mod installed in the game.

* **First, the mods with settings here** (Keystone's own family). Each has a switch at its left: it is the
  mod's own on/off setting, the same one as on its page, so a mod switched off here is off everywhere. The
  line under its name says how it is doing, or whether its settings are as installed or how many you have
  changed. **Errors** (since 0.9.0): when a mod's own code logs an error or throws one while the game runs, its row says
  so in red after its version ("an error", "3 errors"), and its hint (hold the pointer over the row) gives the first line
  of the last one; the whole of each is in `KSP.log`. An error is a mod's when its stack passes through that mod's code
  first, or, for the many errors the game logs without a stack, when its line begins with the mod's name in brackets, as
  every mod of the family writes its own ("[Natural Light] ..."). The count starts again with each run of the game.
* **Then every other mod in GameData**, Keystone itself included. For each: its name and version, and the
  line its makers describe it with. Marks after the version: `library` (something other mods are built on),
  `needs ...` (something it depends on is not installed), `did not load` (its library is in GameData but the
  game did not load it: `KSP.log` says why), `made for KSP ...` (its own files say it was made for other
  versions of the game; that is a warning, not a fault), and, if you allow looking online, `newer: ...`.
* **Search** with the box at the top (names, makers, descriptions, folders, and every setting of Keystone's mods by its name or what it says when pointed at: "shadow" finds the settings that have to do with shadows, and the list shows which), or show only the mods **with
  settings**. The line under the box is the game itself and its expansions.
* **By tag** (after 0.11.1, not yet released), beside that line if you use CKAN: the list in CKAN's own categories, the
  tags it gives each mod (graphics, parts, physics, planets and so on). Each is a heading with the number of mods under
  it; click one to shut it or open it. A mod with several tags is under each of them. The tags that say what a mod is
  made of and not what it is about (plugins, configs, libraries) come last, and are shut until you open them; mods CKAN
  did not install are under "No tags" at the end (Keystone's own have theirs all the same). The search finds tags too:
  `#` and a tag, or its first letters, shows the mods with that tag alone (`#graphics`, `#planet`). Each mod's page has
  its tags as buttons, each with how many mods have it: click one for those mods. How you leave the list is kept.
* **Click a mod for its page.** For the mods with settings, their settings (the choices' buttons in as many columns as
  the window has room for, and more or fewer as it is made wider or narrower: after 0.11.1, not yet released; until then
  a window made narrower cut them off at its right edge): hold the pointer over one to
  read what it does at the foot of the window; drag a slider or type a number; click a colour to choose one
  on a gradient; click a key and press the key you want (Esc leaves it as it was, Backspace takes it off).
  `Defaults` puts a page back as installed. For every mod, under that: who made it, its licence, buttons for
  its addresses (its home page, its source, where to report faults; each opens in your web browser), what it
  needs and what needs it, which versions of the game it is made for, whether CKAN installed it, and its
  folders and libraries. `<` and `>` go to the mod before and after it in the list.

What is known of a mod comes from the mod itself and from your computer only: what CKAN wrote down when it
installed it, its tags too (if you use CKAN, its registry is in the game's `CKAN` folder), the mod's `.version` file (the
form KSP-AVC reads), and its libraries. A mod that has none of these is shown with its folder's name.

A mod that is not one of Keystone's cannot be switched off from inside the game: the game loads every mod
when it starts and cannot let one go. To leave one out, take its folder out of `GameData` (or use CKAN)
and start the game again.

## Newer versions

At the foot of the list: **Look for newer versions online**, off as installed. Switched on, while the
window is open and no more than once a day for each mod, Keystone asks each mod's own address for its
newest version, one request at a time: the copy of its `.version` file its makers keep online (the address
in its `.version` file or in CKAN's record), and its releases on GitHub. What is new in a release is said on its
page in a few words, as its makers put them, with **Details** to read the rest on GitHub (after 0.12.0, not yet
released; until then the first lines of its notes stood there). Nothing about you is sent with these requests; the sites see that this computer asked, as with any
web page. What is learnt is kept in `GameData/Keystone/PluginData/online.json`. `Look now` asks again (at
most every ten minutes).

A mod with a newer release on its own GitHub page gets an **Update to ...** button on its page. Pressed, it
fetches that release from the mod's GitHub page and nowhere else, checks that it holds only that mod's own
folders, and puts them in place of the old ones: on Windows when you close the game (the game holds a mod's
library while it runs), elsewhere at once; either way the new version is used from the next start. The old
folders are kept in `Keystone/Replaced` beside GameData, and what they kept in their PluginData (your
settings) is carried over. Nothing is downloaded unless you press it. **Update all** (after 0.11.1, not yet
released), under the head of the list whenever there are such mods, does the same for every one of them, one
after another, and says what it did; one that fails is left as it was and the rest go on. A mod CKAN
installed is left to CKAN, which keeps a record of every file it put in.

**Pre-releases** (after 0.12.0, not yet released): a newer release that its makers marked a pre-release on GitHub, a
test version put out before its release, is shown in the list as `pre-release: ...` and on the mod's page with what is
new in it. It is offered there only: **Try the pre-release** first says that it is a test version and may have bugs, and
only then **Update to the pre-release** fetches it and puts it in, as **Update** does (the version you had is kept in
`Keystone/Replaced`). **Update all** leaves pre-releases out, and a mod CKAN installed gets none from Keystone.

## What each mod costs

At the foot of the list: **What each mod costs**. Its page has a switch, **Measure the game's main
thread**, off until you switch it on. While it is on, every mod's own work is timed, and the page shows,
for each, how many milliseconds of a frame it takes on average over three seconds, as a share of the frame,
and its worst frame; the list shows the same figure beside each mod. Switching it on holds the game still
for a moment while it is set up; it goes off by itself when the window closes, and then nothing of it is
left running. It needs the Harmony mod (HarmonyKSP), which many mods already need; without Harmony the page
says so. [How it is measured, and what it leaves out](What-each-mod-costs).

Under that, with nothing switched on: what each mod loaded through the game from its folder (pictures,
models, sounds) and roughly how much memory that takes.

## Keys

Beside **What each mod costs**: **Keys** (since 0.9.0), a page of every key the mods of the family use: the key, what it
does and whose it is. A key that is also another mod's, or one of the game's own (as you have them in the game's settings,
both the main and the second binding of every control), is marked with whose it also is, and the line under the list says
how many such there are. Click a key to go to its mod's page, where it can be changed. (Each mod's page already warned of a
key the same as another mod's; it now warns of one the same as the game's too.)

## Settings

Kept in `GameData/Keystone/PluginData/<mod>.cfg`, written a second after you change something; Keystone's
own (its key, looking online) in `Keystone.cfg`. Deleting a file there puts that mod back as installed.
(They are kept in `PluginData` because the game does not read that folder as part of its own data, so
saving a setting never makes it, or ModuleManager, rebuild anything at the next start.)

## Every mod at once

On Keystone's own page (the last in the list): **Set for speed** sets each mod's dearest settings to what costs least for
what is lost (the clouds drawn less finely, the sun's shafts off, the seaweed off, rocket smoke not hanging as long; each
mod's page shows what changed, and its Defaults button puts that mod alone back), and **All as installed** puts every mod's
settings back as they come (Keystone's own key and online switch are left as they are).

**Sets of settings** (since 0.9.0), on the same page: type a name and **Keep as a set**, and every mod's settings as they
are now are written to `GameData/Keystone/PluginData/Sets/<name>.cfg`. Each set kept is listed with a **Put back** button,
which sets every mod as the set has it (a mod the set does not have, or a setting it does not name, is left as it is; keys
are never in a set, being this computer's). To try a look and come back to your own, keep yours first. A set file can be
given to someone else: put in their `Sets` folder, it shows in their list within a few seconds. A mod's row, while a newer version
of it is out, also says in its hint what is new in it.

## Simple and Advanced (0.11.0)

A mod with fine details among its settings has two views at the head of its page: **Simple**, the settings most worth
knowing (as installed), and **Advanced**, every one, down to the finest details, each under the setting it refines. In
Simple a line at the foot of the settings says how many more there are. The choice is the same for every mod's page, and
kept; Keystone's own page has it as "Show every setting". Searching finds a fine detail in either view. (Natural Weather
0.7.0 is the first with fine details: how much rain gathers on the camera's glass, how big the drops on it are, how fast it
dries, how many raindrops and flakes fall, and more.)

## Sharing your settings (0.11.0)

On Keystone's own page, under the sets: **Copy a code** makes a code of every mod's settings as they are now (a line of
letters beginning `KS1`, a few hundred long) and copies it, to paste into a message, a forum post or wherever you like. It
holds each mod you have installed, its version, its GitHub address and those of its settings you have changed; your keys
are left out, being this computer's.

Whoever has it copies it and presses **Paste a code**: the code is read from what they copied last (a whole message is
fine: the words and line breaks round the code are passed over), and the page says what using it would do, changing
nothing yet:

* how many of the mods in it are installed here;
* **needed for these settings, and not installed here**: the mods it changes that this game has not got, each with a
  **Get** button that opens that mod's GitHub page (only a plain `owner/name` address is ever opened);
* also in the game it was made in, as installed: mods it has, unchanged, that this game has not got (not needed);
* mods made with other versions than here (a setting your version has not got is left out).

**Use it** keeps your own settings first as a set (named "Mine" and the time, under Sets of settings, to put back with
one click), then sets each mod in the code that is installed here as the code has it, its other settings as installed.
Mods the code has not got are left as they are. **Forget it** changes nothing. Whatever is in a code is only ever read
as settings' values, each kept within its own limits; a value a setting cannot take is passed over. Keystone's own
settings (its key, looking online) are never in a code.
