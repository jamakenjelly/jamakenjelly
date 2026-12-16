# jamakenjelly

ARK server tools: plugins and server managers for my O.W.S.C clusters, shared for anyone running their own.

## Server managers
| Game | Repo | What it is |
|---|---|---|
| ASE | [ASEARKServerManager](https://github.com/jamakenjelly/ASEARKServerManager) | My ARK: Survival Evolved server manager. Latest: 1.1.0.105 - server window icons on the taskbar (ASE square, green PVE / orange PVP), profile edits kept until Save or server start, custom maps kept in every profile. |
| ASA | [ASAARKServerManager](https://github.com/jamakenjelly/ASAARKServerManager) | My ARK: Survival Ascended server manager. Latest: 1.1.0.204 - server window icons on the taskbar (ASA round, green PVE / orange PVP), profile edits kept until Save or server start, new maps Bjarnheim / Dragontopia / Svartalfheim with Active Map Mod filled in, AsaApi cache watch with Discord messages. |
| Original | [ServerManagers-source-ase-original](https://github.com/jamakenjelly/ServerManagers-source-ase-original) | (private) The original manager fork (based on Bletch1971's ServerManagers), before the ASA features were merged in. |

## Manager and plugin source code

All plugin source is kept in one private repo, split by game: [ARK-Plugins-Source](https://github.com/jamakenjelly/ARK-Plugins-Source) (private)
- [ASE plugins source](https://github.com/jamakenjelly/ARK-Plugins-Source/tree/main/ASE)
- [ASA plugins source](https://github.com/jamakenjelly/ARK-Plugins-Source/tree/main/ASA)
- [ASE server manager source](https://github.com/jamakenjelly/ARK-Plugins-Source/tree/main/ASE/ServerManager)
- [ASA server manager source](https://github.com/jamakenjelly/ARK-Plugins-Source/tree/main/ASA/ServerManager)

Each plugin repo below holds the release only (DLL + config).

## ARK: Survival Evolved (ASE) plugins
ArkApi 3.56.

| Plugin | What it does |
|---|---|
| [ASE-PluginCrashManager](https://github.com/jamakenjelly/ASE-PluginCrashManager) | Saves the world and restarts the server when it crashes (based on the original in ArkServerApi/ASE-Plugins). |
| [ASE-IdleServerOptimizer](https://github.com/jamakenjelly/ASE-IdleServerOptimizer) | Lowers the tick rate while no one is online to cut idle CPU, without pausing breeding. |
| [ASE-NoArtifactCrates](https://github.com/jamakenjelly/ASE-NoArtifactCrates) | Removes cave artifact crates so they can't block passages. |
| [ASE-AllEngrams](https://github.com/jamakenjelly/ASE-AllEngrams) | Learn all engrams the easy way (based on the original in ArkServerApi/ASE-Plugins). |
| [ASE-ArkEventsRevival](https://github.com/jamakenjelly/ASE-ArkEventsRevival) | Brings back the seasonal events (Fear Evolved, Winter Wonderland, Love Evolved...) with event creatures, bosses, drops and Discord announcements. |
| [ASE-ExtinctionEventManager](https://github.com/jamakenjelly/ASE-ExtinctionEventManager) | Extinction: cleans up stuck or wandering Orbital Supply Drop / Element Vein Horde creatures, blocks meteor showers, and drops meteors on bases built past the map edge. |
| [ASE-ExtinctionNotify](https://github.com/jamakenjelly/ASE-ExtinctionNotify) | Extinction: announces Orbital Supply Drops and Element Veins with their tier and Lat/Lon. |
| [ASE-ExtinctionProtection](https://github.com/jamakenjelly/ASE-ExtinctionProtection) | Extinction: stops tamed dinos from damaging OSD crates and Element Veins (gatherers still allowed). |

## ARK: Survival Ascended (ASA) plugins
AsaApi.

| Plugin | What it does |
|---|---|
| [ASA-PluginCrashManager](https://github.com/jamakenjelly/ASA-PluginCrashManager) | Saves the world and restarts the server when it crashes (port of the original in ArkServerApi/ASE-Plugins). |
| [ASA-IdleServerOptimizer](https://github.com/jamakenjelly/ASA-IdleServerOptimizer) | Lowers the tick rate while no one is online to cut idle CPU, without pausing breeding. |

## Private plugins (testing / unavailable)
These run on my servers or are still being built, and are not public yet - the links only open for me.

### ARK: Survival Evolved (ArkApi 3.56)
| Plugin | What it does | Status |
|---|---|---|
| [AntiMeshV8](https://github.com/jamakenjelly/ASE-AntiMeshV8) | Anti-mesh detection and rollback. Two triggers - past the collision buffer, or floating over a void - with a walking-on-collision exemption. Water is judged... | Testing / unavailable |
| [CheatPrevention](https://github.com/jamakenjelly/ASE-CheatPrevention) | Cheat detection: aim-pattern and hit-rate checks that log and alert (no kicks), plus a movement-speed stat check (MovementGuard, logs only until Kick is... | Testing / unavailable |
| [ClusterLoginGuard](https://github.com/jamakenjelly/ASE-ClusterLoginGuard) | One login per Steam/Epic ID across the cluster. A second login attempt while the first session is still live is refused, telling the player which map to log... | Testing / unavailable |
| [CraftSpeed](https://github.com/jamakenjelly/ASE-CraftSpeed) | Speeds up crafting in structures - forges, fabricators, chem benches, replicators, terminals - by hooking UPrimalInventoryComponent.GetCraftingSpeed. Global... | Testing / unavailable |
| [CrossBan](https://github.com/jamakenjelly/ASE-CrossBan) | Bans a player, or an IP address directly, across every server in the cluster at once, using a shared MySQL table. Ban key works for both Steam and Epic... | Testing / unavailable |
| [CrossChat](https://github.com/jamakenjelly/ASE-CrossChat) | Relays global chat between every server in the cluster via a shared MySQL table. Server name auto-derived from the map. Local chat is never blocked. | Testing / unavailable |
| [DamageNumbers](https://github.com/jamakenjelly/ASE-DamageNumbers) | Floating damage text coloured per viewer - green for damage you caused, red for everyone else's. Split out of DamageAdjuster; carries only the damage text. | Testing / unavailable |
| [DeathCacheRetriever](https://github.com/jamakenjelly/ASE-DeathCacheRetriever) | A player recovers their OWN death bag or corpse: the items are moved into their inventory rather than the player teleported to the body. Ownership is read... | Testing / unavailable |
| [DinoGender](https://github.com/jamakenjelly/ASE-DinoGender) | /cg swaps the gender of the tamed dino you are looking at (male to female and back). Own tribe only; admins can change any tamed dino. Refused while... | Testing / unavailable |
| [DinoHarvestFilter](https://github.com/jamakenjelly/ASE-DinoHarvestFilter) | Whitelist what an allow-listed dino (default: Tek Strider) is allowed to keep. Create a folder in the dino's inventory (default name 'harvest') and drag in... | Work in progress |
| [ElementConversionUnlock](https://github.com/jamakenjelly/ASE-ElementConversionUnlock) | Makes Extinction's Element<->Element Dust<->Element Shards conversion recipes craftable at an Obelisk/Tribute Terminal, not just a City Terminal. Two... | Work in progress |
| [Farm](https://github.com/jamakenjelly/ASE-Farm) | Allows explicitly whitelisted carried dinos to attack and harvest while preventing creature damage. | Testing / unavailable |
| [FillFertilizer](https://github.com/jamakenjelly/ASE-FillFertilizer) | /fert tops up every owned crop plot in range with Fertilizer, pooled from the player's own inventory and any nearby owned Dung Beetle. Same even-split... | Testing / unavailable |
| [FillTurret](https://github.com/jamakenjelly/ASE-FillTurret) | Chat command that pools ammo from the player's inventory and nearby storage containers, then evenly redistributes it (one full stack per turret by default)... | Testing / unavailable |
| [Gen2BiomeNotifier](https://github.com/jamakenjelly/ASE-Gen2BiomeNotifier) | Announces which resource (Ambergris, Crystal, Sulfur, Element Shards, Obsidian, Oil, Element Dust, Black Pearls) is currently available from Genesis Part... | Testing / unavailable |
| [Gen2MissionEdit](https://github.com/jamakenjelly/ASE-Gen2MissionEdit) | Adjusts Genesis 2 mission behaviour that the game exposes no setting for. Currently: halves the impact damage the race canoe takes when it hits a rock... | Work in progress |
| [GenesisMissionAutoComplete](https://github.com/jamakenjelly/ASE-GenesisMissionAutoComplete) | Starting a Genesis mission records it as completed for that player, with no loot and without ending the run - they can still play it, fail it, or walk away.... | Testing / unavailable |
| [HandcuffTimeout](https://github.com/jamakenjelly/ASE-HandcuffTimeout) | Player types /cuffed to start a countdown (kills them if still restrained when it expires) or /uncufed to cancel it early. Stops indefinite handcuff griefing. | Testing / unavailable |
| [ItemIdDump](https://github.com/jamakenjelly/ASE-ItemIdDump) | Writes the game's master item list (item names and their ID numbers) to item-ids.json once the server has loaded. Read-only. | Work in progress |
| [ItemWeightReduction](https://github.com/jamakenjelly/ASE-ItemWeightReduction) | Reduces item carry weight by a configurable percentage, globally or per item class, applied when items are created. | Testing / unavailable |
| [Lottery](https://github.com/jamakenjelly/ASE-Lottery) | Shared MySQL ArkShop-points lottery with a random bonus | Testing / unavailable |
| [ModifiedSpawnLevelDistribution](https://github.com/jamakenjelly/ASE-ModifiedSpawnLevelDistribution) | Raises the chance of higher-level wild creature spawns using temporary, Aquatica-safe level-distribution overrides. FixedSpawnLevels can also force a... | Testing / unavailable |
| [MutationChanceBooster](https://github.com/jamakenjelly/ASE-MutationChanceBooster) | Gives bred baby dinos an extra, independent per-side chance to roll one bonus mutation point, capped at your server's mutation limit. | Testing / unavailable |
| [NameChanger](https://github.com/jamakenjelly/ASE-NameChanger) | Validates player character names, tribe names and dino names against disallowed patterns, blocking or auto-renaming to a random approved name. | Testing / unavailable |
| [NetGunBlocker](https://github.com/jamakenjelly/ASE-NetGunBlocker) | Blocks the Net Gun/Net Projectile Trap immobilization from applying to configured target categories (players, tamed dinos, wild dinos). | Work in progress |
| [NewPlayerProtection](https://github.com/jamakenjelly/ASE-NewPlayerProtection) | Tribe-wide PVP/PVE modes with shared state, anti-grief protection and protected-base building rules. | Work in progress |
| [NoBuildNearLandmarks](https://github.com/jamakenjelly/ASE-NoBuildNearLandmarks) | Blocks structure placement near map-owned landmark actors (obelisks, tribute/mission terminals, player spawn points). Split out of PVPVE's build-restriction... | Testing / unavailable |
| [OfflinePlayerCleanup](https://github.com/jamakenjelly/ASE-OfflinePlayerCleanup) | Automatically removes a sleeping player body after too many offline days, or immediately if the player transferred to another map. Tracks online/offline... | Testing / unavailable |
| [PVPVE](https://github.com/jamakenjelly/ASE-PVPVE) | Tribe-wide PVP/PVE modes with shared state, anti-grief protection and protected-base building rules. | Work in progress |
| [PVPVEBossGuard](https://github.com/jamakenjelly/ASE-PVPVEBossGuard) | Diagnoses and optionally separates PVE and PVP players during boss arena mass teleports. | Work in progress |
| [PlayerDesyncMonitor](https://github.com/jamakenjelly/ASE-PlayerDesyncMonitor) | Monitors players for desync (position mismatches between client and server). | Work in progress |
| [RaidBaseAnnouncer](https://github.com/jamakenjelly/ASE-RaidBaseAnnouncer) | Announces raid bases in chat when they appear and when they are gone, and answers /raid with the current one's map coordinates. Recognises bases by... | Work in progress |
| [RaidBaseBuilder](https://github.com/jamakenjelly/ASE-RaidBaseBuilder) | Admin saves a real base as a template by looking at one of its structures, then rebuilds it elsewhere as a raid base - loaded turrets, a vault of... | Work in progress |
| [ResourcePuller](https://github.com/jamakenjelly/ASE-ResourcePuller) | Create a "pull" folder in a structure's inventory (ARK's own "New Folder" button), drop a blueprint/engram in it, then use /p <amount> - it pulls the raw... | Testing / unavailable |
| [SaveOnJoin](https://github.com/jamakenjelly/ASE-SaveOnJoin) | Saves the world when a player joins. | Work in progress |
| [SimpleDino](https://github.com/jamakenjelly/ASE-SimpleDino) | Dino stat display (/show), stat-tag renaming (/renamedino), ranged baby claiming (/claim) with configurable claim settings, a force-cuddle-only... | Testing / unavailable |
| [SteamNameMask](https://github.com/jamakenjelly/ASE-SteamNameMask) | Reports a fixed placeholder name to Steam's game-server player list, so A2S_PLAYER scrapers cannot see who is online. In-game names are untouched. | Testing / unavailable |
| [StorageLink](https://github.com/jamakenjelly/ASE-StorageLink) | Turns a vault into a sorting hopper for Tek Dedicated Storage. /linkstorage renames the container you are standing at, and from then on anything put in it... | Testing / unavailable |
| [StriderBlacklist](https://github.com/jamakenjelly/ASE-StriderBlacklist) | Controls what an allow-listed dino (default: Tek Strider) is allowed to keep from harvesting. Create a folder in the dino's inventory (default 'harvest')... | Testing / unavailable |
| [StriderCryo](https://github.com/jamakenjelly/ASE-StriderCryo) | Adds a /podstrider command that puts a tamed, allow-listed dino (default: Tek Strider) into an empty cryopod the player ALREADY owns - one is never created,... | Testing / unavailable |
| [StructureCollision](https://github.com/jamakenjelly/ASE-StructureCollision) | Lets structures be placed against and into world collision (caves, cliffs). A moment after placement it checks whether a shot from the player's position... | Testing / unavailable |
| [TrackExplorerNotes](https://github.com/jamakenjelly/ASE-TrackExplorerNotes) | /ten draws a floating tag above the nearest MaxResults unclaimed Explorer Note/Dossier chests. /exp shows every unclaimed chest of every type, uncapped.... | Work in progress |
| [TrackWildDino](https://github.com/jamakenjelly/ASE-TrackWildDino) | /twd <species> [level] draws a floating name/level tag above matching wild dinos map-wide (up to 10), falling back to the closest-level match if no exact... | Testing / unavailable |
| [TransferBufferGuard](https://github.com/jamakenjelly/ASE-TransferBufferGuard) | Mitigates the Outgoing Reliable Buffer Overflow crash on server transfer by capping engram count, and optionally handling item overflow via ARK's native... | Testing / unavailable |
| [TurretCorpsePassThrough](https://github.com/jamakenjelly/ASE-TurretCorpsePassThrough) | Turret shots pass through dead dinos and dead players instead of being soaked up by the body, so they reach the live target behind it. | Testing / unavailable |
| [UploadOriginCheck](https://github.com/jamakenjelly/ASE-UploadOriginCheck) | Removes tamed dinos whose 'Tamed on' or 'Uploaded from' server name does not contain the configured text (default O.W.S.C). Starts in dry-run mode, which... | Work in progress |
| [WeatherWarning](https://github.com/jamakenjelly/ASE-WeatherWarning) | Detects weather event start functions, displays HUD notifications, and can block selected weather events. | Testing / unavailable |
| [WeekendRates](https://github.com/jamakenjelly/ASE-WeekendRates) | Weekend rate factors that rebase on Genesis mission and map multiplier changes instead of overwriting them. | Testing / unavailable |
| [WelcomeMessage](https://github.com/jamakenjelly/ASE-WelcomeMessage) | Sends a configurable welcome chat message to a player on login, with {0} replaced by their character name. | Testing / unavailable |
| [WildDinoRecolor](https://github.com/jamakenjelly/ASE-WildDinoRecolor) | Recolors wild dino spawns using only valid ARK Color IDs (skips the 101-200 gap that renders black/invisible). Every region gets its own random pick by... | Testing / unavailable |
| [ZenSpyglass](https://github.com/jamakenjelly/ASE-ZenSpyglass) | Shows compact creature level-point stats and player GPS while visibly aiming at a living dino. | Testing / unavailable |

### ARK: Survival Ascended (AsaApi)
| Plugin | What it does | Status |
|---|---|---|
| [CrossChat](https://github.com/jamakenjelly/ASA-CrossChat) | Relays global chat between every server in the cluster via a shared MySQL table. Server name auto-derived from the map. Local chat is never blocked. | Testing / unavailable |
| [GenesisMissionAutoComplete](https://github.com/jamakenjelly/ASA-GenesisMissionAutoComplete) | Starting a Genesis mission records it as completed for that player, with no loot and without ending the run - they can still play it, fail it, or walk away.... | Testing / unavailable |
| [ItemIdDump](https://github.com/jamakenjelly/ASA-ItemIdDump) | Writes the game's master item list (item names and their ID numbers) to item-ids.json once the server has loaded. Read-only. | Testing / unavailable |

---
Browse by game: [ASE repos](https://github.com/jamakenjelly?tab=repositories&q=topic%3Aase) · [ASA repos](https://github.com/jamakenjelly?tab=repositories&q=topic%3Aasa)
