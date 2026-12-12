# Concevoir le jeu

Lu à l'étape 3, **après** l'étape 1 (on conçoit pour un joueur déjà décrit dans `jeu.md`). Vérifié le 12 décembre 2026. Niveaux de preuve : `grilles.md`.

**Ce fichier est le carrefour de l'étape 3.** Lis-le en entier, puis, **si le jeu fait apprendre quelque chose**, `apprendre.md` (la notion, ses étapes, les erreurs, ce que dit la recherche, dys et TDAH), puis, **pour tout jeu**, `mecaniques.md` (verbes, but, espace et temps, règles, hasard, les 12 équilibres, récompenses et échecs, économie, énigmes), puis, **si le jeu a des points, des niveaux, une monnaie ou des objets à gagner** (étoiles, pièces, badges, cartes…), `economie.md`, puis `histoire-monde.md` (courbe d'intérêt, amener sans forcer, histoire, monde, personnages, lieux), puis, **si le jeu ne se joue pas seul** (un adulte à côté, 2 joueurs ou plus, une classe), `ensemble.md`, avant la section 5 ci-dessous.

## 0. Commencer par le tableau de bord (avant toute idée)

Méthode de Yu-kai Chou, le Strategy Dashboard (⚪ / 🟡 ; fiche : `livres/yukai-chou-octalysis.md`, section 1). 5 cases, dans l'ordre, **avant** d'inventer quoi que ce soit :
1. **Ce que le jeu doit changer**, classé, le n° 1 en premier. Pour un jeu, c'est par exemple : « il revient de lui-même 3 fois par semaine », « il réussit seul tel exercice ». (Yu-kai parle d'indicateurs d'entreprise ; l'adaptation au jeu est celle de la boîte.) Test : « si le n° 1 va très bien et le reste moyen, ai-je réussi ? » Jeu éducatif : le n° 1 est **un seul** apprentissage, écrit précisément (Schell, section 4) ; « il revient » et le reste le servent. Un moyen (créer un profil, s'inscrire) n'est jamais le n° 1. Écrire aussi **le rythme visé** (une séance par semaine, chaque jour…) : on ne conçoit pas pareil (études de cas, `livres/yukai-chou-economie-cas.md` section 7).
2. **Les joueurs** : 2 à 4 types (souvent un seul ici), décrits par ce qui les motive le plus, et ce qui les retient (à traiter d'abord, sans mentir). Pour trouver les types : ceux de Bartle (`joueur.md`, section 1), ou 2 critères croisés en grille 2 × 2 (Yu-kai Chou, L63).
3. **Les actions désirées**, dans l'ordre, pour chacune des 4 phases (section 2). Aucune n'est trop petite ; chaque victoire est gratifiante, jamais punitive.
4. **Les retours** : chacun déclenche une action désirée, sinon on l'enlève.
5. **Les récompenses** : statut, accès, pouvoir, objets ; le pouvoir qui rend l'action plus efficace (booster) fait rejouer au lieu d'arrêter.

Ensuite : les idées, phase par phase, en passant par les 8 moteurs de motivation (liste courte : fiche, section 2 ; chaque moteur en détail, avec comment s'en servir : `livres/yukai-chou-moteurs.md`) ; chaque idée notée **force × facilité** ; on garde les meilleures. Le tableau tranche les décisions jusqu'à la fin : « cette fonction sert-elle une action désirée ? » Sinon, on ne l'ajoute pas.

Exemple rempli (un jeu de maths pour un élève de 5e ; métriques classées, joueurs, actions par phase) : https://raw.githubusercontent.com/jooxlaur-jooxlaur/atelier-angles/main/source/jeu/fiches/porte-2.md

## 1. Ce qu'on décide à cette étape

- **La boucle courte** : le geste qu'on refait sans arrêt (quelques secondes). Doit être agréable **même sans but** (un jouet).
- **La boucle longue** : ce qui grandit d'une séance à l'autre (un lieu qui se construit, une histoire, une collection, des outils). Sans elle : « toujours la même chose ».
- **Une boucle de jeu, pas une boucle d'activité** : la fin de la boucle donne envie **et moyen** de rejouer mieux (un booster, un nouvel outil), au lieu d'espérer que le joueur revienne. Récompenser le bien-faire, pas le beaucoup-faire. (Yu-kai Chou, fiche section 4.)
- **Les vrais choix** : plusieurs façons justes, chacune avec son intérêt. Un seul bon choix déguisé n'est pas un choix.
- **La difficulté et l'échec** : juste au-dessus du niveau du joueur ; l'échec possible pour de vrai ; après un échec, le joueur voit ce qui manque et sait quoi essayer.
- **Si le jeu est éducatif** : la notion est **le geste du jeu**, pas une question qui coupe le jeu (« le brocoli trempé dans le chocolat », Bruckman, 1999) ; on ne peut pas réussir sans la comprendre (ni au hasard, ni à l'œil, ni en recopiant). C'est prouvé (🟢) ; tout ce qui fait apprendre (demander la notion, découper, erreurs, retour, dys et TDAH) : **`apprendre.md`**, lu juste après ce fichier.
- **Où le faire peiner, où non** (Hodent, 🟡) : l'effort va au défi voulu (la notion) ; tout le reste (menus, commandes, trouver son chemin) ne doit rien coûter (`livres/hodent-gamers-brain.md`, section 1).
- **Le plan d'apprentissage** (Hodent, 🟡 ; tableau complet : `livres/hodent-utilisabilite.md`, section 4) : une ligne par chose à apprendre, avec sa priorité (0 = sans elle on ne joue pas), sa difficulté, **pourquoi le joueur voudrait l'apprendre** (de son point de vue) et comment. Important et difficile → en faisant ; jamais 2 choses difficiles à la suite ; montrer **la serrure avant la clé** (le besoin avant l'outil).
- **Ce qui fait revenir** : une raison d'ouvrir le jeu demain, **jamais une punition s'il ne vient pas**, ni une notification qui le rappelle, ni un défilement sans fin pour le retenir (pièges à refuser : `livres/hodent-methodes-ethique.md`, section 4 ; `joueur.md` section 3, « Une interruption coûte cher »).

Pour décrire tout ça : MDA (les règles → ce qui se passe en jeu → ce qu'on ressent), ou DDE, sa version améliorée. On part du **ressenti** voulu (étape 1), puis on cherche les règles qui le donnent.

## 2. Les 4 phases d'un jeu

Les 4 mots viennent d'Octalysis (liste d'idées, pas une science) :
- **Découverte** : pourquoi on a envie d'essayer.
- **Prise en main** (onboarding) : apprendre les règles en faisant, peu de texte, l'aide au moment où on en a besoin. Guides de l'industrie : Apple (« Onboarding for Games »), Roblox (techniques d'onboarding).
- **Le parcours régulier** (Octalysis l'appelle *scaffolding*) : la boucle qu'on refait chaque jour ou chaque semaine.
- **Fin de jeu** (endgame) : ce qui donne envie de revenir quand on a tout vu (créer, défier, collectionner…).

⚠️ **« Scaffolding » a 2 sens.** Pour Octalysis, c'est le parcours régulier. En éducation, l'**échafaudage** est l'aide qui s'efface quand le joueur réussit seul. Les 2 servent ; toujours dire de quel sens on parle.

- **Chaque phase a besoin d'au moins un moteur de motivation** : sinon le joueur part avant la suivante. Prise en main : jamais environ 4 secondes sans savoir quoi faire ; vite la 1re grande victoire ; elle finit quand le joueur a fait **une fois** l'action principale. (Yu-kai Chou, fiche section 3.) Peu de choix au début, on en ouvre au fur et à mesure ; dessiner l'écran tel que le débutant le voit (vide) ; montrer qu'il y a une suite (une case grisée) ; repérer où il pourrait se sentir bête ou seul et en faire une victoire ; rien à demander (inviter, partager) avant la 1re victoire (`livres/yukai-chou-economie-cas.md` section 7).
- **Moteurs du haut ou du bas** : la peur de perdre, la rareté, l'imprévu pressent mais laissent un mauvais goût ; pour un enfant ou un joueur fragile, un assaisonnement léger seulement (fiche section 6).
- **Choisir les moteurs** (Yu-kai Chou, ⚪ / 🟡, `livres/yukai-chou-moteurs.md`) : partir de **ce que le joueur doit ressentir**, puis choisir l'élément de jeu (un badge peut rendre fier ou vexer) ; **1 ou 2 moteurs très forts** plutôt qu'un peu de tout ; viser le coin « choix, créer, boosters » (haut droite), le plus durable (fiche, section 3) ; au début, ce que le joueur aime déjà, plus tard ce qu'il désire sans le dire (section 4) ; le défi monte avec lui. Joueur fragile : la fondation et ce qui est refusé, fiche section 8.

Pour chaque phase, l'IA propose des idées, dit d'où elles viennent et leur niveau de preuve. Des techniques toutes prêtes : le catalogue `livres/yukai-chou-techniques.md` (une soixantaine, rangées par famille, avec ce qui convient à un joueur fragile). On ne pioche pas dedans : on part de l'action désirée qui coince et du moteur qui la débloque, puis règle d'or 1.

## 3. Ce qui rend un jeu ennuyeux (ou prenant)

Aucune liste n'est complète. À cette étape (pour concevoir) et à l'étape 7 (pour vérifier), passer le jeu dans ces grilles reconnues :
- **GameFlow** (8 éléments : concentration, défi, compétences, contrôle, buts clairs, retour, immersion, les autres) ;
- **PLAY** (jouabilité : jeu, histoire, mécanique, utilisation) ;
- les **« lentilles » de Jesse Schell** (116 points de vue, chacun quelques questions : catalogue `livres/schell-lentilles.md`, colonne « Étape » = 3 ou 7) ;
- l'**autodétermination** (`joueur.md`) ;
- les **3 piliers de l'envie** de Celia Hodent : motivation, émotion, flow (`livres/hodent-engagement.md` ; courbe en dents de scie, ce qui casse le flow).

**Chercher plus loin en ligne est permis**, à 2 conditions : chaque idée reçoit son niveau de preuve ; un article « 10 raisons pour lesquelles ton jeu ennuie », sans étude ni pratique reconnue derrière, = ⚪.

**Erreurs déjà faites** (conception) : `lecons.md`, section 8. Liste plus longue, avec la question qui attrape chaque piège : les 22 pièges de https://raw.githubusercontent.com/jooxlaur-jooxlaur/atelier-angles/main/source/jeu/methode.md (section 2 ; écrits pour un jeu de maths, la plupart valent pour tous).

## 4. L'aide de Jesse Schell (fiche `livres/schell-art-of-game-design.md`)

- **Jeu éducatif** : écrire **un seul** changement visé, précisément ; le jeu est l'**outil de l'adulte**, pas son remplaçant ; décider d'avance comment on saura que ça marche (fiche, section 3).
- **Mécaniques, équilibre, énigmes** (chapitres 10 à 14) : dans `mecaniques.md` (fiche `livres/schell-mecaniques.md`).
- **Courbe d'intérêt, contrôle indirect, histoire, monde, personnages, lieux** (chapitres 15 à 22) : dans `histoire-monde.md` ; **interface et esthétique** (chapitres 15, 22, 23) : `style.md` section 0, à l'étape 5 (fiche `livres/schell-histoire-monde.md`).
- **Jouer à plusieurs, l'adulte à côté, communauté** (chapitres 24, 25) : `ensemble.md` (fiche `livres/schell-ensemble-metier.md`). Compléments sur les jeux qui transforment (reprendre confiance, laisser casser le système, la séance comptée) : même fiche, section 10.
- **Lentilles** : pour chaque décision qui coince, 3 à 5 lentilles du catalogue (jamais toutes). Celles marquées ⚠️ : doucement avec un joueur fragile (fiche, section 4).

## 5. La sortie de l'étape 3

Le tableau de bord (section 0) et la partie 3 de `jeu.md` remplis (avec les réponses de `apprendre.md` s'il a été lu, de `mecaniques.md`, de `economie.md` s'il a été lu, de `histoire-monde.md` et, si on joue ensemble, de `ensemble.md`), puis :
1. Relire la section « Vérifier une idée » de `joueur.md` sur cette conception.
2. Écrire en tête de `jeu.md` **le jeu en une phrase** (pour qui, sur quoi, quel genre, quel rêve). Raconter à la personne **une partie de 2 minutes**, vue par le joueur (ce qu'il voit, touche, ressent), pas une liste de fonctions.
3. Si possible, un **prototype moche** (papier, ou écran gris sans dessin) joué par un vrai joueur, puis amélioré par étapes, avant de choisir la technique et le style (leçon L5 du cours de Yu-kai Chou, avec une invitée ; même conseil chez Schell : la règle de la boucle et ses conseils pour les prototypes, fiche section 2 : 🟡). Chaque prototype répond à **une question**, écrite avant. Pas trop beau trop tôt : on s'y attache et on n'ose plus tout changer (Hodent, `livres/hodent-what-ux.md`, section 4).
4. Elle dit oui ou corrige. Ensuite seulement : la technique.
