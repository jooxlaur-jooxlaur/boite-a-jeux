# Fiche de lecture : Octalysis (cours de Yu-kai Chou)

- **Source** : les vidéos de Yu-kai Chou (Octalysis Prime et son cours Udemy), lues à travers les notes de la personne (108 leçons, export du 28/11/2026). Les notes sont tirées des sous-titres : une phrase mal transcrite reste possible. Les notes et les vidéos **ne sont pas** dans ce dépôt (cours payant) ; ici, seulement des idées dites avec d'autres mots.
- **Repères** : « L82 » = la leçon 82 des notes ; son titre est donné pour la retrouver dans le cours.
- **Niveau de preuve** : ⚪ / 🟡. Méthode de praticien, très utilisée, sans étude contrôlée qui prouve qu'elle marche (`grilles.md`). Quand Yu-kai s'appuie sur une théorie vérifiée (autodétermination, récompenses), c'est dit.
- Fiche faite le 12 décembre 2026.

## 1. La méthode : du but aux écrans (→ `conception.md`)

- **5 étapes, dans l'ordre** (L81, « Vue d'ensemble : le design Octalysis en 5 étapes ») : le tableau de bord stratégique (Strategy Dashboard) ; le remue-méninges ; la liste des fonctions ; le plan ; les maquettes d'écrans. On ne fabrique (dessin, code) qu'après.
- **Le Strategy Dashboard : 5 cases, dans l'ordre** (L82 masterclass, L83 atelier, L31) :
  1. **Ce qu'on veut améliorer** (business metrics) : chiffrable, et **classé** ; un écran sert un seul but principal. Test : « si le n° 1 va très bien et le reste moyen, ai-je réussi ? ». Chercher les effets pervers.
  2. **Les joueurs** : 2 à 4 types, décrits par ce qui les motive le plus (2 ou 3 moteurs, pas tous), classés selon ce qu'ils apportent au but n° 1. Ce sont des hypothèses à vérifier.
  3. **Les actions désirées**, dans l'ordre du parcours, pour chacune des 4 phases ; aucune n'est trop petite (chaque clic use la motivation). Chaque « état de victoire » est gratifiant, jamais punitif ni décevant.
  4. **Les retours** (feedback mechanics) : ce que le joueur voit. Chacun doit déclencher une action désirée ; sinon, c'est une distraction à enlever.
  5. **Les récompenses** : Statut, Accès, Pouvoir, Objets (SAPS), du plus durable et moins cher au moins durable et plus cher. Le **pouvoir** donné sous forme de **booster** (qui rend l'action plus efficace) est souvent le meilleur : il fait rejouer au lieu d'arrêter.
  - Un document vivant : il tranche les décisions de tous les jours (« telle fonction sert-elle une action désirée ? »). Il se remplit en un jour ou une semaine, pas en deux mois.
- **Avant d'ajouter des moteurs, traiter ce qui retient le joueur loin de l'action** (les « anti-moteurs »), sans jamais mentir (L83).
- **Remue-méninges** : 8 moteurs × 4 phases = 32 cases, des dizaines d'idées ; chacune notée **Force** (puissance de motivation) × **Facilité** (de 1 à 10), on garde les meilleures (L81, L86, L87). Une bonne idée sert une action désirée, colle aux vrais moteurs du public, et s'emboîte avec les autres autour d'un même thème.
- **Choisir une technique** : partir des joueurs et des actions désirées, puis du moteur qui résout le problème, et seulement ensuite de la technique (L49). Jamais piocher dans une liste.

## 2. Les 8 moteurs de motivation (Core Drives) (→ `conception.md`)

(L15, L19 à L26) 1 Sens épique (faire partie de plus grand que soi) · 2 Progrès et accomplissement · 3 Créativité avec un retour immédiat · 4 Posséder · 5 Les autres (influence sociale, lien) · 6 Rareté et impatience · 7 Imprévu et curiosité · 8 Peur de perdre.
- **Haut / bas** (L16, L27) : 1, 2, 3 (« White Hat ») font se sentir bien et puissant, sans urgence ; 6, 7, 8 (« Black Hat ») pressent et obsèdent, mais laissent un mauvais goût et font partir dès qu'on peut. Règle donnée : prise en main surtout en haut, parcours régulier en équilibre, fin de jeu surtout en haut ; après une action obtenue par le bas, ramener vite vers le haut.
- **Gauche / droite** (L17, L28) : 2, 4, 6 = agir pour un résultat (extrinsèque) ; 3, 5, 7 = agir parce que l'activité plaît (intrinsèque). Points et badges restent extrinsèques. Conseil : attirer avec l'extrinsèque, puis basculer vite vers 3, 5 et 7. Yu-kai s'appuie ici sur l'autodétermination et les récompenses qui tuent le plaisir (`joueur.md`, vérifié).
- **Les plus durables** : la créativité avec un retour immédiat (on combine des briques et on voit le résultat : le cerveau s'amuse seul, longtemps, sans nouveau contenu) (L21).
- **Moteurs dominants et cachés** (L91) : au début, montrer au joueur ce qu'il cherche déjà ; plus tard, faire apparaître ce qu'il désire sans le dire (variété, attachement).
- Mieux vaut 1 ou 2 moteurs très forts qu'un peu de tout (outil « Octalysis Tool » des notes).

## 3. Les 4 phases (→ `conception.md`)

(L18, L82)
- Découverte, prise en main, parcours régulier (*scaffolding*), fin de jeu. On n'est pas motivé par les mêmes choses au jour 1 et au jour 100.
- **Si aucun moteur n'agit dans une phase, les gens partent** avant la suivante.
- Les joueurs anciens (fin de jeu) sont souvent oubliés.
- **Prise en main** (L70) : environ **4 secondes** sans savoir quoi faire, et le joueur se sent bête. Le mener vite à sa **1re grande victoire**. Signal temporaire qui disparaît après l'action (« Glowing Choice ») ; action principale qui ressort sur un fond calme (« Desert Oasis ») ; tutoriel par-dessus le jeu qui fait faire, pas lire. La prise en main finit quand le joueur a fait **une fois** l'action principale. Le pourquoi peut se montrer ; le comment se fait en jouant.
- Le joueur veut se sentir intelligent, pas utiliser un produit intelligent (L18).

## 4. La boucle (→ `conception.md`)

- **Boucle d'activité ≠ boucle de jeu** (L3, L8) : une boucle d'activité se répète en espérant que le joueur revienne ; dans une boucle de jeu, la fin renforce le début (jouer donne envie **et moyen** de rejouer mieux). Pour juger un jeu : dessiner ses ressources, activités, récompenses reliées par des flèches, chercher les fins qui ne mènent nulle part et les boosters.
- Un gain qui s'ajoute (plus de pièces) n'est pas un booster ; un booster rend l'action elle-même plus efficace, donc crée de la stratégie (L3, L56).
- **Récompenser le bien-faire, pas le beaucoup-faire** (L3, L51).

## 5. Des techniques utiles (→ `conception.md`, à passer par la règle d'or 1)

Les plus utiles ici ; toutes les autres : `yukai-chou-techniques.md`.

- **Boss** (L44) : un défi très dur qui demande tout ce qu'on a appris ; il rend fier s'il est juste, **choisi**, sans dégât permanent, et qu'on peut retenter.
- **Palier qui débloque une nouvelle façon de jouer**, pas un simple badge (L46).
- **Fêter à la bonne taille** : petit bravo pour les petites réussites, vraie fête pour les grandes (L45).
- **Vrais choix** qui changent le résultat (« Plant Picker »), plutôt qu'une illusion de choix (« Poison Picker ») (L73).
- **Série** (streak) : en cas d'oubli, redescendre doucement plutôt que tout remettre à zéro ; une façon de la récupérer enlève la peur de perdre (L57, L65).
- **Phrase à trou** : faire produire le mot plutôt que le faire lire (L40).
- **Plusieurs attributs au lieu d'un score unique** (graphique en toile d'araignée) : se comparer sans compétition, célébrer les différences (L68).
- **Mode 2 joueurs** : un joueur de soutien aide dans une activité solitaire (L69).
- **Montée de l'attente** juste avant un grand moment (L77).

## 6. Prudence, surtout avec un enfant ou un joueur fragile (→ `joueur.md`)

- Yu-kai présente aussi des techniques du bas (peur de perdre, rareté, pause forcée, prison de ce qu'on a déjà investi, peur de rater, roue de la fortune qui « rappelle les jeux d'argent », boîtes mystère) (L59 à L66). Elles marchent à court terme et laissent un mauvais goût (L27).
- Pour un enfant ou un joueur fragile, la boîte retient : le bas est un **assaisonnement léger** (un peu de suspense), jamais la fondation ; rien qui ressemble à un jeu d'argent ; rien qui punit l'absence. (Choix de la boîte, pas une règle de Yu-kai.)
- Un classement classique ne motive que les meilleurs (L52) : pour un joueur fragile, plutôt des attributs (L68) ou se battre contre soi.

## 7. Pas encore résumé (à lire quand un jeu en a besoin)

Seule l'idée de départ a été lue pour : les systèmes de niveaux à calculer (L84), l'économie de jeu, avec ce qui fait entrer et sortir la monnaie (L85), le paradoxe du sens épique (L92), le gratuit et la rareté (L93), les types de joueurs de Bartle vus par Octalysis (L1, L63), le flow et l'autodétermination vus par Yu-kai (L11, L12), les autres théories (Reiss, Maslow, McGonigal : L4, L10, L48), et les vidéos de la carte pas encore traitées dans les notes (persuasion, économie comportementale).
