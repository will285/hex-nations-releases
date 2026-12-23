# Hex Nations: rules and how to play

This page covers alpha release 0.4.0. Numbers may change as the game is balanced.
For what the game is and how to install it, see the [README](README.md).

- [The goal](#the-goal)
- [Your first ten turns](#your-first-ten-turns)
- [Starting a game](#starting-a-game)
- [Charters](#charters)
- [Rival nations](#rival-nations)
- [The map](#the-map)
- [Fog of war and exploring](#fog-of-war-and-exploring)
- [Ruins](#ruins)
- [Resources](#resources)
- [Towns and cities](#towns-and-cities)
- [People settle land](#people-settle-land)
- [Projects](#projects)
- [Claiming land](#claiming-land)
- [Units](#units)
- [Wind and weather](#wind-and-weather)
- [Lantern Paths and trade routes](#lantern-paths-and-trade-routes)
- [Bridges and Sky Docks](#bridges-and-sky-docks)
- [Technology](#technology)
- [Studies](#studies)
- [War](#war)
- [Borders](#borders)
- [Holding land and forts](#holding-land-and-forts)
- [Harpooners](#harpooners)
- [Sieges and conquest](#sieges-and-conquest)
- [Score, medals, and par](#score-medals-and-par)
- [The Daily Island](#the-daily-island)
- [Ending your turn](#ending-your-turn)
- [Undo and the guide](#undo-and-the-guide)
- [Saving](#saving)
- [Controls](#controls)
- [Hints](#hints)

## The goal

Control the number of tiles you chose on the New Game screen (90 in the standard game) before the turn
limit (200 turns) runs out. Tiles you claim with Gold, tiles your towns start with, tiles your people settle,
and the land of towns you take in war all count.

With War on there is a second way to win: be the last nation left (see
[Sieges and conquest](#sieges-and-conquest)).

If the turns run out first, the nation holding the most land wins. An exact tie has no winner, and in a
solo game (no rivals) running out of time means the game ends without a winner.

## Your first ten turns

1. Look over the map and tap a land tile on a good-sized island, then **Found Capital Here**. Meadow and
   Heath nearby feed a growing town; Cloudwood and Crags give Production. Once your capital stands, cloud
   covers everything your nation hasn't seen yet.
2. Tap your capital and **Choose Project**. A Soldier to explore or a Builder to improve your land are good
   first projects; an Orchard is a good first building, because more Food means more people and more land.
3. When your Soldier is ready, select it and tap **Explore**: it heads into the cloud by itself, turn after
   turn, and searches any ruins it stops on.
4. Tap **Tech** and buy your first technology as soon as you have 20 Science.
5. Each person your capital gains settles a free tile for you. Spend spare Gold on tiles ringed in white,
   next to your border, to grow faster.
6. When your capital reaches 3 population, train a **Founder** and walk it at least 5 tiles away to found
   a second town. New towns are the cheapest way to gain land.
7. Press **End Turn**. If it won't let you, it will show you the town or unit that still needs orders.

A first game is guided: a card at the top right names one step at a time (see
[Undo and the guide](#undo-and-the-guide)).

## Starting a game

**New Game** lets you set:

| Choice | Options |
|---|---|
| Nation | Your nation's name |
| Colour | Your nation's colour |
| Map size | Small (26 x 18), Medium (34 x 23), Large (42 x 28), Extra Large (52 x 34) |
| Islands | Small (many islands), Medium, Large (fewer islands) |
| Bridges | Few, Some, Many |
| Win at | 60, 90, 120, 160, or 200 tiles: up to 90 on a Small map, 120 on Medium, 160 on Large, and 200 on Extra Large |
| Turn limit | 150, 200, 300, or none |
| Rivals | None (play solo), or up to 1 rival on a Small map, 2 on Medium, and 3 on Large and Extra Large (1 by default), at a steady or relaxed pace |
| War | On (the default) or Off, peaceful. Only asked when you have rivals: a solo game has no war |
| Charter | None, Stonewrights, Lorekeepers, or Windborn |
| Map seed | Type a seed to replay a map, or press **New Seed** |

The map behind the panel is a live preview: drag it to look around. The same seed and choices always make
the same map. If a seed's map has nowhere to found a capital, the game moves on to the next seed and
tells you. The page remembers your last choices.

Fog of war, ruins, and wind and weather are part of every new game.

The title screen also has the **Daily Island**, one fixed map a day (see [The Daily Island](#the-daily-island)).

## Charters

A charter gives your nation a free first technology and one perk that lasts all game:

| Charter | Starts knowing | Perk |
|---|---|---|
| None | Nothing | No perk |
| Stonewrights | Stonecraft | Town and city centers +1 Production |
| Lorekeepers | Stargazing | Town and city centers +1 Science |
| Windborn | Woodcraft | Units on foot +1 movement |

The free technology counts towards opening the next tiers of the tree. The Tech screen reminds you of your
charter, and **Restart** keeps it. Rivals always have a charter: they take them in turn after yours.

## Rival nations

Rivals are computer nations racing you for the same land. They play by exactly the same rules as you,
with the same commands: they found towns, grow them into cities, research, buy land, explore, and (with
War on) fight. They take the colours you didn't, and names such as Cirrus League and Emberwing Compact.

- **Turns.** Each round you play first, then each rival plays its turn, one move at a time (opening the
  menu pauses them). The turn limit counts rounds.
- **Starting places.** The map is made with a capital site for every nation, spread well apart.
- **Pace.** Steady rivals play as well as they can. Relaxed rivals buy land only while they are behind a
  pace that would win on turn 140, and their land (bought or settled) stops one tile short of the win
  target, so a relaxed rival can never win outright, only by holding the most land when time runs out. At war
  they fight and hold land, but they never start a war or enter a town.
- **Towns** must be more than 4 tiles from any nation's town or city, so land near a rival is
  contested. Land another nation owns can't be claimed.
- **The standings** panel under the top bar shows every nation's land against the target, leader first.
  With War on, tap it to see the list of nations and whether you are at war with each. Tap a rival's town
  to see who holds it.
- **News.** Notifications tell you when a rival founds a town, grows a town into a city, or passes half,
  three quarters, or nine tenths of the target.

## The map

The world is made of hexagonal tiles. Land comes in six kinds; everything else is Open Sky.

| Terrain | Yields each turn | Moving onto it on foot |
|---|---|---|
| Meadow | 2 Food | 1 tile of movement |
| Heath | 1 Food, 1 Production | 1 |
| Dustflat | 1 Gold | 1 |
| Cloudwood | 1 Food, 2 Production | 2 |
| Crags | 2 Production | 2 |
| Spires | 1 Production, 1 Gold | Can't be entered |
| Bridge | Nothing | 1 |
| Open Sky | Nothing | Airships only |

Bridges join some islands. Units on foot can cross them, and your borders can reach across them. Islands
without a bridge can only be reached by Airship, or by a bridge of your own (see
[Bridges and Sky Docks](#bridges-and-sky-docks)).

The **island rim** is land with at least 2 Open Sky tiles beside it. Sail Mills and Sky Docks can only stand
there.

## Fog of war and exploring

You see the whole map while you choose where to start. Once your capital is founded, cloud covers every
tile your nation hasn't explored.

- Founding your capital explores 6 tiles around it. After that, units on foot see 2 tiles around them,
  Airships 3, and your land 2 tiles beyond its edge. Sky Charts adds 1 tile to each.
- Tiles stay explored once seen. Other nations' towns and borders stay on your map once found, but you
  only see their units while they are in sight of your units or your land.
- You can only move to, claim, settle, found a town on, or build on tiles you have explored, and routes
  only pass through explored tiles. The minimap hides what you haven't explored too.

**Explore.** Select a unit and tap **Explore**. It sets off at once, and at the start of each of your turns
it heads for the nearest place that will show it something new, until there is nothing left it can reach. An
exploring unit counts
as having orders. **Stop Exploring** ends it, and so does any other order. A unit aboard an Airship can't
explore, but the Airship itself can.

## Ruins

Ruins, left by the builders of the bridges, lie on about one island in two. A broken arch marks each one
once you have explored its tile, and a notification tells you when you sight one.

The first unit on foot to stop on a ruin searches it, for its nation. Each ruin holds one of:

- 30 Gold.
- Old writings worth 30 Science.
- Stone and timber: 30 Production for your nearest town or city.
- A Builder, waiting on a free tile beside the ruin.
- Old charts that explore everything within 5 tiles of the ruin.

If a Builder has no free tile to stand on, or you have no town for the materials, you get 30 Gold instead.
Each ruin can be searched only once, by whichever nation gets there first, and each one you search adds 12
points to your score. Airships can't search ruins.

## Resources

- **Gold** and **Science** belong to your whole nation and pile up from turn to turn. Gold buys land,
  rushes projects, and helps pay for cities; Science buys technologies and Studies. You start with 10 Gold.
- **Food** and **Production** belong to the town whose tiles make them. Food is never stored: it sets how
  many people the town can support. Production goes into the town's current project.

Only tiles you own yield anything. Every owned tile belongs to one town or city.

## Towns and cities

**Founding.** Your capital is your first town. It needs an island of at least 8 tiles, joined by bridges to
enough land to win. Later towns are founded by Founders, and must be more than 4 tiles from any town or
city, yours or a rival's. A new town claims the free tiles around its center.

**The price of spreading out.** Your first Founder costs 60 Production. Each one after costs 30 more for every
town you have beyond the capital, every Founder you have on the map, and every other town already training
one, so 60, 90, 120, and so on. The price is fixed when the town starts training it.

**Population.** A town supports one person for every 2 Food it makes each turn. While there is room it
gains a person every 7 turns (Hearthlore makes it twice as fast), and each new person settles a tile (see
[People settle land](#people-settle-land)). If its Food falls below what its people need, it loses one
every 2 turns.

**Borders.** A town's borders can reach 3 tiles from its center, a city's 4. You can only claim or settle
land inside that reach.

**Growing into a city.** A town with enough people can take the **Grow into a City** project:

- It needs 3 population for your first city, and 2 more for each city you already have.
- It costs 40 Production (as the project) and 30 Gold (paid when it finishes), plus 20 of each for every
  city you already have. Towns already growing into cities count as cities here.
- The price and population needed are fixed when the town starts growing.

When a town becomes a city, its people settle up to 3 free tiles in reach at once, chosen as a new person's
tile is. From then on its buildings yield +1 of each resource they make, its borders reach a tile further, and
its trade routes are worth more.

**The town card.** Tap a town to see whether it is a town or city, how far its borders reach, its
population against what its Food supports and when it next grows or shrinks, whether its next person has
land to settle, what it makes each turn, its trade routes, its project queue, and how close it is to
becoming a city.

## People settle land

Whenever a town or city gains a person, that person settles one free tile for it, at no cost: the
best-yielding tile next to the town's land (or at the far end of a bridge from it), inside its borders, and
explored. On a tie it takes the tile nearest the town's center.

Settled land is yours like any other: it counts towards victory (a settled tile can win the game) and
towards the price of buying more land. A town that loses people keeps the land they settled. If there is
no free land in reach, the new person still counts, but settles nothing.

## Projects

Each town works on one project at a time. A project takes its Production cost divided by the town's
Production per turn. Progress carries over when you switch projects, but a town with no project wastes
its Production.

**Units**

| Unit | Production | Needs |
|---|---|---|
| Builder | 30 | Nothing |
| Founder | 60, and 30 more each time (see [Towns and cities](#towns-and-cities)) | A town of at least 3 population; 2 of its people leave with it |
| Soldier | 35 | Nothing |
| Airship | 50 | Skysails |
| Harpooner | 45 | Skysails, in a game with War on |

**Buildings.** You pick the tile after the building. A tile can hold one building and one improvement,
but a fort and a building can't share a tile.

| Building | Production | Yields | Built on | Needs |
|---|---|---|---|---|
| Orchard | 25 | +2 Food | Meadow, Heath | Nothing |
| Sail Mill | 30 | +2 Production | Any land on the island rim | Nothing |
| Skystone Mine | 30 | +2 Production, +1 Gold | Crags, Spires | Stonecraft |
| Sawmill | 25 | +1 Production, +1 Gold | Cloudwood | Woodcraft |
| Observatory | 40 | +2 Science | Meadow, Heath, Dustflat, Crags | Stargazing |
| Bazaar | 40 | +3 Gold | Meadow, Heath, Dustflat | Trade Winds |
| Sky Dock | 40 | +2 Gold, and trade (see [Bridges and Sky Docks](#bridges-and-sky-docks)) | Any land on the island rim | Sky Harbors |

**Where a building stands matters.** Each building gains from what is beside it, whoever owns those tiles:

| Building | Placement bonus |
|---|---|
| Orchard | +1 Food for each Rain Catcher beside it, up to 2 |
| Sawmill | +1 Production for each Cloudwood tile beside it, up to 2 |
| Skystone Mine | +1 Production for each Spires tile beside it, up to 2 |
| Observatory | +1 Science for each Spires tile beside it, up to 2 |
| Bazaar | +1 Gold on or beside a Lantern Path, bridge, or town center |
| Sail Mill | +1 Production with 3 or more Open Sky tiles beside it |

When you choose a building's tile, each ringed tile shows what the building would add there, best first.

**Focus.** A town can focus on Food, Gold, or Science instead of building: +50% of what it makes of that
resource for 3 turns, or +100% for 8 turns, and always at least +2 a turn. After a focus's first turn it
can't be changed until it ends.

**Grow into a City.** See above.

**The project queue.** A town with a project can queue up to 3 more behind it. When a town already has a
project, **Change or Queue Project** opens the project list in **Add to queue** mode; tap its first row to
switch to **Build now**, which replaces the current project instead. When a project finishes, the first queued
one starts by itself, just as if you had
chosen it then (so growing into a city is priced when it starts). A queued project that can no longer be
built when its turn comes, such as a Founder in a town that has shrunk, is skipped with a notification.
The town panel lists what comes next, with a button to remove each.

**Rushing.** **Rush** finishes a town's project with Gold: 2 Gold for each Production it still needs, and
at least 5 Gold. The project still completes at the end of your turn as usual, so a Founder still waits
for its people, a unit for room to stand, and growing into a city still costs its own Gold. A focus can't
be rushed.

## Claiming land

Tap an unowned, explored land tile next to your border, or at the far end of a bridge from it, and inside
the reach of one of your towns. Tiles you can claim show a white ring.

A claim costs 5 Gold plus 1 for every tile you already own: 12 Gold for your first claim, 25 when you own
20 tiles. It keeps getting dearer as you grow (and settled tiles count too), so founding towns and letting
your people settle is usually the cheaper way to gain land. Anchorstones takes a quarter off every claim.

## Units

**Moving.** Units on foot move 2 tiles a turn. Cloudwood and Crags cost 2; Open Sky and Spires can't be
entered. One unit on foot may stand on a tile, and one Airship may fly over it.

- Tap your unit to select it. The tiles it can reach this turn are tinted.
- Tap a tile to see the path there, then tap it again (or **Move Here** / **Go There**) to go.
- A tile too far to reach this turn becomes a **route**: each stop is numbered with how many turns away
  it is, and the unit moves on by itself at the start of each turn until it arrives. It goes around other
  nations' units and waits for your own to move, giving up after 3 turns stuck. **Stop Route** ends it.
- Tap a unit's tile again to step through the units on it, then the tile itself.

**Waiting.** **Wait This Turn** skips a unit for one turn. **Stand Guard** keeps it where it is, needing no
orders, until you tap **Stop Guarding** or give it another order. **Explore** sends it out on its own (see
[Fog of war and exploring](#fog-of-war-and-exploring)). A turning cog floats over each of your units that
still needs orders this turn, and a shield, compass, or lantern shows a unit standing guard, exploring, or
laying a road.

**Founder.** Founds a new town where it stands. If the town that trained it shrinks below 3 population
first, the finished Founder waits until it grows back.

**Builder.** Has 3 uses. Each use builds one tile improvement in your territory:

| Improvement | Yields | Built on | Needs |
|---|---|---|---|
| Rain Catcher | +1 Food | Meadow, Heath, Dustflat | Nothing |
| Cliff Garden | +1 Food | Crags | Cliffworks |
| Lantern Path | +1 Gold, and it is a road | Any land but Spires, yours or unclaimed | Wayfinding |
| Fort | Nothing, but it helps the unit in it defend (see [Holding land and forts](#holding-land-and-forts)) | Your land but Spires, without a building or another improvement | Warding, in a game with War on |

With Anchorstones a Builder can also spend a use to bridge Open Sky (see
[Bridges and Sky Docks](#bridges-and-sky-docks)), and from one of your towns it can lay a whole road to
another (see [Lantern Paths and trade routes](#lantern-paths-and-trade-routes)).

**Soldier.** Moves, guards, and when your nation is at war, attacks enemy units, holds enemy land, and takes
enemy towns (see [War](#war)). Strength 4, Health 10.

**Harpooner.** Moves 2 tiles, guards, and at war shoots enemy units from a distance (see
[Harpooners](#harpooners)). Strength 3 when it shoots and 2 when it is attacked, Health 10.

**Airship.** Flies 4 tiles a turn over anything, passing under bridges and over units on foot. The wind
and storms change how far it gets (see [Wind and weather](#wind-and-weather)).

- Walk a unit onto your Airship to board it. An Airship carries one unit (two with Tempest Sails; tap the
  Airship's tile again to pick which passenger lands).
- To land, select the passenger and tap a tinted tile next to the Airship.
- Boarding and landing each end that unit's turn.

## Wind and weather

Only Airships feel the weather; units on foot and bridges never notice it. The weather is the same for
every nation during a round and moves on when the round ends.

- **Wind lanes** are long straight lanes of wind over the Open Sky, shown as pale streaks. They stay put
  all game. An Airship leaving a windy tile straight along the wind pays half a tile's movement (so it flies
  twice as far), and straight against it pays double. Any other direction costs the usual amount.
- **Storms**, shown as dark cloud, each cover a tile and the six tiles around it. A storm drifts one tile a
  turn in a straight line for 12 turns, then blows out while a new one forms elsewhere. An outline shows
  where each storm will be next turn. A Medium map has about three wind lanes and two storms; bigger maps
  have more.
- An Airship can't fly into a storm. One under a storm at the start of its turn is caught and can't move
  that turn; it isn't harmed, and anyone aboard can still land. A route held up only by a storm waits for
  it to pass.
- **Stormriding** lets your Airships fly through storms at double cost, and they are never caught.

Tap a tile to see its wind or storm.

## Lantern Paths and trade routes

Lantern Paths are roads. Bridges (built ones too) and town centers count as road.

Two of your towns joined by an unbroken road trade with each other. Each route gives +1 Food, Production,
and Gold a turn to a town, and +2 to a city. A town reached only through another of your towns trades
indirectly, for half. Sky Docks make routes too (see below).

**Lay Path to a Town.** A Builder standing in one of your towns can lay a whole road to another:

- It walks there by the way that needs the fewest new paths, re-using paths and bridges already there,
  and lays one path a turn on each tile that needs it.
- The road costs none of its uses, however long it is, but it uses up the Builder: it retires when the
  road is done.
- Once it has laid a path it takes no other orders. **Stop Laying Path** retires it; another Builder can
  finish the road.
- Keep the way clear: a Builder blocked by one of your own units for 3 turns gives up.

Laying a single Lantern Path by hand still costs a use.

## Bridges and Sky Docks

**Builder bridges.** With Anchorstones, a Builder standing next to an Open Sky tile can bridge it: select the
Builder, tap the Open Sky tile, then **Build Bridge Here**. It costs one use and the rest of the Builder's
turn.

- The tile must be explored, without a bridge, and no more than 2 tiles from land. Building outwards tile by
  tile, gaps of up to 4 tiles of Open Sky can be crossed.
- A new bridge can't be the first to reach another nation's land.
- A built bridge works exactly like the ones made with the world: units on foot cross it, borders reach
  across it, and it is part of the road for trade routes.

**Sky Docks.** With Sky Harbors, towns can build Sky Docks (40 Production, +2 Gold) on the island rim. Two of
your towns or cities whose docks stand within 6 tiles of each other trade directly, as if joined by road,
and a faint line joins the docks on the map.

## Technology

Tap **Tech** to open the tree: 27 technologies in three branches, nine tiers deep. Tap one to read what it
does and buy it with Science.

- A technology needs the one above it in its branch. Two also need one from another branch, shown on their
  cards: **Keystone Vaults** needs Sky Charts, and **Guild Charters** needs Wayfinding.
- Each tier opens once you know enough technologies from any branch: 2 for tier 2, 4 for tier 3, and 2
  more for each tier after, so 16 for tier 9. Your charter's free technology counts.
- Costs by tier: 20, 35, 50, 70, 95, 125, 160, 200, and 245 Science.

| Tier | Stone (industry and defence) | Lore (growth, trade, and science) | Wind (airships and travel) |
|---|---|---|---|
| 1 | **Stonecraft**: build Skystone Mines | **Stargazing**: build Observatories | **Woodcraft**: build Sawmills |
| 2 | **Cliffworks**: Builders make Cliff Gardens; town centers +1 Production | **Grafting**: Orchards +1 Food | **Skysails**: build Airships and, with War on, train Harpooners |
| 3 | **Warding**: Soldiers +1 movement and cost 10 less; with War on, Builders can build forts | **Trade Winds**: build Bazaars | **Wayfinding**: Builders lay Lantern Paths; all units +1 movement |
| 4 | **Deep Quarries**: Skystone Mines and Sawmills +1 Production | **Sky Charts**: town centers +2 Science; units and borders see 1 tile further | **Stormriding**: Airships +2 movement, and fly through storms at double cost without being caught |
| 5 | **Anchorstones**: claiming tiles costs a quarter less; Builders can build bridges | **Cloud Archives**: Observatories +2 Science | **Sky Harbors**: Airships cost 20 less, Founders 15 less; towns can build Sky Docks |
| 6 | **Stoneguilds**: growing into a city costs a quarter less | **Hearthlore**: population grows twice as fast | **Lamplighters**: new Builders have 2 more uses |
| 7 | **Keystone Vaults** (also needs Sky Charts): borders reach 1 tile further | **Guild Charters** (also needs Wayfinding): each trade route gives 1 more of each resource | **Glowroads**: moving along roads costs half |
| 8 | **Skyforges**: town centers +2 Production | **Star Ledgers**: Bazaars +2 Gold | **Windwardens**: all units +1 movement |
| 9 | **Heartstone Works**: buildings cost half Production | **Great Almanac**: your capital makes 1 Gold a turn for each technology you know | **Tempest Sails**: Airships carry two units |

"Town centers" means town and city centers alike. In war, Warding also helps a Soldier or Harpooner standing
guard defend (see [War](#war)).

## Studies

Once you know every technology in a branch, its **Study** opens at the bottom of the Tech screen, so spare
Science still has a use:

- Each Stone Study adds 1 Production a turn at your capital, each Lore Study 1 Science, and each Wind Study
  1 Gold.
- You can buy as many as you like. The first in a branch costs 100 Science, and each one after costs 50
  more than the last.
- Each Study adds 8 points to your score.

## War

War is a New Game choice, offered only when you have rivals (it is on by default). With it off, nations
stay at peace all game, borders are open, and none of this section or the four after it applies.

**Declaring war.** Any nation may declare war on another: from a rival's town panel, from the list of
nations (tap the standings panel), or by tapping an enemy unit beside your Soldier. The nation that
declares can only attack, cross the border, and hold land from the next round, so the other side always has a
turn's warning; the side declared on may strike back at once. Steady rivals may declare war on a leader close
to the target; relaxed rivals never start a war.

**Attacking.** Only Soldiers and Harpooners fight. Select your Soldier and tap an enemy unit on foot next to
it: the panel shows exactly what the attack will do, then tap **Attack**. There is no luck.

- A unit's attack is its Strength times its Health; its defence is the same, raised or lowered by its
  defence bonuses. The two are compared, and the defender loses Health in proportion, at least 1. If it
  survives, the attacker loses some Health too. In an even fight between two unhurt Soldiers with no
  bonuses, the defender loses 5 Health and the attacker 3.
- A unit that reaches 0 Health is lost. When the defender is lost, the attacking Soldier moves onto its tile,
  unless that is the land of a third nation whose borders are closed to it.
- Attacking ends the unit's turn, and its route or guard.
- Builders and Founders can't fight back: attacked, they are lost. Airships and their passengers can't be
  attacked, and Airships don't attack.

**Defence bonuses** add together:

| Situation | Defence |
|---|---|
| Standing guard | +50% |
| Standing guard, with Warding | A further +25% |
| On Crags or in Cloudwood | +25% |
| On its own nation's land | +25% |
| On a bridge | -25% |
| In a fort of its own nation | +250% |
| In the center of its own nation's town | +150% |
| In the center of its own nation's city, or its capital | +200% |

**Healing.** A unit that didn't fight since its last turn heals 2 Health at the start of its turn, 3 on
its own nation's land, or 4 in one of its nation's forts.

**On the map.** A health bar hangs over a wounded unit, and a flag in the holder's colour, with the turns
left, stands beside a Soldier holding land. Tap a tile to see another nation's unit there, its Health, and
whether the land is being held.

**Peace.** There is no peace treaty: a war ends by itself after 8 rounds with no attack and no turn of
holding land or besieging a town by either side. While you are at war, the standings show how many quiet
rounds are left.

**First times.** The first time a war, an escort, a fort, a Harpooner, a siege, or a defeat comes up in a game,
its notification also explains what it means and what you can do.

## Borders

With War on, the borders between two nations at peace are closed.

- Neither nation's units on foot may enter the other's land, and routes go around it. An Airship may fly over
  it, but can't land a unit there. Bridges are never closed.
- War opens the borders between the two nations: at once to the one war was declared on, and from the next
  round to the one that declared it.
- When a war ends, or when land is claimed, settled, founded on, or captured under another nation's unit, the
  unit is escorted to the nearest free tile outside. That ends its orders, and its nation is told. A Builder that
  has begun laying a road between towns retires instead.
- The map draws the borders closed to you as a raised rail.

## Holding land and forts

**Holding land.** A Soldier standing on land of a nation it may attack holds that tile: the tile yields its
owner nothing and carries none of its trade, by road or Sky Dock. If the Soldier stays on the same tile for 3
of its own turns, the tile is released: it becomes unclaimed, its building and improvement are lost (a Lantern
Path stays), and anyone may claim or settle it. The holder gains nothing for free. Moving away starts the
count again. A town's center is taken by siege instead (see [Sieges and conquest](#sieges-and-conquest)).

**Forts.** With Warding, a Builder can spend a use to build a fort on your own land, at least 3 tiles from your
other forts. The tile can't have a building or another improvement (a Lantern Path is fine).

- A Soldier or Harpooner standing in its own nation's fort is its **garrison**. It defends 250% better and
  heals 1 more Health a turn.
- While a fort is garrisoned, no enemy can hold its nation's land on the six tiles around it. A town's center
  beside it isn't guarded: that needs a Soldier of its own.
- An empty fort guards nothing, and an enemy can walk in, hold it, and destroy it like any other improvement.

## Harpooners

With Skysails, towns can train Harpooners (45 Production) in a game with War on.

- A Harpooner shoots an enemy unit on foot up to 2 tiles away, or 3 from a garrisoned fort or a town of your
  own. Your nation must be able to see the target.
- It takes no damage back, and stays where it is when its target is lost. Shooting ends its turn.
- It is weak when attacked, so keep a Soldier beside it.
- It can garrison a fort or defend a town, but it can't hold enemy land or take towns.

Select a Harpooner and a ring marks each unit it can shoot, with the Health the shot would take. A harpoon badge
floats over your Harpooners that have a target.

## Sieges and conquest

**Entering a town.** At war, a Soldier can walk into an enemy town or city with nobody in its center, or destroy
the unit defending it and move in. No other unit can enter an enemy town.

**The siege.** While an enemy Soldier stands in the center, the town doesn't grow, its project stops, its center
yields nothing, and it has no trade. The town's label counts the turns left. After 3 of the Soldier's turns the town
is captured, or after 5 if it is a capital. The siege ends if the Soldier leaves or is destroyed; walls help only the
town's own nation, so the Soldier inside gets nothing from them.

**A captured town** changes hands with all its land and buildings, and stays a city if it was one. It loses a
person (one always stays), and for 5 turns it is unsettled: it works on no project, and its people settle no land. Its
land counts for its new owner at once, so a capture can win the game. It can be taken back the same way.

**Losing a capital.** A nation that loses its capital rules from its settlement with the most people. While your own
capital is under siege, a red banner says how many turns are left; tap it to go there.

**Conquest.** A nation that loses its last town is defeated: its units are gone, and it plays no more turns. The last
nation left wins by conquest. If your nation is defeated, the game is over.

**Rivals at war** guard their capital and the towns in most danger, come to the relief of a besieged one, and
train Harpooners once they know Skysails. A steady rival also goes for your towns, but for your capital only when you
near the target or have no other town. A relaxed one never enters a town.

## Score, medals, and par

When a game ends, every nation gets a score:

| Counted | Points each |
|---|---|
| Tile you own | 10 |
| Person in your towns and cities | 5 |
| Technology you know | 8 |
| Direct trade route | 6 |
| City (towns don't count) | 15 |
| Ruin you searched | 12 |
| Study | 8 |
| Town you took in war | 15 |
| Capital you took in war | 25 more |

**Par** is the turn on which the computer wins the same map alone, with your charter and the same
settings but no rivals. It is worked out in the background a few moments into a game and shown under the
top bar ("Par: turn 88").

**Medals** are only for a territory win (not for conquest, or for holding the most land when time runs out):

| Medal | Against par | Without a par |
|---|---|---|
| Gold | Won within 80% of par | Won within a quarter of the turn limit |
| Silver | Won by par | Within 35% of the turn limit |
| Bronze | Won within 125% of par | Within 60% of the turn limit |

There is no par in the rare game where the computer can't win the map; medals then go by the turn limit,
counting 200 turns in a game without one. The game remembers your best score for each map size.

## The Daily Island

**Daily Island** on the title screen plays one map a day, the same for everyone, picked by your device's
date: a Medium map with medium islands and some bridges, 90 tiles to win in 200 turns, and one steady rival
with War on. You keep your name, colour, and charter from the New Game page.

The button shows the day's result and your streak of days won in a row. A daily game's game-over screen
has **Copy Result**, which puts one line about how you did on the clipboard to share. Restarting on the
**Same Map** is another attempt at the day; a **New Map** is an ordinary game. Nothing is sent anywhere.

## Ending your turn

At the end of your turn your tiles pay out, projects advance, towns grow or shrink, and new people settle
land. Then each rival plays its turn. At the start of your next turn, units on routes or exploring move on,
wounded units heal, Soldiers holding enemy land or besieging a town count a turn, and storms catch Airships.

You can't end the turn while a town has no project, or a unit with all its moves has no orders: **End Turn**
selects the first one and tells you. A captured town that is still unsettled doesn't hold you up.

Everything that happens goes into the **notification list**, the button under Menu, newest first:
finished projects, new technologies, founded towns, towns growing, settling land, shrinking, or becoming
cities, retired units, arriving or blocked routes, Airships caught by storms, ruins sighted and searched,
the rivals' progress, and news of war (wars declared and ended, attacks, units lost, units escorted over a
border, land held and lost, sieges, towns captured, and nations defeated). Tap one to
read it and jump to where it happened.

## Undo and the guide

**Undo**, beside End Turn, takes back your last action this turn, and can be pressed again for the one
before, up to 20. It is for slips of the finger, not for scouting: an action that showed you something new
(a tile explored, a ruin searched, or another nation's unit coming into sight) can't be undone and clears
the history, and so do ending your turn, loading, restarting, and the game ending. Attacks follow the same
rule.

**The guide** walks you through a first game one step at a time: found your capital, give it a project, end
a turn, explore, research, settle land, found a second town, build a building, search a ruin, join two towns
by road, and grow a city. **Show me** points at what the step is about, and **Hide** puts it away for this
game. Steps you have already done are skipped. The guide never stops you doing anything else, and it turns
itself off a few turns after the last step; turn it back on with **Guide** in Settings.

## Saving

- The game autosaves at the start of each turn (you can turn this off in Settings), when you leave for
  the title screen, and when the app is paused or closed. **Continue** on the title screen resumes it.
- **Menu > Save Game** saves to one of three slots; **Load Game** loads the autosave or a slot.
- **Menu > Restart** offers a **New Map** (same choices, new seed) or the **Same Map** from turn 1. Restart
  keeps your charter and the game's War choice.
- A finished game's autosave is removed.
- Games saved in an earlier version still load, and play on by the rules they were started with:
  - A game from 0.3.0 keeps its own win target, turn limit, and distance between towns. Founders keep their old
    price, new cities settle no extra land, and with War on, borders stay open and there are no forts,
    Harpooners, or sieges.
  - A game from 0.2.0 or 0.1.0 also has no fog of war, ruins, weather, settling, placement bonuses, Sail Mills,
    Studies, rushing, Builder bridges, Sky Docks, or war, and its towns gain a person every 3 turns. It stays
    a solo game without a charter.
  - Restarting one starts a new game with the 0.4.0 rules, but with the win target, turn limit, distance between
    towns, and War choice of the old game.

## Controls

- Drag to pan, pinch to zoom, tap to select.
- **Menu** (top right, or the Android Back button) saves, loads, restarts, and returns to the title screen.
- **Minimap** (bottom left): tap or drag on it to move the camera. Drag the grip in its top-right corner
  to resize it, or tap the bar in its top-left corner to fold it into a small **Map** button.
- **Yields** (under the notifications button) shows what each tile of your land, and the land your towns'
  borders could take, yields.
- **Settings** (title screen): interface size, camera tilt, frame rate, autosave, the guide, sound (Off,
  Quiet, or Full), the wind and chimes behind a game, and day and night. Day and night follow the turns for
  feel only and never change the rules.

## Hints

- Food first. A bigger population is what lets a town train Founders and grow into a city, and every new
  person settles another tile for free. Orchards and Rain Catchers pay for themselves, and an Orchard beside
  Rain Catchers pays even more.
- Explore early. A Soldier on **Explore** finds good land, rival borders, and ruins, and a ruin's Gold,
  Science, or free Builder is a big help in the first turns.
- Found towns before you buy much land. Every tile you own makes the next claim dearer, but a new town
  brings its starting tiles for the price of a Founder.
- Build up as well as out. Each Founder costs more than the last, while a town that grows into a city settles
  up to 3 tiles at once, works its land better, and reaches further.
- Leave room. Towns must be at least 5 tiles apart, and each wants space for its borders and its settlers,
  so plant them where their reach covers fresh land rather than land you already hold.
- Read the rings. When you place a building, each ring shows what it would add there: a Skystone Mine
  beside Spires or a Sawmill deep in Cloudwood is worth much more. A Sail Mill needs no technology, so an
  early one on the island rim is cheap Production.
- Don't leave a town idle: Production isn't stored. Queue its next projects, and if there is nothing worth
  building, a Gold or Science focus turns the time into something useful.
- Rush what matters. Gold spent finishing a Founder a few turns early is often worth more than another
  claim.
- A long focus doubles a town's output of one resource, but locks it in for 8 turns. Start one when you are sure you
  won't need a Founder or a building from that town soon.
- Join towns early. One Builder can lay a whole road with **Lay Path to a Town**, and both ends get the
  trade bonus every turn for the rest of the game. A city gets twice what a town does from each route.
- Wayfinding is worth an early detour into the Wind branch: it unlocks Lantern Paths and speeds up every unit.
- When an island is full, look across the sky. An Airship with a Founder aboard reaches land no bridge
  does; ride the wind lanes and steer clear of storms.
- Watch the standings. Once you lead and near the target, a steady rival may declare war on you.
- Never leave a town empty in a war. A lone enemy Soldier can walk in and take it, while a Soldier standing
  guard in the center has the walls, your land, and its guard to help it.
- If a town is besieged, bring Soldiers beside it at once and destroy the one inside: you have 3 turns, or 5 for
  your capital. Harpooners can help from 2 tiles away.
- Put a fort where an enemy would come in, and keep a Soldier in it. It protects every tile of yours around it, except a
  town's center, which needs a Soldier of its own.
- Stand Guard units you aren't using, so End Turn only stops for things that matter.
