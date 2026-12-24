# Ship Cores and Block Limits

!!! abstract "Quick facts"
    - Every grid you build needs a **Ship Core**. The core sets its block count, PCU, dry mass, top speed, and how
      many of each functional block it may carry.
    - Utility cores, the Base, the Miner, Armored Car, Fighter, and Corvette cores cost only basic components.
      The rest need [special components](../economy/salvage.md).
    - Over the mass cap the grid is slowed and penalised; blocks over a limit don't work.
    - Some cores are capped per player and per faction (a carrier: 1 per player, 3 per faction).

!!! warning "These are the launch values (26 December)"
    Build to the numbers on this page. The mods on the Workshop today still enforce older ones.

    **Ships: more blocks and PCU** (today → from launch)

    | Core | Max blocks | Max PCU |
    |---|---|---|
    | Naval Utility | 4,000 → 4,600 | 15,000 → 20,000 |
    | Corvette | 650 → 750 | 4,000 → 5,000 |
    | Destroyer | 1,500 → 1,725 | 8,000 → 9,000 |
    | Cruiser | 4,500 → 5,200 | 21,000 → 23,000 |
    | Heavy Cruiser | 5,000 → 5,750 | 21,000 → 25,000 |
    | Battleship | 8,500 → 9,800 | 27,500 → 35,000 |
    | Carrier | 9,250 → 10,600 | 29,000 → 35,000 |

    **Torpedoes:** today a Corvette may carry no Special weapons; from launch it may carry 2. The quintuple launcher
    rises from 1 Special point to 3. The triple stays at 2 and a single tube at 1. The Torpedo Rack arrives at launch
    and is not yet tested in game.

    **O2/H2 generators:** today no core limits them. From launch every core does; see
    [Propulsion and other blocks](#propulsion-and-other-blocks).

    **Planes**

    - Fighter: max blocks 300 → 450, max PCU 2,500 → 3,500, max dry mass 7.5 t → 8.5 t.
    - Max PCU also rises for the Recon and Attacker (4,000 → 4,500) and the Bomber (5,000 → 5,500).
    - The Recon's forced broadcast range falls from 1,500 m to 500 m.
    - The Plane Utility loses its speed boost.

The cores come from the Ship Core Framework mod; War in the Mediterranean supplies its own set. Place the core block
on your grid and it shows, on its HUD and terminal, how close you are to each limit.

## Cores at a glance

Top speed is the cap for that class of grid. Max dry mass counts the build components of every block, not cargo,
ammo, or fuel, so it works as an **armour budget**: you choose between thick plate and more guns.

<!-- table:cores -->

| Core | Max blocks | Max PCU | Max dry mass | Top speed | Per player / faction | Special components to build |
|---|---|---|---|---|---|---|
| Ground Utility | 1,500 | 6,000 | 80.0 t | 45 m/s | – / – | Basic only |
| Armored Car | 400 | 2,500 | 21.0 t | 45 m/s | – / – | Basic only |
| Light Tank | 400 | 3,000 | 24.5 t | 35 m/s | – / – | 2 Military |
| Medium Tank | 500 | 3,500 | 45.3 t | 30 m/s | 10 / 20 | 4 Military |
| Heavy Tank | 650 | 4,500 | 80.5 t | 25 m/s | 5 / 10 | 4 Advanced Military |
| Plane Utility | 3,000 | 12,000 | 100.0 t | 90 m/s | – / – | Basic only |
| Fighter | 450 | 3,500 | 8.5 t | 147 m/s | 10 / 40 | Basic only |
| Recon | 600 | 4,500 | 11.0 t | 135 m/s | 2 / 8 | 1 Military |
| Attacker | 600 | 4,500 | 12.8 t | 121 m/s | 6 / 20 | 2 Military |
| Bomber | 800 | 5,500 | 22.0 t | 118 m/s | 4 / 12 | 4 Advanced Military |
| Naval Utility | 4,600 | 20,000 | 1,000.0 t | 18 m/s | – / – | Basic only |
| Corvette | 750 | 5,000 | 218.0 t | 22 m/s | 3 / 15 | Basic only |
| Destroyer | 1,725 | 9,000 | 890.0 t | 45 m/s | 3 / 15 | 40 Military |
| Cruiser | 5,200 | 23,000 | 1,530.0 t | 44 m/s | 3 / 10 | 20 Advanced Military |
| Heavy Cruiser | 5,750 | 25,000 | 2,500.0 t | 44 m/s | 2 / 6 | 30 Advanced Military |
| Battleship | 9,800 | 35,000 | 4,000.0 t | 39 m/s | 2 / 5 | 40 Advanced Military |
| Carrier | 10,600 | 35,000 | 4,070.0 t | 34 m/s | 1 / 3 | 50 Advanced Military |
| Base | 6,000 | 20,000 | – | static | – / 2 | Basic only |
| Outpost | 1,200 | 6,000 | – | static | – / 8 | 4 Industrial |
| Miner | 100 | 1,500 | – | static | – / 16 | Basic only |

<!-- /table -->

**Battleships** depend on the size of your faction: every faction may have 2, and from 3 members on it may have 1 per
member, up to 5. You must be in a faction to have one.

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
**Turrets** caps manned plane turrets. The core's terminal lists which blocks fall in each group.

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
| Attacker | 8 | 2 | – | – | – | 4 | 2 | 0 |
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
| Plane Utility | 5 | 2 | 1 | 2 | – | 2 | 0 | – | 2 | 0 | 0 |
| Fighter | 3 | 1 | 0 | 2 | – | 0 | 0 | – | 0 | 0 | 0 |
| Recon | 3 | 1 | 0 | 2 | – | 0 | 0 | – | 0 | 0 | 1 |
| Attacker | 3 | 1 | 1 | 2 | – | 0 | 0 | – | 0 | 0 | 0 |
| Bomber | 5 | 2 | 1 | 2 | 1 | 0 | 0 | – | 0 | 0 | 0 |
| Naval Utility | 0 | 4 | 4 | 2 | 3 | 8 | 8 | 4 | 10 | 4 | 0 |
| Corvette | 0 | 1 | 1 | 2 | 1 | 2 | 0 | 3 | 1 | 1 | 0 |
| Destroyer | 0 | 2 | 3 | 4 | 1 | 1 | 0 | 4 | 1 | 1 | 0 |
| Cruiser | 0 | 2 | 4 | 4 | 1 | 1 | 0 | 6 | 1 | 1 | 0 |
| Heavy Cruiser | 0 | 2 | 4 | 4 | 1 | 1 | 0 | 7 | 1 | 1 | 0 |
| Battleship | 0 | 2 | 4 | 5 | 1 | 1 | 0 | 7 | 1 | 3 | 0 |
| Carrier | 0 | 2 | 4 | 4 | 4 | 1 | 0 | 7 | 1 | 5 | 0 |
| Base | 0 | 6 | 4 | 0 | 3 | 12 | 6 | – | 10 | 8 | 0 |
| Outpost | 0 | 2 | 2 | 0 | 3 | 4 | 2 | – | 4 | 2 | 0 |
| Miner | 0 | 2 | 0 | 0 | 0 | 0 | 0 | – | 4 | 0 | 0 |

<!-- /table -->

Naval cores may carry no navigation computers.

– means the core sets no limit for that block. 0 means it may carry none.

## Siege drives and safe zones

The Heavy Cruiser, Battleship, Carrier, and Outpost cores may carry one **siege drive**. Only the Base core may carry a
**safe zone** (fixed 200 m radius, no Zone Chips to build or run; a siege still costs chips).

## Speeds in this world

The world speed cap is 150 m/s (Relative Top Speed mod). Each core sets its own share of that. Ground cores are set
by role, lighter being faster; naval cores follow the historical speed of their class. NPC planes fly a little slower
than yours. Planes lose speed quickly without thrust, because world drag is high.
