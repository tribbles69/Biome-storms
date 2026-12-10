# Biome Storms: Roadmap

## Design pillars

1. **Hunker down.** A storm is a siege by the weather. The right play is to get everything inside and wait it out.
2. **Walls matter.** Thick walls made of strong materials are what keep you alive in the big ones.
3. **Real aftermath.** Every storm leaves debris that has to be mined and cleared.
4. **Know what's coming.** Better weather tech means more warning and more detail. Without it, you're guessing.
5. **TPS-light.** No per-tick scans of the whole map. Do the work on rare ticks, in small random batches.

---

## 1. Core systems (shared by every storm)

### 1.1 Storm lifecycle
- **Warning** (letter): how much it tells you depends on your meteorology tech (see section 2).
- **Prep window**: time to haul things inside, bring animals in, stock food, and reinforce walls.
- **Storm**: an active GameCondition (the same system as cold snaps and toxic fallout).
- **Aftermath**: the condition ends, the debris stays, and a letter says the storm has passed.

### 1.2 Severity tiers
| Tier | Name | Duration | Effects |
|---|---|---|---|
| 1 | Squall | ~0.5 day | Visibility drop, light debris. Mostly a nuisance. |
| 2 | Storm | ~1 day | Debris blocks doors; exposed pawns take a weather hit; weak structures (wood walls, crops, solar panels) take damage. |
| 3 | Severe | 2-3 days | Outside is a no-go without top gear; outer walls take real damage; heavy debris. |
| 4 | Cataclysmic | 3-5 days | Rolls a chance every few seconds on random outer walls to **destroy them outright**; outside is lethal; map-wide burial. |

- Severity is weighted by how harsh the biome is and how far into the game you are (colony age and wealth). A cataclysmic storm should be rare enough that you remember it.
- Mod options: frequency slider, max severity cap, toggle per storm type.

### 1.3 Visibility
- Every storm uses a heavy weather overlay.
- A big accuracy penalty for everyone outdoors, raiders included.
- Optional: storm raids, where raiders use the storm as cover. Rare and only from tier 2 up.

### 1.4 Exposed-wall damage (the "thick walls" mechanic)
- Only **exposed** walls get hit, meaning walls with an unroofed or outdoor cell next to them.
- If an outer wall is destroyed, the wall behind it becomes the new outer wall. A double layer of granite buys time; a single layer of wood is gone by morning.
- Damage scales with the wall material's HP and the storm tier. At tier 4, there's a chance the wall is destroyed outright.
- **Performance:** on a rare tick (every ~250 ticks), pick a small random batch of cells from a cached list of exposed walls. Rebuild the cache only when buildings change, not every tick.

### 1.5 Debris and cleanup
- Debris spawns as proper blocking buildings, not filth, so it actually blocks paths.
- It's cleared with existing jobs: **mining** for drifts, rubble and dunes, and **floor removal** for buried floors. No new work type.
- Fewer, bigger blocks that grow as the storm goes on (stacking depth), rather than thousands of separate things, to protect TPS.
- Debris piles up against walls and in doorways first, so you have to dig your way out.

### 1.6 Wind direction
- Each storm rolls its own wind direction (vanilla only tracks wind speed, as far as we know, so the mod keeps its own value).
- Exposed walls facing the wind take more damage. The exposed-wall cache is grouped by facing, so this costs nothing extra per tick.

---

## 2. Meteorology (forecasting tech)

The better your weather tech, the earlier you know and the more you know. With nothing, you get a short, vague warning.

| Tech level | Building | Research | What it tells you |
|---|---|---|---|
| None | - | - | Short warning (a few hours). "A storm is coming." No type or severity. |
| Neolithic/medieval | **Weather vane / storm glass** (wood, no power) | none | A bit more warning. Shows storm type. Shows wind direction. |
| Industrial | **Barometer** (steel, no power) | Meteorology | Longer warning. Shows severity tier. Pressure readout on the building (falling fast = big storm). |
| Industrial | **Weather station** (powered, needs a clear outdoor spot) | Meteorology | Much longer warning (1-2 days). Severity, rough duration and wind direction. A **forecast panel** (button on the building) with the next few days' outlook. |
| Spacer | **Weather radar** (powered, heavy) | Advanced meteorology | Earliest warning. Exact severity, duration and which walls will take the worst of it. Shows the eye's timing if eye storms are enabled. |
| Spacer (later) | **Weather satellite** via comms console | Orbital meteorology | Map-wide and world-map storm tracking, so caravans can avoid storms. |

- Only the best forecasting building on the map counts (no stacking), so the check is a single lookup when a storm is rolled. No ticking.
- Weather stations and radar exposed to the storm can be damaged, so you may lose the forecast mid-storm unless you shelter or repair them.
- Optional: a **storm siren** (powered) that sounds when a storm is close and pulls colonists indoors (draft-free "go inside" order).

---

## 3. Storm types

