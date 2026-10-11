# Which systems it works on

The window, its list of mods, the settings files, the keys, looking online (Unity's own web requests) and
the costs page are plain C# with nothing in them that belongs to one system. The lens is the one part that
differs from system to system: see [The lens](The-lens).

| System | |
| --- | --- |
| Mac | Made and tried here (KSP 1.12.5, OpenGL). |
| Windows | Tried on Windows 11 (KSP 1.12.5, Direct3D 11, 2026-10-09): the window opens with Alt-K, lists every mod installed (its own with their pages, the others with their folders) and the game's expansions; settings changed on a page were kept across a restart; the lens drew through its Direct3D shader. With the game started on OpenGL (`-force-glcore`, 2026-10-10) it took its OpenGL lens instead, as on a Mac (the log: `has a lens of its own`). On 2026-10-10, with HarmonyKSP and TUFX installed: the costs page (at the space centre a frame took 5.6 ms, the mods' own work 0.52 ms of it, TUFX 0.25 and Natural Light 0.11 the most; 193 methods of 19 mods timed, none failed), the film through `KeystoneTUFX` (Natural Light's film look and Impact Frames' inked frames), looking online ("looked at 5 mods ... 1 newer version"), and a key changed on a mod's page (Mission Music's next track, to Alt-N, and back with Defaults); the lens again on OpenGL after its bundle was packed with explicit texture locations. Later that day: `Lens.Best` going over to TUFX's lens where its own was missing (the release build started with `lens-windows.bundle` taken out: the log said `no lens of its own: Keystone's lens shader for Direct3D11 (...lens-windows.bundle) is missing`, and Cinema Camera's page "The blur, the smear and the grain are being done by TUFX"); and the settings file of a mod held open with no sharing by another program for 4 s as it was to be written: it failed twice ("Sharing violation ... (trying again)") and was written once free. Before, one failed write was not tried again. |
| Linux | **Never run.** |

The costs page needs the Harmony mod (HarmonyKSP), through Keystone's companion `KeystoneHarmony.dll`,
which the game loads only where Harmony is installed. Harmony itself works on every system the game runs on.
