---
title: "RunicGame — Complete MMORPG Vision"
tags:
  - "vision"
source: "RunicGame — Complete MMORPG Vision"
source_url: "https://docs.google.com/document/d/1BgyjnLHmloU-AswLXJO2lkD7R-jxIFSedYrKTsCNnqk/edit"
created: "2026-10-13"
modified: "2026-12-18"
---

> [!warning] The Vision is experimental: the focus is the Engine
> The game's vision is still being orchestrated; the focus now is the Engine (the owner, 18 December 2026). Everything in the Vision is 100% experimental: ideas and hypotheses, an abstract picture of the game. Nothing is decided until the game is actually being made; only then does it become concrete, because development finds what does not work as imagined, polishes it into the game it should be and redirects the vision.
>
> **What the Vision is for.** Ideas keep coming while the Engine is built. Each one is written down here and checked against the Engine: whether it is technically possible, and if not, what the Engine would need or how the idea adapts. The Engine's goal stays extreme performance.
>
> **Conflicts.** Conflicts between ideas are recorded, but resolving them now is not a priority: many are not real conflicts, and how they behave in the game is unknown until it is played.
>
> Being redefined now: the faction system, and RunicGame's PvE and PvP model, which is open; the idea kept for now puts PvP at the center, with the open world always PvP and PvE only in instances ([[Factions, PvP and crime]]).

Updated 30 October 2026 · Pedro. Rewritten in English from the Portuguese version of 13 October 2026, with every conflict recorded in [[RunicGame — Ideias]] resolved.

**Contents**

