# Onglets d'artisanat

**Où :** les onglets de la fenêtre d'[Artisanat](fr-Artisanat).

Chaque module ajoute ses propres onglets. Vous ne voyez que ceux des modules actifs.

| Onglet | Module | Don ou compétence |
|---|---|---|
| [Armes et armures magiques](#armes-et-armures-magiques) | Armurerie | Création d'armes et armures magiques |
| [Armes et armures magiques spécifiques](#armes-et-armures-magiques-spécifiques) | Armurerie | Création d'armes et armures magiques |
| [Armes et armures (Artisanat)](#armes-et-armures-artisanat) | Armurerie | Artisanat (fabrication d'armes, fabrication d'armures, fabrication d'arcs) |
| [Cristaux de sertissage](#socket-crystals) | Armurerie (tant que **Cristaux de sertissage** est activé) | Création d'armes et armures magiques |
| [Parchemins, potions, baguettes](#parchemins-potions-baguettes) | Curiosités | Écriture de parchemins, Préparation de potions, Création de baguettes magiques (et les dons psioniques) |
| [Anneaux, sceptres, bâtons, merveilleux](#anneaux-sceptres-bâtons-merveilleux) | Curiosités | Création d'anneaux magiques, Création de sceptres magiques, Création de bâtons magiques, Création d'objets merveilleux |
| [Objets spéciaux](#objets-spéciaux) | Curiosités | Artisanat (alchimie) |
| [Cristaux, couronnes psioniques](#cristaux-couronnes-psioniques) | Curiosités | Création de cristaux condensateurs, Création de couronnes psioniques |
| [Kits de piège](#kits-de-piège) | Pièges | Artisanat (fabrication de pièges) |
| [Pièges magiques](#magic-traps) | Pièges | Lancer le sort (pièges à sort), Création d'objets merveilleux (pièges à dispositif magique) |

> **<img width="610" height="248" alt="image" src="https://github.com/user-attachments/assets/7aedf4bf-e8b1-4044-b8dc-bda438a35991" />**

> **[Capture : les onglets de la fenêtre d'Artisanat]**

Chaque onglet a une visite guidée, pour les joueurs aussi : le menu **⋮** de la fenêtre d'Artisanat → **Visite de cet onglet** (sous Foundry 11, **Visite** dans le menu **Axecleft** de la barre de titre). Voir [Artisanat](fr-Artisanat#visites-guidées).

---

## Armes et armures magiques

Ajoutez un bonus d'altération et des propriétés spéciales à une arme, une armure, un bouclier ou des munitions de maître (SRD), ou améliorez un objet magique (ci-dessous). Les fournitures magiques coûtent la moitié du prix de base de la magie en po et 1/25 en PX ; l'objet de maître est le coût de l'objet.

| Commande | Effet |
|---|---|
| **Objet de maître ou magique** | D'où vient la base : **L'acheter (payer le coût de l'objet)**, **De l'inventaire de l'artisan**, **De l'inventaire de {nom}** (celui d'un autre personnage), ou **Le fabriquer d'abord avec Artisanat** (matières premières à ⅓ de son prix ; la magie est ajoutée quand les tests réussissent). |
| **Objet** | Avec une source d'inventaire : l'objet de maître ou magique à enchanter. Dans une pile d'armes ou d'armures, un seul objet est utilisé. |
| **Objet de base** | Pour l'achat ou la fabrication : l'arme, l'armure, le bouclier ou les munitions. |
| **Matériau** | Un matériau spécial, pour l'achat ou la fabrication. |
| **Altération** | +1 à +5, et **+6 à +20 (épique)** avec **Épique** coché. |
| **Épique** | Autorise une altération épique. Demande **Objets épiques** activé dans les [Réglages de génération](fr-Réglages-de-génération#campagne). |
| **Propriété 1, 2…** | Les propriétés spéciales. Les propriétés du SRD portent leurs conditions préalables dans les données de l'Armurerie. Les propriétés psioniques demandent Création d'armes et armures psioniques, avec des pouvoirs à la place des sorts. Quatre lignes ; une autre apparaît dès que toutes sont remplies. |
| **Ennemi juré** | Pour *tueuse* : le type de créature. |
| **Diffuse de la lumière** | **Non** ou **Oui**. SRD : le créateur décide maintenant ; cela ne peut pas être changé ensuite. |
| **Apparence** | L'aspect de la lumière : **D'après ses propriétés (ou neutre)**, ou un thème. |
| **Intelligent** | Le rendre intelligent (SRD : niveau de lanceur de sort 15 ; il prend l'alignement de l'artisan). Son esprit, ses pouvoirs et son éventuel dessein spécial sont tirés quand le MJ approuve, et leur prix (à partir de +1 000 po) est ajouté : les po, les PX et le temps augmentent. |
| **Pièces** | Munitions : les munitions magiques se fabriquent par 50 ; moins de pièces coûtent proportionnellement moins. Avec des munitions de l'inventaire, le nombre est celui de la pile (50 au plus) et ne peut pas être changé. |

- **Niveau de lanceur de sort** : au moins 3 × le bonus d'altération, et le niveau de lanceur de sort propre à chaque propriété.
- Les **propriétés personnalisées** (de Shared Data ou de vos propres objets d'altération) sont lues d'après la ligne de fabrication de leur description. Voir [Comment les conditions sont trouvées](fr-Artisanat#comment-les-conditions-sont-trouvées). Sans elle, c'est le MJ qui décide.
- Les **armes doubles** comptent comme deux armes pour le coût, le temps, les PX et les propriétés (SRD). Une section **Autre extrémité (armes doubles)** fixe l'altération et les propriétés de l'autre extrémité ; ses po, PX et temps s'ajoutent. Améliorer une arme double garde son autre extrémité. Voir [Forge](fr-Forge#armes-doubles).
- Au-delà de +10 sans objets épiques autorisés, c'est un avertissement dans les notes d'artisanat, pas un refus.
- Une fois terminé, l'objet choisi devient l'objet magique.

### Améliorer un objet magique

La règle **Ajouter de nouvelles propriétés** du Guide du Maître (p. 288 de la version anglaise) permet à un artisan d'ajouter à un objet magique. Choisissez une arme, une armure, un bouclier ou des munitions magiques dans l'inventaire :

- **Altération** est son nouveau bonus. Il ne peut pas descendre sous l'actuel.
- **Propriétés** sont celles à ajouter. Ses propriétés existantes restent : la magie déjà présente est figée. Une *épée longue de feu +2* peut devenir une *épée longue de feu, explosive +2* ou une *épée longue de feu, de froid +3*, mais pas une *épée longue de froid +3*.
- Le coût, les PX et le temps sont la **différence** entre le prix du nouvel objet et celui de l'ancien.
- Il faut **toutes les conditions préalables du nouvel objet**, anciennes propriétés comprises, comme s'il était créé de zéro : l'artisan travaille avec la magie déjà présente sans l'abîmer. Cela comprend un niveau de lanceur de sort d'au moins 3 × le nouveau bonus.
- Le supplément de 50 % du Guide du Maître pour les objets qui occupent un emplacement corporel ne s'applique pas aux armes et armures : augmenter un bonus ou ajouter une propriété relève de la même magie.
- Sa lumière a été décidée à sa création : **Diffuse de la lumière** n'est donc pas proposé.
- Seuls les objets magiques créés par l'Armurerie sont listés (sa forge, ses générateurs ou son artisanat), car leur magie peut être relue. Les objets maudits et intelligents ne sont pas listés.

## Armes et armures magiques spécifiques

> **<img width="624" height="772" alt="image" src="https://github.com/user-attachments/assets/ad98ed50-c795-48a4-a54c-8784f69ac629" />**

Les armes, armures, boucliers et munitions magiques spécifiques (*Langue de feu*, *Armure céleste*…) de vos compendiums d'objets.

| Commande | Effet |
|---|---|
| **Type** | **Armes**, **Armures et boucliers**, ou **Munitions**. |
| **Objet** | Tapez pour chercher. |
| **Combien** | Munitions seulement, jusqu'à 50. Les munitions magiques spécifiques (*carreau hurleur*, *flèche tueuse*…) ont un prix à l'unité, donc le prix, le coût, les PX et le temps sont multipliés. |

- Les conditions viennent du bloc de statistiques du SRD dans la description de l'objet : son niveau de lanceur de sort, ses sorts et ses autres conditions préalables.
- Coût : l'objet de maître, plus la moitié du prix de la magie en po, et 1/25 en PX. Un **Cost** dans le bloc de statistiques le remplace.
- La section d'aide de l'onglet, **Comment les conditions sont trouvées**, explique comment rendre vos propres objets fabricables. Voir [Artisanat](fr-Artisanat#comment-les-conditions-sont-trouvées).

## Armes et armures (Artisanat)

> **<img width="621" height="705" alt="image" src="https://github.com/user-attachments/assets/74793b01-f562-4fdd-93a2-6d6b27d8cbf3" />**

Armes, armures, boucliers et munitions ordinaires fabriqués avec Artisanat (SRD).

| Commande | Effet |
|---|---|
| **Objet** | L'arme, l'armure, le bouclier ou les munitions. |
| **De maître** | Le rendre de maître. L'adamantium, le mithral, l'ébénite et la peau de dragon le sont toujours. |
| **Matériau** | Un matériau spécial. |
| **Pièces** | Pour les munitions. |

- Les matières premières coûtent ⅓ du prix. Le DD vient de la table d'Artisanat du SRD.
- Un objet de maître a une composante de maître séparée (DD 20), avec son propre test.
- Un test raté de 5 ou plus gâche la moitié des matières premières de cette partie.

<a id="socket-crystals"></a>
## Cristaux de sertissage

Seulement tant que **Configurer les paramètres → Armurerie d'Axecleft → Cristaux de sertissage** est activé. Fabriquez un cristal de sertissage avec Création d'armes et armures magiques : la moitié de son prix en po et 1/25 en PX.

- La liste contient les neuf cristaux d'exemple de l'Armurerie et les cristaux de vos compendiums d'objets (par exemple les cristaux d'augmentation d'Axecleft's Shared Data), relus chaque fois que la fenêtre s'ouvre.
- Un cristal pris dans un compendium utilise la ligne de fabrication de sa description : ses sorts, ses autres conditions préalables, son niveau de lanceur de sort et le coût du SRD. Voir [Comment les conditions sont trouvées](fr-Artisanat#comment-les-conditions-sont-trouvées).
- Pour sertir un cristal dans une arme, une armure ou un bouclier, voir [Forge : utiliser un cristal](fr-Forge#using-a-crystal).

---

## Parchemins, potions, baguettes

> **<img width="622" height="790" alt="image" src="https://github.com/user-attachments/assets/523fd2b4-eb26-4824-bf75-e61d830ac239" />**
> **<img width="616" height="486" alt="image" src="https://github.com/user-attachments/assets/7855a84d-a90e-40c2-9435-e1ebc94befb7" />**

Parchemins, potions et baguettes, et (si Psioniques est activé) pierres psioniques, tatouages psioniques et dorjés (SRD). Les fournitures coûtent ½ du prix de base et les PX 1/25 de celui-ci.

| Commande | Effet |
|---|---|
| **Objet** | **Parchemin** (Écriture de parchemins), **Potion ou huile** (Préparation de potions), **Baguette** (Création de baguettes magiques), **Pierre psionique** (Inscription de pierres psioniques), **Tatouage psionique** (Création de tatouages psioniques), **Dorjé** (Création de dorjés). |
| **Sorts** / **Pouvoirs** | Parchemins et pierres psioniques : un par ligne ; plusieurs font un seul parchemin ou une seule pierre. Potions, tatouages, baguettes et dorjés en contiennent un. Ajoutez **@** et un niveau de lanceur de sort : `Vol @7`. |
| **Type de parchemin** | **Comme l'artisan le lance**, **Profane** ou **Divin**. |
| **Niveau de lanceur de sort** | Vide : le plus bas qui puisse le lancer. Pas plus haut que celui de l'artisan. |
| **Combien** | Potions et tatouages : chacun coûte et prend autant (SRD : pas d'économie à en préparer plusieurs). |

- **Métamagie** : ajoutez `+empower`, `+enlarge`, `+extend`, `+heighten N`, `+maximize`, `+quicken`, `+silent`, `+still` ou `+widen` après le sort (voir [l'Atelier des Curiosités](fr-Atelier-des-Curiosités#sorts-et-pouvoirs) pour les noms des dons). Chacun augmente son niveau effectif (prix et niveau de lanceur de sort minimal), et l'artisan doit avoir le don.
- **Limites de niveau** : les potions restent au niveau 3, les baguettes au niveau 4 et les parchemins au niveau 9, métamagie comprise. Les limites plus hautes du MJ dans l'onglet Curiosités ne s'appliquent pas à l'artisanat.
- **Épique** : au-delà du niveau 9 ou du niveau de lanceur de sort 20, l'objet est épique. Les parchemins vont jusqu'au niveau 19 et au niveau de lanceur de sort 30 (Écriture de parchemins épiques). Les potions et baguettes gardent leur limite de niveau mais peuvent dépasser le niveau de lanceur de sort 20.
- Le **choix des sorts**, sous la case Sorts, liste chaque sort par niveau, avec une case de niveau de lanceur de sort et des cases de métamagie, et ajoute le sort à la case. Il ne propose que les sorts que l'objet peut contenir, métamagie comprise. Voir [le choix des sorts](fr-Atelier-des-Curiosités#le-choix-des-sorts).
- Chaque sort doit être fourni chaque jour de travail. Voir [Sorts](fr-Artisanat#sorts).

## Anneaux, sceptres, bâtons, merveilleux

>**<img width="621" height="891" alt="image" src="https://github.com/user-attachments/assets/08f0e25b-2c0b-4485-852f-511a28965d97" />**

Anneaux, sceptres, bâtons et objets merveilleux (et objets psioniques universels) de vos compendiums d'objets (SRD). Le prix de base est le prix de vente ; les fournitures en coûtent la moitié, et les PX 1/25.

| Commande | Effet |
|---|---|
| **Type** | Anneau, sceptre, bâton ou objet merveilleux (et objets psioniques universels si Psioniques est activé), chacun avec son don. |
| **Objet** | Tapez pour chercher. Les objets épiques sont listés tant que **Objets épiques** est activé. |
| **Intelligent** | Le rendre intelligent (SRD : niveau de lanceur de sort 15 ; il prend l'alignement de l'artisan). Son esprit et ses pouvoirs sont tirés quand le MJ approuve, et leur prix est ajouté. |
| **Diffuse de la lumière** | **Non** ou **Oui**. Le créateur décide maintenant, comme le dit le SRD pour les armes et armures. Son apparence suit l'école de magie de l'objet. |

- Les conditions préalables viennent de la ligne de fabrication de l'objet. Voir [Comment les conditions sont trouvées](fr-Artisanat#comment-les-conditions-sont-trouvées).

## Objets spéciaux

> **<img width="624" height="688" alt="image" src="https://github.com/user-attachments/assets/c42ce538-9be8-4ef5-8ac4-46f4866aa78c" />**

Artisanat (alchimie) selon le SRD : les matières premières coûtent ⅓ du prix ; un test contre le DD de l'objet.

| Commande | Effet |
|---|---|
| **Objet** | Les objets alchimiques du SRD, plus ceux de vos compendiums d'objets (par leur nom, ou étiquetés `Shop: Alchemical item`). Affichés avec leur prix et leur DD. |
| **DD d'Artisanat** | Pour un objet hors du SRD : choisissez son DD dans la table d'Artisanat du SRD. |
| **Combien** | Fabriqués ensemble : un seul test, le prix de l'ensemble pour le temps. |

- Un échec de 4 ou moins ne fait aucun progrès ; de 5 ou plus, il gâche la moitié des matières premières.
- Seul un lanceur de sorts peut utiliser Artisanat (alchimie). Un laboratoire d'alchimiste donne +2.

## Cristaux, couronnes psioniques

>**<img width="620" height="737" alt="image" src="https://github.com/user-attachments/assets/8173e890-74a9-47ef-ad6f-9020dc5733fb" />**

Seulement si Psioniques est activé (Générateur de trésors → [Réglages de génération](fr-Réglages-de-génération)). Les fournitures coûtent ½ du prix et les PX 1/25 de celui-ci.

| Commande | Effet |
|---|---|
| **Objet** | **Cristal condensateur** (Création de cristaux condensateurs) ou **Couronne psionique** (Création de couronnes psioniques). |
| **Capacité** | Cristal condensateur : ses points psi, avec le prix. Son niveau de manifestation est sa capacité. |
| **Couronne psionique** | Une couronne psionique du SRD (avec ses points psi, son niveau de manifestation et son prix), ou **Personnalisée : les pouvoirs que j'indique**. |
| **Pouvoirs** | Couronne personnalisée : un pouvoir par ligne. L'artisan doit connaître chacun. |
| **Niveau de manifestation** | Couronne personnalisée : au moins 8 et le minimum du pouvoir le plus élevé, au plus 5 au-dessus. |

- Une couronne psionique contient 50 points psi par niveau de manifestation (SRD : Création de couronnes psioniques, niveau de manifestation 12).
- Le prix d'une couronne personnalisée utilise la formule des bâtons du SRD (règle maison d'Axecleft).

---

## Kits de piège

> **<img width="614" height="685" alt="image" src="https://github.com/user-attachments/assets/28b0dcba-3075-4bdf-a6b4-89e4929b8ba5" />**

Artisanat (fabrication de pièges) selon le SRD : pièges mécaniques seulement. Le résultat est un objet **Kit de piège** que le personnage peut poser quelque part. Voir [Kits de piège](fr-Kits-de-piège).

| Commande | Effet |
|---|---|
| **Piège** | Un acteur piège mécanique, listé « FP {fp} : {nom} ». Groupés par source : **Ce monde** (les acteurs pièges de la barre latérale des Acteurs que vous voyez, sauf les pièges posés) et chaque compendium indiqué dans **Kits de piège : compendiums pour l'artisanat**. |

- Les matières premières coûtent ⅓ du prix du piège. Les poisons et les maladies qu'il contient sont achetés au prix plein (×20 avec un réarmement automatique). Une maladie a un prix quand sa description a une ligne *Coût : 1 000 po*, comme celle qu'écrit le [Créateur de poisons et maladies](fr-Créateur-de-poisons-et-maladies) à partir de sa case **Prix (po)**.
- Avec le paramètre **Kits de piège : Artisanat (fabrication de pièges) requis** activé (par défaut), l'artisan doit avoir au moins 1 degré de maîtrise en Artisanat (fabrication de pièges). Désactivé, tout le monde le peut, comme le permet le SRD. Voir [Kits de piège](fr-Kits-de-piège#paramètres).
- Le progrès de chaque semaine est un test : test × DD en pièces d'argent (SRD), ou dans la pièce choisie par le paramètre **Kits de piège : progression de la fabrication** (pièces de cuivre, d'or ou de platine). Voir [Kits de piège](fr-Kits-de-piège#paramètres).
- Le piège a besoin d'un prix : ajoutez « Market Price - 1,000 gp » (son prix du SRD) à ses notes s'il n'en a pas.
- Les pièges magiques ne sont pas faits sous forme de kits de piège : utilisez l'onglet [Pièges magiques](#magic-traps).
- Les pièges du [Générateur de pièges aléatoires](fr-Générateur-de-pièges-aléatoires) sont dans le monde du MJ. Pour qu'un joueur en fabrique un, le MJ le lui montre (permission Observateur).
- **Comment un acteur piège est lu** : une section d'aide de cet onglet et de l'onglet Pièges magiques liste les lignes que le module lit dans un acteur piège (Market Price, déclencheurs, réarmements, poisons, maladies, effets de sorts), en anglais ou en français.

<a id="magic-traps"></a>
## Pièges magiques

Des pièges magiques selon les coûts des pièges magiques du SRD. Le résultat est un objet **Piège magique**. Il n'y a pas de test de compétence.

| Genre | Ce qu'il demande |
|---|---|
| **Piège à sort** (*piège à feu*, *glyphe de garde*…) | Lancé par son créateur, gratuitement, ou au prix du SRD pour engager un lanceur de sorts PNJ. |
| **Piège à dispositif magique** | Création d'objets merveilleux et chaque sort qu'il contient, y compris celui de son déclencheur (*alarme*, *détection du Bien*, *vision lucide*). Il coûte ses po et PX du SRD (avec un réarmement automatique, 500 po et 40 PX × niveau de lanceur de sort × niveau du sort pour chaque sort) et prend 1 jour par tranche de 500 po. |

- Par défaut, seul le lanceur de sorts qui l'a construit peut le poser, et seulement sur la scène où il a été construit. Avec le paramètre **Pièges magiques : transportables** activé, c'est un kit que tout lanceur de sorts peut transporter et poser. Voir [Kits de piège](fr-Kits-de-piège#paramètres).
- Les pièges magiques ne sont jamais remis en kit.
- La section d'aide **Comment un acteur piège est lu** se trouve aussi dans cet onglet.
