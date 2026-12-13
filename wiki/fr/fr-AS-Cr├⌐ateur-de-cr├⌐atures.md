# Créateur de créatures (Aventuriers et Serviteurs)

**Où :** [Aventuriers et Serviteurs](fr-Aventuriers-et-Serviteurs) → **Créer une créature**, ou **Modifier avec le Créateur de créatures** dans le menu du clic droit d'un PNJ dans la barre latérale des Acteurs.

Créez des monstres à partir de dés de vie raciaux et d'éléments tirés du bestiaire du SRD, tirez une créature aléatoire à un Facteur de puissance donné, ou changez n'importe quel PNJ : ses dés de vie et sa taille, ses caractéristiques, ses archétypes, ses attaques, ses défenses, ses propriétés spéciales, ses vitesses, ses pouvoirs magiques, ses dons et ses compétences.

Le résultat est un **PNJ D35E ordinaire** : un objet de dés de vie raciaux, la table de progression de D35E et des objets ordinaires. Il fonctionne sans les modules d'Axecleft, et le bouton **Faire progresser** de D35E sur la fiche du PNJ le fait progresser.

Le Créateur de créatures est réservé au MJ, sauf si le paramètre **Les joueurs peuvent créer des créatures** est activé (voir [Paramètres](#settings)).

> 📷 **Capture d'écran :** la page d'accueil du Créateur de créatures : Une nouvelle créature, Partir d'une créature, Une créature aléatoire et Composants maison.

## La page d'accueil

| Partie | Effet |
|---|---|
| **Une nouvelle créature** | Choisissez un **Type** puis **Commencer une créature vierge**. Ses dés de vie, son BBA, ses jets de sauvegarde et ses points de compétence viennent de l'objet Racial HD de D35E pour ce type. |
| **Partir d'une créature** | **PNJ du monde** et **Modifier** : changer un des PNJ de ce monde sur place (seulement ce que vous changez). **Bestiaire SRD** : tapez le nom d'une créature pour la copier dans un nouveau PNJ. Ou déposez un PNJ ici, depuis la barre latérale des Acteurs ou n'importe quel compendium (une créature de compendium est copiée). |
| **Une créature aléatoire** | Choisissez un **Facteur de puissance** et, si vous voulez, un **Type**, une **Taille**, un **Climat** et un **Terrain**, puis **Tirer une créature**. Voir [Une créature aléatoire](#a-random-creature). |
| **Reprendre…** | Revient à la créature que vous étiez en train de créer dans ce navigateur. Le **x** l'oublie. |
| **Composants maison** | MJ seulement. Vos propres attaques, propriétés et archétypes. Voir [Composants maison](#homebrew-components). |
| **Recharger les composants** | Les éléments sont lus une fois par session. Appuyez dessus après avoir ajouté ou changé un compendium. |

Partir d'une créature du SRD remplit ce que le bestiaire de D35E laisse vide : **environnement**, **organisation**, **trésor**, **ajustement de niveau** et **table de progression**, d'après le SRD 3.5. Seuls les champs vides sont remplis, et Généralités dit lesquels l'ont été.

## Les étapes

Les étapes sont en haut de la fenêtre. Allez à n'importe laquelle à tout moment ; **Retour** et **Suivant** les parcourent dans l'ordre, et **Vérification** saute à la dernière. **Accueil** revient à la page d'accueil.

Quand vous modifiez un PNJ, une ligne en haut le rappelle : rien ne change sur l'acteur avant **Appliquer les modifications** dans Vérification.

### Généralités

| Commande | Effet |
|---|---|
| **Nom** | **Nouveau nom** en tire un. |
| **Taille (catégorie)** | La changer change la For, la Dex, la Con et l'armure naturelle comme le fait la table des tailles du SRD, sauf si **Garder For, Dex, Con et l'armure naturelle quand la taille change** est coché. |
| **Type**, **Sous-types** | Des sous-types comme *Mal, Extraplanaire, Loyal*. |
| **Alignement** | Texte libre, comme *Toujours chaotique mauvais*. |
| **Environnement** | Lu par le [Générateur de rencontres](fr-AS-Générateur-de-rencontres) pour le climat et le terrain. |
| **Organisation** | Comme *Solitaire, couple ou meute (3–6)*. Gardée sur le PNJ : le Générateur de rencontres en tire ses groupes, et les [Fiches imprimables](fr-Fiches-imprimables) l'impriment dans le bloc de statistiques. |
| **Trésor** | Un des préréglages du SRD, ou **Autre (ci-dessous)** avec vos propres % de **Pièces**, **Biens** et **Objets**. C'est un % de la quantité standard pour le FP (100 = standard), tel que le générateur de trésor de D35E le lit. Pour une créature du SRD, la ligne du SRD s'affiche dessous. |
| **Ajustement de niveau** | Va sur un objet de race D35E au nom de la créature (créé quand elle en a un), avec son type et ses sous-types. D35E l'ajoute, avec l'ajustement de niveau de ses archétypes, au niveau effectif de la créature. |
| **Langues** | |
| **Facteur de puissance** | Avec **L'augmenter quand les dés de vie et la taille augmentent** coché, le FP suit les dés de vie, comme le fait Faire progresser de D35E. |
| **Portrait**, **Jeton** | Cliquez pour choisir les images. |
| **Description** | La biographie de la fiche. **Le décrire** écrit une courte description de départ d'après sa taille, son type, ses attaques, ses propriétés et son environnement ; appuyez encore pour une autre, puis modifiez-la à votre guise. |

### Dés de vie et caractéristiques

| Partie | Effet |
|---|---|
| **Dés de vie** | Les dés de vie raciaux de la créature. Passer dans la plage d'une taille supérieure de la table de progression fait grandir la créature, comme Faire progresser de D35E. |
| L'objet de DV raciaux | Affiché avec son **Dé de vie**, son **Bonus de base à l'attaque** (Bon, Moyen ou Faible), sa **Vigueur**, ses **Réflexes** et sa **Volonté** (Bon ou Faible), ses **Points de compétence par DV** et son **FP par DV ajouté**. D35E en tire les points de vie, le BBA, les jets de sauvegarde et les points de compétence. |
| **Points de vie** | Les dés seulement (D35E ajoute la Constitution). Vide : la moyenne. **Lancer** les lance. |
| **Valeurs de caractéristiques** | Laissez une valeur vide (ou tapez –) pour aucune : les créatures artificielles et les morts-vivants n'ont pas de Constitution, les créatures dénuées d'intelligence pas d'Intelligence. |
| **Progression** | La table de progression de D35E : **De DV**, **À DV** et la taille, ou **Inchangée**. **Ajouter une ligne** en ajoute une. Le bouton Faire progresser de D35E sur la fiche du PNJ lit cette table. |

Un PNJ dont les niveaux sont des niveaux de classe n'a pas de dés de vie raciaux : le créateur laisse les niveaux de classe tels quels, mais ses caractéristiques, attaques, vitesses, sens, dons et compétences peuvent quand même être changés. **Lui donner des dés de vie raciaux** les ajoute.

### Archétypes

Les classes d'archétype de D35E : semi-fiélon, créature céleste et fiélonne, liche, vampire, zombi, squelette, fantôme, semi-dragon, semi-céleste et les autres du compendium Templates de D35E, les classes d'archétype de tout autre compendium, et vos archétypes maison. Un archétype est une classe sur le PNJ : D35E applique ses changements de caractéristiques, son armure naturelle, sa résistance à la magie, sa réduction des dégâts, ses résistances et son FP, et garde son niveau égal aux dés de vie. L'étape montre les valeurs, le FP et l'ajustement de niveau de la créature avec ses archétypes.

**En faire un lycanthrope** (humanoïdes et géants, *Manuel des Monstres*) : choisissez un animal (les lycanthropes courants, ou n'importe quel animal d'au plus une catégorie de taille d'écart) et **Naturel** ou **Affligé**. Les dés de vie de l'animal s'ajoutent à ceux de la créature. Elle gagne +2 en Sagesse, +2 d'armure naturelle, la vision nocturne, l'odorat, Volonté de fer, les dons de l'animal, la forme alternative et l'empathie avec ses semblables, avec des buffs Forme animale et Forme hybride pour ses formes. Retirer l'archétype retire tout cela.

### Attaques

Les **Attaques naturelles** sont notées comme celles d'une créature de taille M (**Dés (taille M)**) ; D35E les adapte à la taille de la créature (**À sa taille**). Chacune a **Combien**, **Principale** ou **Secondaire**, et un **Bonus** : un bonus d'attaque propre (d'altération ou racial), écrit comme le bonus au jet d'attaque de D35E (un nombre ou une formule). Le bouton à côté des dés passe des dés qui s'adaptent à la taille à des dés fixes, pour des dégâts comme 1d8+5 qui ne changent pas avec la taille. La colonne **Attaque** montre le bonus d'attaque et les dégâts à la taille de la créature, et l'attaque à outrance est faite à partir d'elles.

Les **Attaques spéciales** (souffles, poison, étreinte…) ont une case **/jour** : les utilisations par jour, par exemple 3 pour un souffle utilisable trois fois par jour. Vide garde celles de la fiche, 0 veut dire sans limite quotidienne.

### Défenses

Les défenses vont sur l'objet de DV raciaux, là où le bestiaire du SRD les garde : **Armure naturelle**, **Résistance à la magie** (un nombre ou une formule comme `11 + @attributes.hd.total`), **Défense critique %**, **Guérison accélérée**, **Régénération**, **Réduction des dégâts** (avec son type : magie, argent, fer froid, adamantium, un alignement, épique, un type d'arme, ou – pour aucun) et **Résistance, immunité et vulnérabilité aux énergies** (les types d'énergie du compendium Types de dégâts de D35E, avec **Demi-dégâts** *(à vérifier)* pour une énergie dont la créature ne subit que la moitié des dégâts). Les propriétés spéciales qui donnent des défenses comptent aussi.

### Propriétés spéciales

Les particularités et autres : Odorat, Bond, Poison, Changement de forme… Quand le bestiaire en a plusieurs versions, choisissez la plus proche de la vôtre et changez-la sur sa fiche une fois la créature créée.

### Vitesses et sens

**Vitesses** : **Au sol**, **Escalade**, **Nage**, **Creusement** et **Vol** en pieds, et la **Manœuvrabilité** d'une vitesse de vol. **Sens** : les portées de **Vision dans le noir**, **Vision aveugle**, **Perception des vibrations** et **Vision lucide**, la **Vision nocturne**, et les **Autres sens** (*perception aveugle 18 m, odorat, télépathie 30 m*). Les sens qui ont un effet en jeu, comme l'Odorat et la Perception aveugle, sont aussi des propriétés spéciales : ajoutez-les à l'étape Propriétés spéciales.

### Pouvoirs magiques

N'importe quel sort ou pouvoir, dans le grimoire Pouvoirs magiques du PNJ. Le niveau de lanceur est égal à ses dés de vie et les DD de sauvegarde viennent du Charisme, comme dans le bestiaire du SRD. **Utilisations par jour** : 0 veut dire à volonté. **Chercher sorts et pouvoirs** les recherche.

### Dons et compétences

**Dons** : l'étape les compte (1 + 1 par tranche de 3 DV). Les conditions des dons ne sont pas vérifiées ici ; les monstres prennent souvent des dons comme Attaques multiples, Arme naturelle améliorée et Attaque en vol. Les dons qui demandent un choix (Arme de prédilection, Talent, École renforcée…) l'obtiennent ici, et Arme de prédilection propose les attaques propres de la créature (Coup, Morsure…) en plus des armes.

**Compétences** : les points dépensés et le degré de maîtrise maximum. Les compétences de la créature sont des compétences de classe sur ses dés de vie raciaux, comme dans le *Manuel des Monstres*.

### Vérification

| Partie | Ce qu'elle montre |
|---|---|
| **Les chiffres** | Les chiffres du créateur à côté de ceux de D35E, **Sur la fiche (enregistrée)** : points de vie, CA (contact, pris au dépourvu), BBA et lutte, jets de sauvegarde, points de compétence. La colonne de D35E se remplit une fois la créature créée, ou après **Appliquer les modifications** en modification. |
| FP | **L'estimation de FP de D35E** (un repère, pas la règle du SRD) : **L'utiliser** la prend. |
| **Attaques** | Les attaques avec leurs bonus et leurs dégâts, l'organisation, le trésor, l'ajustement de niveau, l'espace occupé et l'allonge, et la progression. |
| **Éléments** | Ses archétypes, attaques spéciales, particularités et pouvoirs magiques. |
| **Créatures SRD semblables** | Le SRD fixe le FP d'une nouvelle créature en la comparant à des créatures semblables. Voici les plus proches en dés de vie, points de vie, CA, type et taille, avec leur taille et leur FP, et **FP de cette créature** *(à vérifier)* à côté ; **Prendre FP** prend celui du milieu des trois plus proches. Un repère seulement : les attaques spéciales, les défenses et les pouvoirs magiques comptent beaucoup et ne sont pas pris en compte ici. |
| **À vérifier** | Ce que le créateur a remarqué. Cliquez sur une ligne pour aller à son étape. |
| **Où** | Le **Dossier** d'une nouvelle créature et, pour le MJ, son **Propriétaire**. |

**Créer la créature** crée le PNJ ; **Appliquer les modifications** change celui que vous modifiez. Appliquer les modifications n'écrit que ce que le créateur gère : les DV raciaux, les caractéristiques, la taille, les vitesses, les sens, la progression, les attaques et propriétés listées, les dons et les compétences. Les armes, l'équipement, les niveaux de classe et les buffs restent tels quels.

La nouvelle créature d'un joueur est créée par le Foundry d'un MJ, comme un personnage (un MJ doit être connecté).

## Ajouter des éléments

Chaque étape qui prend des éléments a une recherche : **Chercher un composant à ajouter**. Tapez le nom dans la langue de votre monde ou en anglais : avec un D35E traduit (Babele), les éléments du bestiaire du SRD et les créatures qui les ont affichent leur nom traduit (pointez sur l'un d'eux pour son nom anglais). Leurs courtes descriptions restent telles que la traduction les donne, surtout en anglais. Elle parcourt les attaques naturelles et aptitudes raciales de D35E, les attaques spéciales et particularités du bestiaire du SRD (quelque 550, chacune avec ses versions et les créatures qui l'ont), le compendium **Monster Abilities** d'A&M (les capacités génériques du *Manuel des Monstres*, comme Présence terrifiante, Étreinte, Bond, Piétinement et Engloutissement) et vos composants maison. Quand un élément a plusieurs versions, **Versions** les liste. Chaque recherche a un **x** pour l'effacer.

**Copier d'une créature** : tapez le nom d'une créature du bestiaire, ou déposez n'importe quel PNJ, cochez les éléments voulus puis **Ajouter ceux cochés**.

Chaque élément de la créature a des boutons : **Le modifier ici** (les curseurs), **Ouvrir sa fiche** (une fois qu'il est sur un PNJ), **Enregistrer comme composant maison** (la fiole, MJ seulement) et **Retirer**.

**Le modifier ici** change un élément avant que la créature soit créée : ses lignes de dégâts (les dés en plus, comme les 2d4 d'acide d'une vase, vont sur leur propre ligne), le **Jet de sauvegarde** et le **DD de sauvegarde** (10 + ½ DV + une caractéristique, ou votre propre nombre ou formule), Ext, Sur ou Mag, et sa description. Les DD automatiques sont écrits comme une formule D35E : ils suivent les changements de dés de vie et de caractéristiques, et la carte de chat de l'attaque montre son bouton de sauvegarde. Le reste (portée, changements, notes) se trouve sur la fiche de l'élément une fois la créature créée.

## Les notes de la créature

La section Combat des notes du PNJ (les Notes de D35E, que les [Fiches imprimables](fr-Fiches-imprimables) impriment sous le bloc de statistiques) est écrite pour vous, à la manière du SRD : chaque attaque spéciale et particularité avec sa description et les chiffres propres à cette créature (*Cette créature : 4d6 feu ; Réflexes 1/2 dégâts, DD 14 (basé sur la Constitution)*), ses pouvoirs magiques, et sa réduction des dégâts, ses résistances, immunités, résistance à la magie, guérison accélérée, régénération et sens. Créer ou appliquer la créature de nouveau ne réécrit que cette section. Le reste des notes reste, les capacités que la description SRD d'une créature décrit déjà ne sont pas répétées, et une section Combat que vous avez modifiée vous-même est laissée telle quelle.

<a id="a-random-creature"></a>
## Une créature aléatoire

Sur la page d'accueil : choisissez un **Facteur de puissance** et, si vous voulez, un type, une taille, un climat et un terrain, puis **Tirer une créature**.

Elle est construite à partir de vraies créatures du SRD :
- Une créature proche du FP donne son corps : taille, valeurs, armure naturelle, vitesses, sens, attaques naturelles et dons.
- Une ou deux créatures apparentées prêtent des attaques spéciales et des particularités (le feu et le froid restent séparés).
- Les attaques sont variées, et ses dés de vie sont ajustés, dans la progression habituelle du SRD, jusqu'à ce que les créatures SRD semblables la placent au FP voulu.
- Elle reçoit une table de progression, l'organisation et le trésor de sa base, et un nom à changer.

Elle s'ouvre dans le créateur, où une ligne en haut nomme les créatures dont elle est tirée. Changez ce que vous voulez, ou **Relancer**. Rien n'est créé avant **Créer la créature**.

> 📷 **Capture d'écran :** une créature aléatoire ouverte sur Généralités, avec la ligne « construite sur » et Relancer.

<a id="homebrew-components"></a>
## Composants maison

MJ seulement. Vos propres attaques naturelles, attaques spéciales, pouvoirs spéciaux et archétypes, gardés dans le compendium du monde **Composants de créatures A&M** (créé avec le premier) et proposés dans chaque recherche à côté de ceux du SRD.

- Sur la page d'accueil, choisissez un genre, tapez un nom puis **Nouveau composant** : la fiche d'objet de D35E s'ouvre pour le remplir.
- Enregistrez n'importe quel élément d'une créature avec son bouton fiole.
- Ou déposez des objets dans le compendium.

Un archétype maison est une classe d'archétype D35E : remplissez ses changements, sa réduction des dégâts, ses résistances et ses aptitudes accordées sur sa fiche.

<a id="settings"></a>
## Paramètres

**Configurer les paramètres → Aventuriers et Serviteurs d'Axecleft → Les joueurs peuvent créer des créatures** (désactivé). Activé : les joueurs peuvent ouvrir le Créateur de créatures depuis la page d'accueil d'A&M, créer de nouvelles créatures (par l'intermédiaire du MJ, comme les personnages) et modifier les PNJ dont ils sont propriétaires. Désactivé : le Créateur de créatures est réservé au MJ. Les composants maison sont toujours réservés au MJ.

## Foundry 11

Le Créateur de créatures fonctionne de la même façon sur Foundry 11 (D35E 2.4.3). La fiche de PNJ de D35E 2.4.3 n'affiche pas le réglage de trésor : le trésor choisi est gardé sur le PNJ pour A&M et les Fiches imprimables.
