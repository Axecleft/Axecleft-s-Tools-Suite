# Étiquettes de boutique

**Où :** **Outils d'Axecleft → Étiquettes de boutique**, ou l'onglet **Étiquettes de boutique** du Générateur de marchands.

Répartissez les objets de vos compendiums entre les boutiques qui les vendent. Un objet est déjà vendu par les boutiques qui stockent son propre genre (un tome magique est un objet merveilleux, donc les boutiques de magie le vendent). Une **étiquette de boutique** permet à d'autres boutiques de le vendre aussi : étiquetez le tome *Scroll* et les scribes le stockent, étiquetez-le *Book* et ce sont les libraires.

> **<img width="599" height="535" alt="image" src="https://github.com/user-attachments/assets/38eb2460-4af8-42ff-8db7-f6a3ae13c2a2" />**

## Fonctionnement des étiquettes de boutique

Les étiquettes de boutique sont des étiquettes d'objet D35E ordinaires, écrites `Shop: Scroll`, `Shop: Book`, etc. Cet outil les écrit pour vous, et vous pouvez aussi les ajouter ou les retirer à la main dans les étiquettes d'un objet.

- Les **étiquettes de catégorie** ajoutent l'objet à cette catégorie en plus de la sienne : `Shop: Gem` (gemme), `Shop: Art object` (objet d'art), `Shop: Tools and gear` (outils et équipement), `Shop: Alchemical item` (objet alchimique), `Shop: Poison`, `Shop: Weapon` (arme), `Shop: Armor` (armure), `Shop: Shield` (bouclier), `Shop: Ammunition` (munitions), `Shop: Masterwork weapon` (arme de maître), `Shop: Masterwork armor` (armure de maître), `Shop: Magic weapon` (arme magique), `Shop: Magic armor` (armure magique), `Shop: Potion`, `Shop: Scroll` (parchemin), `Shop: Wand` (baguette), `Shop: Ring` (anneau), `Shop: Rod` (sceptre), `Shop: Staff` (bâton), `Shop: Wondrous item` (objet merveilleux).
- Les **étiquettes de spécialité** choisissent les objets merveilleux d'une boutique spécialisée : **Book** (libraires), **Clothing** (tailleurs), **Jewelry** (joailliers). Vos propres [types de boutique](fr-Générateur-de-marchands#onglet-types-de-boutique) peuvent aussi les utiliser. Tant qu'aucun objet n'est étiqueté, la ligne de ces boutiques indique « aucun dans vos sources d'objets pour l'instant (voir Étiquettes de boutique) », et le reste de la boutique est approvisionné comme avant.
- **Vos propres étiquettes** : n'importe quelle étiquette `Shop: …` que vous inventez. Étiquetez vos statues `Shop: Statue`, puis créez un type de boutique qui vend des **Objets par étiquette de boutique** (voir [Types de boutique](fr-Générateur-de-marchands#onglet-types-de-boutique)) : un sculpteur de statues. Un type de boutique qui vend par étiquette prend les objets étiquetés de vos sources d'objets, quel que soit leur genre, chaque étiquette avec sa propre part du stock.
- Les étiquettes de boutique sont toujours écrites en anglais (`Shop: Scroll`), quelle que soit la langue du monde, pour que tous les mondes les lisent.

## Étiqueter un compendium

> **<img width="597" height="822" alt="image" src="https://github.com/user-attachments/assets/b5ce8d90-dd1b-4e0d-a5db-2000df7d07e1" />**

1. **Compendium** : choisissez un compendium d'objets, et appuyez sur **Analyser**.
   - Les suggestions viennent des noms des objets et des dossiers : un dossier « Books », ou « Libram » dans le nom, suggère Scroll et Book ; « Clothing » suggère Clothing ; « Gems and Jewelry », les amulettes et les broches suggèrent Jewelry ; les élixirs et les huiles suggèrent Potion.
   - Si le compendium ne fait pas partie de vos sources d'objets, une note le dit, avec un bouton pour l'ajouter.
2. **Afficher** : Tous les objets, Objets avec étiquettes de boutique, Objets sans étiquettes de boutique, Lignes avec de nouvelles suggestions, ou Lignes cochées.
3. **Filtrer par nom, dossier ou étiquette** pour réduire les lignes. Les longues listes affichent 600 lignes à la fois ; filtrez pour voir le reste.
4. Chaque ligne montre l'**Objet**, comment il est **Vendu comme** actuellement, et ses **Étiquettes de boutique**. Modifiez directement les étiquettes d'une ligne, séparées par des virgules.
5. Cochez les lignes à modifier. La case de l'en-tête coche ou décoche toutes les lignes affichées. Cliquer sur le nom d'un objet coche sa ligne.
6. Pour modifier beaucoup de lignes à la fois :
   - **Ajouter** : ajoute une étiquette à chaque ligne cochée.
   - **Retirer** : retire une étiquette de chaque ligne cochée.
   - **Effacer** : efface les étiquettes de chaque ligne cochée.
   - **Réinitialiser** : revient aux étiquettes actuelles plus les suggestions.

   Si aucune ligne n'est cochée, ils agissent sur la dernière ligne où vous avez cliqué ou tapé (et la cochent).
7. Appuyez sur **Écrire les étiquettes sur les objets cochés**, et confirmez. Une ligne cochée sans étiquette voit ses étiquettes de boutique retirées. Seules les étiquettes de boutique changent ; les autres étiquettes d'un objet sont gardées.

## Remarques

- Cet onglet a une visite guidée : le menu ⋮ de la fenêtre → **Visite de cet onglet**, ou **Configurer les paramètres → Gestion des visites guidées** (sous Foundry 11, **Visite** dans le menu **Axecleft** de la barre de titre).
- Seuls les compendiums de vos [Sources d'objets](fr-Générateur-de-marchands#onglet-sources-dobjets) approvisionnent les marchands.
- Les compendiums verrouillés sont déverrouillés pour l'écriture, puis reverrouillés.
- Écrivez les étiquettes dans **vos propres** compendiums. Les compendiums du système et des modules sont remplacés lors de leurs mises à jour, et les étiquettes seraient perdues.
