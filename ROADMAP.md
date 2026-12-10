# Biome Storms: Roadmap

## Design pillars

1. **Hunker down.** A storm is a siege by the weather. The right play is to get everything inside and wait it out.
2. **Walls matter.** Thick walls made of strong materials are what keep you alive in the big ones.
3. **Real aftermath.** Every storm leaves debris that has to be mined and cleared.
4. **TPS-light.** No per-tick scans of the whole map. Do the work on rare ticks, in small random batches.

---

## 1. Core systems (shared by every storm)

### 1.1 Storm lifecycle
- **Warning** (letter): "A [severity] [storm] is approaching. It will arrive in about X hours." The warning time scales with severity: big storms give more notice.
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
- Every storm uses a heavy weather overlay (like the Reddit screenshot that inspired the mod).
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

---

## 2. Storm types

### 2.1 Blizzard
**Biomes:** tundra, ice sheet, sea ice, boreal forest (and cold temperate in winter at low odds)
- The temperature crashes well below a normal cold snap and holds there. Frostbite is near-certain without layered cold gear (parka + duster, wool).
- Heavy snow cover slows movement to a crawl.
- **Snowdrift blocks:** mineable, pile against walls and doors, and slowly melt into water filth once the temperature rises (so leaving them is an option, just a messy one).
- Roof load: long unsupported roof spans can collapse under snow at tier 3 and above, so roof supports matter.
- Crops and outdoor plants freeze and die; outdoor food spoils... or freezes, which is fine.

### 2.2 Sandstorm
**Biomes:** desert, extreme desert, arid shrubland
- Near-zero visibility (the worst of the three).
- Abrasion: exposed pawns slowly take scratch damage, and get a lung irritation hediff at higher tiers.
- **Sand dune blocks:** mineable, cover floors, crops and solar panels. Clearing them can give a small amount of sand (a possible link with Þjappa-style materials later).
- Solar panels buried by dunes stop working until cleared.

### 2.3 Typhoon
**Biomes:** tropical rainforest, tropical swamp, coastal maps in warm temperate biomes
- Wind damages walls and structures over time. Wood and thin walls fail first.
- **Flying debris:** occasional falling-object impacts (like the existing skyfaller and meteorite mechanics) that hit whatever is below.
- **Rubble and wreckage blocks:** mineable, give small amounts of stone chunks and wood.
- Flooding on low ground: temporary shallow water on the map's lowest cells.
- Wind turbines take heavy damage unless switched off (add a "storm lock" toggle to turbines).

---

## 3. Later ideas (not for v1)
- Storm shelters / storm shutters: a buildable reinforced shutter for windows and doors.
- Barometer building that gives extra warning time.
- Thunder snow and dust devils as tier 4 extras.
- Compatibility pass for popular biome mods and Combat Extended (accuracy penalty hooks).
- Sound design: howling wind, sand hiss, typhoon roar (ElevenLabs).
- Textures for debris blocks and overlays (Higgsfield).

---

## 4. Build order
1. Mod skeleton: About.xml, folder layout, Harmony, mod settings (sliders above).
2. Storm GameCondition base class: lifecycle, warning letter, severity roll.
3. Visibility overlay and accuracy penalty.
4. Exposed-wall cache plus rare-tick damage roller.
5. Debris block defs and spawner (growing depth).
6. Blizzard (first storm, full feature set).
7. Sandstorm.
8. Typhoon (including the flying-debris impacts).
9. Balance pass and TPS test with a mid-size colony.
10. Art and sound.
