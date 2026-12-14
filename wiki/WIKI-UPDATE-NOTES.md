# Wiki update, 13 Dec 2026 (screenshots)

This is the whole `wiki/` folder as it should be now. Upload it over the repository's `wiki/` folder, keeping the subfolders (`fr/`, `es/`, `pt-BR/`, `pt-PT/`).

## First: delete 13 broken French files
In the last upload, the French pages with accents in their names arrived with garbled names, for example `fr-Param├¿tres.md` instead of `fr-Paramètres.md`. Unzipping on Windows read the names in the wrong encoding. So the wiki got 13 extra pages, and the real pages kept their old text. Delete these 13 files from `wiki/fr/` in the repository:

- fr-AS-Cr├⌐ateur-de-cr├⌐atures.md
- fr-AS-Cr├⌐er-un-personnage.md
- fr-Atelier-des-Curiosit├⌐s.md
- fr-Cr├⌐ateur-de-poisons-et-maladies.md
- fr-G├⌐n├⌐rateur-de-marchands.md
- fr-G├⌐n├⌐rateur-de-pi├¿ges-al├⌐atoires.md
- fr-G├⌐n├⌐rateur-de-tr├⌐sors.md
- fr-Kits-de-pi├¿ge.md
- fr-Listes-de-tr├⌐sors.md
- fr-Param├¿tres.md
- fr-R├⌐glages-de-g├⌐n├⌐ration.md
- fr-├ëditeur-de-tr├⌐sors.md
- fr-├ëtiquettes-de-boutique.md

This archive stores the names in UTF-8, so the correct pages (`fr-Paramètres.md` and the rest) unzip with the right names. Before uploading, check that the `fr` folder holds names with é and è, not ├.

## English
- Your screenshots are kept as they are.
- Curios-Workshop: the two picture lines had their closing `**` on a separate line, which shows as stray `**` on the page. Joined.
- Axecleft's-Shop: removed a leftover word ("open.") under the GM settings pictures.

## Screenshots copied to the other languages
Every picture on the English pages is now in the same place on the matching French, Spanish and Portuguese (both) pages, where the translated page has that section. Pictures that replaced older ones replace them there too.

- **French:** all pages, including pictures that were never placed before: Crafting (2 pictures), Crafting Tabs (9), Trap Kits (3), and the new ones in Generation Settings, Gems, Forge (crystals) and Hoard Editor.
- **Spanish and Portuguese:** all their pages. These translations are older and don't have some English sections yet, so these pictures are left out there:
  - Generation Settings: the "Your item compendiums" picture.
  - Forge: the two crystal pictures.

## Next release only (`next-release/wiki/`)
The same four English and four French pages as last time (Prefer your own creatures, Include your creature compendiums), rebuilt on top of the new screenshots. Hold them back until the next A&M release. They replace the copies in `wiki/` then.

## Still to do
- French labels marked *(à vérifier)* wait for Gilgalad.
- The Spanish and Portuguese pages don't have the December text changes (Divine Rank, Rare spells, Scribe and the rest), only the pictures.

## Checked
- Every internal link and anchor resolves, in `wiki/` and in `next-release/`.
- No 📷 placeholder lines are left in any translated page.
