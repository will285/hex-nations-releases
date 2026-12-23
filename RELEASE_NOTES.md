# Hex Nations release notes

Newest release first. Download the latest build from the [latest release](../../releases/latest) page.

- [0.4.0 (alpha), 2026-12-22](#040-alpha-2026-12-22)
- [0.3.0 (alpha), 2026-12-18](#030-alpha-2026-12-18)
- [0.2.0 (alpha), 2026-12-17](#020-alpha-2026-12-17)
- [0.1.0, 2026-12-17](#010-2026-12-17)

## 0.4.0 (alpha), 2026-12-22

Towns can now be taken. War in Hex Nations grows up in this release: borders close at peace, forts and
Harpooners defend them, and sieges can win you a rival's towns, its capital, and the whole game. The race for land is
twice as long, building a nation up counts for as much as spreading out, and nearly every model in the world has been
remade.

### What's new

**Sieges and conquest**

- **Sieges.** At war, a Soldier can walk into an enemy town with nobody in its center, or destroy its defender and move
  in. While it stands there the town's growth, project, and trade stop, and after 3 turns (5 for a capital) the town is
  captured with all its land and buildings.
- A captured town loses a person and is unsettled for 5 turns: it works on no project and settles no land. It can be
  taken back the same way.
- **Walls.** A unit in the center of its own nation's town defends 150% better, and 200% in a city or a capital.
- **Conquest.** A nation that loses its capital rules from its settlement with the most people. One that loses its last
  town is defeated, and the last nation left wins. If your nation is defeated, the game is over.
- A red banner stays up while your own capital is under siege. Tap it to go there.
- Each town you take adds 15 points to your score, and a capital 25 more.

**Borders, forts, and Harpooners**

- **Closed borders.** With War on, no unit on foot may enter the land of a nation it is at peace with, and an Airship
  can't land one there. War opens the way in. When a war ends, or land is claimed under a unit, the unit is escorted to
  the nearest free tile outside (a Builder partway through laying a road retires instead).
- **Forts.** With Warding, a Builder can build a fort on your land, at least 3 tiles from your others. A Soldier or
  Harpooner in it defends 250% better and heals 1 more a turn, and no enemy can hold your land on the six tiles
  around it (a town's center still needs a Soldier of its own).
- **Harpooners** (45 Production, need Skysails) shoot enemy units on foot from 2 tiles away, or 3 from a fort or one of
  your towns, and take no damage back. They are weak when attacked and can't hold land or take towns.

**Smarter rivals at war**

- At war, rivals guard their capital and the towns in most danger, relieve a besieged town, and train Harpooners. Steady
  ones also come for your towns, but for your capital only when you near the target or have no other town. Relaxed ones
  never take a town.

**Growing your nation**

- When a town grows into a city, its people settle up to 3 free tiles in reach at once.

**A remade world**

- Every settlement, building, unit, and improvement has a new, more detailed model, and so do the trees, crags, bridges,
  and paths. Buildings are larger on the map, and a town's roofs show its nation's charter.
- New sounds for a shot, a siege, a captured town, a new fort, and the endings conquest brings.

**Help when you want it**

- The first time each part of war comes up in a game, its notification also says what it means and what you can do.
- How to Play covers borders, forts, Harpooners, sieges, and conquest.

### Changes

- **Win targets are doubled**: 60, 90, 120, 160, or 200 tiles, with 90 in the standard game and on the Daily Island.
  Turn limits are now 150, 200, 300, or none, with 200 as the standard. Expect a game to last about twice as long.
- Relaxed rivals now pace themselves to win around turn 140 (it was 75), and still stop a tile short of the target.
- Towns can stand one tile closer: they must be more than 4 tiles apart (it was 5).
- Each Founder costs 30 Production more for every town you have beyond the capital, and every Founder you have or are
  training: 60, 90, 120, and so on.
- Towns could not be attacked, entered, or taken before. With War on, leave a Soldier in yours.
- Panels that hold too much for a small screen now scroll instead of running off it, a message moves beside a tall panel
  instead of covering it, and taps on scrolling buttons and lists are more forgiving.
- Finding a route, for your units and your rivals', is about three times quicker.
- Rivals no longer get stuck behind their own idle units.

### Install

1. Download `HexNations-0.4.0.apk` from the release on your Android phone and open it.
2. If Android asks, allow your browser to install unknown apps.
3. Play Protect may warn that the game isn't from the Play Store; choose to install anyway.

Install it over any older version: your saved games are kept. A game saved in an earlier version carries on by the
rules it was started with, though relaxed rivals in it now buy land more slowly. One from 0.3.0 keeps its win target, turn limit, town spacing, and Founder price, and has no closed
borders, forts, Harpooners, or sieges. Start a new game to play with everything new.

**Needs:** Android 8.0 or newer on a 64-bit (arm64) phone.

Found a bug or have an idea? Open an [issue](../../issues).

## 0.3.0 (alpha), 2026-12-18

You no longer race only the clock: computer nations now share the sky with you, founding towns and claiming
land by the same rules you play by, and, if you let them, going to war. This release also brings fog of war,
ruins, and weather to explore, new ways to grow, a ninth tier of technologies, a score with medals, a Daily
Island, and a whole new steampunk look with sound.

### What's new

**Rivals and charters**

- Race computer nations for land: one on a Small map, up to 2 on Medium, and up to 3 on Large and Extra
  Large (1 by default). They found towns, grow them into cities, research, buy land, and (with War on) fight, all by the
  same rules as you.
- Choose your rivals' pace. **Steady** rivals play to win. **Relaxed** rivals only buy land while they are behind
  a pace that would win around turn 75, and stop a tile short of the target, so they can only win by holding the
  most land when the turns run out.
- The standings under the top bar show every nation's land against the target; with War on, tap them for a
  list of nations. Tap a rival's town to see who holds it.
- Notifications tell you when a rival founds a town, grows a town into a city, or passes half, three quarters,
  and nine tenths of the target.
- When the turn limit is reached, the nation holding the most land wins. An exact tie has no winner, and a solo
  game that runs out of turns still ends without one.
- Pick a **charter** on the New Game page for a free first technology and a lasting perk: **Stonewrights**
  (Stonecraft, and +1 Production on town and city centers), **Lorekeepers** (Stargazing, and +1 Science there),
  or **Windborn** (Woodcraft, and units on foot move 1 tile further). The default is none. Restart keeps your
  charter.

**Exploring: fog, ruins, and weather**

- **Fog of war.** You see the whole map while you choose where to start; once your capital is founded, the sky
  beyond what your nation has seen lies under cloud. Founding your capital uncovers 6 tiles around it; after
  that, units on foot see 2 tiles, airships 3, and your borders 2 beyond your land (Sky Charts adds a tile to
  each).
- You can only move, claim, found towns, or build on tiles you have explored, and you see other nations' units
  only when they are in sight.
- Give a unit the **Explore** order and it heads, turn after turn, for the nearest place that shows it
  something new. **Stop Exploring**, or any other order, ends it.
- **Ruins**, left by the builders of the bridges, are marked by a broken arch. The first unit on foot to stop on
  one searches it and finds Gold, Science, building materials for your nearest town, a Builder, or old charts
  of the sky around it. Each ruin can be searched once, by whoever gets there first.
- **Wind lanes** blow across the Open Sky: an airship flying straight along the wind goes twice as far, and
  flying straight against it costs double.
- **Storms** drift a tile a turn. Airships can't fly into one, and an airship caught under a storm at the start
  of its turn can't move that turn (it isn't harmed). The map shows where each storm will be next turn.
  Stormriding lets airships fly through storms at double cost without being caught.

**Growing your nation**

- **People settle land.** Whenever a town or city gains a person, that person claims the best free tile next
  to its land and inside its borders. Settled land counts towards victory.
- **Where a building stands matters.** Observatories and Skystone Mines gain +1 for each Spires tile beside
  them, Sawmills +1 for each Cloudwood tile, and Orchards +1 for each Rain Catcher, up to +2; a Bazaar gains +1
  Gold on or beside a Lantern Path, bridge, or town. When you choose a building's tile, each site shows what it
  would add, best first.
- The new **Sail Mill** (30 Production, +2 Production, no technology needed) stands only on an island's rim, and
  makes +1 more where three or more Open Sky tiles are beside it.
- **Builder bridges.** With Anchorstones, a Builder can bridge an Open Sky tile beside it, up to 2 tiles out
  from land. Built bridges work like the ones the world was made with.
- **Sky Docks.** With Sky Harbors, towns can build Sky Docks (40 Production, +2 Gold) on the island rim. Two of
  your settlements whose docks are within 6 tiles of each other trade as if joined by road.
- **Project queue.** A town can queue up to 3 projects after its current one, and each starts by itself when
  the one before it finishes. One that can no longer be built is skipped with a notification.
- **Rushing.** Pay Gold for the Production a town's project still needs, 2 Gold for each (at least 5 Gold), and
  it finishes when you end your turn. A focus can't be rushed.

**Technology**

- The tree now has 27 technologies, nine tiers deep. Tier 9 changes a rule in each branch: **Heartstone Works**
  (buildings cost half Production), **Great Almanac** (your capital makes 1 Gold a turn for each technology you
  know), and **Tempest Sails** (Airships carry two units).
- Two technologies also need one from another branch: Guild Charters needs Wayfinding, and Keystone Vaults
  needs Sky Charts. The Tech screen draws the links.
- **Studies.** Once you know a whole branch, spend spare Science on its Studies: each adds 1 Production (Stone),
  Science (Lore), or Gold (Wind) a turn at your capital. A branch's first Study costs 100 Science, and each one
  after it in that branch costs 50 more.

**War**

- War is a New Game choice when you play with rivals, on by default. A solo game never has war.
- Declare war from a rival's town panel, from the list of nations, or by tapping an enemy unit beside your
  Soldier. The nation that declares can only attack from the next round, so the other side always gets a turn's
  warning.
- Soldiers (Strength 4, Health 10) attack enemy units next to them. There is no luck: the panel shows the
  exact result before you tap **Attack**.
- Standing guard, Crags, Cloudwood, and a unit's own land help it defend; a bridge leaves it exposed. Wounded
  units heal over the turns they don't fight. Builders and Founders can't fight back and are lost if attacked,
  and airships and their passengers can't be attacked.
- A Soldier standing on enemy land holds it: the tile yields its owner nothing and carries none of its trade.
  After 3 turns it becomes unclaimed land, and any building or improvement on it is lost.
- The map shows a health bar over wounded units and a flag, with the turns left, beside a Soldier holding land.
- Towns can't be attacked, entered, or taken, so no nation is ever wiped out. A war ends by itself after 8
  rounds with no attack and no land held.
- Steady rivals may declare war on a nation close to the target; relaxed rivals never start one.

**Score, medals, and the Daily Island**

- Every game ends with a score: 10 for each tile, 5 for each person, 8 for each technology, 6 for each direct
  trade route, 15 for each city, 12 for each ruin searched, and 8 for each Study. With rivals, every nation's
  score is listed, and the game remembers your best score for each map size.
- A territory win earns a medal measured against **par**, the turn on which the computer would win the same map
  alone with your charter: gold within 80% of par, silver by par, and bronze within 125%. If the computer can't
  win the map in time, medals are measured against the turn limit instead. Par is shown under the top bar a few
  moments into a game.
- **Daily Island** on the title screen: one map a day, the same for everyone, on a Medium map with 45 tiles to
  win in 150 turns against one steady rival, with war on. The button shows the day's result and your streak,
  and **Copy Result** on the game-over screen puts a one-line summary on the clipboard to share. Nothing is sent
  anywhere.

**A new look and sound**

- A steampunk look for the sky islands: every terrain has its own detail, from Meadow flowers to Cloudwood
  forests and snow-capped Spires, and islands have rocky undersides, glinting with skystone crystals, above a
  sky with drifting clouds.
- Towns are houses round a clock tower, with more houses as their people grow, and cities add a domed hall, a
  smokestack, and a turning gear; roofs and banners carry your nation's colour. Buildings have turning parts,
  and units glide from tile to tile. A turning cog floats over your units that still need orders, and a
  shield, compass, or lantern over units standing guard, exploring, or laying a road.
- The selection is hard to miss: a brass ring on the selected tile, an outline on the selected unit, your
  town's tiles washed in your colour, and a small picture of what you selected in its panel.
- Day turns to night as the turns go by. From dusk to dawn, lanterns and town windows glow and stars come out,
  and night stays bright enough to read the map.
- A brass-and-teak interface, with pictures for Food, Production, Gold, and Science.
- Sound, all made by the game itself: a soft wind with the odd chime, and sounds for your moves, building,
  founding towns, learning, ruins, storms, battles, and winning or losing. You only hear what happens to your
  own nation, so a rival's attack on you sounds, but rivals' moves elsewhere don't.
- New Settings: **Sound** (Off, Quiet, or Full), **Wind, chimes**, and **Day and night**.

**Comfort**

- **Undo**, beside End Turn, takes back your last action this turn, up to 20 in a row. An action that showed you
  something new (an explored tile, a searched ruin, or another nation's unit) can't be undone.
- A **guide** walks you through your first game one step at a time, with **Show me** and **Hide**. It turns
  itself off a few turns after you have done every step; switch it back on with **Guide** in Settings.
- **Yields** shows each tile's Food, Production, Gold, and Science on your land and the land your borders could
  take.
- The notification list now also covers settled land, storms, ruins, rivals, and war.

### Changes

- Terrain has new names to suit the sky islands: Grassland is now **Meadow**, Plains **Heath**, Desert
  **Dustflat**, Forest **Cloudwood**, Hills **Crags**, and Mountains (called peaks on the old rules page)
  **Spires**. Open Sky keeps its name. What each one yields and costs to cross is unchanged.
- The technology tree grew from 24 technologies in eight tiers to 27 in nine.
- Some technologies do more: Anchorstones also lets Builders build bridges, Sky Charts also widens sight under
  fog of war, Stormriding also lets airships fly through storms, and Sky Harbors also unlocks Sky Docks.
- Towns now gain a person every 7 turns rather than every 3, because each new person also settles a tile.
- A new game has one rival by default. Set Rivals to "None, play solo" for a game on your own.
- Soldiers can now fight, when a game has war.

### Install

1. Download `HexNations-0.3.0.apk` from the release on your Android phone and open it.
2. If Android asks, allow your browser to install unknown apps.
3. Play Protect may warn that the game isn't from the Play Store; choose to install anyway.

Install it over 0.2.0 (or 0.1.0): your saved games are kept. A game saved in an earlier version carries on
the way it was started: on its own, with no charter, and without fog of war, ruins, weather, war, settling,
placement bonuses, the Sail Mill, Studies, rushing, Builder bridges, or Sky Docks, and its towns still grow
every 3 turns. Start a new game to play with everything new.

**Needs:** Android 8.0 or newer on a 64-bit (arm64) phone.

Found a bug or have an idea? Open an [issue](../../issues).

## 0.2.0 (alpha), 2026-12-17

The first alpha of Hex Nations: a turn-based strategy game for Android, set among floating sky islands.

It is a complete solo game, playable from your first town to a win, and still in development: there are no
rival nations yet, and plenty will change.

### In this release

- Seeded sky-island maps in four sizes, with a live preview, island and bridge choices, and your own win target
  and turn limit.
- Towns with population that grow into cities, and projects for units, buildings, and focus.
- Land claimed with Gold, or by founding new towns with Founders.
- Builders, tile improvements, and Lantern Paths; a Builder can lay a whole road between two towns by itself.
- Trade routes between towns joined by road.
- Airships that fly between islands and carry a unit.
- Multi-turn routes for units, Stand Guard, and an End Turn that points out anything still waiting for orders.
- A tree of 24 technologies in three branches.
- A minimap, a notification list, autosave, and three save slots.

### Install

Download `HexNations-0.2.0.apk` from the 0.2.0 release on your Android phone and open it. If Android asks,
allow your browser to install unknown apps; Play Protect may warn that the game isn't from the Play Store.
Installed over 0.1.0, it keeps your saved games.

**Needs:** Android 8.0 or newer on a 64-bit (arm64) phone.

## 0.1.0, 2026-12-17

The first public build of Hex Nations. It was an early version, with no computer opponents.

### What's in it

- Found a nation on floating sky islands, claim land, and grow your territory.
- Cities with production projects: train units, and build buildings and tile improvements.
- Science and a small technology tree.
- Bridges between islands for units on foot, and airships that fly anywhere and carry units.
- New Game options: map size, island size, bridges, win target, turn limit, and map seed.
- An autosave (Continue) plus three save slots, and Settings for interface size, camera tilt, and frame rate.

### Install

Download `HexNations-0.1.0.apk` from the 0.1.0 release on your Android phone and open it.

**Needs:** Android 8.0 or newer on a 64-bit (arm64) phone.
