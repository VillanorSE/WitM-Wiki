# Chat Commands

!!! abstract "Quick facts"
    - WitM's own commands start with `/`. The ones you need first: `/alliance` (pick a side), `/contracts` (paid jobs),
      and `/launch` (turn a deed into a vehicle).
    - The `=` key opens the war map, with contracts and settings.
    - Server commands start with `!`: fix a stuck ship, claim your vote reward, list your grids, and more.

## The war map key

Press `=` to open the war map. Its tabs are Map, Contracts, War Score, Settings, and Start Here. On the map, `T` shows or hides
territories. Change the key with `/map key`.

## Sides

| Command | Who | What it does |
|---|---|---|
| `/alliance GRAY` | Faction founder or leader | Ally your faction with Gray (Italy); Green becomes your enemy. Once per faction. |
| `/alliance GREEN` | Faction founder or leader | Ally your faction with Green (France); Gray becomes your enemy. |
| `/alliance status` | Anyone in a faction | Show your faction's and your own reputation with each side. |
| `/alliance list` | Anyone | Show the factions you can ally with. |
| `/alliance help` | Anyone | Show the alliance commands. |

## Contracts and score

Contracts are not yet tested in game from start to finish.

| Command | What it does |
|---|---|
| `/contracts` | Open the Contracts tab of the war map. |
| `/contracts text` | Show the same list as plain text, with a number for each job. |
| `/contracts take <number>` | Accept the job with that number. `/contracts accept <number>` does the same and reopens the list. |
| `/deliver` | Hand in a cargo or Spanish contract at its site. |
| `/score` | Show the Campaign Scoreboard. |

 See [Contracts](fighting-the-war.md#contracts).

## Map

| Command | What it does |
|---|---|
| `/map` | Say which key opens the map, and how to change it. |
| `/map key <name>` | Change the map key, for example `/map key M` or `/map key F10`. |
| `/map style <1-3>` | Change how territories look on the map. |

## Vehicles, planes, and ships

| Command | What it does |
|---|---|
| `/launch` | Carry a vehicle deed to the vehicle store of an installation your side holds, stand within 150 m, and type this. The vehicle appears and the deed is used up. |
| `/launch <name>` | The same, when you carry several deeds. |
| `/assist` or `/assist status` | Show whether Flight Assist is on for you, with a short report on your plane. |
| `/assist on` | Turn Flight Assist on for yourself. To turn it off, use the Settings tab of the war map. |
| `/assist log` | Write a flight log (above 100 m/s) to the game log, for reporting problems. |
| `/keel` or `/keel status` | Show the ship handling settings and, at the helm, how your ship's keel is working. |

 `/flightassist` works the same as `/assist`. Flight Assist is
explained on [Building](../economy/building.md#flight-assist).

## Faction grids

| Command | Who | What it does |
|---|---|---|
| `/claim` | Faction founder or leader | Take over the grid of another member of your faction, even while they are offline. Sit in it, or look at it from within 100 m, type `/claim`, and type it again within 30 seconds to confirm. |

The grid becomes yours and is shared with your faction. Parts on its rotors, pistons, and hinges come with it; grids
docked by a connector don't. `/claim` is refused if any block belongs to someone outside your faction, NPCs included.

## Server commands

The server runs three plugins with commands for players. Type them in chat.

| Command | What it does |
|---|---|
| `!fixship` | Fix the stuck ship you are looking at: the server stops it and puts it back in place. Works on grids you own most of. |
| `!fixship <name>` | The same, for a ship you name. |
| `!reward` | Claim your reward after voting for the server. |
| `!grids list` | List the grids you own at least half of. |
| `!motd` | Show the server's message of the day. |
| `!w <player>` | Send a private message to another player. |
| `!entities refresh` | Reload the grids and objects around you, if something looks out of sync. |
| `!vote <name>` | Start a vote the server has set up. `!yes` and `!no` cast your vote; `!vote cancel` stops it. |

`!fixship` fails while a connector or landing gear is locked, or while anyone is sitting in a seat or cryo pod on the
ship. Unlock and get everyone out first. It has a cooldown between uses.

The mods underneath (MES, Ship Core, WeaponCore, Water Mod) have their own commands; see their Workshop pages.
