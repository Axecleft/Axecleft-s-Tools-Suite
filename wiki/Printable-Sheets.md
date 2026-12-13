# Printable Sheets (Axecleft's Printable Sheets)

**Where:** **Print** in an actor sheet's title bar (in its **Axecleft** menu when the sheet has other suite buttons), or right-click an actor in the **Actors** sidebar and choose a **Print: …** entry. GM and players.

Print D35E actors on paper: characters, NPCs and monsters as a character sheet or a stat block, and merchants, loot piles, hoards, traps and companions in layouts of their own. The print dialog opens with the sheet (no pop-up window, so it works in the Foundry desktop app and in browsers). Choose your printer, or **Save as PDF**.

Axecleft's Printable Sheets runs on Foundry 13 and 14 (versions 1.14.x) and on Foundry 11 (Axecleft's Printable Sheets for v11, versions 1.11.x).

The printed sheets are in the world's language: every label, heading and worked-out line, and the buttons, menu entries and settings, go through the suite's translation files (see [Languages](Languages)). French is included.

> **<img width="927" height="844" alt="image" src="https://github.com/user-attachments/assets/91bf576f-06f1-4e56-a51d-5b2b018b67b3" />**
> **<img width="263" height="446" alt="image" src="https://github.com/user-attachments/assets/4354b4d8-e3de-4e09-a4fc-84a0702d6029" />**

## How to print

