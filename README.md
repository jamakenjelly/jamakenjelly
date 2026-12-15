# jamakenjelly

ARK server tools: plugins and server managers for my O.W.S.C clusters, shared for anyone running their own.

## Server managers
| Game | Repo | What it is |
|---|---|---|
| ASE | [ASEARKServerManager](https://github.com/jamakenjelly/ASEARKServerManager) | My ARK: Survival Evolved server manager. |
| ASA | [ASAARKServerManager](https://github.com/jamakenjelly/ASAARKServerManager) | My ARK: Survival Ascended server manager. |
| Original | [ServerManagers-source-ase-original](https://github.com/jamakenjelly/ServerManagers-source-ase-original) | The original manager fork (based on Bletch1971's ServerManagers), before the ASA features were merged in. |

## ARK: Survival Evolved (ASE) plugins
ArkApi 3.56.

| Plugin | What it does |
|---|---|
| [ASE-IdleServerOptimizer](https://github.com/jamakenjelly/ASE-IdleServerOptimizer) | Lowers the tick rate while no one is online to cut idle CPU, without pausing breeding. |
| [ASE-NoArtifactCrates](https://github.com/jamakenjelly/ASE-NoArtifactCrates) | Removes cave artifact crates so they can't block passages. |
| [ASE-AllEngrams](https://github.com/jamakenjelly/ASE-AllEngrams) | Learn all engrams the easy way (based on the original All Engrams by Michidu). |
| [ASE-ArkEventsRevival](https://github.com/jamakenjelly/ASE-ArkEventsRevival) | Brings back the seasonal events (Fear Evolved, Winter Wonderland, Love Evolved...) with event creatures, bosses, drops and Discord announcements. |
| [ASE-ExtinctionEventManager](https://github.com/jamakenjelly/ASE-ExtinctionEventManager) | Extinction: cleans up stuck or wandering Orbital Supply Drop / Element Vein Horde creatures, blocks meteor showers, and drops meteors on bases built past the map edge. |
| [ASE-ExtinctionNotify](https://github.com/jamakenjelly/ASE-ExtinctionNotify) | Extinction: announces Orbital Supply Drops and Element Veins with their tier and Lat/Lon. |
| [ASE-ExtinctionProtection](https://github.com/jamakenjelly/ASE-ExtinctionProtection) | Extinction: stops tamed dinos from damaging OSD crates and Element Veins (gatherers still allowed). |

## ARK: Survival Ascended (ASA) plugins
AsaApi.

| Plugin | What it does |
|---|---|
| [ASA-IdleServerOptimizer](https://github.com/jamakenjelly/ASA-IdleServerOptimizer) | Lowers the tick rate while no one is online to cut idle CPU, without pausing breeding. |

## Private plugins (testing / unavailable)
These run on my servers but are not public yet - the links only open for me.

### ARK: Survival Evolved (ArkApi 3.56)
| Plugin | What it does | Status |
|---|---|---|
| [AntiMeshV8](https://github.com/jamakenjelly/ASE-AntiMeshV8) | Anti-mesh detection and rollback. Two triggers - past the collision buffer, or floating over a void - with a walking-on-collision exemption. Water is judged by ARK own immersion depth (the liquid-surface measure behind the walking-to-swimming transition) rather than movement mode, so shorelines and seated riders are classified correctly. Collision readings beyond MaxCredibleDepth are discarded as unreliable. Aquatics are never moved; their riders are checked on dismount. Attacks from behind collision deal no damage. Chat: /mesh8. Console: antimeshv8.reload. | Testing / unavailable |
| [CheatPrevention](https://github.com/jamakenjelly/ASE-CheatPrevention) | Cheat detection: aim-pattern and hit-rate checks that log and alert (no kicks), plus a movement-speed stat check (MovementGuard, logs only until Kick is enabled). Writes per-hit CSV logs. | Testing / unavailable |
| [ClusterLoginGuard](https://github.com/jamakenjelly/ASE-ClusterLoginGuard) | One login per Steam/Epic ID across the cluster. A second login attempt while the first session is still live is refused, telling the player which map to log out of first; if two are ever live at once anyway, both are closed. | Testing / unavailable |
| [CraftSpeed](https://github.com/jamakenjelly/ASE-CraftSpeed) | Speeds up crafting in structures - forges, fabricators, chem benches, replicators, terminals - by hooking UPrimalInventoryComponent.GetCraftingSpeed. Global multiplier with optional per-structure overrides. Player and dino crafting untouched. | Testing / unavailable |
| [CrossBan](https://github.com/jamakenjelly/ASE-CrossBan) | Bans a player, or an IP address directly, across every server in the cluster at once, using a shared MySQL table. Ban key works for both Steam and Epic accounts, and can auto-block the account's last-known IP too. Commands (admin-only, plus RCON equivalents): /ban, /unban, /banip, /unbanip, /banlist. Requires libmysql.dll, libssl-1_1-x64.dll and libcrypto-1_1-x64.dll next to the DLL. | Testing / unavailable |
| [CrossChat](https://github.com/jamakenjelly/ASE-CrossChat) | Relays global chat between every server in the cluster via a shared MySQL table. Server name auto-derived from the map. Local chat is never blocked. | Testing / unavailable |
| [DamageNumbers](https://github.com/jamakenjelly/ASE-DamageNumbers) | Floating damage text coloured per viewer - green for damage you caused, red for everyone else's. Split out of DamageAdjuster; carries only the damage text. | Testing / unavailable |
| [DeathCacheRetriever](https://github.com/jamakenjelly/ASE-DeathCacheRetriever) | A player recovers their OWN death bag or corpse: the items are moved into their inventory rather than the player teleported to the body. Ownership is read from the survivor ID ARK stamps on the cache, so no other player's body can ever be reached. | Testing / unavailable |
| [DinoGender](https://github.com/jamakenjelly/ASE-DinoGender) | /cg swaps the gender of the tamed dino you are looking at (male to female and back). Own tribe only; admins can change any tamed dino. Refused while pregnant or mating. | Testing / unavailable |
| [Farm](https://github.com/jamakenjelly/ASE-Farm) | Allows explicitly whitelisted carried dinos to attack and harvest while preventing creature damage. | Testing / unavailable |
| [FillFertilizer](https://github.com/jamakenjelly/ASE-FillFertilizer) | /fert tops up every owned crop plot in range with Fertilizer, pooled from the player's own inventory and any nearby owned Dung Beetle. Same even-split water-filling distribution FillTurret's /fill uses for turrets/ammo. | Testing / unavailable |
| [FillTurret](https://github.com/jamakenjelly/ASE-FillTurret) | Chat command that pools ammo from the player's inventory and nearby storage containers, then evenly redistributes it (one full stack per turret by default) across any nearby owned turrets - standard or modded, whatever ammo type each one actually uses. | Testing / unavailable |
| [Gen2BiomeNotifier](https://github.com/jamakenjelly/ASE-Gen2BiomeNotifier) | Announces which resource (Ambergris, Crystal, Sulfur, Element Shards, Obsidian, Oil, Element Dust, Black Pearls) is currently available from Genesis Part 2's Space biome asteroids, with its map location, whenever a new one appears. | Testing / unavailable |
| [GenesisMissionAutoComplete](https://github.com/jamakenjelly/ASE-GenesisMissionAutoComplete) | Starting a Genesis mission records it as completed for that player, with no loot and without ending the run - they can still play it, fail it, or walk away. The ascension boss fights on both Genesis maps are excluded. Silent: no chat, no commands. | Testing / unavailable |
| [HandcuffTimeout](https://github.com/jamakenjelly/ASE-HandcuffTimeout) | Player types /cuffed to start a countdown (kills them if still restrained when it expires) or /uncufed to cancel it early. Stops indefinite handcuff griefing. | Testing / unavailable |
| [ItemWeightReduction](https://github.com/jamakenjelly/ASE-ItemWeightReduction) | Reduces item carry weight by a configurable percentage, globally or per item class, applied when items are created. | Testing / unavailable |
| [Lottery](https://github.com/jamakenjelly/ASE-Lottery) | Shared MySQL ArkShop-points lottery with a random bonus | Testing / unavailable |
| [ModifiedSpawnLevelDistribution](https://github.com/jamakenjelly/ASE-ModifiedSpawnLevelDistribution) | Raises the chance of higher-level wild creature spawns using temporary, Aquatica-safe level-distribution overrides. FixedSpawnLevels can also force a specific species to always spawn at one exact level (e.g. Strider only ever spawns at 150). | Testing / unavailable |
| [MutationChanceBooster](https://github.com/jamakenjelly/ASE-MutationChanceBooster) | Gives bred baby dinos an extra, independent per-side chance to roll one bonus mutation point, capped at your server's mutation limit. | Testing / unavailable |
| [NameChanger](https://github.com/jamakenjelly/ASE-NameChanger) | Validates player character names, tribe names and dino names against disallowed patterns, blocking or auto-renaming to a random approved name. | Testing / unavailable |
| [NoBuildNearLandmarks](https://github.com/jamakenjelly/ASE-NoBuildNearLandmarks) | Blocks structure placement near map-owned landmark actors (obelisks, tribute/mission terminals, player spawn points). Split out of PVPVE's build-restriction feature so it runs independently. | Testing / unavailable |
| [OfflinePlayerCleanup](https://github.com/jamakenjelly/ASE-OfflinePlayerCleanup) | Automatically removes a sleeping player body after too many offline days, or immediately if the player transferred to another map. Tracks online/offline status, current map, and last-online time in a shared MySQL table across the cluster. Requires libmysql.dll, libssl-1_1-x64.dll and libcrypto-1_1-x64.dll next to the DLL. | Testing / unavailable |
| [PluginCrashManager](https://github.com/jamakenjelly/ASE-PluginCrashManager) | Detects server crashes, saves the world, and automatically restarts the server. | Testing / unavailable |
| [ResourcePuller](https://github.com/jamakenjelly/ASE-ResourcePuller) | Create a "pull" folder in a structure's inventory (ARK's own "New Folder" button), drop a blueprint/engram in it, then use /p <amount> - it pulls the raw resources needed to craft that many from nearby owned structures and tamed dinos into whichever structure you're currently accessing. | Testing / unavailable |
| [SimpleDino](https://github.com/jamakenjelly/ASE-SimpleDino) | Dino stat display (/show), stat-tag renaming (/renamedino), ranged baby claiming (/claim) with configurable claim settings, a force-cuddle-only imprint-request override, baby trough feeding at any maturation, shortened Cryo Cooldown, and rider-based imprint/owner transfer. Replaces the standalone SimpleDinoStats, BabyTroughFeeding, CryoCooldown, and RiderImprintTransfer plugins. | Testing / unavailable |
| [SteamNameMask](https://github.com/jamakenjelly/ASE-SteamNameMask) | Reports a fixed placeholder name to Steam's game-server player list, so A2S_PLAYER scrapers cannot see who is online. In-game names are untouched. | Testing / unavailable |
| [StorageLink](https://github.com/jamakenjelly/ASE-StorageLink) | Turns a vault into a sorting hopper for Tek Dedicated Storage. /linkstorage renames the container you are standing at, and from then on anything put in it is moved out to whichever nearby Dedicated Storage already holds that resource. The container's own BoxName IS the link record, so it survives restarts and is visible to players without a command. Stacks are only moved into storage that already contains that item class - which one an empty box is FOR is the player's decision, and it also proves acceptance. Item moves reuse ResourcePuller's audited add/remove path. Console: storagelink.reload. | Testing / unavailable |
| [StriderBlacklist](https://github.com/jamakenjelly/ASE-StriderBlacklist) | Controls what an allow-listed dino (default: Tek Strider) is allowed to keep from harvesting. Create a folder in the dino's inventory (default 'harvest') and drag in one of each resource you want KEPT - everything else is blocked before it enters the inventory, with a periodic sweep as a backstop. Note the folder is a KEEP list, not a block list. Fails safe: no folder or an empty folder does nothing, and items in the folder, equipped items, blueprints and engrams are never removed. | Testing / unavailable |
| [StriderCryo](https://github.com/jamakenjelly/ASE-StriderCryo) | Adds a /podstrider command that puts a tamed, allow-listed dino (default: Tek Strider) into an empty cryopod the player ALREADY owns - one is never created, and if they have none the command refuses. Builds the same 'Dino' FCustomItemData payload ArkShop's cryopod code builds in production, minus the MissionTemporary flag so the pod is handed back empty and reusable after the dino is deployed. Bypasses CanCryo/BPCanCryo entirely. Targets by ray-cylinder against the dino's full body axis so large creatures can be aimed at anywhere, not just at their feet. Also contains a GlobalCryoTuning section that shortens the server-wide ~300s Buff_CryoCooldown (confirmed working; its CryoCooldownBaseDuration sub-option is inert and cannot work - see the design doc). | Testing / unavailable |
| [StructureCollision](https://github.com/jamakenjelly/ASE-StructureCollision) | Lets structures be placed against and into world collision (caves, cliffs). A moment after placement it checks whether a shot from the player's position could hit the structure, and hands it back to the player if it is buried in the rock. | Testing / unavailable |
| [StructureReplaceGuard](https://github.com/jamakenjelly/ASE-StructureReplaceGuard) | Placing a structure only replaces (destroys) an existing one of the same kind, e.g. a wood ceiling upgraded to a metal ceiling. A hatchframe placed over a ceiling no longer destroys the ceiling. | Testing / unavailable |
| [TrackWildDino](https://github.com/jamakenjelly/ASE-TrackWildDino) | /twd <species> [level] draws a floating name/level tag above matching wild dinos map-wide (up to 10), falling back to the closest-level match if no exact level exists. Locked to one search at a time - /stop clears the lock so /twd can be run again. | Testing / unavailable |
| [TransferBufferGuard](https://github.com/jamakenjelly/ASE-TransferBufferGuard) | Mitigates the Outgoing Reliable Buffer Overflow crash on server transfer by capping engram count, and optionally handling item overflow via ARK's native tribute-upload system. | Testing / unavailable |
| [TurretCorpsePassThrough](https://github.com/jamakenjelly/ASE-TurretCorpsePassThrough) | Turret shots pass through dead dinos and dead players instead of being soaked up by the body, so they reach the live target behind it. | Testing / unavailable |
| [WeatherWarning](https://github.com/jamakenjelly/ASE-WeatherWarning) | Detects weather event start functions, displays HUD notifications, and can block selected weather events. | Testing / unavailable |
| [WeekendRates](https://github.com/jamakenjelly/ASE-WeekendRates) | Weekend rate factors that rebase on Genesis mission and map multiplier changes instead of overwriting them. | Testing / unavailable |
| [WelcomeMessage](https://github.com/jamakenjelly/ASE-WelcomeMessage) | Sends a configurable welcome chat message to a player on login, with {0} replaced by their character name. | Testing / unavailable |
| [WildDinoRecolor](https://github.com/jamakenjelly/ASE-WildDinoRecolor) | Recolors wild dino spawns using only valid ARK Color IDs (skips the 101-200 gap that renders black/invisible). Every region gets its own random pick by default; LevelColorOverrides can force one flat color across the whole dino for a level range instead (e.g. all wild level 145+ glow gold). | Testing / unavailable |
| [ZenSpyglass](https://github.com/jamakenjelly/ASE-ZenSpyglass) | Shows compact creature level-point stats and player GPS while visibly aiming at a living dino. | Testing / unavailable |

### ARK: Survival Ascended (AsaApi)
| Plugin | What it does | Status |
|---|---|---|
| [CrossChat](https://github.com/jamakenjelly/ASA-CrossChat) | Relays global chat between every server in the cluster via a shared MySQL table. Server name auto-derived from the map. Local chat is never blocked. | Testing / unavailable |
| [GenesisMissionAutoComplete](https://github.com/jamakenjelly/ASA-GenesisMissionAutoComplete) | Starting a Genesis mission records it as completed for that player, with no loot and without ending the run - they can still play it, fail it, or walk away. The ascension boss fights on both Genesis maps are excluded. Silent apart from one message when the mission ends. ASA port of the ASE plugin. | Testing / unavailable |
| [ItemIdDump](https://github.com/jamakenjelly/ASA-ItemIdDump) | Writes the game's master item list (item names and their ID numbers) to item-ids.json once the server has loaded. Read-only. | Testing / unavailable |
| [PluginCrashManager](https://github.com/jamakenjelly/ASA-PluginCrashManager) | Detects server crashes, saves the world, and automatically restarts the server. | Testing / unavailable |

---
Browse by game: [ASE repos](https://github.com/jamakenjelly?tab=repositories&q=topic%3Aase) · [ASA repos](https://github.com/jamakenjelly?tab=repositories&q=topic%3Aasa)
