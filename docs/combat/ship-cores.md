# Ship Cores and Block Limits

!!! abstract "Quick facts"
    - Every grid you build needs a **Ship Core**. The core sets its block count, PCU, dry mass, top speed, and how
      many of each functional block it may carry.
    - Utility cores, the Base, the Miner, Armored Car, Fighter, and Corvette cores cost only basic components.
      The rest need [special components](../economy/salvage.md).
    - Over the mass cap the grid is slowed and penalised; blocks over a limit don't work.
    - Some cores are capped per player and per faction (a carrier: 1 per player, 3 per faction).
    - Two [upgrade modules](#upgrade-modules) raise the limits of the Bomber and Recon cores.

The cores come from the Ship Core Framework mod; War in the Mediterranean supplies its own set. Place the core block
on your grid and it shows, on its HUD and terminal, how close you are to each limit.

The five plane cores (Fighter, Attacker, Recon, Bomber, and Plane Utility) carry a name plate with an arrow on top.
Point the arrow toward the front of the plane.

## Cores at a glance

Top speed is the cap for that class of grid. Max dry mass counts the build components of every block, not cargo,
ammo, or fuel, so it works as an **armour budget**: you choose between thick plate and more guns.

<!-- table:cores -->

| Core | Max blocks | Max PCU | Max dry mass | Top speed | Per player / faction | Special components to build |
|---|---|---|---|---|---|---|
| Ground Utility | 1,600 | 6,000 | 80.0 t | 45 m/s | – / – | Basic only |
| Armored Car | 600 | 2,500 | 21.0 t | 45 m/s | 8 / 20 | Basic only |
| Light Tank | 600 | 3,000 | 24.5 t | 35 m/s | 6 / 18 | 2 Military |
| Medium Tank | 700 | 3,500 | 45.3 t | 30 m/s | 4 / 12 | 4 Military |
| Heavy Tank | 800 | 4,500 | 80.5 t | 25 m/s | 3 / 9 | 4 Advanced Military |
| Plane Utility | 3,000 | 12,000 | 100.0 t | 90 m/s | 3 / 9 | Basic only |
| Fighter | 500 | 3,500 | 8.5 t | 147 m/s | 10 / 20 | Basic only |
| Recon | 700 | 4,500 | 11.0 t | 135 m/s | 2 / 6 | 1 Military |
| Attacker | 750 | 4,500 | 12.8 t | 121 m/s | 4 / 12 | 2 Military |
| Bomber | 950 | 5,500 | 22.0 t | 118 m/s | 3 / 9 | 4 Advanced Military |
| Naval Utility | 4,600 | 20,000 | 1,000.0 t | 18 m/s | 3 / 9 | Basic only |
| Corvette | 900 | 5,000 | 218.0 t | 22 m/s | 3 / 10 | Basic only |
| Destroyer | 1,725 | 9,000 | 890.0 t | 45 m/s | 3 / 8 | 40 Military |
| Cruiser | 5,200 | 23,000 | 1,530.0 t | 44 m/s | 3 / 6 | 20 Advanced Military |
| Heavy Cruiser | 5,750 | 25,000 | 2,500.0 t | 44 m/s | 2 / 5 | 30 Advanced Military |
| Battleship | 9,800 | 35,000 | 4,000.0 t | 39 m/s | 2 / 3 | 40 Advanced Military |
| Carrier | 10,600 | 35,000 | 4,070.0 t | 34 m/s | 1 / 3 | 50 Advanced Military |
| Base | 7,000 | 25,000 | – | static | 2 / 2 | Basic only |
| Outpost | 2,000 | 6,000 | – | static | 2 / 8 | 4 Industrial |
| Miner | 100 | 1,500 | – | static | 6 / 16 | Basic only |

<!-- /table -->

**Battleships** depend on the size of your faction: every faction may have 2, and a faction of 3 or more members may
have 3. You must be in a faction to have one.

## Upgrade modules

An upgrade module is a small-grid block that raises the limits of one core. It must touch that core, on any side, and
you may fit one per plane. It works only while built and switched on; lose it and the plane drops back to the core's
normal limits.

### Long Range Recon Module

Fits the **Recon** core. Costs 1 Advanced Military Component.

| Limit | Recon | With the module |
|---|---|---|
| Max blocks | 700 | 900 |
| Max dry mass | 11.0 t | 20.0 t |
| Max PCU | 4,500 | 5,500 |
| Top speed | 135 m/s | about 122 m/s |
| Engines | 2 | 4 |
| Propellers | 2 | 3 |
| Turrets | 1 | 3 |
| Bomb racks (250 or 500 lb) | 0 | 1 |
| Recon cameras | 1 | 2 |
| Batteries | 2 | 3 |
| Plane wheels | 4 | 6 |
| Cargo | 4 | 8 |

Torpedoes and 1,000 lb bombs do not fit.

### Heavy Bomber Module

Fits the **Bomber** core. Costs 2 Advanced Military Components. It is **locked** at the start of Campaign 1: you can't
build it yet.

| Limit | Bomber | With the module |
|---|---|---|
| Max blocks | 950 | 1,650 |
| Max dry mass | 22.0 t | 34.0 t |
| Max PCU | 5,500 | 9,500 |
| Special weapons | 4 | 16 |
| Turrets | 5 | 8 |
| Engines | 4 | 6 |
| Propellers | 3 | 5 |
| Cargo | 10 | 13 |
| Basic weapons (fixed guns) | 3 | 2 |

16 special weapons means 16 racks of 250 or 500 lb bombs, or 8 of 1,000 lb bombs or torpedoes.

## Weapon limits

Guns are counted by calibre class. The classes stack: a Medium limit counts medium *and bigger* guns, and every gun
also counts toward **Weapons**.

| Class | Naval guns | Ground guns |
|---|---|---|
| Weapons (light) | Below 150 mm | Below 54 mm |
| Medium | 150 to 155 mm | 54 to 77 mm |
| Heavy | 203 mm | 84 mm and up |
| Capital | 254 mm and up | |

**Basic weapons** are the lightest guns, machine guns and 20 mm guns, and have their own count. **Special** covers
bomb racks, torpedo racks and tubes, and a few other weapon blocks; a 1,000 lb bomb rack or a torpedo rack counts as 2. A ship's torpedo launcher counts by size: the quintuple mount 3, the triple mount 2, a single tube 1.
**Turrets** caps manned plane turrets; a twin turret counts as 2. The core's terminal lists which blocks fall in each group.

<!-- table:core-weapons -->

| Core | Basic weapons | Weapons | Medium | Heavy | Capital | Special | Turrets | AA mounts |
|---|---|---|---|---|---|---|---|---|
| Ground Utility | 1 | 0 | – | – | – | 0 | 0 | 0 |
| Armored Car | 2 | 1 | 1 | 0 | – | 0 | 0 | 1 |
| Light Tank | 3 | 1 | 0 | 0 | – | 0 | 0 | 0 |
| Medium Tank | 4 | 2 | 2 | 0 | – | 0 | 0 | 0 |
| Heavy Tank | 5 | 3 | 2 | 1 | – | 1 | 0 | 0 |
| Plane Utility | 3 | 0 | – | – | – | 0 | 2 | 0 |
| Fighter | 5 | 1 | – | – | – | 0 | 0 | 0 |
| Recon | 2 | 0 | – | – | – | 0 | 1 | 0 |
| Attacker | 8 | 2 | – | – | – | 2 | 2 | 0 |
| Bomber | 3 | 1 | – | – | – | 4 | 5 | 0 |
| Naval Utility | 6 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| Corvette | 9 | 3 | 0 | 0 | 0 | 2 | 0 | 0 |
| Destroyer | 16 | 6 | 0 | 0 | 0 | 6 | 0 | 0 |
| Cruiser | 20 | 12 | 12 | 0 | 0 | 5 | 0 | 0 |
| Heavy Cruiser | 24 | 20 | 6 | 4 | 0 | 5 | 0 | 0 |
| Battleship | 36 | 24 | 12 | 4 | 4 | 8 | 0 | 0 |
| Carrier | 44 | 20 | 0 | 0 | 0 | 5 | 0 | 0 |
| Base | 24 | 8 | 8 | 2 | 0 | 0 | 0 | 0 |
| Outpost | 8 | 4 | 2 | 1 | 0 | 0 | 0 | 0 |
| Miner | 0 | 0 | – | – | – | 0 | 0 | 0 |

<!-- /table -->

**Turrets** also counts the open tail-gun turrets. **AA mounts** are the small-grid anti-aircraft guns, such as the
Breda 20/65 AA mount. 20 mm guns count as basic weapons.

## Propulsion and other blocks

<!-- table:core-other -->

| Core | Propellers | Engines | Wheels | Gyros | Batteries | Seats | Cargo | Safe zones | Siege drives | O2/H2 generators |
|---|---|---|---|---|---|---|---|---|---|---|
| Ground Utility | 0 | 3 | 10 | 2 | 6 | 12 | 18 | 0 | 0 | 3 |
| Armored Car | 0 | 2 | 6 | 1 | 2 | 3 | 5 | 0 | 0 | 1 |
| Light Tank | 0 | 1 | 14 | 1 | 3 | 3 | 5 | 0 | 0 | 1 |
| Medium Tank | 0 | 2 | 20 | 2 | 4 | 4 | 8 | 0 | 0 | 1 |
| Heavy Tank | 0 | 2 | 24 | 2 | 4 | 5 | 8 | 0 | 0 | 1 |
| Plane Utility | 4 | 6 | 0 | 1 | 8 | 10 | 21 | 0 | 0 | 3 |
| Fighter | 2 | 2 | 0 | 1 | 2 | 2 | 6 | 0 | 0 | 1 |
| Recon | 2 | 2 | 0 | 1 | 2 | 4 | 4 | 0 | 0 | 1 |
| Attacker | 3 | 4 | 0 | 1 | 3 | 4 | 8 | 0 | 0 | 1 |
| Bomber | 3 | 4 | 0 | 1 | 4 | 5 | 10 | 0 | 0 | 1 |
| Naval Utility | 7 | 16 | 0 | 3 | 8 | – | 15 | 0 | 0 | 2 |
| Corvette | 5 | 2 | 0 | 2 | 2 | – | 4 | 0 | 0 | 2 |
| Destroyer | 6 | 4 | 0 | 3 | 4 | – | 10 | 0 | 0 | 4 |
| Cruiser | 10 | 24 | 0 | 4 | 7 | – | 36 | 0 | 0 | 6 |
| Heavy Cruiser | 10 | 24 | 0 | 5 | 8 | – | 40 | 0 | 1 | 16 |
| Battleship | 10 | 22 | 0 | 7 | 7 | – | 45 | 0 | 1 | 12 |
| Carrier | 10 | 16 | 0 | 5 | 10 | – | 48 | 0 | 1 | 8 |
| Base | 0 | 3 | 0 | – | 8 | – | 24 | 1 | 0 | 8 |
| Outpost | – | 1 | 0 | – | 2 | – | 8 | 0 | 1 | 4 |
| Miner | 0 | 1 | 0 | 0 | 1 | – | 5 | 0 | 0 | 0 |

<!-- /table -->

**Wheels** above means ground-vehicle wheels. Plane wheels are counted below.

## Other block limits

<!-- table:core-more -->

| Core | Plane wheels | Connectors | Medical | Smoke and flares | Pistons | Production | Tools | Air vents | Wind turbines | Grid storage | Recon camera |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Ground Utility | 0 | 2 | 1 | 2 | 3 | 4 | 2 | – | 1 | 0 | 0 |
| Armored Car | 0 | 1 | 1 | 2 | – | 0 | 0 | – | 0 | 0 | 0 |
| Light Tank | 0 | 1 | 1 | 2 | – | 0 | 0 | – | 0 | 0 | 0 |
| Medium Tank | 0 | 1 | 1 | 2 | – | 0 | 0 | – | 0 | 0 | 0 |
| Heavy Tank | 0 | 1 | 2 | 3 | – | 0 | 0 | – | 0 | 0 | 0 |
| Plane Utility | 6 | 2 | 1 | 2 | – | 2 | 0 | – | 2 | 0 | 0 |
| Fighter | 4 | 1 | 0 | 2 | – | 0 | 0 | – | 0 | 0 | 0 |
| Recon | 4 | 1 | 0 | 2 | – | 0 | 0 | – | 0 | 0 | 1 |
| Attacker | 4 | 1 | 1 | 2 | – | 0 | 0 | – | 0 | 0 | 0 |
| Bomber | 6 | 2 | 1 | 2 | 1 | 0 | 0 | – | 0 | 0 | 0 |
| Naval Utility | 0 | 4 | 4 | 2 | 3 | 8 | 8 | 4 | 10 | 2 | 0 |
| Corvette | 0 | 2 | 1 | 2 | 1 | 2 | 0 | 3 | 1 | 1 | 0 |
| Destroyer | 0 | 3 | 3 | 4 | 1 | 1 | 0 | 4 | 1 | 1 | 0 |
| Cruiser | 0 | 5 | 4 | 4 | 1 | 1 | 0 | 6 | 1 | 1 | 0 |
| Heavy Cruiser | 0 | 6 | 4 | 4 | 1 | 1 | 0 | 7 | 1 | 1 | 0 |
| Battleship | 0 | 6 | 4 | 5 | 1 | 1 | 0 | 7 | 1 | 1 | 0 |
| Carrier | 0 | 12 | 4 | 4 | 4 | 1 | 0 | 7 | 1 | 2 | 0 |
| Base | 0 | 6 | 4 | 0 | 3 | 12 | 6 | – | 10 | 3 | 0 |
| Outpost | 0 | 2 | 2 | 0 | 3 | 4 | 2 | – | 4 | 1 | 0 |
| Miner | 0 | 2 | 0 | 0 | 0 | 0 | 0 | – | 4 | 0 | 0 |

<!-- /table -->

**Grid storage** counts Grid Garage blocks. Services Terminals have their own limit and do not use up a garage slot.

Naval cores may carry no navigation computers.

– means the core sets no limit for that block. 0 means it may carry none.

## MnM Projector

The **MnM Projector** builds and repairs a grid with components from connected cargo.

| Core | MnM Projectors |
|---|---|
| Cruiser, Heavy Cruiser, Battleship, Carrier | 1 |
| Base, Outpost | no limit |
| Every other core, and grids without a core | 0 |

Only the large-grid MnM Projector is open to players; the small one is off.

## Siege drives and safe zones

The Heavy Cruiser, Battleship, Carrier, and Outpost cores may carry one **siege drive**. Only the Base core may carry a
**safe zone** (fixed 200 m radius, no Zone Chips to build or run; a siege still costs chips).

## Speeds in this world

The world speed cap is 150 m/s (Relative Top Speed mod). Each core sets its own share of that. Ground cores are set
by role, lighter being faster; naval cores follow the historical speed of their class. NPC planes fly a little slower
than yours. Planes lose speed quickly without thrust, because world drag is high.