### 3.1 Blizzard
**Biomes:** tundra, ice sheet, sea ice, boreal forest (and cold temperate in winter at low odds)
- The temperature crashes well below a normal cold snap and holds there. Frostbite is near-certain without layered cold gear (parka + duster, wool).
- Heavy snow cover slows movement to a crawl.
- **Snowdrift blocks:** mineable, pile against walls and doors, and slowly melt into water filth once the temperature rises.
- Roof load: long unsupported roof spans can collapse under snow at tier 3 and above, so roof supports matter.
- Crops and outdoor plants freeze and die.

### 3.2 Sandstorm
**Biomes:** desert, extreme desert, arid shrubland
- Near-zero visibility (the worst of all the storms).
- Abrasion: exposed pawns slowly take scratch damage, and get a lung irritation hediff at higher tiers.
- **Sand dune blocks:** mineable, cover floors, crops and solar panels. Clearing them can give a small amount of sand.
- Solar panels buried by dunes stop working until cleared.

### 3.3 Typhoon
**Biomes:** tropical rainforest, tropical swamp, coastal maps in warm temperate biomes
- Wind damages walls and structures over time. Wood and thin walls fail first.
- **Flying debris:** occasional falling-object impacts that hit whatever is below.
- **Rubble and wreckage blocks:** mineable, give small amounts of stone chunks and wood.
- Flooding on low ground: temporary shallow water on the map's lowest cells.
- Wind turbines take heavy damage unless switched off (add a "storm lock" toggle to turbines).

### 3.4 Hailstorm
**Biomes:** temperate forest, temperate swamp, grasslands and other mild biomes (spring and summer)
- Short and violent. Hail hits everything that's **unroofed**: crops shredded, solar panels cracked, pawns and animals outside take blunt damage.
- Bigger tiers bring bigger hail, which can crack thin roofs (a small chance of roof collapse on wood-supported spans).
- **Ice blocks:** hail piles into small mineable heaps that melt into water filth.
- The temperate counterpart to the blizzard: brief, but it can wipe out a harvest in an afternoon.

### 3.5 Derecho
**Biomes:** temperate and boreal forest, grasslands, open plains
- A wall of straight-line wind that crosses the map from one side to the other in a few hours.
- **Falls trees:** trees in its path are knocked down into **fallen log blocks** (cleared for wood). A forested map is buried in timber afterwards.
- Hits one side of the base hard (uses the wind direction system), then moves on.
- Fast and brutal rather than long: a little prep window and a big cleanup.

### 3.6 Ice storm
**Biomes:** boreal forest, cold temperate (autumn and winter)
- Freezing rain coats everything in ice.
- Outdoor **power conduits, wind turbines and power lines can snap**, causing blackouts mid-storm.
- Ice-laden trees break and fall (shares the derecho's fallen log blocks).
- Iced ground slows movement and gives exposed pawns a chance to slip and fall (minor injuries).
- The quiet storm: low visibility and wall damage, but it cripples your power grid.

---

## 4. Maybe (nice to have, not essential)

### 4.1 Eye of the storm ("The Devil's Eye")
From the pirate council (Dec 2026). Kept as a maybe.
- On Severe and Cataclysmic typhoons, a calm lull comes partway through. A countdown letter warns you, visibility returns and the accuracy penalty lifts. A window to go out and repair.
- When the lull ends, the wind returns from the **opposite side** and hits the exposed walls there. An on-screen marker shows which side.
- Pawns still outside when the lull ends get hit by debris.
- Weather radar shows the eye's timing in advance.
- Mutiny clause: if the wind turn costs measurable tick time, or players can't tell which side is coming, keep the lull and drop the turn.
- Possible later extension: a "whiteout break" for blizzards.

### 4.2 Storm moods
- "We Held": mood boost and a little opinion gain for pawns who sheltered together in one room.
- "Stormtouched": a lingering mood debuff for pawns caught outside.

---

## 5. Later ideas (not for v1)
- Storm shutters: a buildable reinforced shutter for windows and doors.
- Thunder snow and dust devils as tier 4 extras.
- Salvage hidden in debris piles.
- "Weathered" marks on walls that survived a big storm (watch save size).
- Compatibility pass for popular biome mods and Combat Extended (accuracy penalty hooks).
- Sound design: howling wind, sand hiss, typhoon roar, hail on roofs (ElevenLabs).
- Textures for debris blocks, overlays and weather buildings (Higgsfield).

---

## 6. Build order
1. Mod skeleton: About.xml, folder layout, Harmony, mod settings (sliders above).
2. Storm GameCondition base class: lifecycle, warning letter, severity roll, wind direction.
3. Visibility overlay and accuracy penalty.
4. Exposed-wall cache (grouped by facing) plus rare-tick damage roller.
5. Debris block defs and spawner (growing depth).
6. Meteorology tier 1-2: storm glass and barometer, and warning letters that scale with tech.
7. Blizzard (first storm, full feature set).
8. Sandstorm.
9. Typhoon (including the flying-debris impacts).
10. Weather station and forecast panel.
11. Hailstorm, derecho and ice storm (sharing fallen log and ice debris).
12. Weather radar and storm siren.
13. Balance pass and TPS test with a mid-size colony.
14. Art and sound.
15. Maybes (eye of the storm, storm moods) if wanted.
