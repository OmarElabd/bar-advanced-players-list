# Advanced Players List

A player list widget for [Beyond All Reason](https://www.beyondallreason.info/), by OmarElabd. It is a modified copy of BAR's built-in **AdvPlayersList** by Marmoth, spiced up by Floris ([original source](https://github.com/beyond-all-reason/Beyond-All-Reason/blob/master/luaui/Widgets/gui_advplayerslist.lua)).

It takes the place of the built-in list: while it's on, the game switches the built-in one off, and switches it back on if you remove this widget.

## Changes from the built-in list

- **Teammates' factions during placement.** Before the game starts, each teammate's row shows the faction they've picked and updates as they switch. Their ready state is still shown, as a small dot on the icon: green means ready, orange means start point placed, red means not ready. Enemies keep the plain ready icon, because the game doesn't share their pick.
- **Enemy factions once scouted.** The game only shares a team's faction with its allies, so enemies start as `?`. Their faction is filled in from the first of their units you see, and corrected if you later see their commander.
- **Faction and OS columns on by default.** The built-in list hides both.
- **Settings carried over.** The first time it loads, it brings over the settings saved for the built-in list, such as columns and size.

## Settings

All of these are under **Settings → Plugin → Advanced Players List**, on by default, and saved between games:

- **Faction column:** show or hide the faction icons.
- **Teammates' factions during placement:** show teammates' picks before the game starts.
- **Show scouted enemy factions:** fill in enemy factions as they're scouted. When this is off, enemies stay `?`.

The player-list options in the main Settings menu (columns, size and so on) work as before.

## Install

Copy `gui_advanced_players_list.lua` into `Beyond-All-Reason/data/LuaUI/Widgets/`, then start a game or run `/luaui reload`.

This is a separate copy, so it won't pick up later changes BAR makes to the built-in list.

## License

GNU GPL v2 or later, the same as the original widget. See [LICENSE](LICENSE).
