---
title: "Recorded decisions and next steps"
tags:
  - "vision"
  - "appendix/combat-review"
  - "appendix/design-compile"
  - "appendix/rendering-lighting-visibility"
  - "appendix/nodes-economy-exploration"
source: "RunicGame — Complete MMORPG Vision"
source_url: "https://docs.google.com/document/d/1BgyjnLHmloU-AswLXJO2lkD7R-jxIFSedYrKTsCNnqk/edit"
created: "2026-10-13"
modified: "2026-12-10"
---

### Recorded decisions

| Topic | Decision |
| :---- | :---- |
| Class | A weapon loadout plus a Discipline makes a named class with a single role (Damage, Tank or Support); there is no separate role choice |
| Loadouts | Ten fixed loadouts: Sword \+ Shield, Wand \+ Shield, Wand \+ Focus, Spear, Quarterstaff, Staff, Bow, Instrument, Greatsword and Dual Axes; no versatile weapons; Mace, Dagger, War Axe, the one-handed Axe and hand instruments removed |
| Vertentes | Removed; the class is chosen at the Altar |
| Disciplines | Five at launch: War, Defense, Vitality, Arcane and Occultism |
| Named classes | 50, with English names; 18 Damage, 15 Tank and 17 Support |
| Class change | Only through the full reset at any Altar, which redistributes the skill points and level choices |
| Weapon swap | None in combat; no weapon-type change outside the Altar reset |
| Skills and points | Weapon skills are the basic kit, unlocked by level at no cost; skill points go only into Discipline skills; one merged tree per class; the same points for everyone at max level; at most 28 combat skills (weapon plus Discipline), with emotes, the context kit and other auxiliary skills in their own categories |
| Ranged | No ranged slot; the Bow is a loadout, and melee loadouts have a few cheap long-range skills |
| Weapon Mastery and Infusion | Removed |
| Context kit | Mount and aerial trees per class, with their own points; mounted, with a glider or with a wing only context skills apply; details being defined |
| Combat rhythm | Slower, inspired by Crimson Desert |
| Combat state | Starts on the first hostile action and ends 30 s after the last one |
| PvE and PvP values | Every value has a base; a skill, item or effect can declare its own PvE and/or PvP values |
| Tank without a shield | Possible; Guard without a shield is limited and trades versatility for damage (timed on the Quarterstaff, during the side dash on the Greatsword, during the sprint skill on the Spear, magic Guard for mages) |
| Resolve | A full hard CC, then Resolve T1 (about 2 s, the next CC drops a level), then Resolve T2 (about 2 s, immune to every CC); slows capped at about 10 s, then about 5 s of slow immunity; the numbers are examples |
| Conditions | Build-up per source, one acting instance per condition, peaks with an extra effect; Burn, Chill, Shock, Poison, Bleed, Curse, Madness and Acid; detailed rules can change |
| Tolerance | Per condition: after about 10 s of the condition in a row, or at once on a peak, about 5 s of immunity to that condition's build-up; the numbers are examples |
| Environment and CC | Hazards go through Resolve and Tolerance unless their own rule says otherwise (e.g. slips) |
| Role efficiency | Values documented as the starting point, tuned in playtests |
| Balance numbers | Coefficients, ceilings and any specific value are set in development and playtests |
| Damage types | Physical and magical domains with separate armor pools; physical subtypes Slash, Pierce and Blunt against armor weight; magic subtypes Elemental, Arcane and Occult as rules, never item stats |
| Armor | Five pieces; the iframe blends per piece; Guard is the sum of the pieces; total armor reduces damage on a curve that never reaches 100% |
| Damage and effects | The damage type only affects defenses; effects, CC and conditions are declared components |
| Unique effects | Change tags or the element, add an effect or a skill; come from PvE and also from PvP; can be extracted (destroying the item) into a gem |
| Extraction and gems | Extraction is the same process as dismantling; the effect becomes a gem holding an Infusion Rune (flavor), with one socket per weapon; a gem can be socketed, sold or crushed |
| Grades | As documented; the system must make adding or removing grades easy |
| Races | Five: Humans and Dragonkin (Faction 1), Elves and Orcs (Faction 2), Undead in both; one shared skeleton and hitbox; traits are convenience only and will be redefined |
| Pirates | Do PvE with both factions |
| Exploration XP | Spent in the exploration shop on adventurer abilities, resources and maximum stamina; never combat skills or cosmetics |
| Professions | 23, based on ArcheAge's list; Cartography includes nautical charts and exploration; Larceny includes coin purses; Commerce, Printing and Artistry are professions; masteries per character, 3 active for now |
| Labor | Shared by the Lineage; the same maximum for everyone; only subscribers regenerate offline; a labor reserve for subscribers that never expires; every labor cost belongs to a profession |
| World maps | One continuous map with the surface, floating islands and the Underground; the Sky Island is a separate map (how it is reached is being defined); no sky layer and no geysers |
| Underground | In the same map, below the surface |
| Floating islands | Inside the surface map, all in the flight-zone region of the neutral continent; fixed and indestructible; never split between simulation servers |
| Flight | Only in flight zones: special regions of the neutral continent, for now one (the region of the floating islands), and the Sky Island; unlimited inside the zones, with an altitude ceiling; aerial PvP in the neutral continent's flight zone |
| Ocean | Only gliding, with the wind current; gliding against it is impossible; sailing is still necessary |
| Currents | A cyclic, mappable base routine; admin events change the routine for a while |
| Gliders, wings and mounts | The glider only glides; the wing is equipment that glides and flies in the flight zones; mounts have gliding and flying as separate capabilities; other vehicles are summoned by scroll |
| Stamina and climbing | Stamina for sprinting, climbing, fast swimming and other non-combat effort; character climbing with stamina; some surfaces never climbable |
| Trade packs | World objects outside the inventory; drop on death or when the vehicle is destroyed or dismissed; no flying or gliding; specialized vehicles or mounts (one pack per mount); ArcheAge pack types; 80% to the deliverer and 20% to the crafter |
| Map discovery | Account-wide (Lineage); three detail levels; charts per node and per layer, consumed when used; your own position always visible; surveying is PvP |
| Altars | Respawn at the nearest Altar the character has discovered, in the same map; the Lineage sees found Altars on the map, but respawn and teleports need the character's own visit; every city has one |
| Teleports | Only when idle; cost by distance, much higher between continents, no cargo fee; from the field also a consumable and a long cooldown; Altar to Altar only the cost; world portals with a toll, without packs or mounts |
| Death penalty | Light: equipment loses durability; maps, equipment and quest items are not lost; trade packs drop on the spot |
| Economy | One world auction with NPC listings at the price cap; one global chest; mail priced per unit; the auction tax kept entirely by the NPC; regional price movement in trade-pack demand |
| Nodes and guilds | A region is a city node with its child nodes; a guild holds at most 3 nodes or one region; a fixed weekly payout by tier and prosperity; weekly node missions; region projects built with packs |
| Castles | Only on the neutral continent, one per region in a designated zone, fixed once placed; on the faction continents the ruling guild uses the city and an exclusive guild building |
| Black market | Four passive goblins buy crafted equipment at the average auction price; bought items go into mob drops; mobs never drop gold |
| Living world | Routines mapped to world time, without simulating empty areas; deterministic drift; player exceptions stored in a service |
| Camera | Close to the character, with no far zoom |
| Business model | A subscription and no cash shop at all; free-to-play or buy-to-play is open |
| Inventory | No weight, only slots; expansions with in-game money; a special tab for character-bound items; character-bound, account-bound and unbound items |
| Market Isle | An instanced, Mirage Isle-style shop that sells designs, not finished items; designs and what they build are bound |
| Main story | Mandatory, long and non-intrusive; chapters per race, then per faction, mirrored; one thread across every expansion |
| Quests | Activities, never kill or collect chores; no markers over NPCs; an automatic Codex; a timeline Chronicle; asking NPCs through knowledge tags; secrets; quest points |
| Repeated effects between role and Discipline | Don't stack; the strongest wins. Provisional: confirm with the skill pools |
| Starting world size | The surface map is 51.2 × 51.2 km (about 2,621 km²), with about 600 km² of land as a baseline that follows the content and sea around every continent; the Sky Island map is the same size; the world grows with the game live |
| Pillar 8 | Play without obligation: no dailies, login streaks or rewards that punish time away |
| PvP and PvE | Working assumption (9 December 2026), replacing the PvE and PvP modes: the open world is always PvP, in ArcheAge's style, and PvE content is instanced; one world and one economy; whether a PvE mode or a PvE server returns is open |
| Crowded regions | A crowded region opens channels, copies of the region; the player picks one from a list; players with no visible link to a fight may be moved to a lighter channel, with a notice; nobody in a fight or linked to one is ever moved (9 December 2026) |
| Content and targets | All content is PvE, PvP or PvPvE; target discovery is decided by the attacker, without marking ordinary mobs |
| Vocabulary | Jurisdiction and Balance Profile are distinct terms; neither is ever called just "context" |
| World bosses and the boss region | PvPvE in the open world: every character there takes part, and world bosses target players |
| Trade packs and ships | Exposed to PvP on every route except the safe routes of the starting areas; a ship with a trade pack becomes a PvP trade ship |
| Outlaw and Infamy | A toggle skill that allows attacking your own faction (what PvP mode means under the current idea); a cooldown of about 30 min restarted by each hit on your own faction; Infamy only for reported kills; enough Infamy makes a pirate; support only from another Outlaw |
| Runes | Nothing is ever called just "Rune": every use carries a qualifier (see [[Runes]]) |
| Names | Every specific name in the game is in English |
| Housing | Open-world plots only, no instanced housing; two-floor designs with balconies; farming and husbandry on the plot; recall with a cost and a cooldown; home crafting stations need the profession's mastery; any house can have a packing bench and a resource-pack processing station; buffs only from rare-reward furniture, never combat; no bank, commerce, workers or expeditions at the house |
| Basements | An extra added after the house: an entrance (trapdoor or staircase), then one cell per expansion, horizontally up to the plot's area or vertically; each expansion needs a new Market Isle design and resource packs; a room like any other, with a cellar by default |
| Crops and climate | Every crop grows anywhere; the node's climate sets growth efficiency; only neutral-continent crops are exclusive |
| Knowledge | Server-only, never public; depths Common, Doctrine, Expertise, Hidden and Lost; every entry is true, and only Doctrine can be a misreading, marked with `clarifies` (see [[Knowledge entries]]) |
| Use of knowledge | Secrets, collections and some storylines; never gear, vendors or services; the main storylines are easy to find |
| Asking NPCs | Choices and typed words use one query; typing finds topics and adds choices, never knowledge; Hidden and Lost words need a lead (see [[Conversations]]) |
| Patience | Unknown typed words and unwanted offers cost an NPC's patience; it refills on a hard real-time timer that nothing bypasses; at 0, every knowledge option disappears and only quest dialogue and services remain |
| Knowledge exchange | The main conversation mechanic, per character; good offers raise standing with that NPC, each piece once, with wants, a trade cap and a reputation cost for secrets (see [[Knowledge exchange]]) |
| NPC knowledge web | Known entries lit by depth, wherever they were learned; unknown Common, Doctrine and Expertise as dark circles that show their depth once the entry before is known; Hidden and Lost never shown until learned (see [[NPC knowledge web]]) |
| Bestiary | Basics from inspecting, dealing or taking damage; more at kill thresholds; each drop and then its true rate at its own threshold; secret drops only once dropped; conditional drops such as an active questline; "used in" from known recipes (see [[Knowledge tab and bestiary]]) |
| Confronting | Dropped, together with the contradicts relation |