- [[About the Vision]]
- [[Overview]]
- [[Weapon Class System]]
  - [[Weapon Class System#The layers of the class|The layers of the class]]
  - [[Weapon Class System#Choosing and resetting the class|Choosing and resetting the class]]
  - [[Weapon Class System#Loadouts|Loadouts]]
  - [[Weapon Class System#Disciplines|Disciplines]]
  - [[Weapon Class System#Skills, trees and points|Skills, trees and points]]
  - [[Weapon Class System#Weapon mastery|Weapon mastery]]
  - [[Weapon Class System#Roles|Roles]]
  - [[Weapon Class System#Context kit mount, glider and wing|Context kit: mount, glider and wing]]
  - [[Weapon Class System#Example Sword + Shield|Example: Sword + Shield]]
  - [[Weapon Class System#Named classes|Named classes]]
  - [[Weapon Class System#Why this is easier to balance|Why this is easier to balance]]
- [[Races]]
- [[Combat]]
  - [[Combat#Resolve hard and light CC|Resolve: hard and light CC]]
  - [[Combat#Resources|Resources]]
  - [[Combat#Conditions, build-up and Tolerance|Conditions, build-up and Tolerance]]
- [[Controls, targeting and skill delivery]]
  - [[Controls, targeting and skill delivery#Controls and input|Controls and input]]
  - [[Controls, targeting and skill delivery#Command board|Command board]]
  - [[Controls, targeting and skill delivery#Timeline and cancelling|Timeline and cancelling]]
  - [[Controls, targeting and skill delivery#Targeting|Targeting]]
  - [[Controls, targeting and skill delivery#Skill delivery and casting|Skill delivery and casting]]
  - [[Controls, targeting and skill delivery#Supports and combos|Supports and combos]]
  - [[Controls, targeting and skill delivery#Configurability|Configurability]]
- [[Defense Evasion, Guard and armor|Defense: Evasion, Guard and armor]]
  - [[Defense Evasion, Guard and armor#Evasion|Evasion]]
  - [[Defense Evasion, Guard and armor#Guard|Guard]]
  - [[Defense Evasion, Guard and armor#Armor|Armor]]
- [[Skills by components]]
  - [[Skills by components#Damage types and defenses|Damage types and defenses]]
  - [[Skills by components#Effects, CC and conditions|Effects, CC and conditions]]
  - [[Skills by components#Balance per component|Balance per component]]
  - [[Skills by components#Skill anatomy|Skill anatomy]]
  - [[Skills by components#Hidden attributes, public attributes and timing profiles|Hidden attributes, public attributes and timing profiles]]
  - [[Skills by components#Interaction framework|Interaction framework]]
  - [[Skills by components#Skill API (illustrative format)|Skill API (illustrative format)]]
- [[Open world]]
  - [[Open world#Crowded regions and channels|Crowded regions and channels]]
- [[Real exploration]]
  - [[Real exploration#Maps as a resource|Maps as a resource]]
  - [[Real exploration#Regional and hard mobs|Regional and hard mobs]]
  - [[Real exploration#Night and lighting|Night and lighting]]
  - [[Real exploration#Altars, death, respawn and teleports|Altars, death, respawn and teleports]]
  - [[Real exploration#Exploration XP|Exploration XP]]
  - [[Real exploration#Professions|Professions]]
- [[Factions, PvP and crime]]
  - [[Factions, PvP and crime#PvP in the open world (open)|PvP in the open world (open)]]
  - [[Factions, PvP and crime#Jurisdiction|Jurisdiction]]
  - [[Factions, PvP and crime#Who finds whom|Who finds whom]]
  - [[Factions, PvP and crime#Outlaw and Infamy|Outlaw and Infamy]]
- [[PvE]]
- [[Quests and story]]
  - [[Quests and story#Series and story|Series and story]]
  - [[Quests and story#Quest design|Quest design]]
- [[Knowledge and dialogue overview|Knowledge and dialogue]]
  - [[Knowledge entries]]
  - [[NPC knowledge and trust]]
  - [[Conversations]]
  - [[Knowledge exchange]]
  - [[NPC knowledge web]]
  - [[Knowledge tab and bestiary]]
  - [[Conversation demo]] and [[Bestiary demo]]
- [[Item progression and infinite progression]]
  - [[Item progression and infinite progression#Anatomy of a weapon|Anatomy of a weapon]]
  - [[Item progression and infinite progression#Power budget|Power budget]]
  - [[Item progression and infinite progression#Grades|Grades]]
  - [[Item progression and infinite progression#Where everything comes from|Where everything comes from]]
  - [[Item progression and infinite progression#Infinite progression|Infinite progression]]
  - [[Item progression and infinite progression#The leveling run (New Game+)|The leveling run (New Game+)]]
- [[Inventory, equipment and the Market Isle]]
  - [[Inventory, equipment and the Market Isle#Inventory|Inventory]]
  - [[Inventory, equipment and the Market Isle#Equipment slots|Equipment slots]]
  - [[Inventory, equipment and the Market Isle#Market Isle (working name)|Market Isle (working name)]]
- [[Economy, housing and land]]
- [[Movement and vehicles]]
- [[Business model, launch, visuals and audio]]
  - [[Business model, launch, visuals and audio#Business model|Business model]]
  - [[Business model, launch, visuals and audio#Launch|Launch]]
  - [[Business model, launch, visuals and audio#Subscription|Subscription]]
  - [[Business model, launch, visuals and audio#Visuals|Visuals]]
  - [[Business model, launch, visuals and audio#Custom soundtrack (client only)|Custom soundtrack (client only)]]
- [[How the systems connect]]
- [[Runes]]
- [[What the engine and the platform must support]]
- [[Recorded decisions and next steps]]
  - [[Recorded decisions and next steps#Recorded decisions|Recorded decisions]]
  - [[Recorded decisions and next steps#Still proposed|Still proposed]]
  - [[Recorded decisions and next steps#Being defined (Open)|Being defined (Open)]]
  - [[Recorded decisions and next steps#Archived and discarded|Archived and discarded]]
  - [[Recorded decisions and next steps#Risks|Risks]]
  - [[Recorded decisions and next steps#Next steps|Next steps]]
