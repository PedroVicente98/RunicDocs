---
title: "Factions, PvP and crime"
tags:
  - "vision"
  - "appendix/design-compile"
  - "appendix/nodes-economy-exploration"
source: "RunicGame — Complete MMORPG Vision"
source_url: "https://docs.google.com/document/d/1BgyjnLHmloU-AswLXJO2lkD7R-jxIFSedYrKTsCNnqk/edit"
created: "2026-10-13"
modified: "2026-12-10"
---

> [!warning] Being redefined (9 December 2026)
> The faction system will change, and RunicGame's PvE and PvP model is not decided. This note keeps the two continental factions and the pirates as the baseline and follows the idea below, which is still open: PvP at the center, in the whole open world, with PvE only in instances. The direction being explored is several kingdoms with treaties between them instead of two fixed factions; nothing of it is decided yet.

There are three factions: Faction 1 (Continent 1), Faction 2 (Continent 2\) and the Pirates. Every character starts in a continental faction and, through their own actions, can move to the other or become a pirate. Working names and lore: [[RunicGame — Lore]].

| Faction | Where it lives | Group PvE with | PvP against |
| :---- | :---- | :---- | :---- |
| Faction 1 | Continent 1 | Its own faction and pirates | Faction 2 and Pirates |
| Faction 2 | Continent 2 | Its own faction and pirates | Faction 1 and Pirates |
| Pirates | Open-sea islands | Any faction | Everyone |

* **Crime.** Only an Outlaw can attack their own faction. Killing someone of your own faction is a crime and generates Infamy when the victim reports it; enough Infamy turns the character into a pirate (see [[Factions, PvP and crime#Outlaw and Infamy|Outlaw and Infamy]]).  
* **Changing continental faction** needs raising reputation with the other faction and also committing a crime against the current one: the break must be a visible choice. *Proposal: it also needs the Language profession.*  
* **Group PvE.** Continental factions do dungeons and raids only among themselves. World bosses are PvPvE in the open world. Pirates can do PvE with both factions: that is the advantage of playing the hardest faction. In the boss region, also PvPvE, every character competes for contribution in the same space.  
* **Sources of PvP.** Faction wars, intercepting trade packs, node wars, disputes on the wild continent, stealing contribution in the boss region and Outlaws against their own faction.  
* **PvP on the same scale** (decided on 9 November): PvP numbers can differ from PvE, since each is balanced separately, and PvP must work for 1v1 and for 100v100 on the same number scale. At the current scale, characters deal too much damage in PvP relative to other characters' health; PvE is fine. *Proposals: health stays one pool, since in PvPvE a character is hit by mobs and players at once; a PvP damage coefficient on hits against players sets the 1v1 time to kill (open: ×0.25 fits the slow, long-cooldown combat best, ×0.4 gives sharper PvP); focus-fire pressure, PvP only, where each extra attacker on the same target within a few seconds adds less (×0.85 per attacker, capped at about 6.7 times a single attacker); healing on a player hit by another player in the last 10 s uses the PvP value.*

### PvP in the open world (open)

Open: RunicGame's PvE and PvP model is not decided (10 December 2026). The idea kept for now puts PvP at the center: the open world is always PvP, in the style of ArcheAge, and PvE happens only in instances. There is no PvE mode for now; whether a PvE mode or a separate PvE server comes back is open (see [[Recorded decisions and next steps#Being defined (Open)|Being defined]]). It replaces the earlier participation modes, a default PvP mode and a protected PvE mode sharing one world.

* **Enemy factions and pirates** can be attacked anywhere in the open world, except in Sanctuaries and on the safe routes of the starting areas.
* **Your own faction** can be attacked only with the Outlaw toggle on: under this idea, that toggle is what "PvP mode" means (see [[Factions, PvP and crime#Outlaw and Infamy|Outlaw and Infamy]]).
* **PvE instances.** Dungeons and raids are instances. Inside them everyone plays under the same PvE rules and can heal, buff and revive each other; on leaving, the open-world rules return.
* **Trade packs** are exposed to PvP on every route except the safe routes of the starting areas: the shortest, the least profitable and repeatable without limit.
* **Ships.** A ship carrying trade packs is a PvP trade ship. On ordinary ships the usual owner and crew permissions apply.
* **One economy.** The farmer sells, and the merchant takes the cargo along the risky route.
* **Cartography.** Surveying is open to every character; charts are made and sold.
* **Crowded regions** open channels, copies of the region, and a fight is never split between them (see [[Open world#Crowded regions and channels|Crowded regions and channels]]).

### Jurisdiction

Jurisdiction is the rule of the place where the character is: Open world, Sanctuary, Safe route (the trade routes of the starting areas) or PvE instance. It is different from the Balance Profile, the Base, PvE or PvP values of each hit. Neither is ever called just "context".

### Who finds whom

The attacker decides: the queries of each actor's skills choose which entities it finds. Ordinary mobs need no marking; the target only needs its category (player, mob or world boss). In the Open world:

| Actor | Hostile skills find | Support skills find |
| :---- | :---- | :---- |
| Mob | Any player | Mobs |
| World boss | Any player | — |
| Player | Mobs, world bosses and hostile players | Allies; an active Outlaw only receives support from another Outlaw |

* **Hostile players:** enemy factions, pirates and active Outlaws of your own faction. If the attacker is an Outlaw, their whole faction counts. Group members never count.  
* **PvE instance:** all players form one PvE group; mobs target any player.  
* **Sanctuary and Safe route:** players' hostile skills never find players.

### Outlaw and Infamy

Outlaw is a toggle skill: when on, it allows attacking your own faction.

* **Cooldown.** After turning it on, it can only be turned off after about 30 min without attacking your own faction: each hit on a character of your own faction restarts the count. Healing or buffing another Outlaw doesn't restart it.  
* **Both ways.** While on, hostile skills, area ones included, find players of your own faction (except the group), and your whole faction can attack the Outlaw without committing a crime.  
* **Support.** An active Outlaw only receives healing and buffs from another Outlaw; whoever helps isn't marked.  
* **Infamy.** Killing someone of your own faction generates Infamy only when the victim reports it, within a time window; damage without a kill generates none. Enough Infamy turns the character into a pirate, and Infamy decays slowly over time.  
* **Protected zones.** Sanctuary and Safe route ignore the Outlaw.  
* *Proposal: Outlaw stays on after death.*
