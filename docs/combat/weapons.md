# Weapons

!!! abstract "Quick facts"
    - All guns are **WeaponCore** weapons: WitM's own guns, plus period weapon packs for naval and ground guns.
    - Machine guns and 20 mm guns count as **basic weapons** on your [Ship Core](ship-cores.md#weapon-limits).
    - Some guns cost **Military** or **Advanced Military Components** to build.
    - Out-of-period weapons are hidden from the build menu.

## Where the guns come from

| Domain | From |
|---|---|
| Aircraft guns, turrets, bombs, torpedoes | WitM Block Weapons |
| Naval guns | Fletcher Armaments, Terran Titans WW2 Weapons Pack, and the Strasbourg's 130 mm quad |
| Ground guns | Yakobe's Machinations, KONTAKT Ground Systems |
| Hand weapons | WitM Hand Weapons: Lee-Enfield, Carcano, MAB 38A, MAS-38, Boys anti-tank rifle, and PIAT |

## WitM guns

| Gun | Fire rate | Muzzle speed | Notes | Special components |
|---|---|---|---|---|
| Fixed MG, 7.7 mm | 900 rounds/min | 730 m/s | Fires straight ahead; regular and offset | – |
| Fixed HMG, 12.7 mm | 600 rounds/min | 760 m/s | Fires straight ahead; regular and offset | – |
| Glazed turret, 7.5 to 7.92 mm | 900 rounds/min | 730 m/s | Manned plane turret under a glass dome | – |
| Glazed turret, 12.7 mm | 600 rounds/min | 760 m/s | As above; holds 8 L of ammo | 2 Military |
| Open tail-gun turret, 7.5 to 7.92 mm | 900 rounds/min | 730 m/s | Manned open mount, low or high | – |
| Open tail-gun turret, 12.7 mm | 600 rounds/min | 760 m/s | As above; holds 8 L of ammo | 2 Military |
| Twin versions of the glazed and open turrets | Twice the single gun | As the single gun | Hold twice the ammo; count as 2 turrets on your core | 2 Military (MG), 4 Military (HMG) |
| Twin Breda 38 | 800 rounds/min | 730 m/s | Twin machine gun in a hull ball mount; fires by itself out to 200 m | – |
| Breda 20/65 cannon | 240 rounds/min | – | 20 mm fixed gun | 1 Military |
| Breda 20/65 AA mount | 240 rounds/min | – | Anti-aircraft, fires by itself out to 1,400 m; only the Armored Car core may carry it | 1 Military |
| Puteaux SA 18 | 18 rounds/min | – | 37 mm fixed gun; a vehicle version arms the Renault R35 | 1 Military |
| Breda 37/54 | 120 rounds/min | 800 to 820 m/s | 37 mm fixed gun, high explosive or armor-piercing | 4 Military |
| 130 mm/45 Mle 1932 quad | 120 rounds/min | – | The Strasbourg's secondary battery | 14 Advanced Military |

Manned turrets have no AI: a player sits in them and aims.

## Machine gun and 20 mm rounds

Every machine gun and heavy machine gun loads a mixed belt that fires tracer, ball, and incendiary rounds in turn:

| Round | What it does |
|---|---|
| Tracer | The base damage |
| Ball | Hits 20% harder than the tracer |
| Incendiary | Hits like the tracer, plus a small burst of half as much again inside the block it hits |

A second belt, **All-Tracer**, is in the gun's ammo list in the terminal. It is easier to aim with and does less
damage than the mixed belt. It uses the same magazines.

Machine gun and heavy machine gun rounds fly up to **3 km**, and 20 mm rounds up to **5 km**. Machine gun rounds do full
damage to 400 m, falling to 80% from 800 m. Heavy machine gun rounds (12.7 mm) do full damage to 800 m, falling to
70% from about 1,160 m. These are how far a round flies, not how far a gun fires by itself.

## Ship guns

Ship guns scatter two to three times as wide as their packs set them, at every target, so ship duels last longer and
planes live longer near a fleet.

Shells of 57 mm and up arc over the horizon and reach the gun's full range. They fly as a red streak with dark smoke:

| Caliber | Shell speed |
|---|---|
| 57 to 130 mm | 760 to 900 m/s |
| 138 to 203 mm | 650 m/s |
| 250 mm and up | 500 m/s |

The biggest shells fly for 9 to 10 seconds at full range, so lead your target. Anti-air shells fly fast and flat.

## Bombs and torpedoes

| Rack | Holds | Counts as, in your core's Special limit | Reload |
|---|---|---|---|
| 250 lb Dual Bomb Rack | Two 250 lb HE bombs | 1 | 30 s |
| 500 lb Bomb Rack | One 500 lb bomb, HE or AP | 1 | 45 s |
| 1000 lb Bomb Rack | One 1,000 lb bomb, HE or AP | 2 | 60 s |
| Torpedo Rack | One torpedo | 2 | 60 s |

HE (high explosive) breaks light armor and unarmored targets. AP (armor-piercing) goes through heavy armor. A direct
hit on a flat large-grid deck of full armor blocks does about this:

| Bomb | Light armor | Heavy armor |
|---|---|---|
| 250 HE | No block broken; a 3 x 3 patch badly damaged | Little damage |
| 500 HE | 5 blocks broken in a plus shape; the corners nearly gone | No hole |
| 1,000 HE | A 3 x 3 patch broken; the layer below and the blocks around badly damaged | No hole |
| 500 AP | 1 wide, 3 deep | 1 wide, 2 deep |
| 1,000 AP | 3 layers deep, widest (3 x 3) at the bottom | 1 wide, 3 deep |

Real decks have slopes, half blocks, and thin parts, so bombs break more there, and a second hit in the same hole does
much more. These figures come from the weapon files and test-rig runs, not from play.

Bombs need about 1.2 m of fall to arm.

**Plane torpedo:** drop it flying level, 10 to 100 m above the water, and lead the ship. It arms after 150 m in the
water and runs up to 4 km. It steers a little towards the ship you select on the WeaponCore HUD, and runs straight if
you select none.

**Ship torpedoes** use the same torpedo. It runs 2 m deep for up to 5 km.

| Launcher | Reload | Special limit | Aiming |
|---|---|---|---|
| Single submerged tube | 60 s | 1 | Fixed: aim the boat, less than 40 m deep |
| Triple deck tubes | 90 s | 2 | By hand from any seat: the tubes follow your view |
| Quintuple deck tubes | 120 s | 3 | By hand from any seat: the tubes follow your view |

A left click fires the deck tubes along with your guns. To stop that, set the launcher's **Trigger Mode** to **Key Fire
(Shoot Once)** and put its Shoot action on your toolbar.

## Hand weapons

All are built in an assembler.

| Weapon | Magazine | Damage, body / head | Range |
|---|---|---|---|
| Lee-Enfield, Carcano | 8 | 80 / 100 | 1,500 m |
| Beretta MAB 38A | 30 | 20 / 25 | 600 m |
| MAS-38 | 30 | 20 / 25 | 450 m |
| Boys anti-tank rifle | 5 | 150 / 200 | 1,800 m |
| PIAT | 1 bomb | Explosive, for vehicles | About 100 m; aim high |

## Tech costs

The Framework adds special components to strong blocks, so progression runs through salvage:

- **Basic weapons:** machine guns up to 8 mm cost only basic components. The Breda 20/65 costs 1 Military Component.
  Larger anti-aircraft mounts cost 1 to 4.
- **Weapons:** the lighter guns cost Military Components, the strongest Advanced Military Components.
- **Ammunition:** the heaviest naval shells need **Salvaged Ordnance**.

See [Salvage and Special Components](../economy/salvage.md) for how to make them.

## Things worth knowing

- If you control a turret and clicking does nothing, your middle mouse button is probably not bound to anything. Type
  `/wc remap mouse` and press a side mouse button the game already uses, or bind any action to the middle button under
  Options > Controls. Then leave the turret and take control again.
- Tank main guns (the YtD CC54-38, the SC20-37, the SHA Sh.37) also target soldiers on foot.
- Fixed plane guns fire straight ahead in Mouse Control mode with the cockpit's fire button.
- NPC turrets run WeaponCore's own AI.
