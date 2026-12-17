# Hex Nations

**A turn-based strategy game for Android, set among floating sky islands.**

Found a nation on an island in the sky, raise towns into cities, string lantern-lit roads across the
bridges between islands, and fly airships to the ones no bridge reaches. Claim enough of the world before
the turns run out and the sky is yours.

![A nation spread over four islands, joined by bridges](screenshots/overview.png)

> **Alpha.** This is the first alpha release. It is a complete solo game you can play from the first
> town to a win, but it is still being built: there are no rival nations yet, and plenty will change.
> See [What's coming](#whats-coming). Feedback is very welcome.

This repository only hosts the downloads. The game's source code is private.

- [Download and install](#download-and-install)
- [Features](#features)
- [What's coming](#whats-coming)
- [Rules and how to play](RULES.md)

## Download and install

1. Open the [latest release](../../releases/latest) on your Android phone.
2. Download the `.apk` file under **Assets**.
3. Open it. If Android asks, allow your browser to **install unknown apps**.
4. Android may show a Play Protect warning because the game isn't from the Play Store; choose to install anyway.

To update, install the newer APK over the old one; your saved games are kept.

**Needs:** Android 8.0 or newer on a 64-bit (arm64) phone. The game plays in landscape and works offline.

## Features

### A new world of sky islands every game

Every map is grown from a seed: a scatter of islands of grassland, plains, desert, forest, hills, and
peaks, with open sky between them. Some islands are joined by bridges that came with the world; others
can only be reached by air.

- Four map sizes, from a quick Small map to a sprawling Extra Large one.
- Choose small, crowded islands or a few big ones, and how many bridges join them.
- Set your own finish line: how much land wins the game, and how many turns you have (or no limit).
- A live preview shows the exact map before you start. Like it? Note the seed and play it again, or
  share it with a friend.
- Name your nation and pick its colour.

![The New Game screen with a live preview of the map](screenshots/new-game.png)

### Towns that grow into cities

Your capital starts as a small town. Each town owns the land around it, works that land for Food and
Production, and always has one project on the go: a unit, a building on one of its tiles, or a few
turns of focus on Food, Gold, or Science.

- People matter. A town's Food decides how many people it supports, and its population grows towards
  that number turn by turn.
- A town with enough people can grow into a **city**: wider borders and better buildings.
- The town card shows everything at a glance: population, what the town makes each turn, who it trades
  with, and how close it is to becoming a city.

![A town card showing population, yields, and progress towards a city](screenshots/town.png)

![Choosing a town's next project](screenshots/projects.png)

### Two ways to take land

You win by territory, and you choose how to get it. Buy tiles one at a time with Gold, next to your
border or across a bridge from it, at a price that climbs with every tile you own. Or train a
**Founder**, walk it to fresh ground, and plant a whole new town. Tiles you can claim are ringed in white,
so the edge of your nation is always easy to read.

![Claiming a tile at the edge of the nation](screenshots/claim.png)

### Lantern Paths and trade

Builders lay **Lantern Paths**, roads that join your towns into trade routes. Every route gives both ends
extra Food, Production, and Gold, so a well-connected nation outgrows a scattered one.

You don't have to lay a road tile by tile: stand a Builder in a town, choose **Lay Path to a Town**, and it
finds the way that needs the fewest new paths, re-using the bridges and paths you already have, then
walks off and builds the whole road by itself.

![A Builder laying a road between two towns](screenshots/road.png)

![A town trading with its neighbour along a finished road](screenshots/trade.png)

### Airships

Bridges only go so far. Learn Skysails and your towns can build **Airships**, which fly over anything,
pass under bridges, and carry a unit to islands nothing else can reach. Put a Founder aboard and the whole
map opens up.

![An Airship planning a flight across open sky](screenshots/airship.png)

### Orders that carry themselves out

Tap a unit to see every tile it can reach this turn. Tap somewhere further away and you get the whole
route, with each stop numbered by how many turns away it is; the unit then travels there by itself, turn
after turn, going around anything in its way. Units with nothing to do can **Stand Guard** so they stop
asking for orders, and **End Turn** won't let you forget an idle town or unit: it takes you straight to
the first one still waiting.

### 24 technologies in three branches

Spend Science on a tree of 24 technologies, eight tiers deep:

- **Stone**: industry and defence. Mines, stronger town centers, cheaper land, cheaper cities, and wider borders.
- **Lore**: growth, trade, and science. Observatories, Bazaars, faster-growing towns, and richer trade routes.
- **Wind**: airships and travel. Sawmills, Airships, Lantern Paths, faster units, and roads that speed you along.

Tiers open as your nation learns more, from any branch, so you can spread evenly or push one branch far
ahead of the others.

![The technology tree](screenshots/tech.png)

### Built for a phone

- Drag to pan, pinch to zoom, tap to select, with an interface size you can change.
- A **minimap** shows the whole world and your place in it. Tap it to jump anywhere, drag its corner to
  resize it, or fold it away.
- A **notification list** keeps every event (finished projects, new technologies, growing towns, and
  arriving units) so nothing is lost if you look away. Tap one to jump to where it happened.
- The game **autosaves** every turn and whenever you leave, and there are three save slots of your own.
  **Continue** picks up where you stopped.
- Settings for camera tilt and frame rate (30 frames a second saves battery).
- A **How to Play** page is built into the game.

![The notification list](screenshots/notifications.png)

![Victory](screenshots/victory.png)

## What's coming

Hex Nations is in active development. These are the things being designed now. They are plans, not
promises: details will change, and some may not make it.

**Rival nations.** The biggest gap in the alpha is that you race only the turn limit. Computer-run nations
are planned: peaceful rivals at first, founding towns and claiming land by the same rules you play by,
with standings so you can see who is ahead. When the turns run out, the nation with the most land would
win.

**Nation charters.** Pick a charter when you start a game. Each would give a free first technology and a
lasting perk, so a nation of stoneworkers, scholars, or sky-sailors plays differently from turn one.

**Fog and ruins.** You would see the whole world while you choose where to start; founding your capital
brings the cloud down. After that you learn the map by exploring it, with an Explore order for your
scouts, and ruins left by the builders of the bridges to find and search.

**Wind and weather.** Wind lanes that speed an Airship along (or slow it down, flown the wrong way), and
drifting storms to steer around.

**More ways to grow.**

- Towns that settle nearby land by themselves as their population grows.
- Buildings that do better in the right spot (an Observatory beside the peaks, a Sawmill deep in the
  forest), and a mill that only works on an island's rim.
- Builders that can bridge gaps between islands, and Sky Docks that let far-apart towns trade by air.
- Spending Gold to rush a project.

**A deeper late game.** A ninth tier of technologies that change the rules rather than add numbers,
links between the branches, and repeatable Studies so spare Science always has a use.

**Score and medals.** A score at the end of every game, medals for fast wins, and a best score to beat.

**Further off.** Combat and new game modes are ideas for later.

## Feedback

Found a bug or have an idea? Open an [issue](../../issues). It helps to say which version you have (it is
shown in the corner of the title screen) and, for anything about a particular map, the map seed.
