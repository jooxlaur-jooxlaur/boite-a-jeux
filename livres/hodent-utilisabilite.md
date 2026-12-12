# Fiche de lecture : Celia Hodent, *The Gamer's Brain* (utilisabilité et plan d'apprentissage)

Source et niveau de preuve : voir `hodent-gamers-brain.md` (2e édition, 2026 ; lu sur l'exemplaire de la personne, **pas dans ce dépôt** ; dans mes mots, pXX = page du livre). Chapitres 10, 11 et 13. Résumé le 12 décembre 2026.
⚠️ Hodent dit elle-même que son cadre (7 piliers, « engageabilité ») vient de son métier (Ubisoft, LucasArts, Epic) et **n'a pas été testé comme une étude** (p119) : 🟡. Les lois qu'elle cite (Fitts, Hick, heuristiques de Nielsen) sont 🟢 ou 🟡 (voir `grilles.md`).

## 1. Ce qu'est l'UX d'un jeu (ch. 10, p109-120)

- **Né d'avions qui s'écrasaient** (p109-110) : des pilotes entraînés se trompaient de manette parce que les cockpits changeaient d'un avion à l'autre. On a cessé d'accuser le pilote : **si beaucoup font la même erreur, c'est le dessin qui la provoque** (p142).
- **2 lois de l'écran** (p110) :
  - **Fitts** : une cible petite ou loin prend plus de temps à toucher ; 2 boutons trop proches = on touche le mauvais ; un bord d'écran « arrête » le pointeur.
  - **Hick** : plus il y a de choix affichés, plus on met de temps à choisir.
- **Un jeu = 2 parties** (p119) : l'**utilisabilité** (est-ce qu'on comprend et manie le jeu sans peine ?) et l'**engageabilité** (est-ce qu'on a envie d'y jouer, est-ce que ça fait vivre quelque chose ? `hodent-engagement.md`).
- **7 idées fausses** (p111-117), réponses utiles pour défendre la méthode :
  1. « L'UX rend le jeu facile » : non, elle aide à faire **le jeu voulu**. Une table qui gêne la fuite devant un zombie, c'est voulu dans un jeu d'horreur, on ne la retire pas (p111-112). D'où : **décider où on veut faire peiner le joueur**.
  2. « Elle bride la création » : elle ajoute des contraintes, celles de l'esprit humain (une balle de golf verte serait un mauvais choix, p113).
  3. « C'est un avis de plus » : non, une analyse avec méthode et données (p114-115).
  4. « C'est du bon sens » : le bon sens vient après coup (biais rétrospectif, p115).
  5. « Pas le temps » : corriger sur papier coûte moins que dans le jeu fini (p116).
  6. « UX = interface » : non, tout ce que le joueur perçoit et vit (p116-117).
  7. « L'UX sert à faire du chiffre » : non, elle défend le joueur ; bienveillance, accessibilité, éthique (p117).
- **L'état d'esprit UX, 4 piliers** (p118) : centré sur l'humain · appuyé sur la science (hypothèses vérifiées) · collectif (toute l'équipe) · bienveillant.

## 2. Les 7 piliers de l'utilisabilité (ch. 11, p121-146)

Avant les piliers : les **5 qualités** de Nielsen (p121) : facile à apprendre, rapide une fois appris, **facile à reprendre après une pause**, peu d'erreurs (et réparables), agréable. Puis ses **10 heuristiques** (p124-125) et des règles propres aux jeux (p125-126 : pouvoir **s'entraîner sans conséquence grave**, pas de gros blocs de texte, ne rien faire mémoriser sans raison, ne pas laisser se perdre, voir son progrès). La grille de la boîte en tire déjà parti (`verifier.md`, couche 1).

