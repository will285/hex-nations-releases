# Hex Nations

**A turn-based strategy game for Android, set among floating sky islands.**

Found a nation on an island in the sky, raise towns into cities, string lantern-lit roads across the
bridges between islands, and fly airships to the ones no bridge reaches. Race rival nations for the land,
explore the sky under its cloud, and claim enough of the world before the turns run out to make it yours.
Or settle it by war: besiege their towns, take their capitals, and be the last nation left.

![A nation spread over several islands in brass and steam, with the sky and drifting cloud far below](screenshots/overview.png)

> **Alpha.** This is an alpha release. It is a complete game you can play from the first town to a win,
> alone or against computer-run rival nations, but it is still being built and plenty will change. See
> [What's coming](#whats-coming). Feedback is very welcome.

This repository only hosts the downloads. The game's source code is private.

- [Download and install](#download-and-install)
- [Features](#features)
- [What's coming](#whats-coming)
- [Rules and how to play](RULES.md)
- [Release notes: what changed in each version](RELEASE_NOTES.md)

## Download and install

1. Open the [latest release](../../releases/latest) on your Android phone.
2. Download the `.apk` file under **Assets**.
3. Open it. If Android asks, allow your browser to **install unknown apps**.
4. Android may show a Play Protect warning because the game isn't from the Play Store; choose to install anyway.

To update, install the newer APK over the old one; your saved games are kept. A game saved in an older
version carries on under the rules it was started with, so start a new game to play with everything new.

**Needs:** Android 8.0 or newer on a 64-bit (arm64) phone. The game plays in landscape and works offline.

## Features

### A new world of sky islands every game

Every map is grown from a seed: a scatter of islands of Meadow, Heath, Dustflat, Cloudwood, Crags, and
Spires, with Open Sky between them. Some islands are joined by bridges that came with the world; others can
only be reached by air, or by a bridge you build yourself.

- Four map sizes, from a quick Small map to a sprawling Extra Large one.
- Choose small, crowded islands or a few big ones, and how many bridges join them.
- Set your own finish line: how much land wins the game, and how many turns you have (or no limit).
- Choose how many rival nations you face, how hard they push, whether war is allowed, and your nation's
  charter.
- A live preview shows the exact map before you start. Like it? Note the seed and play it again, or
  share it with a friend.
- Name your nation and pick its colour.

![The New Game page with a live preview of the map and the choices for rivals and their pace, war, and charter](screenshots/new-game.png)

### A steampunk world, built piece by piece

Brass, steam, and teak among the clouds, with every settlement, building, improvement, and unit remade for
this release.

- Every town, city, building, and unit has a model of its own, with parts that turn, rock, or puff steam, and
  every tile is dressed with detail that is always the same for that map, so a loaded game looks just as you
  left it.
- A town's roofs show its nation's charter.
- You can always tell at a glance what a tile is, who owns it, what is built on it, and whose unit stands
  there. Your colour shows on house gables, banners, airship envelopes, and the rings your units stand on.
- A selected unit is outlined, with a turning brass chevron over it, and a selected town washes its land in
  its colour.
- The sky is a real sky, with slow clouds drifting below the islands.
- **Day and night** follow the turns. From dusk to dawn, windows and lamp posts glow and the stars come out,
  and night stays bright enough to read the map. You can switch it off in Settings.
- The interface is dark teak with brass frames and buttons that press in, with little pictures of Food,
  Production, Gold, and Science right in the text.
- **Sound**: a soft wind with the odd chime behind the game, and sounds for moving, building, founding,
  learning, spending Gold, your turn starting, and more. Settings offers Off, Quiet, or Full.

![The same world at night, with lit windows, glowing lamp posts, and stars](screenshots/night.png)

### Rival nations and charters

You no longer race only the clock. Computer-run nations (one by default, and up to one on a Small map, two
on a Medium one, and three on Large and Extra Large maps) play by exactly the same rules you do: they found
towns, grow them into cities, research, buy land, and, if you allow war, fight. A panel under the top bar shows
every nation's land against the target, leader first, and your
notifications tell you when a rival founds a town, grows a city, or closes in on a win. When the turns run
out, the nation holding the most land wins.

- **Rival pace.** Steady rivals play to win. Relaxed rivals hold back, stopping a tile short of the target,
  so they can only win by holding the most land when time runs out. Prefer the quiet life? Play solo.
- **Charters.** Pick a charter at the start and your nation begins with a free first technology and a
  lasting perk: the **Stonewrights** start with Stonecraft and get +1 Production on each town and city
  center, the **Lorekeepers** start with Stargazing and get +1 Science there, and the **Windborn** start
  with Woodcraft and their units on foot move 1 tile further. Or start with none.

![A rival nation's towns beside yours, with the standings in the corner](screenshots/rivals.png)

### Towns that grow into cities

Your capital starts as a small town. Each town owns the land around it, works that land for Food and
Production, and always has one project on the go: a unit, a building on one of its tiles, or a few
turns of focus on Food, Gold, or Science.

- People matter. A town's Food decides how many people it supports, and its population grows towards
  that number turn by turn.
- A town with enough people can grow into a **city**: wider borders, better buildings, and up to 3 free
  tiles settled at once, so building up wins land as well as spreading out.
- The town card shows everything at a glance: population, what the town makes each turn, who it trades
  with, and how close it is to becoming a city, and the panel shows a small picture of the town itself.

![A selected town washed in its colour, with its town card showing population, yields, trade, and progress towards a city](screenshots/town.png)

### A deeper economy

- **People settle land.** Each time a town or city gains a person, that person claims a free tile for it:
  the best-yielding one beside its land and inside its borders. Settled land counts towards victory just
  like land you buy.
- **Where a building stands matters.** An Observatory or a Skystone Mine gains +1 for each Spires tile
  beside it, a Sawmill +1 for each Cloudwood tile, and an Orchard +1 for each Rain Catcher, up to +2; a
  Bazaar gains +1 Gold on or beside a Lantern Path, bridge, or town. When you pick a building's tile, each
  choice shows what it would add, best first.
- **The Sail Mill** needs no technology, but only stands on an island's rim, where the wind blows, and
  makes a little more where Open Sky is all around.
- **A project queue.** Line up to 3 more projects after a town's current one, and each starts by itself
  when the one before it finishes.
- **Rush it.** Finish a town's project with Gold instead of waiting, at 2 Gold for each Production it
  still needs (at least 5 Gold). It finishes when you end your turn.

![Choosing a town's next project, with the project queue](screenshots/projects.png)

### Two ways to take land

You win by territory, and you choose how to get it. Buy tiles one at a time with Gold, next to your
border or across a bridge from it, at a price that climbs with every tile you own. Or train a
**Founder**, walk it to fresh ground, and plant a whole new town; each Founder costs more than the last, so
choose your ground well. Tiles you can claim are ringed in white,
so the edge of your nation is always easy to read.

![Claiming a tile at the edge of the nation](screenshots/claim.png)

### Lantern Paths, bridges, and trade

Builders lay **Lantern Paths**, roads that join your towns into trade routes. Every route gives both ends
extra Food, Production, and Gold, so a well-connected nation outgrows a scattered one.

You don't have to lay a road tile by tile: stand a Builder in a town, choose **Lay Path to a Town**, and it
finds the way that needs the fewest new paths, re-using the bridges and paths you already have, then
walks off and builds the whole road by itself.

- **Builder bridges.** Learn Anchorstones and your Builders can bridge the Open Sky, up to 2 tiles out from
  land, so a gap of up to 4 tiles can be closed from both sides. A bridge you build works just like the
  ones the world was made with.
- **Sky Docks.** Learn Sky Harbors and towns can build Sky Docks on the island rim. Two of your towns whose
  docks stand within 6 tiles of each other trade as if joined by road, even across Open Sky.

![A Builder laying a Lantern Path between two towns](screenshots/road.png)

### Airships, wind, and weather

Bridges only go so far. Learn Skysails and your towns can build **Airships**, which fly over anything,
pass under bridges, and carry a unit to islands nothing else can reach. Put a Founder aboard and the whole
map opens up.

The sky has weather now. Long **wind lanes** blow across the Open Sky: fly straight along one and an
airship goes twice as far, but fly straight into it and every tile costs double. **Storms** drift a tile a
turn; airships can't fly into one, and an airship caught under a storm sits out its turn. The map shows
where each storm will be next turn, so you can plan around it, and Stormriding lets your airships push
through. Units on foot and bridges don't notice the weather.

![An airship planning a flight across open sky](screenshots/airship.png)

![A storm drifting past the islands, with outlines showing where it will be next turn](screenshots/weather.png)

### Fog of war, exploring, and ruins

You see the whole world while you choose where to start. Found your capital and the cloud comes down:
from then on you know only what your nation has seen, and you can only move, claim, found towns, or
build where you have explored. Rival units show only while they're in sight.

- Give a unit the **Explore** order and it heads off by itself, turn after turn, towards whatever will show
  it something new.
- **Ruins** left by the builders of the bridges lie scattered across the islands, marked by a broken arch.
  The first unit on foot to stop on one searches it and might find Gold, Science, building materials, a
  Builder, or old charts of the sky. Each ruin can be searched only once, by whoever gets there first.

![Fog of war: the islands your nation hasn't explored yet lie under cloud](screenshots/fog.png)

### Orders that carry themselves out

Tap a unit to see every tile it can reach this turn. Tap somewhere further away and you get the whole
route, with each stop numbered by how many turns away it is; the unit then travels there by itself, turn
after turn, going around other nations' units on the way. Units with nothing to do can **Stand Guard** so
they stop asking for orders, and **End Turn** won't let you forget an idle town or unit: it takes you
straight to the first one still waiting. A turning cog floats over each of your units that still needs
orders, and a shield, compass, or lantern shows a unit standing guard, exploring, or laying a road.

### 27 technologies in three branches

Spend Science on a tree of 27 technologies, nine tiers deep:

- **Stone**: industry and defence. Mines, forts, stronger town centers, cheaper land, cheaper cities, wider
  borders, and bridges of your own.
- **Lore**: growth, trade, and science. Observatories, Bazaars, faster-growing towns, richer trade routes,
  and wider sight.
- **Wind**: airships and travel. Sawmills, Airships, Harpooners, Lantern Paths, faster units, Sky Docks, and roads that
  speed you along.

Tiers open as your nation learns more, from any branch, so you can spread evenly or push one branch far
ahead of the others.

- **The ninth tier** changes the rules rather than adding numbers: **Heartstone Works** halves the
  Production cost of buildings, the **Great Almanac** makes your capital earn 1 Gold a turn for each
  technology you know, and **Tempest Sails** lets an Airship carry two units.
- **Links between the branches.** Two technologies need one from another branch too: Guild Charters needs
  Wayfinding, and Keystone Vaults needs Sky Charts.
- **Studies.** Once you know a whole branch, spare Science always has a use: each Study adds 1 Production,
  Science, or Gold a turn at your capital, and each costs more than the last.

![The technology tree, with three branches nine tiers deep](screenshots/tech.png)

### War, if you want it

In a game with rivals, you choose at New Game whether war is allowed; solo games are always peaceful.

- Any nation can declare war on another, and the declarer has to wait until the next round to strike, so
  nobody is caught without warning. A war ends by itself after 8 quiet rounds.
- **No luck.** Before you tap **Attack**, the panel shows you exactly what will happen. Standing guard, Crags,
  Cloudwood, a unit's own land, forts, and town walls all help a defender; a bridge leaves it exposed. Wounded
  units heal each turn they don't fight.
- **Closed borders.** At peace, no unit on foot may cross into another nation's land. War opens the way in.
- **Holding land.** A Soldier standing on enemy land stops it yielding anything for its owner or carrying
  trade, and after 3 turns the tile is freed for anyone to claim, losing any building or improvement on it.

![An attack preview on an enemy unit during a war](screenshots/war.png)

**Forts.** Learn Warding and your Builders can put up forts. A Soldier or Harpooner standing in one defends 250%
better and heals faster, and no enemy can hold your land around it while it stands.

![A fort with a Harpooner in it at the edge of the nation, and an enemy Soldier close by](screenshots/fort.png)

**Harpooners.** Learn Skysails and your towns can train Harpooners, who shoot enemy units from 2 tiles away, or 3 from
a fort or town, and take no damage back. A ring marks every unit they can shoot, with what the shot would do. They are
weak up close and can't hold land, so keep Soldiers beside them.

![A Harpooner in a fort about to shoot an enemy Soldier, with the damage shown under its target](screenshots/harpooner.png)

### Sieges and conquest

Towns, cities, and even capitals can change hands.

- Walk a Soldier into an enemy town that nobody is defending, or fight your way in, and the siege begins. The town
  stops growing, building, and trading, and after 3 turns (5 for a capital) it is yours, with all its land and
  buildings.
- Walls make a defended town hard to storm, and a defended city or capital harder still. An empty one falls to a
  single Soldier, so guard yours. If a town is besieged, drive the Soldier out before the count runs down.
- A nation that loses its capital rules on from its largest town. One that loses its last town is defeated, and the
  last nation left wins by **conquest**.
- Rivals defend their towns, come to the relief of besieged ones, and, at a steady pace, come for yours. Relaxed rivals
  never take a town.
- The first time each part of war comes up in a game, its notification explains what it means and what you can do.

![A rival's town under siege, with the turns left on its label](screenshots/siege.png)

![A red banner warns that your own capital is under siege](screenshots/capital-siege.png)

### Score, medals, and the Daily Island

- **Score.** Every game ends with a score for your land, people, technologies, trade routes, cities, ruins
  searched, Studies, and towns taken in war, line by line. With rivals, every nation's score is listed, and the game remembers
  your best score for each map size.
- **Medals and par.** A few moments into each game, the game works out **par**: the turn on which the
  computer would win your map alone, with your charter. Win by territory no later than 125% of par and you
  earn a gold, silver, or bronze medal for how you did against it.
- **The Daily Island.** One map a day, the same for everyone, with one steady rival and war on. The title
  screen shows the day's result and your streak of days won in a row, and **Copy Result** puts a line on
  your clipboard to share. Nothing is sent anywhere.

![The game-over screen with the score breakdown and a medal](screenshots/victory.png)

![The title screen, with Continue and the Daily Island](screenshots/title.png)

### Help when you want it

- **A guide** for your first game: a card names one step at a time, from founding your capital to growing
  your first city, with **Show me** to point at what it means. Steps you've already done are skipped, and
  once every step is done the guide bows out by itself. Turn it back on in Settings any time.
- **Undo** takes back your last action this turn, and the one before that, for slips of the finger. It
  isn't for scouting: anything that showed you something new can't be undone.
- **Yields** numbers each tile of your land with its Food, Production, Gold, and Science, so you can see
  where your nation's wealth comes from.

### Built for a phone

- Drag to pan, pinch to zoom, tap to select, with an interface size you can change.
- A **minimap** shows the whole world and your place in it. Tap it to jump anywhere, drag its corner to
  resize it, or fold it away.
- A **notification list** keeps every event (finished projects, new technologies, growing towns, settled
  land, ruins found, storms, rivals' progress, wars, and sieges) so nothing is lost if you look away. Tap one to
  jump to where it happened.
- The game **autosaves** every turn and whenever you leave, and there are three save slots of your own.
  **Continue** picks up where you stopped.
- Settings for interface size, camera tilt, frame rate (30 frames a second saves battery), autosave, the
  guide, sound, the wind and chimes behind a game, and day and night.
- A **How to Play** page is built into the game.

![The notification list](screenshots/notifications.png)

## What's coming

Hex Nations is in active development. These are ideas being considered for later. They are plans, not
promises: details will change, and some may not make it.

**Busier rivals.** Rival nations that lay Lantern Paths for trade, train Builders, build forts, and fly
Airships to reach other islands.

**More to war.** Airships that fight, and ways to make peace, such as offered truces and alliances.

**New game modes.**

- **Drowned world**: the seas are retreating from a flooded world, and nations race to reclaim the land as
  it surfaces.
- **Discovery draft**: instead of the fixed technology tree, spend Science to draw three random discoveries
  and keep one, so each game builds differently.

**More life in the world.** Music, a display font for titles, and people moving about in your towns.

## Feedback

Found a bug or have an idea? Open an [issue](../../issues). It helps to say which version you have (it is
shown in the corner of the title screen) and, for anything about a particular map, the map seed.
