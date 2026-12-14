# Générateur de pièges aléatoires (Pièges, poisons et maladies)

**Où :** **Outils d'Axecleft → Générateur de pièges aléatoires**, ou le bouton **Piège aléatoire** en haut de la barre latérale des Acteurs. MJ seulement.

Tirez des pièges aléatoires par facteur de puissance et créez des acteurs pièges D35E. Les pièges sont construits à partir des pièges d'exemple du SRD et des règles de conception de pièges du SRD, y compris des pièges à poison et à maladie.

> **<img width="1307" height="698" alt="image" src="https://github.com/user-attachments/assets/f2220c27-8db2-44b1-b1f8-853753150e43" />**

## La fenêtre

| Commande | Effet |
|---|---|
| **Facteur de puissance** | FP 1 à 20. |
| **Piège** | **Aléatoire**, ou un piège de ce FP. Les pièges d'exemple du SRD sont marqués **(SRD)**, les pièges à poison et à maladie **(poison/maladie)**. La liste change avec le FP et les deux cases ci-dessous. |
| **Combien** | De 1 à 10 pièges. |
| **Inclure les pièges d'exemple du SRD** | Permet les pièges d'exemple du SRD (caractéristiques fixes). |
| **Inclure les pièges à poison et à maladie** | Permet les pièges construits autour d'un poison ou d'une maladie. |
| **Créer les acteurs** | Crée un acteur piège pour chaque piège. Décochez pour seulement publier les lignes de caractéristiques dans le chat. |

Boutons :
- **Générer** : tire les pièges.
- **Personnaliser…** : ouvre la fenêtre de personnalisation pour un piège (voir ci-dessous).
- **Annuler**.

## Résultats

- Une carte de chat, **Piège aléatoire — FP {fp}**, liste la ligne de caractéristiques de chaque piège.
- Avec **Créer les acteurs**, chaque piège devient un acteur piège D35E dans le dossier d'Acteurs **Random Traps**. Ses notes contiennent le déclencheur, le DD de sauvegarde et les effets, et se terminent par « Créé par le Générateur de pièges aléatoires. »
- Un piège publié sans acteur a un bouton **Créer l'acteur** sur la carte de chat, pour que vous gardiez ceux qui vous plaisent.

## Personnaliser

Choisissez vous-même les valeurs d'un piège. **Personnaliser : {piège} (FP {fp})** s'ouvre pour le piège choisi, ou, sur **Aléatoire**, pour un piège aléatoire qui n'est pas un piège d'exemple du SRD.

> **<img width="618" height="637" alt="image" src="https://github.com/user-attachments/assets/b8728088-d297-4c9b-9a0c-7aa7e993a6a6" />**

### Pièges ordinaires

Laissez un champ vide pour qu'il soit tiré au hasard. Les cases suggèrent les valeurs qu'utilise le générateur, mais vous pouvez taper n'importe quelle valeur.

| Section | Commandes |
|---|---|
| **Piège** | **Type**, **Déclencheur**, **Réarmement**, **Contournement** (chacun une liste, ou Aléatoire) ; **Bonus d'attaque**, **Dégâts**, **Jet de Réflexes**, **DD de Fouille**, **DD de Désamorçage** (des cases ; survolez-les pour voir les valeurs suggérées). |
| **Effet** / **Durée** | Quand le piège a des variantes : **Choisir** l'une, ou Aléatoire. Puis ses valeurs. |
| **Poison** | Pour un piège empoisonné : un poison du SRD par blessure ou par contact (avec son DD et son modificateur de FP), ou **Aléatoire (force semblable)**. |

### Pièges à poison et à maladie

Chaque choix montre son modificateur de FP du SRD. Laissez un choix sur **Aléatoire** et le générateur le remplit pour que le piège s'approche autant que possible du FP choisi. Le FP final est la somme des modificateurs.

Choix : **Poison / maladie**, **Piège de base**, **Profondeur de la fosse**, **Jet de Réflexes**, **Cibles**, **Pointes**, **Délai d'action**, **Bonus d'attaque**, **Dégâts**, **DD de Fouille**, **DD de Désamorçage**.

### Boutons

- **Créer le piège** (avec **Créer les acteurs** coché) crée l'acteur ; **Publier dans le chat** (décoché) ne publie que la ligne de caractéristiques.
- **Annuler**.

Les pièges d'exemple du SRD ont des caractéristiques fixes et ne peuvent donc pas être personnalisés : ils sont générés tels quels.

## Ensuite

- Placez le token de l'acteur piège sur une scène, ou laissez les joueurs le fabriquer sous forme de [kit de piège](fr-Kits-de-piège). Les pièges de votre monde peuvent être fabriqués dès que le MJ les montre à un joueur (permission Observateur).
- Créez vos propres poisons et maladies avec le [Créateur de poisons et maladies](fr-Créateur-de-poisons-et-maladies).
- Piégez un coffre au trésor : choisissez le piège dans l'onglet [Trésors](fr-Éditeur-de-trésors#on-the-scene), et il est placé caché sur la case du coffre.
- Imprimez un piège sous forme de bloc de piège à la manière du Guide du Maître avec les [Fiches imprimables](fr-Fiches-imprimables#traps).

## Visites guidées

Le Générateur de pièges aléatoires et sa fenêtre **Personnaliser** ont chacun une visite guidée : le menu **⋮** de la fenêtre → **Visite de cette fenêtre** (sous Foundry 11, **Visite** dans le menu **Axecleft** de la barre de titre), ou **Configurer les paramètres → Gestion des visites guidées**.