| # | Pilier | Ce qu'il demande (p) |
|---|---|---|
| 1 | **Signes et retours** | Signes qui **informent** (une barre de vie), signes qui **invitent** (un « ! » au-dessus d'un personnage), **retour** immédiat à chaque geste, aussi au geste **impossible** (« Pas encore prêt ! », pas juste un son triste) (p127-128). **Lister tous les états** de chaque élément : une compétence a au moins 4 états (bloquée, pas assez de points, achetable, achetée) ; chacun doit se distinguer (p129). Bons signes = moins de texte d'aide (p129). |
| 2 | **Clarté** | Contraste ; police simple, **sans empattement**, 3 polices ou couleurs de texte au plus, pas de longs textes en MAJUSCULES, texte sur un fond uni, pas sur le décor (p129) ; des listes à puces, pas des phrases longues ; des **barres** pour comparer (p130). Gestalt (p130). **Détection du signal** : un signe se voit s'il tranche ; trop de rouge partout et le rouge du danger ne se voit plus (« surcharge de rouge », son avis, p131-132). **Classer les sons et effets par importance**, couper les moins utiles quand tout arrive en même temps (p133-134). |
| 3 | **La forme dit la fonction** | On doit deviner l'usage en voyant la forme : une croix verte = soin ; un ennemi avec bouclier = plus dur (p134-135). Silhouettes reconnaissables (p135). **Pire qu'une icône floue : une icône qui trompe** (p136). Fausses promesses à éviter : une zone qui a l'air explorable mais un mur invisible, une échelle qui ne se grimpe pas (p136). **Tester** : une icône par page, ordre au hasard, « que vois-tu ? à quoi ça sert ? » (p136). |
| 4 | **Cohérence** | Même forme = même effet ; formes différentes = effets différents (p136-137). Si une porte s'ouvre, toutes s'ouvrent, sinon elles ont un autre dessin. **Mêmes touches pour les mêmes gestes** (la main apprend sans y penser, p137-138). Suivre les habitudes des autres jeux sauf raison forte (p138). |
| 5 | **Charge minimale** | **Physique** : peu de gestes ; Fitts ; sur téléphone, les boutons fréquents **près du pouce**, les rares en haut (p138-139). **Mentale** : afficher ce qui n'est pas le défi (les touches à l'écran, p139-140) ; carte qui tourne avec le joueur ; repères posés par le joueur (p140). « Ne me faites pas réfléchir » (Krug, p140). Mais garder l'effort **là où on veut qu'il apprenne** (traitement profond, p140). |
| 6 | **Éviter et réparer les erreurs** | **Éviter** : boutons opposés éloignés (« Valider » loin de « Annuler »), confirmation pour ce qui est **précieux et définitif** seulement (sinon c'est un geste de plus), zones de collision un peu plus petites que le dessin, petit délai pour sauter au bord (« coyote time », p141-142). **Ne jamais perdre la partie en quittant** : sauvegarde automatique (p142). **Réparer** : annuler, repartir tout près, défaire un choix (p142-143). Si le joueur ne comprend pas son erreur, il accuse le jeu (dissonance, p140-141). |
| 7 | **Souplesse et accessibilité** | Réglages : touches, taille du texte, couleurs ; **sous-titres activés par défaut** (la plupart les veulent, p143). **Bien choisir les réglages par défaut** : presque personne ne les change (p143). Discussion vocale **coupée par défaut** (protéger, surtout les enfants, p143). Choisir sa difficulté ; ne pas bloquer des parties du jeu sans raison (p144). **80/20** : une interface simple par défaut, les options pour ceux qui les cherchent (p144). Accessibilité (Ian Hamilton, p144-145) : y penser dès le début coûte peu ; ne jamais dire une chose par la couleur seule ; gros boutons ; une main suffit. Ressource : gameaccessibilityguidelines.com. |

**Interface « transparente »** (p122-123) : ce n'est pas l'enlever, c'est que rien ne gêne. Retirer l'affichage « pour l'immersion » oblige à retenir ou à chercher, donc gêne plus. Une info posée dans le monde du jeu (la vie dessinée sur le dos du héros) est élégante mais **plus dure à rendre claire**.

## 3. La méthode : penser, essayer, recommencer (ch. 13, p185-190)

- **Boucle** : observer → idées → prototype → test → recommencer ; **se tromper tôt et souvent** (Norman, p185). L'expérience n'est pas dans le jeu, elle est **chez le joueur** : impossible de réussir du premier coup (p185).
- Une idée, ce n'est pas 15 % du travail ; c'est la réalisation qui compte (p185).
- **Papier d'abord**, puis prototype jouable, puis le vrai jeu (p187) : moins cher à changer, et on s'attache moins à ce qui n'est pas encore joli.
- **Retirer le bruit** (p188-189) : le nombre de fonctions ne fait pas la qualité ; une fonction profonde mais compliquée arrive **plus tard**, ou plus discrète.
- **4 sortes d'affordances** (Hartson 2003, p189) : physique (facile à toucher : Fitts), cognitive (on comprend : la forme dit la fonction), sensorielle (on voit, on entend : clarté), fonctionnelle (ça aide à faire : trier, comparer, épingler).

## 4. Le plan d'apprentissage (ch. 13, p190-196)

**La méthode la plus directement utilisable du livre.** Un tableau, une ligne par chose que le joueur doit apprendre :

| Colonne | Ce qu'on y met (p191-193) |
|---|---|
| **QUOI** | La chose à apprendre (tirer, fabriquer, un écran, une règle) |
| Famille | Le grand système dont elle fait partie |
| **Priorité** | 0 = sans elle on ne peut pas jouer · 1 = sans elle on ne s'amuse pas · 2 = utile · 3 = pas grave s'il ne la trouve jamais |
| QUAND | Vers quel moment (1 = 1re mission ou 15 premières minutes…) |
| Ordre | Numéro unique (1.1, 1.2…), pour trier |
| **Difficulté** | Facile, moyenne, difficile (selon ce que le public sait déjà) |
| **POURQUOI** | Pourquoi **le joueur** voudrait l'apprendre, de son point de vue (« sans arme, les monstres me tuent ») |
| **COMMENT** | Montrer et dire, **faire**, texte, signes et retours |
| Histoire | L'histoire qui habille ces moments, écrite **après** l'ordre |
| Retour des tests | Ce que les essais ont montré |

Règles qui vont avec (p193-196) :
- **Important + difficile → apprendre en faisant**, dans une situation qui a du sens. Facile ou peu important → un texte, ou une aide qui n'apparaît **que s'il ne fait pas le geste** tout seul (p195).
- **Jamais 2 choses difficiles à la suite** ; répartir dans le temps (p193).
- **Important ne veut pas dire tôt** : on peut d'abord s'amuser avec le facile (p193).
- **La serrure avant la clé** (p195) : d'abord l'arme casse (besoin), ensuite on apprend à récolter (moyen). Plus parlant que l'ordre « logique ».
- **Écrire le POURQUOI au moins pour tout ce qui n'est pas facile** (p194). Exemple : un trou dont on sort en construisant un escalier, trouvé après beaucoup d'essais et testé tôt dans un niveau d'essai (p194).
- **L'histoire suit le plan**, pas l'inverse (p194).
- Le plan aligne l'équipe, sert les essais (on sait quoi vérifier), et se corrige après les tests (p196).
- **Écrans d'attente** : 3 choses courtes au plus, plutôt le **but** que le geste (p196). L'attente paraît plus courte avec une barre qui bouge, qui **accélère** à la fin, et quelque chose à faire (p196).
- Le premier quart d'heure décide (sur téléphone, souvent moins de 30 % reviennent le lendemain, p190). Penser aussi à **réapprendre** à celui qui revient après une pause (p190).

## 5. Pour la boîte (choix de la boîte, pas de Hodent)

- Le **plan d'apprentissage** devient l'outil de l'étape 3 pour tout jeu éducatif (`conception.md`) : la notion visée = priorité 0, difficile, **en faisant**, avec son POURQUOI.
- Les **7 piliers** recoupent la couche 1 de `verifier.md` (signes et retours, erreurs réparables, accessibilité) ; on y ajoute « lister tous les états de chaque élément » et « tester ses icônes ».
- Enfant : réglages par défaut prudents (sous-titres, son et image, pas de discussion ouverte), gros boutons près du pouce, rien de définitif sans annuler.
