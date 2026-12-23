# Weapons

!!! abstract "Quick facts"
    - All guns are **WeaponCore** weapons: WitM's own guns, plus period weapon packs for naval and ground guns.
    - Machine guns and 20 mm guns count as **basic weapons** on your [Ship Core](ship-cores.md#weapon-limits).
    - Some guns cost **Military** or **Advanced Military Components** to build.
    - Out-of-period weapons are hidden from the build menu.

!!! warning "Launch values (26 December)"
    Until launch the Workshop mods differ:

    - 7.5 to 7.92 mm machine guns, including the Breda 38, fire slower rounds: 550 m/s (730 m/s at launch).
    - 12.7 mm machine guns: 730 m/s (760 m/s at launch).
    - Bombs do less damage.
    - There is no Torpedo Rack yet. It arrives at launch and is not yet tested in game.

    Don't use guns or bomb mounts from Consty Aircraft Pack - Ordnance: that mod
    [leaves at launch](../reference/mod-list.md#leaving-at-launch).

## Where the guns come from

| Domain | From |
|---|---|
| Aircraft guns, turrets, bombs, torpedoes | WitM Block Weapons |
| Naval guns | Fletcher Armaments, Terran Titans WW2 Weapons Pack, and the Strasbourg's 130 mm quad |
| Ground guns | Yakobe's Machinations, KONTAKT Ground Systems |
| Rifles | WitM Hand Weapons: Lee-Enfield No. 1 Mk III*, Carcano M91/38, and Boys anti-tank rifle |

## WitM guns

| Gun | Fire rate | Muzzle speed | Notes | Special components |
|---|---|---|---|---|
| Fixed MG, 7.7 mm | 900 rounds/min | 730 m/s | Fires straight ahead; regular and offset | – |
| Fixed HMG, 12.7 mm | 600 rounds/min | 760 m/s | Fires straight ahead; regular and offset | – |
| Glazed turret, 7.5 to 7.92 mm | 900 rounds/min | 730 m/s | Manned plane turret under a glass dome | – |
| Glazed turret, 12.7 mm | 600 rounds/min | 760 m/s | As above; holds 8 L of ammo | 2 Military |
| Open tail-gun turret, 7.5 to 7.92 mm | 900 rounds/min | 730 m/s | Manned open mount, low or high | – |
| Open tail-gun turret, 12.7 mm | 600 rounds/min | 760 m/s | As above; holds 8 L of ammo | 2 Military |
| Twin Breda 38 | 800 rounds/min | 730 m/s | Twin machine gun in a hull ball mount; fires by itself out to 200 m | – |
| Breda 20/65 cannon | 240 rounds/min | – | 20 mm fixed gun | 1 Military |
| Breda 20/65 AA mount | 240 rounds/min | – | Anti-aircraft, out to 1,200 m; only the Armored Car core may carry it | 1 Military |
| Puteaux SA 18 | 18 rounds/min | – | 37 mm fixed gun; a vehicle version arms the Renault R35 | 1 Military |
| Breda 37/54 | 120 rounds/min | 800 to 820 m/s | 37 mm fixed gun, high explosive or armor-piercing | 4 Military |
| 130 mm/45 Mle 1932 quad | 120 rounds/min | – | The Strasbourg's secondary battery | 14 Advanced Military |

Manned turrets have no AI: a player sits in them and aims.

## Bombs and torpedoes

| Rack | Holds | Counts as, in your core's Special limit |
|---|---|---|
| 250 lb Dual Bomb Rack | Two 250 lb HE bombs | 1 |
| 500 lb Bomb Rack | One 500 lb bomb, HE or AP | 1 |
| 1000 lb Bomb Rack | One 1,000 lb bomb, HE or AP | 2 |
| Torpedo Rack (at launch, not yet tested) | One torpedo | 2 |

HE (high explosive) breaks light armor and unarmored targets. AP (armor-piercing) goes through heavy armor. A direct
hit on a large-grid deck does about this:

| Bomb | Light armor (wide x deep, blocks) | Heavy armor |
|---|---|---|
| 250 HE | 3 x 1 | No hole; 7 hits on one spot break a block |
| 500 HE | 4 x 3, narrowing at the bottom | No hole; 4 hits |
| 1,000 HE | 4 to 5 x 3 | No hole; 2 hits |
| 500 AP | 1 x 3 | 1 x 2 |
| 1,000 AP | 1 x 5, 3 wide at the bottom | 1 x 3 |

Bombs need about 1.2 m of fall to arm.

## Tech costs

The Framework adds special components to strong blocks, so progression runs through salvage:

- **Basic weapons:** machine guns up to 8 mm cost only basic components. The Breda 20/65 costs 1 Military Component.
  Larger anti-aircraft mounts cost 1 to 4.
- **Weapons:** the lighter guns cost Military Components, the strongest Advanced Military Components.
- **Ammunition:** the heaviest naval shells need **Salvaged Ordnance**.

See [Salvage and Special Components](../economy/salvage.md) for how to make them.

## Things worth knowing

- Tank main guns (the YtD CC54-38, the SC20-37, the SHA Sh.37) also target soldiers on foot.
- Fixed plane guns fire straight ahead in Mouse Control mode with the cockpit's fire button.
- NPC turrets run WeaponCore's own AI.
