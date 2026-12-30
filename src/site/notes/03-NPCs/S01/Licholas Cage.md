---
{"dg-publish":true,"permalink":"/03-np-cs/s01/licholas-cage/","dg-note-properties":{"Gender":"Male","Race":"Formerly Human","Age":600,"Role":"Potion manufacturer","Status":"Active"}}
---

> [!infobox]
> # Licholas Cage
> ![lich-cage.jpg\|cover hsmall](/img/user/z_assets/NPCs/S01/lich-cage.jpg)
> ###### Basic Information
> Type |  Stat |
> ---|---|
> Sex | Male |
> Race | Formerly Human |
> Age | 600 |
> Location | [[04-Locations/S01/Athkatla\|Athkatla]] |
> Status | Active |

## Appearance

He is a [[compendium/bestiary/undead/lich\|Lich]].

## Personality

"Oh no, Not the bees!" - Wickerman
“I said, put the bunny back in the box!” - Conair
“I'd like to take his face… off” - Faceoff
“You know, I could eat a peach for hours.” - Faceoff
"I’m gunna steal the declaration of independence" - National Treasure

##  Minions

- [[compendium/bestiary/construct/iron-golem\|Iron Golems]]: His personal bodyguards, constructed using ancient techniques discovered during one of his archaeological expeditions.
- [[compendium/bestiary/fiend/erinyes\|Erinyes]]: A devil employed under an infernal contract. Licholas discovered her while investigating an ancient temple.

## Backstory

Licholas Cage was once a celebrated wizard and alchemist from Thay. A brilliant but eccentric academic, he spent much of his mortal life studying ancient civilisations, forgotten magic and the secrets of immortality.

He was particularly obsessed with ancient relics and lost treasures. His obsession eventually led him to an ancient necromantic manuscript, The declaration of life independence, which contained the secret to becoming a lich. 

He became wealthy supplying magical products throughout Faerûn. He spends much of his time hunting down ancient artefacts and pursuing historical leads.

Licholas recently discovered an alchemical factory, situated above a network of ancient underground tunnels. According to some obscure historical documents, the tunnels were once used by a forgotten cult that worshipped an ancient god of fertility and death. Licholas believes the cult possessed a formula for creating an extraordinarily potent magical substance for exchanging faces.

Licholas discovered an old underground passage connecting the tunnels to the storage room. He's been infiltrating the factory to run alchemy experiments using the equipment and ingredients there.

Licholas is concerned about rival alchemists or agents sent to sabotage his operation.

##  Statblock

