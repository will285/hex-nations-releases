# Hex Nations: rules and how to play

This page covers the first alpha release (0.2.0). Numbers may change as the game is balanced.
For what the game is and how to install it, see the [README](README.md).

- [The goal](#the-goal)
- [Your first ten turns](#your-first-ten-turns)
- [Starting a game](#starting-a-game)
- [The map](#the-map)
- [Resources](#resources)
- [Towns and cities](#towns-and-cities)
- [Projects](#projects)
- [Claiming land](#claiming-land)
- [Units](#units)
- [Lantern Paths and trade routes](#lantern-paths-and-trade-routes)
- [Technology](#technology)
- [Ending your turn](#ending-your-turn)
- [Saving](#saving)
- [Controls](#controls)
- [Hints](#hints)

## The goal

Control the number of tiles you chose on the New Game screen (45 in the standard game) before the turn
limit (150 turns) runs out. If the turns run out first, the game ends without a winner.

## Your first ten turns

1. Look over the map and tap a land tile on a good-sized island, then **Found Capital Here**. Grassland
   and plains nearby feed a growing town; forest and hills give Production.
2. Tap your capital and **Choose Project**. An Orchard is a good first building: more Food means more people.
3. Tap **Tech** and buy your first technology as soon as you have 20 Science.
4. Spend spare Gold on tiles ringed in white, next to your border.
5. When your capital reaches 3 population, train a **Founder** and walk it at least 6 tiles away to found
   a second town. New towns are the cheapest way to gain land.
6. Press **End Turn**. If it won't let you, it will show you the town or unit that still needs orders.

## Starting a game

**New Game** lets you set:

| Choice | Options |
|---|---|
| Nation | Your nation's name and colour |
| Map size | Small (26 x 18), Medium (34 x 23), Large (42 x 28), Extra Large (52 x 34) |
| Islands | Small (many islands), Medium, Large (fewer islands) |
| Bridges | Few, Some, Many |
| Win at | 30, 45, 60, 80, or 100 tiles, as many as the map size allows |
| Turn limit | 100, 150, 200, or none |
| Map seed | Type a seed to replay a map, or press **New Seed** |

The map behind the panel is a live preview: drag it to look around. The same seed and choices always make
the same map. If a seed's map has nowhere to found a capital, the game moves on to the next seed and
tells you.

## The map

The world is made of hexagonal tiles. Land comes in six kinds; everything else is open sky.

| Terrain | Yields each turn | Moving onto it on foot |
|---|---|---|
| Grassland | 2 Food | 1 tile of movement |
| Plains | 1 Food, 1 Production | 1 |
| Desert | 1 Gold | 1 |
| Forest | 1 Food, 2 Production | 2 |
| Hills | 2 Production | 2 |
| Peaks | 1 Production, 1 Gold | Can't be entered |
| Bridge | Nothing | 1 |
| Open sky | Nothing | Airships only |

Bridges join some islands. Units on foot can cross them, and your borders can reach across them. Islands
without a bridge can only be reached by Airship.

## Resources

- **Gold** and **Science** belong to your whole nation and pile up from turn to turn. Gold buys land
  and helps pay for cities; Science buys technologies. You start with 10 Gold.
- **Food** and **Production** belong to the town whose tiles make them. Food is never stored: it sets how
  many people the town can support. Production goes into the town's current project.

Only tiles you own yield anything. Every owned tile belongs to one town or city.

## Towns and cities

**Founding.** Your capital is your first town. It needs an island of at least 8 tiles, joined by bridges to
enough land to win. Later towns are founded by Founders, and must be more than 5 tiles from any other
town or city. A new town claims the tiles around its center.

**Population.** A town supports one person for every 2 Food it makes each turn. While there is room it
gains a person every 3 turns; if its Food falls below what its people need, it loses one every 2 turns.

**Borders.** A town's borders can reach 3 tiles from its center, a city's 4. You can only claim land
inside that reach.

**Growing into a city.** A town with enough people can take the **Grow into a City** project:

- It needs 3 population for your first city, and 2 more for each city you already have.
- It costs 40 Production (as the project) and 30 Gold (paid when it finishes), plus 20 of each for every
  city you already have. Towns already growing into cities count as cities here.
- The price and population needed are fixed when the town starts growing.

A city's buildings yield +1 of each resource they make, its borders reach a tile further, and its trade
routes are worth more.

**The town card.** Tap a town to see whether it is a town or city, how far its borders reach, its
population against what its Food supports and when it next grows or shrinks, what it makes each turn, its
trade routes, and how close it is to becoming a city.

## Projects

Each town works on one project at a time. A project takes its Production cost divided by the town's
Production per turn. Progress carries over when you switch projects, but a town with no project wastes
its Production.

**Units**

| Unit | Production | Needs |
|---|---|---|
| Builder | 30 | Nothing |
| Founder | 60 | A town of at least 3 population; 2 of its people leave with it |
| Soldier | 35 | Nothing |
| Airship | 50 | Skysails |

**Buildings.** You pick the tile after the building. A tile can hold one building and one improvement.

| Building | Production | Yields | Built on | Needs |
|---|---|---|---|---|
| Orchard | 25 | +2 Food | Grassland, plains | Nothing |
| Skystone Mine | 30 | +2 Production, +1 Gold | Hills, peaks | Stonecraft |
| Sawmill | 25 | +1 Production, +1 Gold | Forest | Woodcraft |
| Observatory | 40 | +2 Science | Grassland, plains, desert, hills | Stargazing |
| Bazaar | 40 | +3 Gold | Grassland, plains, desert | Trade Winds |

**Focus.** A town can focus on Food, Gold, or Science instead of building: +50% of what it makes of that
resource for 3 turns, or +100% for 8 turns, and always at least +2 a turn. After a focus's first turn it
can't be changed until it ends.

**Grow into a City.** See above.

## Claiming land

Tap an unowned land tile next to your border, or at the far end of a bridge from it, and inside the reach
of one of your towns. Tiles you can claim show a white ring.

A claim costs 5 Gold plus 1 for every tile you already own: 12 Gold for your first claim, 25 when you own
20 tiles. It keeps getting dearer as you grow, so founding towns is usually the cheaper way to gain land.

## Units

**Moving.** Units on foot move 2 tiles a turn. Forest and hills cost 2; open sky and peaks can't be
entered. One unit on foot may stand on a tile, and one Airship may fly over it.

- Tap your unit to select it. The tiles it can reach this turn are tinted.
- Tap a tile to see the path there, then tap it again (or **Move Here** / **Go There**) to go.
- A tile too far to reach this turn becomes a **route**: each stop is numbered with how many turns away
  it is, and the unit moves on by itself at the start of each turn until it arrives. It goes around other
  nations' units and waits for your own to move, giving up after 3 turns stuck. **Stop Route** ends it.
- Tap a unit's tile again to step through the units on it, then the tile itself.

**Waiting.** **Wait This Turn** skips a unit for one turn. **Stand Guard** keeps it where it is, needing no
orders, until you tap **Stop Guarding** or give it another order.

**Founder.** Founds a new town where it stands. If the town that trained it shrinks below 3 population
first, the finished Founder waits until it grows back.

**Builder.** Has 3 uses. Each use builds one tile improvement in your territory:

| Improvement | Yields | Built on | Needs |
|---|---|---|---|
| Rain Catcher | +1 Food | Grassland, plains, desert | Nothing |
| Cliff Garden | +1 Food | Hills | Cliffworks |
| Lantern Path | +1 Gold, and it is a road | Any land but peaks, yours or unclaimed | Wayfinding |

**Soldier.** Moves and guards. There is no combat in the alpha; it arrives with rival nations.

**Airship.** Flies 4 tiles a turn over anything, passing under bridges and over units on foot.

- Walk a unit onto your Airship to board it. An Airship carries one unit.
- To land, select the passenger and tap a tinted tile next to the Airship.
- Boarding and landing each end that unit's turn.

## Lantern Paths and trade routes

Lantern Paths are roads. Bridges and town centers count as road too.

Two of your towns joined by an unbroken road trade with each other. Each route gives +1 Food, Production,
and Gold a turn to a town, and +2 to a city. A town reached only through another of your towns trades
indirectly, for half.

**Lay Path to a Town.** A Builder standing in one of your towns can lay a whole road to another:

- It walks there by the way that needs the fewest new paths, re-using paths and bridges already there,
  and lays one path a turn on each tile that needs it.
- The road costs none of its uses, however long it is, but it uses up the Builder: it retires when the
  road is done.
- Once it has laid a path it takes no other orders. **Stop Laying Path** retires it; another Builder can
  finish the road.
- Keep the way clear: a Builder blocked by one of your own units for 3 turns gives up.

## Technology

Tap **Tech** to open the tree: 24 technologies in three branches, eight tiers deep. Tap one to read what it
does and buy it with Science.

- A technology needs the one above it in its branch.
- Each tier opens once you know enough technologies from any branch: 2 for tier 2, 4 for tier 3, and 2
  more for each tier after.
- Costs by tier: 20, 35, 50, 70, 95, 125, 160, and 200 Science.

| Tier | Stone (industry and defence) | Lore (growth, trade, and science) | Wind (airships and travel) |
|---|---|---|---|
| 1 | **Stonecraft**: build Skystone Mines | **Stargazing**: build Observatories | **Woodcraft**: build Sawmills |
| 2 | **Cliffworks**: Builders make Cliff Gardens; town centers +1 Production | **Grafting**: Orchards +1 Food | **Skysails**: build Airships |
| 3 | **Warding**: Soldiers +1 movement and cost 10 less | **Trade Winds**: build Bazaars | **Wayfinding**: Builders lay Lantern Paths; all units +1 movement |
| 4 | **Deep Quarries**: Skystone Mines and Sawmills +1 Production | **Sky Charts**: town centers +2 Science | **Stormriding**: Airships +2 movement |
| 5 | **Anchorstones**: claiming tiles costs a quarter less | **Cloud Archives**: Observatories +2 Science | **Sky Harbors**: Airships cost 20 less, Founders 15 less |
| 6 | **Stoneguilds**: growing into a city costs a quarter less | **Hearthlore**: population grows twice as fast | **Lamplighters**: new Builders have 2 more uses |
| 7 | **Keystone Vaults**: borders reach 1 tile further | **Guild Charters**: each trade route gives 1 more of each resource | **Glowroads**: moving along roads costs half |
| 8 | **Skyforges**: town centers +2 Production | **Star Ledgers**: Bazaars +2 Gold | **Windwardens**: all units +1 movement |

## Ending your turn

At the end of your turn your tiles pay out, projects advance, and towns grow or shrink. You can't end the
turn while a town has no project, or a unit with all its moves has no orders: **End Turn** selects the
first one and tells you.

Everything that happens (finished projects, new technologies, founded towns, towns growing, shrinking, or
becoming cities, retired units, and arriving or blocked routes) goes into the **notification list**, the
button under Menu, newest first. Tap one to read it and jump to where it happened.

## Saving

- The game autosaves at the start of each turn (you can turn this off in Settings), when you leave for
  the title screen, and when the app is paused or closed. **Continue** on the title screen resumes it.
- **Menu > Save Game** saves to one of three slots; **Load Game** loads the autosave or a slot.
- **Menu > Restart** offers a **New Map** (same choices, new seed) or the **Same Map** from turn 1.
- A finished game's autosave is removed.

## Controls

- Drag to pan, pinch to zoom, tap to select.
- **Menu** (top right, or the Android Back button) saves, loads, restarts, and returns to the title screen.
- **Minimap** (bottom left): tap or drag on it to move the camera. Drag the grip in its top-right corner
  to resize it, or tap the bar in its top-left corner to fold it into a small **Map** button.
- **Settings** (title screen): interface size, camera tilt, frame rate, and autosave.

## Hints

- Food first. A bigger population is what lets a town train Founders and grow into a city, and it only
  comes from Food. Orchards and Rain Catchers pay for themselves.
- Found towns before you buy much land. Every tile you own makes the next claim dearer, but a new town
  brings its starting tiles for the price of a Founder.
- Leave room. Towns can't be closer than 6 tiles, and each wants space for its borders, so plant them
  where their reach covers fresh land rather than land you already hold.
- Don't leave a town idle: Production isn't stored. If there is nothing worth building, a Gold or Science
  focus turns the time into something useful.
- A long focus doubles a town's output, but locks it in for 8 turns. Start one when you are sure you
  won't need a Founder or a building from that town soon.
- Join towns early. One Builder can lay a whole road with **Lay Path to a Town**, and both ends get the
  trade bonus every turn for the rest of the game. Routes to cities are worth double.
- Wayfinding is worth an early detour into the Wind branch: it unlocks Lantern Paths and speeds up every unit.
- When an island is full, look across the sky. An Airship with a Founder aboard reaches land no bridge does.
- Stand Guard units you aren't using, so End Turn only stops for things that matter.
