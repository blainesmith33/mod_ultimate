# blAIne Ultimate

blAIne Ultimate is an original unified AzerothCore integration project intended to provide:

- functional playable Worgen and Goblins;
- all supported race/class combinations demonstrated by the functioning ARAC reference realm;
- cross-faction player cooperation across groups, raids, guilds, communication, trade, mail, friends, invitations, and cooperative gameplay;
- open Horde and Alliance questing with real, independently earned reputation;
- preservation of coherent NPC allegiances, explicitly hostile local factions, scripted enemies, and quest targets.

## Faction and reputation principle

Player cooperation is separate from NPC allegiance, quest hostility, team identity, and reputation.

A character outside a major Horde or Alliance faction's normal allegiance should begin Neutral with that faction rather than automatically Hostile or Friendly. For example, an Orc should be able to enter Stormwind, interact with eligible quest givers, complete the same eligible quests, and earn actual Stormwind reputation exactly as a normally eligible Alliance character would. Explicitly hostile local factions and quest enemies must remain Hostile and attackable.

## Project status

The project is at bootstrap and static-discovery stage. This branch contains only documentation; no module source, SQL migrations or tests are tracked. Functioning Vanilla, Worgoblin, ARAC, and Faction Free deployments are reference systems for evidence and behavioral validation; they are not dependencies to be copied or stacked blindly.

All substantive ChatGPT-to-Codex and Codex-to-ChatGPT coordination is governed through the private `blainesmith33/governed_artifact_continuity_protocol` Git repository.
