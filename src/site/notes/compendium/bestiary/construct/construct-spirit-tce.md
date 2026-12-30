---
{"dg-publish":true,"permalink":"/compendium/bestiary/construct/construct-spirit-tce/","tags":["ttrpg-cli/compendium/src/5e/tce","ttrpg-cli/monster/cr/","ttrpg-cli/monster/size/medium","ttrpg-cli/monster/type/construct"],"dg-note-properties":{"obsidianUIMode":"preview","cssclasses":["json5e-monster"],"tags":["ttrpg-cli/compendium/src/5e/tce","ttrpg-cli/monster/cr/","ttrpg-cli/monster/size/medium","ttrpg-cli/monster/type/construct"],"statblock":"inline","statblock-link":"#^statblock","aliases":["Construct Spirit"]}}
---

# [[compendium/bestiary/construct/construct-spirit-tce\|Construct Spirit]]
*Source: Tasha's Cauldron of Everything p. 111*  

```statblock
"name": "Construct Spirit (TCE)"
"size": "Medium"
"type": "construct"
"alignment": "Unaligned"
"ac_class": "13 + the level of the spell (natural armor)"
"hp": "40 + 15 for each spell level above 4th"
"modifier": !!int "0"
"stats":
  - !!int "18"
  - !!int "10"
  - !!int "18"
  - !!int "14"
  - !!int "11"
  - !!int "5"
"speed": "30 ft."
"damage_resistances": "poison"
"condition_immunities": "[charmed](/compendium/rules/conditions.md#Charmed), [exhaustion](/compendium/rules/conditions.md#Exhaustion),\
  \ [frightened](/compendium/rules/conditions.md#Frightened), [incapacitated](/compendium/rules/conditions.md#Incapacitated),\
  \ [paralyzed](/compendium/rules/conditions.md#Paralyzed), [petrified](/compendium/rules/conditions.md#Petrified),\
  \ [poisoned](/compendium/rules/conditions.md#Poisoned)"
"senses": "[darkvision](/compendium/rules/senses.md#Darkvision) 60 ft., passive Perception\
  \ 10"
"languages": "understands the languages you speak"
"traits":
  - "desc": "A creature that touches the construct or hits it with a melee attack\
      \ while within 5 feet of it takes 1d10 fire damage."
    "name": "Heated Body (Metal Only)"
  - "desc": "When a creature the construct can see starts its turn within 10 feet\
      \ of the construct, the construct can force it to make a Wisdom saving throw\
      \ against your spell save DC. On a failed save, the target can't use reactions\
      \ and its speed is halved until the start of its next turn."
    "name": "Stony Lethargy (Stone Only)"
"actions":
  - "desc": "The construct makes a number of attacks equal to half this spell's level\
      \ (rounded down)."
    "name": "Multiattack"
  - "desc": "*Melee Weapon Attack:* your spell attack modifier to hit, reach 5 ft.,\
      \ one target. *Hit:* 1d8 + 4 + the spell's level bludgeoning damage."
    "name": "Slam"
"reactions":
  - "desc": "When the construct takes damage, it makes a slam attack against a random\
      \ creature within 5 feet of it. If no creature is within reach, the construct\
      \ moves up to half its speed toward an enemy it can see, without provoking opportunity\
      \ attacks."
    "name": "Berserk Lashing (Clay Only)"
"source":
  - "TCE"
"image": "https://raw.githubusercontent.com/5etools-mirror-3/5etools-img/main/bestiary/tokens/TCE/Construct%20Spirit.webp"
```
^statblock