```statblock
"name": "Lich"
"size": "Medium"
"type": "undead"
"alignment": "Any Evil alignment"
"ac": !!int "17"
"ac_class": "natural armor"
"hp": !!int "135"
"hit_dice": "18d8 + 54"
"modifier": !!int "3"
"stats":
  - !!int "11"
  - !!int "16"
  - !!int "16"
  - !!int "20"
  - !!int "14"
  - !!int "16"
"speed": "30 ft."
"saves":
  - "constitution": !!int "10"
  - "intelligence": !!int "12"
  - "wisdom": !!int "9"
"skillsaves":
  - "name": "[Arcana](/compendium/rules/skills.md#Arcana)"
    "desc": "+19"
  - "name": "[History](/compendium/rules/skills.md#History)"
    "desc": "+12"
  - "name": "[Insight](/compendium/rules/skills.md#Insight)"
    "desc": "+9"
  - "name": "[Perception](/compendium/rules/skills.md#Perception)"
    "desc": "+9"
"damage_resistances": "cold, lightning, necrotic"
"damage_immunities": "poison; bludgeoning, piercing, slashing from nonmagical attacks"
"condition_immunities": "[charmed](/compendium/rules/conditions.md#Charmed), [exhaustion](/compendium/rules/conditions.md#Exhaustion),\
  \ [frightened](/compendium/rules/conditions.md#Frightened), [paralyzed](/compendium/rules/conditions.md#Paralyzed),\
  \ [poisoned](/compendium/rules/conditions.md#Poisoned)"
"senses": "[truesight](/compendium/rules/senses.md#Truesight) 120 ft., passive Perception\
  \ 19"
"languages": "Common plus up to five other languages"
"cr": "21"
"traits":
  - "desc": "The lich is an 18th-level spellcaster. Its spellcasting ability is Intelligence\
      \ (spell save DC 20, +12 to hit with spell attacks). The lich has the following\
      \ wizard spells prepared:\n\n**Cantrips (at will):** [mage hand](compendium/spells/mage-hand.md),\
      \ [prestidigitation](compendium/spells/prestidigitation.md), [ray of frost](compendium/spells/ray-of-frost.md)\n\
      \n**1st level (4 slots):** [detect magic](compendium/spells/detect-magic.md),\
      \ [magic missile](compendium/spells/magic-missile.md), [shield](compendium/spells/shield.md),\
      \ [thunderwave](compendium/spells/thunderwave.md)\n\n**2nd level (3 slots):**\
      \ [detect thoughts](compendium/spells/detect-thoughts.md), [invisibility](compendium/spells/invisibility.md),\
      \ [Melf's acid arrow](compendium/spells/melfs-acid-arrow.md), [mirror image](compendium/spells/mirror-image.md)\n\
      \n**3rd level (3 slots):** [animate dead](compendium/spells/animate-dead.md),\
      \ [counterspell](compendium/spells/counterspell.md), [dispel magic](compendium/spells/dispel-magic.md),\
      \ [fireball](compendium/spells/fireball.md)\n\n**4th level (3 slots):** [blight](compendium/spells/blight.md),\
      \ [dimension door](compendium/spells/dimension-door.md)\n\n**5th level (3 slots):**\
      \ [cloudkill](compendium/spells/cloudkill.md), [scrying](compendium/spells/scrying.md)\n\
      \n**6th level (1 slots):** [disintegrate](compendium/spells/disintegrate.md),\
      \ [globe of invulnerability](compendium/spells/globe-of-invulnerability.md)\n\
      \n**7th level (1 slots):** [finger of death](compendium/spells/finger-of-death.md),\
      \ [plane shift](compendium/spells/plane-shift.md)\n\n**8th level (1 slots):**\
      \ [dominate monster](compendium/spells/dominate-monster.md), [power word stun](compendium/spells/power-word-stun.md)\n\
      \n**9th level (1 slots):** [power word kill](compendium/spells/power-word-kill.md)"
    "name": "Spellcasting"
  - "desc": "If the lich fails a saving throw, it can choose to succeed instead."
    "name": "Legendary Resistance (3/Day)"
  - "desc": "If it has a phylactery, a destroyed lich gains a new body in 1d10 days,\
      \ regaining all its hit points and becoming active again. The new body appears\
      \ within 5 feet of the phylactery."
    "name": "Rejuvenation"
  - "desc": "The lich has advantage on saving throws against any effect that turns\
      \ undead."
    "name": "Turn Resistance"
"actions":
  - "desc": "*Melee Spell Attack:* +12 to hit, reach 5 ft., one creature. *Hit:* 10\
      \ (3d6) cold damage. The target must succeed on a DC 18 Constitution saving\
      \ throw or be [paralyzed](/compendium/rules/conditions.md#Paralyzed) for 1 minute.\
      \ The target can repeat the saving throw at the end of each of its turns, ending\
      \ the effect on itself on a success."
    "name": "Paralyzing Touch"
"lair_actions":
  - "desc": "On initiative count 20 (losing initiative ties), the lich can take a\
      \ lair action to cause one of the following magical effects; the lich can't\
      \ use the same effect two rounds in a row:\n\n- The lich rolls a d8 and regains\
      \ a spell slot of that level or lower. If it has no spent spell slots of that\
      \ level or lower, nothing happens.  \n- The lich targets one creature it can\
      \ see within 30 feet of it. A crackling cord of negative energy tethers the\
      \ lich to the target. Whenever the lich takes damage, the target must make a\
      \ DC 18 Constitution saving throw. On a failed save, the lich takes half the\
      \ damage (rounded down), and the target takes the remaining damage. This tether\
      \ lasts until initiative count 20 on the next round or until the lich or the\
      \ target is no longer in the lich's lair.  \n- The lich calls forth the spirits\
      \ of creatures that died in its lair. These apparitions materialize and attack\
      \ one creature that the lich can see within 60 feet of it. The target must succeed\
      \ on a DC 18 Constitution saving throw, taking 52 (15d6) necrotic damage on\
      \ a failed save, or half as much damage on a success. The apparitions then disappear.\
      \  "
    "name": ""
"legendary_description": "Legendary Action Uses: 3. Immediately after another creature's\
  \ turn, the lich can expend a use to take one of the following actions. The lich\
  \ regains all expended uses at the start of each of its turns."
"legendary_actions":
  - "desc": "The lich casts a cantrip."
    "name": "Cantrip"
  - "desc": "The lich uses its Paralyzing Touch."
    "name": "Paralyzing Touch (Costs 2 Actions)"
  - "desc": "The lich fixes its gaze on one creature it can see within 10 feet of\
      \ it. The target must succeed on a DC 18 Wisdom saving throw against this magic\
      \ or become [frightened](/compendium/rules/conditions.md#Frightened) for 1 minute.\
      \ The [frightened](/compendium/rules/conditions.md#Frightened) target can repeat\
      \ the saving throw at the end of each of its turns, ending the effect on itself\
      \ on a success. If a target's saving throw is successful or the effect ends\
      \ for it, the target is immune to the lich's gaze for the next 24 hours."
    "name": "Frightening Gaze (Costs 2 Actions)"
  - "desc": "Each non-undead creature within 20 feet of the lich must make a DC 18\
      \ Constitution saving throw against this magic, taking 21 (6d6) necrotic damage\
      \ on a failed save, or half as much damage on a successful one."
    "name": "Disrupt Life (Costs 3 Actions)"
"source":
  - "MM"
"image": "https://raw.githubusercontent.com/5etools-mirror-3/5etools-img/main/bestiary/tokens/MM/Lich.webp"
```

