# Creature Builder (Adventurers and Minions)

**Where:** [Adventurers and Minions](Adventurers-and-Minions) → **Build a creature**, or **Edit with the Creature Builder** in an NPC's right-click menu in the Actors directory.

Build monsters from racial Hit Dice and parts taken from the SRD bestiary, roll a random creature at a Challenge Rating, or change any NPC: its Hit Dice and size, abilities, templates, attacks, defenses, special abilities, speeds, spell-like abilities, feats and skills.

What it makes is a **plain D35E NPC**: a racial Hit Dice item, D35E's advancement table and ordinary items. It works without Axecleft's modules, and D35E's own **Advance** button on the NPC sheet advances it.

The Creature Builder is the GM's unless the setting **Players can build creatures** is on (see [Settings](#settings)).

> **<img width="1036" height="947" alt="image" src="https://github.com/user-attachments/assets/ed0e2313-94eb-49e0-bb11-594799f53c90" />**

## The start page

| Part | What it does |
|---|---|
| **A new creature** | Choose a **Type** and **Start a blank creature**. Its Hit Dice, BAB, saves and skill points come from D35E's Racial HD item for that type. |
| **Start from a creature** | **World NPC** and **Edit**: change one of this world's NPCs in place (only what you change). **SRD bestiary**: type a creature's name to copy it into a new NPC. Or drop an NPC here, from the Actors directory or any compendium (a compendium creature is copied). |
| **A random creature** | Choose a **Challenge Rating** and, if you like, a **Type**, **Size**, **Climate** and **Terrain**, then **Roll a creature**. See [A random creature](#a-random-creature). |
| **Continue…** | Goes back to the creature you were building in this browser. The **x** forgets it. |
| **Homebrew components** | GM only. Your own attacks, abilities and templates. See [Homebrew components](#homebrew-components). |
| **Reload components** | The parts are read once a session. Press it after adding or changing a compendium. |

Starting from an SRD creature fills in what D35E's bestiary leaves blank: **environment**, **organization**, **treasure**, **level adjustment** and the **advancement table**, from the 3.5 SRD. Only empty fields are filled, and Basics says which ones were.

## The steps

The steps are along the top of the window. Go to any of them at any time; **Back** and **Next** go through them in order, and **Review** jumps to the last one. **Start page** goes back to the start.

While you edit an NPC, a line at the top says so: nothing changes on the actor until **Apply changes** on Review.

### Basics

| Control | What it does |
|---|---|
| **Name** | **New name** rolls one. |
| **Size** | Changing it changes Str, Dex, Con and natural armor as the SRD's size table does, unless **Keep Str, Dex, Con and natural armor when the size changes** is ticked. |
| **Type**, **Subtypes** | Subtypes such as *Evil, Extraplanar, Lawful*. |
| **Alignment** | Free text, such as *Usually chaotic evil*. |
| **Environment** | Read by the [encounter generator](AM-Encounters) for its climate and terrain. |
| **Organization** | Such as *Solitary, pair, or pack (3–6)*. Kept on the NPC: the encounter generator builds its groups from it, and [Printable Sheets](Printable-Sheets) prints it in the stat block. |
| **Treasure** | One of the SRD's presets, or **Other (below)** and your own **Coins**, **Goods** and **Items** %. It's a % of the standard amount for the CR (100 = standard), as D35E's treasure generator reads it. For an SRD creature, the SRD's own line is shown under it. |
| **Level adjustment** | Goes on a D35E race item named after the creature (made when it has one), with its type and subtypes. D35E adds it, and its templates' level adjustment, to the creature's effective level. |
| **Languages** | |
| **Challenge Rating** | With **Raise it as Hit Dice and size go up** ticked, the CR follows the Hit Dice, as D35E's Advance does. |
| **Portrait**, **Token** | Click to choose the images. |
| **Description** | The sheet's Biography. **Describe it** writes a short starting description from its size, type, attacks, abilities and environment; press it again for another, then edit it as you like. |

### Hit Dice and abilities

| Part | What it does |
|---|---|
| **Hit Dice** | The creature's racial Hit Dice. Crossing into a larger size's range on the advancement table grows the creature, as D35E's Advance does. |
| The racial HD item | Shown with its **Hit die**, **Base attack** (Good, Average or Poor), **Fortitude**, **Reflex** and **Will** (Good or Poor), **Skill points per HD** and **CR per added HD**. D35E works out hit points, BAB, saves and skill points from it. |
| **Hit points** | The dice only (D35E adds Constitution). Blank: the average. **Roll** rolls them. |
| **Ability scores** | Leave a score blank (or type –) for none: constructs and undead have no Constitution, mindless creatures no Intelligence. |
| **Advancement** | D35E's own advancement table: **From HD**, **To HD** and the size, or **No change**. **Add a row** adds one. D35E's Advance button on the NPC sheet reads this table. |

An NPC whose levels are class levels has no racial Hit Dice: the builder leaves class levels as they are, but its abilities, attacks, speeds, senses, feats and skills can still be changed. **Give it racial Hit Dice** adds them.

### Templates

D35E's template classes: half-fiend, celestial and fiendish creature, lich, vampire, zombie, skeleton, ghost, half-dragon, half-celestial and the others in D35E's Templates compendium, any other compendium's template classes, and your homebrew ones. A template is a class on the NPC: D35E applies its ability changes, natural armor, spell resistance, damage reduction, resistances and CR, and keeps its level equal to the Hit Dice. The step shows the creature's scores, CR and level adjustment with its templates.

**Make it a lycanthrope** (humanoids and giants, Monster Manual): choose an animal (the common lycanthropes, or any animal within one size category) and **Natural** or **Afflicted**. The animal's Hit Dice are added to the creature's own. It gains +2 Wisdom, +2 natural armor, low-light vision, scent, Iron Will, the animal's feats, alternate form and empathy with its kind, with Animal Form and Hybrid Form buffs for its shapes. Removing the template removes all of it.

### Attacks

**Natural attacks** are typed as a Medium creature's (**Medium dice**); D35E scales them to the creature's size (**At its size**). Each has **How many**, **Primary** or **Secondary**, and a **Bonus**: an enhancement or racial attack bonus of its own, written as D35E's Attack Roll Bonus (a number or a formula). The button beside the dice switches between dice that scale with size and fixed dice, for damage such as 1d8+5 that doesn't change with size. The **Attack** column shows the attack bonus and damage at the creature's size, and the full attack is made from them.

**Special attacks** (breath weapons, poison, improved grab…) have a **/day** box: uses a day, such as 3 for a breath weapon used three times a day. Blank keeps the sheet's own, 0 is no daily limit.

### Defenses

Defenses go on the racial HD item, where the SRD bestiary keeps them: **Natural armor**, **Spell resistance** (a number or a formula such as `11 + @attributes.hd.total`), **Fortification %**, **Fast healing**, **Regeneration**, **Damage reduction** (with its type: magic, silver, cold iron, adamantine, an alignment, epic, a weapon type, or – for none) and **Energy resistance, immunity and vulnerability** (the energy types of D35E's Damage Types compendium, with **Half damage** for an energy the creature takes half damage from). Special abilities that grant defenses count too.

### Special abilities

Special qualities and the like: Scent, Pounce, Poison, Change Shape… Where the bestiary has several versions of one, pick the one closest to yours and change it on its sheet once the creature is made.

### Speeds and senses

**Speeds**: **Land**, **Climb**, **Swim**, **Burrow** and **Fly** in feet, and a fly speed's **Maneuverability**. **Senses**: **Darkvision**, **Blindsight**, **Tremorsense** and **True seeing** ranges, **Low-light vision**, and **Other senses** (*blindsense 60 ft., scent, telepathy 100 ft.*). Senses that do something in play, such as Scent and Blindsense, are special abilities too: add them on the Special abilities step.

### Spell-like abilities

Any spell or power, in the NPC's Spell-likes book. Caster level is its Hit Dice and save DCs come from Charisma, as in the SRD bestiary. **Uses a day**: 0 is at will. **Find spells and powers** searches them.

### Feats and skills

**Feats**: the step counts them (1 + 1 per 3 HD). Feat prerequisites aren't checked here; monsters often take feats such as Multiattack, Improved Natural Attack and Flyby Attack. Feats that need a choice (Weapon Focus, Skill Focus, Spell Focus…) get it here, and Weapon Focus offers the creature's own attacks (Slam, Bite…) as well as weapons.

**Skills**: the points spent and the maximum ranks. The creature's skills are class skills on its racial Hit Dice, as the Monster Manual has it.

### Review

| Part | What it shows |
|---|---|
| **The numbers** | The builder's numbers beside D35E's own **On the sheet (as saved)**: hit points, AC (touch, flat-footed), BAB and grapple, saves, skill points. D35E's column fills in once the creature is created, or after **Apply changes** when editing. |
| CR | **D35E's own CR estimate** (a guide, not the SRD's rule): **Use it** takes it. |
| **Attacks** | The attacks with their bonuses and damage, organization, treasure, level adjustment, space and reach, and the advancement. |
| **Parts** | Its templates, special attacks, special qualities and spell-like abilities. |
| **Similar SRD creatures** | The SRD sets a new creature's CR by comparing it with similar ones. These are the closest in Hit Dice, hit points, AC, type and size, with their size and CRs, and **This creature's CR** beside them; **Use CR** takes the middle of the closest three. A guide only: special attacks, defenses and spell-like abilities count for a lot and aren't weighed here. |
| **To look at** | Anything the builder noticed. Click a line to go to its step. |
| **Where** | A new creature's **Folder**, and for the GM its **Owner**. |

**Create creature** makes the NPC; **Apply changes** changes the one being edited. Apply changes writes only what the builder manages: the racial HD, abilities, size, speeds, senses, advancement, the attacks and abilities listed, feats and skills. Weapons, gear, class levels and buffs stay as they are.

A player's new creature is made by a GM's Foundry, as a character is (a GM needs to be logged in).

## Adding parts

Every step that takes parts has a search: **Find a component to add**. Type the name in your world's language or in English: with a translated D35E (Babele), the SRD bestiary's parts and the creatures that have them show their translated names (point at one for its English name). Their short descriptions stay as the translation has them, mostly in English. It looks through D35E's natural attacks and racial abilities, the SRD bestiary's special attacks and qualities (some 550, each with its versions and the creatures that have them), A&M's **Monster Abilities** compendium (the Monster Manual's generic abilities, such as Frightful Presence, Improved Grab, Pounce, Trample and Swallow Whole) and your homebrew ones. Where a part has several versions, **Versions** lists them. Every search has an **x** to clear it.

**Copy from a creature**: type a bestiary creature's name, or drop any NPC, tick the parts you want and **Add the ticked ones**.

Each part on the creature has buttons to **Edit it here** (the sliders), **Open its sheet** (once it's on an NPC), **Save as a homebrew component** (the flask, GM only) and **Remove**.

**Edit it here** changes a part before the creature is made: its damage lines (extra dice, such as an ooze's 2d4 acid, go on their own line), the **Saving throw** and **Save DC** (10 + ½ HD + an ability, or your own number or formula), Ex, Su or Sp, and its description. Automatic DCs are written as a D35E formula, so they follow Hit Dice and ability changes, and the attack's chat card shows its save button. Anything else (range, changes, notes) is on the part's sheet once the creature is made.

## The creature's notes

The Combat section of the NPC's notes (D35E's Notes, which [Printable Sheets](Printable-Sheets) prints under the stat block) is written for you, SRD-style: each special attack and quality with its description and this creature's own numbers (*This creature: 4d6 fire; Reflex half, DC 14 (Constitution-based)*), its spell-like abilities, and its damage reduction, resistances, immunities, spell resistance, fast healing, regeneration and senses. Making or applying the creature again rewrites only that section. The rest of the notes stay, abilities an SRD creature's own write-up already describes aren't repeated, and a Combat section you have edited yourself is left alone.

<a id="a-random-creature"></a>
## A random creature

On the start page: choose a **Challenge Rating** and, if you like, a type, size, climate and terrain, then **Roll a creature**.

It's built from real SRD creatures:
- One near the CR gives its body: size, scores, natural armor, speeds, senses, natural attacks and feats.
- One or two related creatures lend special attacks and qualities (fire and cold kept apart).
- The attacks are varied, and its Hit Dice are moved, within the SRD's usual advancement, until the similar SRD creatures put it at the CR.
- It gets an advancement table, its base's organization and treasure, and a name to change.

It opens in the builder, where a line at the top names the creatures it was built on. Change anything, or **Reroll**. Nothing is made until **Create creature**.

> **<img width="1041" height="950" alt="image" src="https://github.com/user-attachments/assets/4ad28879-0a07-427d-b2ea-aaf09c241f75" />**

<a id="homebrew-components"></a>
## Homebrew components

GM only. Your own natural attacks, special attacks, special abilities and templates, kept in the world compendium **A&M Creature Components** (made with the first one) and offered in every search beside the SRD's.

- On the start page, choose a kind, type a name and **New component**: D35E's item sheet opens to fill it in.
- Save any part of a creature with its flask button.
- Or drop items into the compendium.

A homebrew template is a D35E template class: fill in its changes, damage reduction, resistances and granted abilities on its sheet.

<a id="settings"></a>
## Settings

**Configure Settings → Axecleft's Adventurers and Minions → Players can build creatures** (off). On: players can open the Creature Builder from A&M's start page, make new creatures (through the GM, as characters are) and edit the NPCs they own. Off: the Creature Builder is the GM's only. Homebrew components are always the GM's.

## Foundry 11

The Creature Builder works the same on Foundry 11 (D35E 2.4.3). D35E 2.4.3's NPC sheet doesn't show the treasure setting, so the treasure you choose is kept on the NPC for A&M and Printable Sheets.
