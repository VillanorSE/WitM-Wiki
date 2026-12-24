# Building

!!! abstract "Quick facts"
    - The build menu (G) is sorted into War in the Mediterranean tabs; blocks out of period are hidden.
    - No thrusters or reactors: planes and ships move on propellers, power comes from engines and batteries.
    - Every grid needs a [Ship Core](../combat/ship-cores.md) to work.
    - Player planes get **Flight Assist** by default. Large ships can use the **Ship Control** script.

## The build menu

The G menu is reorganised when the world loads. Tabs, in order:

Ship Cores · Weapons: Naval · Weapons: Ground · Weapons: Air & AA · Armor (4, 12, 25, 50, 75, and 100 mm) ·
Aircraft Parts · Ground Vehicle Parts · Naval Parts · Cockpits & Seats · Engines & Power · Optics & Electronics ·
Logistics · Lights & Doors · Decor & Structure · Production & Utility · Other

All other categories are hidden.

## Block restrictions

Blocks that don't belong in the period are disabled for players by the Block Restrictions mod. NPCs keep them. These
are **defaults**: a server owner can turn any of them back on in the world's Block Restrictions config.

## Radial cowls

Two engine cowls fit nacelles two blocks wide: **Radial Cowl 2x2x2** and **Radial Cowl 2x2x1.5**. Each takes a single
block, the back one, and has no collision.

## Flight Assist

Flight Assist controls your plane's gyros for you. Mouse movement sets a turn rate, the plane rolls into turns, and it
eases back to level when you let go. It works above 30 m/s.

| Setting (cockpit Custom Data, section `[Flight Assist]`) | Default |
|---|---|
| Pitch rate at full mouse (deg per s) | 60 |
| Yaw rate at full mouse (deg per s) | 30 |
| Roll rate at full roll (deg per s) | 100 |
| Roll into turns (0-1, negative reverses) | 0.8 |
| Return to level (0-1) | 0.3 |
| Level dead zone (degrees of bank) | 3 |
| Level fades out by (degrees of bank; 180 always rolls upright) | 150 |
| Max nose angle from flight path (degrees; at most 25) | 25 |
| Assist above speed (m/s; at most 30) | 30 |
| Mouse smoothing (seconds) | 0.08 |

Turn it off or on for yourself in the Settings tab of the war map (`=`). The `/assist off` command works only for a
server admin. WitM planes steer by gyro; Draygo's movable control surfaces are
optional and not used by the scenario's planes.

## Ship handling

Your ship and plane controls are set in the war map (`=`), on the Settings tab.

!!! note "Ships on water (not yet tested by a player)"
    Ships on water go where the bow points. A keel stops most sideways drift, and near 15 degrees between the bow and
    the travel path the ship stops turning further away from it. How fast a ship turns still depends on its rudders,
    gyros, weight, and length. Only a server admin can turn this off.

    Applies to large grids afloat with water propellers or a naval ship core. Planes and other small grids are not
    affected.

## Ship Control

!!! note "For large ships"
    **W/S** step the throttle, **A/D** turn, and the ship holds itself level. The Framework mod now runs the throttle and
    the turning. The ship still needs the **Ship Control** script (2.0 or later) on a Programmable Block: it levels the
    ship and shows the readouts. A ship with an older script keeps
    working as before.

    The throttle setting shows on your HUD (needs the Text HUD API mod, already pulled in), and the throttle lever clicks
    and rings on each step. At Stop the ship brakes to a halt. To let small tilts be, run the script with "deadzone 3"
    (or "deadzone+" / "deadzone-").

    In the Settings tab of the war map you can switch off **W/S** throttle (the keys then give plain thrust) or **A/D**
    turning (the mouse then turns the ship, and A/D push it sideways; not yet tested by a player).

    **A/D** also fire your side thrusters. For docking, run the script with "dock": **A/D** then only strafe, and the
    ship does not turn. Run "dock" again to steer. Docking mode is not yet tested in play.

    Ship rudders (TT Naval Blocks) will only work where a rudder belongs: in the rear 25% of the hull, in the
    water, with open water behind or below. A rudder that fails switches off and says why in its terminal info.

## Respawn trucks

If the Water Mod moves your respawn truck to a safe landing spot, the mod puts its wheels back on. If wheels still
come off, report it.
