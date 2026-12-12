# REPOBlacklist

REPOBlacklist is a BepInEx 5 plugin for R.E.P.O. by Mentalize. The host picks shop items, valuables and enemies
that never spawn, in an in-game menu (F3). The list is one JSON file shared by every save on the install.
`README.md` explains how each hook works; keep it true when the code changes.

## Parts

- `src/Plugin.cs`: plugin entry, config key, store and hook setup.
- `src/BlacklistFilter.cs`: the Harmony hooks on the game's spawn methods.
- `src/BlacklistStore.cs`: reads and writes `BepInEx/config/REPOBlacklist.json`.
- `src/BlacklistUI.cs`, `src/GameInput.cs`: the IMGUI menu and the control hold while it is open.
- `tools/make_package.py`: builds the Thunderstore zip in `dist/`.

## Commands

- Build: `dotnet build -c Release` (needs a local game install; pass `-p:REPOPath="<game root>"` if elsewhere).
- Package: `python tools/make_package.py` (builds first; `--no-build` and `--readme-only` exist).
- There are no automated tests. A hook change is checked in the game.

## Rules for every change

1. **Host only.** Every hook returns early unless `SemiFunc.IsMasterClientOrSingleplayer()` is true.
2. **Leave the game's lists alone.** Hooks filter at the spawn methods. Anything taken out of a game list for a
   call is put back after it, as the valuables hook does. Prefixes never skip the game's own code.
3. **Each part installs on its own.** A missing game method goes through `Hook(...)`: it is logged, marked
   failed, and the other parts keep working. No hook may throw into the game; failures go to `ReportOnce`.
4. **Enemy count stays in step.** A dropped enemy pick must lower the level's enemy count (`AmountSetup`
   postfix). Leaving a pick out without that breaks level loading.
5. **The blacklist file is safe.** Writes go to a `.tmp` file and are swapped in. An unreadable file is copied
   to `.bak` before the list starts empty. The JSON keys `items`, `valuables`, `enemies` and the stored asset
   names must stay readable by older and newer versions.
6. **Don't change the plugin GUID** in `Plugin.cs`. It names the config file users already have.
7. **No network traffic of its own.** A modded host must still play with players who lack the mod.
8. **One version.** The version lives only in `version_number` in `manifest.json`; the csproj generates
   `PluginVersion`. A release adds a `CHANGELOG.md` entry.
9. **README markers.** `<!-- github-only:start/end -->` blocks must pair up, and no thunderstore.io link may sit
   outside them; `make_package.py` fails otherwise. The manifest description stays at 250 characters or fewer.

## Working rules

- Never commit to `main`. One topic per branch and pull request.
- A change to which game methods are patched updates the hook table and patch count in `README.md`.
- Keep the menu's game-control hold on the game's own switches. Don't patch Unity input methods again.

## Reviewing a pull request

- Check the change against the rules above first, then look for bugs.
- Name the rule a finding breaks, with the file and line.
- There are no tests here: ask how a hook change was checked in the game.
- Skip style and naming, and problems that were there before the pull request.