### Still proposed

* A soft flight ceiling.  
* Group and raid sizes.  
* The Balance Profile decided by the target of each hit.  
* Cloth with the longest iframe and plate the shortest.  
* The armor curve A ÷ (A \+ K).  
* Bosses with a Break bar instead of hard CC.  
* The peaks of Poison, Curse and Madness, and the 60% cap per skill on a bar.  
* The dodge shapes of Arcane and Occultism, carried over from the removed Disciplines.  
* Defense's exclusive (absorb barriers, restoring Guard and reflect).  
* The cost of inventory expansions growing up to a maximum.  
* Language as a requirement to change faction.  
* Each current event defining from when it can be predicted.  
* Photo mode only out of combat.  
* Outlaw staying on after death.  
* A chapter needing some of its region's arcs; chapter replays as Altar memories.  
* Four quest guidance levels.  
* The pack overriding the back slot without unequipping the glider.  
* Soul Runes as the name of the runes of living beings.  
* **Combat (Combat Systems Review, 11 Nov):** input resolution from the most specific match (Shift+key, direction+key, key), dodge and Guard always winning; auto-placement rows and default layouts per class, kept across an Altar reset; skill-granted Resolve blocking CC only, ending if the skill is cancelled, with a PvP uptime cap of about 20 to 25% checked at cook time; a grab against Resolve becoming Stagger build-up; big payoffs consuming the state; a combo hint near the crosshair; the Focus scale 0 to 10; mastery up to 50 with 5 passive slots, one per loadout and per character, no duplicate passives and a budget growing with the minimum level; mastery 50 winning about 60 to 65% of mirror duels; Inscriptions at about 3 h per level at a 0.1 rate; base stamina and mana numbers; the item budget as item level × slot weight × grade, with example point rates; reforge offering 3 distributions; an upgrade swapping the secondary Power, never adding a third.  
* **Items (9 Nov):** four axes (tier, grade, quality, unique effect), with grade and quality multiplying to +15.5%; 8 tiers every 7 levels (×1.32 per tier); five quality steps up to Masterwork (+10%, needing the profession's mastery), with labor to push a craft one step like WoW's Concentration; grade materials at a fixed cost (127 units from Common to Mythic, the same on every tier); where items start at level 50 by source. Details in [[RunicGame — Design Compile, 5 to 9 November 2026]].  
* **Number scale (6 Nov):** the scale as a data table that rejects content outside it; damage and healing stored in hundredths and shown as integers, with 1 as the visible floor; a top piece's recipe needing parts of the previous content step's gear.  
* **Leveling run:** the run's inventory and gold joining the original on return; nothing mailed or traded into the run from the same Lineage; labor shared with the alts; home stations at the run's profession level; with free-to-play, a new account needing some play time (e.g. 10 h) before it triggers the teaching bonus.  
* **Visuals (9 Nov):** a clear-day haze visibility around 15 km, with terrain beyond it at its coarsest level of detail; one silhouette per unseen entity with a viewer-scoped handle, removed when visible, when combat ends or above about 20, colored from the viewer's side, with a color-blind option.

* **Knowledge (19 Nov):** Language XP from typing hits, with the Language level raising maximum patience; the knowledge tab's tabs; plants revealed like creatures; standing with NPCs never decaying.  

### Being defined (Open)

* The mount and aerial trees per class: balancing how easy it is to create new skills with the quality of aerial combat.  
* The base business model (free-to-play or buy-to-play) and, with it, the launch plan.  
* Defense's dodge shape and Vitality's exclusive; the Dual Axes' signature mechanic.  
* The new race traits.  
* Whether RunicGame has a PvE mode, a separate PvE server, or only PvP with instanced PvE (the idea kept for now: PvP at the center, PvE only in instances); the faction system, being redefined.  
* Channel hopping for rare spawns: switching channels by hand is possible (10 December 2026), and how freely is open (proposals: a cooldown between changes, rare spawns per region).  
* The Infamy limit to become a pirate and the rate at which Infamy decays.  
* Whether pirates can return to a continental faction.  
* Whether picking up a dropped trade pack from your own faction is a crime.  
* Whether profession proficiency is account-wide or per character.  
* Whether climbing mounts use stamina.  
* The name of the runes of living beings, the special resource from coin purses, quest points and the Market Isle.  
* How story NPCs who die or turn traitor work in a shared world.  
* How players reach the Sky Island, now that the island staircase is gone.  
* **Combat:** the Sword + Shield's signature; charged attacks with press-only input (dropped, or holding comes back); whether the natural Resolve chain stays viable; the weapon mastery format, scope and passive pool; the mastery XP curve; the cost per Inscription level; stamina and mana numbers; the Bow's Guard and alt and the Dual Axes' alt; extra key combinations (W+V, Shift+V); armor weight leanings; the recovery cap (after the recovery table); item slot weights and exchange rates; armor sets; which stats are flat or %; whether healing should come from Magical Power.  
* **Progression:** where the top of the number scale sits above the launch best-in-slot; the level cap's value (50 is an example); the combined power budget of item level, grade, quality, stat budget, mastery and morphs.  
* **PvP:** the PvP damage coefficient (×0.25 or ×0.4).  
* **Leveling run:** crops and animals already on the plot when a run starts (proposed: they keep growing but can be harvested only after returning).  
* **Items:** tier spacing (8 tiers every 7 levels or 10 every 5) and the material names after adamantite; leather, cloth and wood lines; whether grade on crafted items comes from graded materials or from grade materials added at the craft; whether grade costs grow with the tier; how many quality steps and their names; whether quality replaces the item level axis.
* The basement's vertical limit. It has to be set before housing zones are cooked.  
* Which professions get home stations, and whether those stations get the node's specialty return.  
* What a chest placed in a house does.  
* Which profession owns aging (Cooking is the likely one).  
* **Knowledge:** whether players see the patience meter; patience amounts and refill time; topics that collapse in large NPC webs.

### Archived and discarded

| Idea | Status |
| :---- | :---- |
| Mobile island with a castle | Archived; the architecture should be able to support it |
| Destructible islands | Discarded |
| Exploration points unlocking combat skills or cosmetics | Discarded |
| An aerial counterpart for every skill | Discarded |
| Central shared memory between simulations | Discarded (technical decision) |
| Weapon Mastery and Infusion | Discarded |
| A separate role choice | Discarded; the role comes from the named class |
| Vertentes and free weapon pairs | Discarded on 25 October; replaced by ten fixed loadouts |
| Versatile weapons; Mace, Dagger, War Axe, the one-handed Axe and hand instruments | Discarded on 25 October |
| One skill tree per weapon and per Discipline | Discarded; weapon skills are the basic kit and points go into the Discipline |
| Song, Elementalism and Shadow as Disciplines | Discarded; merged into the five Disciplines |
| Tank, Healer and DPS | Replaced by Damage, Tank and Support |
| The sea, highland, rock and deep peoples | Discarded; replaced by the five races |
| A sky layer 8 km up, geysers, spatial layers for the Sky and the Underground | Discarded |
| The island staircase from the neutral continent to the Sky Island | Discarded on 3 November; how the Sky Island is reached is being defined |
| Flight across the whole neutral continent | Discarded on 3 November; flight zones are special regions, for now the floating-island region |
| Regional auction houses and local storage | Discarded; one world auction and one global chest |
| A castle in every region | Discarded; castles exist only on the neutral continent |
| Altars that don't teleport; a cargo fee on teleports | Discarded |
| Map discovery per character; three map types per region | Discarded; map discovery per Lineage and charts per node and layer |
| A short main story | Discarded; later (5 Nov) the main story itself was dropped for a long faction series |
| Gradual free-to-play as a decision | Reopened as part of the business model |

### Risks

* **Scope:** a giant, dense world, the Sky Island, naval and aerial combat and the boss region are a lot of content. Each system should start as a small vertical slice.  
* **Named classes:** 50 classes, each with mount and aerial trees, multiply the content and balance work; the merged trees and shared pools exist to keep it manageable, and launch can start with fewer.  
* **Barrier to entry:** hard mobs and dark nights can push new players away; the first region must teach blocking, dodging and light before punishing.  
* **Launch population:** whatever the base model, opening the servers needs monitoring to decide the pace.  
* **Writing cost:** a long story, a Codex and NPC knowledge profiles need cheap writing tools (taxonomy, role templates, coverage reports).

### Next steps

1. An arena prototype with three named classes, one per role: Guardian (Sword \+ Shield \+ Defense, Tank), Lancer (Spear \+ War, Damage) and Priest (Wand \+ Focus \+ Vitality, Support), with the merged skill trees, Evasion, Guard per weapon, armor per piece, Resolve and condition build-up.  
2. Implement the Skill API: components, timing profiles per weapon, interaction rules, condition build-up and PvE and PvP values, with the two-moment resolver on the server.  
3. Validate role efficiency, component coefficients and the build-up speeds with training dummies before building more loadouts.  
4. A vertical slice of exploration: one region with night, light, regional mobs, Altars, one node with charts and the map per Lineage.  
5. Design the mount and aerial trees and aerial combat before the flight zones.  
6. Write the first quests in the RunicWorld vault, with the Codex and the Chronicle (see [[RunicGame — Quest Design]]).
