Welcome to the gardens-of-the-wasteland wiki!

## Adding a new map for the game

- Add a new folder with following structure:

```sh
_maps/xxx.json # Small caps. Remember to point the maps to the correct files or the change map option will not show
_maps/map_files/XXX/Dungeons.dmm
_maps/map_files/XXX/Map1.dmm
_maps/map_files/XXX/Map2.dmm
config/maps.txt
```

- Add map import statements in `_maps\_basemap.dm` as `#include "map_files\XXX\Map1.dmm"` and so on

## New Yuma

![Image of new Yuma](https://i.imgur.com/m8xSrzN.png)

### Aims
- Ground up map creation
- Use lore and history to guide map creation.
   - First map iteration: 2177 (Before bombs fell) - pre-war landmarks, tileset, materials, machines et cetera
   - 2178 (After bombs fell) - Materials and tilesets are all post war
   - 2241 ~ 2281 (Between Fallout 2 and Fallout: New Vegas), conversion of several landmarks into faction bases, retrofitting using more crude materials
- Balance of factions: Every faction has an edge over all other factions
   - BoS: Strict high tech hoarders in decline
      - Pros: Research, power armor (needs nerfing), has high tier energy weapons, biggest base (need to make it smaller)
      - Cons: No money, low population, strict code of conduct, can never be friends with the Vault. TODO: Need more cons
   - Vault: High tech isolationists in decline
      - Pros: Research, safest base, self-sufficient, has lower tier energy weapons
      - Cons: Low population, no money, no surface plants, no easy access to sand, no money, cannot leave Vault. Can never be friends with BoS. TODO: Need more cons
   - Oasis: Profit-making independent settlement
      - Pros: Central location, most flexible diplomacy, shops, most money, the only currency exchange for Legion, NCR, and caps
      - Cons: Central location means easiest to be attacked by all sides.
   - NCR: Moderately powerful individualistic state on the rise
      - Pros: Moderate tier blackpowder weapons, blueprints, biogenerator, livestock, clinic, chem dispenser. Highly safe location
      - Cons: Only has and accepts NCR money
   - Legion: Disciplined authoritarian collectivistic state on the rise
      - Pros: Better medium armor. Legionaries should be skilled in melee and CQC. High safe location.
      - Cons: Strict code of conduct. Only has and accepts Legion money. No chem dispenser. Cannot build machines.
   - Wayfarers: Low-tech tribals
      - Pros: Flexible diplomacy, livestock (chickens), should be best in melee and CQC, agility? TODO: Need more pros, maybe able to hide better? Some kind of edge over the other factions
      - Cons: No tech, armor
   - Followers: Medicine, botany and chemistry
      - Pros: Hospital, doctors, DNA manipulator, chem dispenser. TODO: Should be best in science, medicine, surgery et cetera
      - Cons: Weakest faction. Cannot make weapons or chems. Most flexible diplomacy
   - Khans: Chem dealers
      - Pros: Chem dispenser, drug production. Like Legion but without hierarchy and slavery
      - Cons: Hated by the NCR
   - Outlaws:
      - Pros: Can do anything, will not be attacked by raiders.
      - Cons: Hated by NCR and Legion