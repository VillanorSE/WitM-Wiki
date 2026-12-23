# Fighting the War

!!! abstract "Quick facts"
    - The war is already running when you arrive. Gray and Green NPCs hold installations, sail, fly, and drive inside
      their own territory, whether or not you join in.
    - Almost everything the factions do runs on **supply**. Reduce enemy supply to weaken enemies, and protect friendly supply to grow allies.

| Front | What you'll meet | Details |
|---|---|---|
| Installations | Ports, airfields, depots, factories, garages, hangars, wrecks | [Installations](../encounters/installations.md) |
| Sea | Cargo ships, convoy raiders, warships | [At Sea](../encounters/sea.md) |
| Air | Fighters, attackers, bombers, cargo planes, strikes | [In the Air](../encounters/air.md) |
| Ground | Depot patrols, defenders, truck convoys, bots | [On the Ground](../encounters/ground.md) |

## Installations

The map is anchored by **permanent** sites: 7 ports, 7 airfields, and 6 vehicle depots. None of them can be
destroyed. The ports always belong to their side (Valencia stays neutral), but airfields and depots change hands as
territory moves. Inside each side's territory, temporary sites come and go: factories, garages, hangars, the
Manufactory, and ammo depots.

Some installations start unowned by either faction. These become claimed when a faction's territory expands to cover it. They change hands as territories grow and shrink.

Most installations have armed bot crews and call in defenders when a hostile player gets close. Pick your targets
with that in mind:

- **Garages and hangars** hold one or two vehicles behind a light guard, and attacking them never brings a reprisal.
  They are the easiest way to get a good vehicle early.
- **Factories and ammo depots** are richer targets, but attacking one brings a reprisal raid after you.
- **Wrecks** along the coasts have no crew at all, and they can be salvaged.

More on the [Installations](../encounters/installations.md) page.

## At sea

Cargo ships sail from each side's headquarters (La Spezia, Toulon) to its other ports and unload for
a few minutes when they arrive. Each completed run delivers supply, adds territory points, and pays the side's treasury,
so sinking enemy cargo ships starves their ports.

Escorting your own side's cargo ships is a fight you opt into. Stay within 1 km of one and the enemy starts sending
raiders.

**Warships** spawn inside their side's territory and hold position until something comes within range. The class of warship you will encounter gets bigger as the War Level rises, starting with corvettes and working up to battleships and carriers. Sinking one hits its side hard.

More on the [At Sea](../encounters/sea.md) page.

## In the air

Owned airfields send fighters, attackers, and bombers to roam their side's territory.

**Cargo planes** (Ju 52, F.222) carry supply between airfields, and shooting them down is a cheap way to hurt the
enemy.

Air reprisals and base strikes:

- **Base strikes:** bases inside a side's territory belonging to players at war with that side can be bombed.
- **Reprisals:** attack a factory or ammo depot and a strike comes for you at any War Level.

Both are announced on War News as a headline, so you get a warning. There is no GPS marker.

More on the [In the Air](../encounters/air.md) page.

## On the ground

Ground fighting centers on the **vehicle depots**. Each depot owned by a faction sends a patrol along its roads periodically and sends defenders when a hostile player comes near.

**Truck convoys** drive supply from the ports to their side's airfields and depots. Your own side's columns show on
the Supply Runs LCD with a GPS on the lead truck, so you can escort them. Disable a truck in an enemy column may stop the convoy.

A crippled NPC vehicle stops for good, but its turrets keep firing, so knock out the guns before you walk up.
After that, salvage it or [capture](../combat/capturing.md) it. On foot, expect armed bots guarding most installations.

More on the [On the Ground](../encounters/ground.md) page.

## Contracts

!!! warning "Coming at launch (26 December)"
    Contracts are not yet tested in game from start to finish. Spanish contracts are not in the published mods yet.

Contracts are paid jobs, listed in the Contracts tab of the war map (`=`). Click one, then click Accept. You can also
type `/contracts` to open the tab, or accept at the Contract block of a site that offers the job. War contracts need a side; Spanish contracts are open to everyone.

| Contract | The job | How it pays | Held at once |
|---|---|---|---|
| Cargo | Bring the listed goods to a port, airfield, or depot within 3 hours | Park at the site, then type `/deliver` or finish at its Contract block | 2 |
| Bounty | Disable the marked enemy | Pays when the target is disabled, if your faction did at least a third of the damage | 1 |
| Recon | Photograph the marked target from a plane with a Recon Core and Recon Camera: use Take Photo and hold the target in view for 3 seconds | Pays on the photograph | 1 |
| Spanish | A civilian errand in Spain, without fighting | Hand in at Cartagena's Contract block, or type `/deliver` there | 2 |

## Score

Type `/score` for the Campaign Scoreboard: both sides, the player factions, and the players, with points for combat,
cargo, and recon.

## How it fits together

Supply flows from each headquarters to its ports by **ship**, from ports to airfields and depots by **truck**, and
between airfields by **plane**. Cut any link and the sites downstream run short: a site on Low supply launches no
attacks and its stores charge more. Keep your own side supplied and its stores stay cheap and its territory keeps
growing.

Every first hit on an NPC grid also pushes the points that control War Level up, and it never comes back down. The more everyone fights, the bigger the ships, the larger the flights, and the better the vehicles in the stores.

Read [Territory and War Level](../world/territory-war-level.md) next.