- **From the sheet:** click **Print** in the sheet's title bar (its **Axecleft** menu). It prints in the layout set for that kind of actor (see [Choosing the layout](#choosing-the-layout)).
- **From the Actors sidebar:** right-click a character or NPC and choose **Print: Classic 3.5 sheet**, **Print: eTools-style sheet** or **Print: Monster Manual stat block**. The menu always offers every layout.
- **A spellbook:** a spellcaster's sheet has **Spellbook** in its title bar's **Axecleft** menu, and the Actors sidebar menu has **Print: Spellbook (two columns)**. See [Spellbook](#spellbook).

Players can print any character they can at least observe. Merchants, loot piles, hoards, traps and companions print in their own layout, picked by what the actor is: see [Merchants, loot, hoards, traps and companions](#merchants-loot-hoards-traps-and-companions).

Every layout prints on whatever paper the printer uses (Letter or A4).

## Characters, NPCs and monsters

Three layouts:

| Layout | What it prints |
|---|---|
| **Classic 3.5 sheet** | The layout of the 3.5 edition character sheet, on three pages: character and combat, gear and feats, spells. The spells page only prints for spellcasters. Spells are listed by level in three balanced columns; a level too long for one column carries on in the next under a "Level N (continued)" title. Each spellbook starts its own page, and long lists start on a fresh page when that uses no more paper. |
| **eTools-style sheet** | The layout of eTools' standard character sheet. Sections flow from page to page (no forced page breaks), and spellcasters get a spells section after their feats. |
| **Monster Manual stat block** | The familiar stat block (Hit Dice, Initiative, Speed, Armor Class, Base Attack/Grapple, Attack, Full Attack, Space/Reach, Special Attacks, Special Qualities, Saves, Abilities, Skills, Feats), the ecology lines (Environment, Organization, Challenge Rating, Treasure, Alignment, Advancement, Level Adjustment), spells if any, then the actor's biography as its description. |

> **<img width="1878" height="905" alt="image" src="https://github.com/user-attachments/assets/f2d544b8-b5e5-4e34-bd7a-6b1eb8206648" />**

<a id="spellbook"></a>
### Spellbook

**Spellbook (two columns)** prints a caster's spells (or a manifester's powers) as the Player's Handbook lays them out: each spell's name, school, level, components, casting time, range, area or targets, duration, saving throw and spell resistance, then its full description. The numbers are worked out for this caster, as D35E does when the spell is cast: caster level, save DC, ranges and durations, and the values that grow with level. It's offered only for actors with spells.

> **<img width="817" height="852" alt="image" src="https://github.com/user-attachments/assets/4e322b72-58a8-4216-aa5f-a2e353058d67" />**

### The eTools-style sheet

- **Page 1:** name, class, race and details; ability scores; HP, AC (with its breakdown, touch and flat-footed); initiative; BAB; saves; melee, ranged and grapple; each equipped weapon (attack, damage, critical); worn armor and shield; all skills.
- **Then:** equipment with load limits and carried weight; money; languages; feats; special abilities (racial traits such as senses, damage reduction, resistances, immunities, fast healing and regeneration, then racial and class features).
- **Spellcasters:** each spellbook, with caster level, spells per day, bonus spells, spells known, save DC by level, and the spells by level.
- **Non-casters:** note lines.

### Numbers on the sheets

- Totals come straight from D35E's own calculations.
- Each weapon's attack and damage line is worked out by the module: base melee or ranged attack + enhancement or masterwork + Weapon Focus; Strength, enhancement and Weapon Specialization for damage. Situational bonuses from buffs or conditional feats aren't added there.
- Blank boxes (deflection, magic and temporary save modifiers, eyes, hair, extra weapon and armor blocks) are left for writing in by hand.

<a id="stat-block-notes"></a>
### Stat block notes

- **Attack lines** are built from the actor's attack items (natural attacks and weapon attacks): attack bonus = BAB + ability + size + the item's attack bonus (+1 for Weapon Focus). Secondary natural attacks get –5 (or –2 with Multiattack) and half Strength to damage. Iterative attacks are added for high base attack bonuses. Actors without attack items use their equipped weapons.
- **Space/Reach** follow the size table: humanoid-shaped creatures (humanoids, giants, outsiders, fey) are tall, others long.
- **Special Attacks** are picked from the actor's abilities by name (breath weapon, gaze, poison, improved grab, rend, spell-like abilities…). Everything else goes under **Special Qualities**.
- **Ecology lines**: **Treasure** prints D35E's treasure setting (Standard, Double standard, None, or the coins, goods and items %); **Organization** what the [Creature Builder](AM-Creature-Builder) records; **Level Adjustment** the race item's and templates' level adjustment; **Advancement** D35E's advancement table (*6–8 HD (Large); 9–15 HD (Huge)*, or *By character class*). Lines with nothing stored print blank, to fill in.
- **Notes**: the actor's notes print under the stat block (the Creature Builder writes an SRD-style Combat section there). Inline rolls such as `[[/r 1d3]]` print as their dice.

<a id="merchants-loot-hoards-traps-and-companions"></a>
## Merchants, loot, hoards, traps and companions

These actors print in a layout of their own, from the **Print** button or the Actors sidebar menu. What a player prints is what they'd see on the sheet: no hidden items, unidentified items by the name they show, and nothing inside a closed container.

Prices, hoard values and trap lines come from [Axecleft's Shop](Axecleft's-Shop), the [Hoard Editor](Hoard-Editor) and [Traps, Poisons, and Diseases](Random-Trap-Generator) when they're active, so they match those modules. Without them, they come from the actor's own data.

<a id="merchants"></a>
### Merchants

Merchants made by the [Merchant Generator](Merchant-Generator) (on the [Axecleft's Shop](Axecleft's-Shop) sheet), or on D35E's merchant sheet.

| | What it prints |
|---|---|
| **Player** | A **price list** of what they can see on the sheet, with a tick box per item and note lines. Players need only Limited permission on a merchant to print it, as to trade. |
| **GM** | The **full stock**: true names, hidden items and trade goods marked, value, price each and the stock total. Then the shop's settings (prices, trade goods %, haggling, pickpocketing and security, lock-outs, purse) and the latest log entries. |

> **<img width="1902" height="921" alt="image" src="https://github.com/user-attachments/assets/1caf4b13-1e83-4265-a760-2d3d4fd1e632" />**

<a id="loot"></a>
### Loot piles and party storage

Loot piles and party storage on the [Axecleft's Shop](Axecleft's-Shop#loot-containers-and-party-storage) sheet, or on D35E's loot sheet.

| | What it prints |
|---|---|
| **Player** | The coins and contents, with a "Taken by" column. A closed or locked container shows nothing inside. Party storage adds its log. |
| **GM** | Values, weights and totals, the lock, the container, the trap and the full log (secret entries included). |

<a id="hoards"></a>
### Hoards

Hoards from the [Hoard Editor](Hoard-Editor).

| | What it prints |
|---|---|
| **Player** (who can loot it) | A "treasure found" list, with lines for who takes what. |
| **GM** | The encounter level against the SRD treasure, what it sells for, its trap and where it's placed, and each item's value, sale value and weight. |

<a id="traps"></a>
### Traps

D35E trap actors have the **Print** button and the Actors sidebar entry too. A trap prints as a DMG-style trap block (with Traps, Poisons, and Diseases active, the SRD stat line), its market price, poisons and description, and **Found** / **Disabled** / **Sprung** / **Reset** boxes to tick at the table.

<a id="companions"></a>
### Companions

Familiars, animal companions and special mounts: an NPC with a master, or with D35E's Animal Companion, Wizard Familiar or Paladin Mount class. It prints as the Monster Manual stat block with:
- a box for its master;
- the SRD advancement row for the master's level;
- its special abilities;
- lines for tricks (animal companions) and notes.

The Actors sidebar menu also offers the other layouts for it.

<a id="choosing-the-layout"></a>
## Choosing the layout

In **Configure Settings → Axecleft's Printable Sheets**, choose the layout the **Print** button uses:

| Setting | Default |
|---|---|
| **Printed sheet layout** (player characters) | **Classic 3.5 sheet** |
| **Printed NPC / monster layout** (NPCs and monsters) | **Monster Manual stat block** |

Each user picks their own. The Actors sidebar right-click menu always offers every layout, whatever is set here.

## Changing how the sheets look

The sheets are HTML templates and stylesheets in the module's folder. To change them, edit:
- `templates/classic-sheet.hbs` and `templates/standard-sheet.hbs`: the Classic and eTools-style sheets;
- `styles/classic-sheet.css` and `styles/print-sheet.css`: fonts, boxes, page size and margins.

The merchant, loot, hoard and trap layouts are `templates/shop-sheet.hbs`, `templates/contents-sheet.hbs` and `templates/trap-sheet.hbs`, with `styles/ledger-sheet.css`.

Reload Foundry after editing.

## Macros

- `game.modules.get("axeclefts-printable-sheets").api.printActor(actor, "classic")` prints one actor. The layouts are `"classic"`, `"standard"` (eTools-style), `"monster"`, `"merchant"`, `"loot"`, `"hoard"`, `"trap"` and `"companion"`.
- `game.modules.get("axeclefts-printable-sheets").api.printTraps(actors, { title: "Crypt" })` prints several traps on one page.
