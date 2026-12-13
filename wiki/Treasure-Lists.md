# Treasure Lists and the Lists tab

Your own entries for every Axecleft module live in a journal named **Axecleft's Treasure Lists**: custom gems, art objects, materials, curses, price corrections, Adventurers and Minions' deities, domains and creature details, and the built-in entries you've switched off. Each list is a page with a table. Edit the tables in the journal directly, or use the Treasure Generator's **Lists** tab.

> **<img width="964" height="805" alt="image" src="https://github.com/user-attachments/assets/357aa51d-aae2-4ce5-af94-2646a7da8357" />**

## The pages

| Page | From | Columns |
|---|---|---|
| **Custom Gems** | Gemstones | Gem, Appraises As, Base Value (gp), Image, Description |
| **Custom Art & Jewelry** | Gemstones | Object, Construction, Art or Jewelry, Weight (lb.), Image, Description |
| **Custom Materials** | Gemstones | Material, Used For, Min Value Level, Max Value Level, Name As |
| **Custom Embellishment Gems** | Gemstones | Gem, Min Value Level, Max Value Level |
| **Custom Premade Art** | Gemstones | Your own premade art objects and books, generated exactly as written. See [below](#custom-premade-art). |
| **Custom Curses** | Treasure Generator | Curse, Table, Weight, Items, What it does, Penalties (buff). The **Lists** tab shows each curse's chance on its table. See [Cursed Items](Cursed-Items#how-likely-is-a-custom-curse). |
| **Price Corrections** | Treasure Generator | Item, Compendium, Price (gp), Note |
| **Deities** | Adventurers and Minions | Deity, Title, Alignment, Domains, Favored Weapon, Portfolio, Holy Symbol. See [Build a character](AM-Build#basics). |
| **Domains** | Adventurers and Minions | Domain, Alignment, Granted Power, 1st to 9th (its domain spells). See [Build a character](AM-Build#spells). |
| **Creature Details** | Adventurers and Minions | Creature, Environment, Organization: your wording for what the Creature Builder fills in from the SRD. See [Creature Builder](AM-Creature-Builder#basics). |
| **Disabled Entries (module)** | each module | Name, List |

The journal is written in your world's language, page names included. Each page explains its columns one per line, and ends with an example row in a separate table that is never read. Keep the column headings as they are: the modules read the tables back by them. When the world's language changes, the pages are rewritten the next time the GM loads the world, keeping your rows; a page whose column headings were changed by hand is left alone.

### Custom Gems

- **Appraises As** is the name shown before the gem is appraised: a *Dragon's Eye Opal* appraises as *Opal*.
- **Base Value** is one of the SRD gem values: 10, 50, 100, 500, 1,000 or 5,000.
- **Image** and **Description** are optional.

### Custom Art & Jewelry

- **Construction** decides which materials the object can be made of:
  - **Molded**: metals, glass, ceramic;
  - **Carved**: wood, bone, ivory, stone;
  - **Clothing**: cloth, fur, hide;
  - **Book**: paper, leather, silk.
- **Art or Jewelry** decides which tab it appears on.

### Custom Materials

- **Used For** lists the constructions it suits (Molded, Carved, Clothing, Book), separated by commas.
- Random rolls only use a material at art values between its **Min** and **Max Value Level** (1 to 12). The value levels are the 12 rows of the SRD Art Objects table, the same as the **Value** list on the [Art Objects and Jewelry](Gems-Art-and-Jewelry#art-objects-and-jewelry) tabs.
- **Name As** is optional: a "Wolf" material named as "Wolf Fur" gives "Wolf Fur Cloak".

### Custom Embellishment Gems

Gemstones that can decorate art and jewelry ("set with ruby", "inlaid with jade"). Random rolls use them at art values between Min and Max Value Level (1 to 12).

<a id="custom-premade-art"></a>
### Custom Premade Art

Premade pieces, such as treasure from a book you own, generated exactly as you write them, with no material, gem or quality added. Give each its value as dice or a number, and optionally its creator and source. Random art includes premade pieces as often as the **Premade pieces in random art (%)** setting says (see [Gems, Art and Jewelry](Gems-Art-and-Jewelry#module-settings)).

### Price Corrections

Fix the price of compendium items without editing the compendium.
- **Compendium** is the compendium's id, for example `D35E.magicitems`. Leave it blank for any compendium.
- Corrections apply to generated treasure and merchant stock.
- Armory and Curios ship their own corrections for known wrong prices in D35E's compendiums; they're listed as built-in rows.

### Disabled Entries

Built-in entries that should never be used, one page per module. **List** is the list they belong to (for example `gems`, `curses`, `deities`), or `any`. A switched-off entry is never rolled or offered.

Adventurers and Minions' built-in deities are the module's own examples (the SRD names no gods): switch off the ones you don't want on its Disabled Entries page, and add your own on **Deities**. A row there with the same name as a built-in deity replaces it.

## The Lists tab

**Where:** Treasure Generator → **Lists** tab.

> **<img width="595" height="1062" alt="image" src="https://github.com/user-attachments/assets/3c60ee04-825a-4a85-872b-b269ce484531" />**

- **List**: pick a list. It shows how many entries you've added and how many built-ins you've switched off.
- **Add to List**: a form with that list's columns. Hover a column's label to see what goes in it; the list's notes show under the fields. Fill it in and press **Add to [list]**.
- **Your entries**: your rows, each with **Remove**. Long lists show the first entries, "…and n more (see the journal)".
- **Switch off built-in entries**: type a built-in entry's name, choose **This list** or **Every [module] list**, and press **Switch Off**. Switched-off entries go on the "Disabled Entries" page.
- **Open Lists Journal**: opens the journal.

A guided tour of the Lists tab is in the window's **⋮** menu (**Tour of this tab**). See [Tours](Treasure-Generator#tours).

## The shared library

Every change is also saved to a library file, **Data/axecleft-treasure/treasure-lists.json** in your Foundry Data folder. Module updates never touch it, and every world on the server loads it at start-up, so your lists survive updates and follow you between worlds. Loading only ever adds rows (matched by name); it never deletes.

- **Save to Library** / **Load from Library**: save or load by hand.
- **Export** / **Import** (*Another Foundry server*): Export downloads all your lists, for every active module, as a file. Import merges such a file in (it only adds entries). Files exported by Gemstones 1.14 work too.

Module settings (**Configure Settings**):
- **Shared treasure lists library**: **Automatic** (save on every change and load at start-up) or **Manual** (only with the Save / Load buttons).
- **Shared library folder**: the folder inside your Foundry Data folder that holds `treasure-lists.json`.
