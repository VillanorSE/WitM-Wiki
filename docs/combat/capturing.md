# Capturing Vehicles

!!! abstract "Quick facts"
    - **Garages** and **hangars** hold ready-built vehicles behind a light guard. They are the intended way to get a
      good vehicle early.
    - Capture by taking a cockpit or remote control (Hostile Takeover mod).
    - Once you own a controller and no NPC still does, the **whole vehicle** becomes yours, shared with your faction.
    - Hitting garages and hangars never brings a reprisal raid.

## How a capture works

1. Deal with the guard soldiers and any defenders.
2. Take over a cockpit or remote control on the vehicle. Hostile Takeover handles the hacking.
3. When you own a controller and no other player or NPC still holds one on that vehicle, every block on it, subgrids
   included, passes to you, shared with your faction.
4. If the vehicle has a Ship Core, it is rebuilt in place a moment later so the core comes online. Anyone seated is
   put back in their seat.

## What you can capture

| Where | What |
|---|---|
| Hangars | Planes: fighters, attackers, bombers, torpedo bombers, cargo planes. Better types at higher War Levels. |
| Garages | One or two ground vehicles of the current War Level, for example AB41 or Panhard 178 at WL1. |
| Factories | Multiple of a single type of plane or ground vehicle, configured for player use. |
| Vehicle Depots | Ground vehicles in the depot bay, configured for player use. They get replaced periodically.

Captured vehicles are the same designs that are sold in the stores, so they fit their Ship Core's limits as they come. Active NPC grids that are captured are configured a little differently than player variants, so may need some minor modifications to use properly.

## Scripts and ownership

A Programmable Block can't see or use blocks owned by Nobody or by another player, even on its own vehicle. If a
script on a vehicle you took says it can't find a cockpit, thrusters, or gyros, check who owns those blocks and
transfer them to yourself in the terminal.
