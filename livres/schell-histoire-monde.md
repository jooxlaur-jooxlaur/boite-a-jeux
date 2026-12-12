# Fiche de lecture : Jesse Schell, chapitres 15 à 23 (interface, courbe d'intérêt, histoire, contrôle indirect, monde, personnages, espaces, présence, esthétique)

Source : *The Art of Game Design: A Book of Lenses*, 3e édition, CRC Press, 2019, p267-435 ; lu sur l'exemplaire de la personne, **pas dans ce dépôt**. Tout est **dans mes mots**, avec la page (pXX). Lu le 12 décembre 2026.
Niveau de preuve : 🟡 (praticien reconnu ; Schell raconte surtout ses projets Disney et ses essais). Ce qui est plus faible ou faux est marqué sur place (⚪, ❌, ❓).
Fichiers d'étape qui s'en servent : `histoire-monde.md` (étape 3) et `style.md` section 0 (étape 5). Lentilles 59 à 94 : `schell-lentilles.md`.

## 1. L'interface (chapitre 15, p267-295)

- **But de l'interface** : que le joueur se sente **maître** de ce qui se passe (lentille 59, p268). Elle a 2 côtés : ce qu'on touche (doigt, souris, manette) et ce qu'on voit à l'écran (score, menus) ; entre eux, 6 correspondances à soigner (le geste → ce qu'il fait dans le monde → ce qu'on voit et entend ; quand et où les nombres changent) (p269-273). Moins d'abstraction = plus d'émotion (p271). À l'écran, seulement ce qui ne se voit pas déjà dans le monde du jeu, au moment où il en a besoin (lentille 61, p273).
- **Transparence** : la meilleure interface se fait oublier ; le joueur dit « j'ai sauté », pas « j'ai appuyé » ; elle doit marcher dans toutes les situations, aussi sous stress (lentille 62, p274-275).
- **Le retour** : à chaque instant, que doit savoir le joueur, que veut-il savoir, que doit-il ressentir ? (lentille 63, p275-278). Chercher aussi les problèmes que les gens ne disent pas : le balai Swiffer plaît parce qu'on **voit** la saleté ramassée (p276-277). **Réponse en moins d'un dixième de seconde**, sinon le geste semble ne pas marcher (un bouton sans retour fait appuyer 10 fois) ; un saut précédé d'une animation d'élan d'un quart de seconde rend fou (p278-279 ; même seuil chez Nielsen, `grilles.md`).
- **Le jus** : une réponse vivante (mouvement, son, éclat) à chaque geste ; plusieurs retours à la fois rendent le geste agréable ; un petit geste qui fait un grand mouvement (p279-281, lentille 64). Une interface sèche dans un jeu drôle = une contradiction (p281). Dosage : `style.md`.
- **Primitif** : les jeux qui marchent tôt sont souvent ceux qu'un animal comprendrait (attraper, chasser, ramasser) (lentille 65, p281-282). ❌ Schell l'explique par le « cerveau reptilien » (cerveau en 3 couches, MacLean) : modèle abandonné par les neurosciences (`grilles.md`) ; garder seulement l'idée « un geste simple et ancien accroche vite ».
- **L'information** (p283-287) : 1) lister tout ce que le joueur doit savoir et le classer : à voir **tout le temps**, **de temps en temps**, **rarement** ; 2) lister les **canaux** (haut de l'écran, le personnage, les sons, la musique, une bulle) ; 3) mettre chaque information sur le canal qui lui va, la plus importante sur le plus visible (Zelda : la vie prend presque un tiers du bandeau) ; 4) les **dimensions** d'un canal (nombre, couleur, taille) : soit elles **redisent la même information** (plus clair), soit elles en portent plusieurs (efficace mais à apprendre, difficile pour certains joueurs) (p283-287, lentille 66).
- **Les modes** (règles qui changent selon le moment) : le moins possible ; jamais 2 modes en même temps sur la même commande ; chaque mode se voit très différent (grand changement à l'écran, le personnage, la caméra) et se dit de plus d'une façon (p288-290, lentille 67).
- **10 conseils** (p290-294) : prendre ce qui marche ailleurs, ou partir de zéro depuis la liste des informations (on invente parfois une meilleure façon, p290) ; dessiner pour l'appareil réel : vouloir que tout marche pareil partout donne un jeu fade (Angry Birds est né du tactile, p291) ; le thème aide (un objet du thème explique la commande) ; **le son remplace le toucher** (on « sent » un bouton par son clic, p291) ; **des couches** pour avoir à la fois beaucoup de choix et une interface simple : le rare se range sous un bouton (p292) ; une **métaphore** connue (ToyTopia, lentille 67½, p292-293) ; **si ça a l'air différent, ça doit agir différemment**, et l'inverse (un même ✕ pour fermer et pour effacer embrouille, p293) ; **tester tôt sur papier** et observer comme un ethnologue (p294) ; casser une règle si ça aide (pour des enfants : les 2 boutons de la souris font la même chose, p294).

## 2. La courbe d'intérêt (chapitre 16, p297-313)

- Un jongleur garde les mêmes tours et change seulement leur **ordre** : 2 fois plus de réactions du public (p298-299). L'ordre compte autant que le contenu.
- On pense l'expérience en **moments**, pas en minutes (« vos 10 meilleurs moments ? », lentille 68, p300).
- **La courbe** : ne pas trop promettre au départ ; un début qui accroche (le crochet) ; une montée avec des creux qui préparent la suite ; un sommet final ; finir en **en voulant encore**. Au-dessous d'un seuil d'intérêt, le joueur part (p300-302). Une courbe par type de joueur (p302).
- **Une partie plate** (Aladdin VR) : y ajouter des moments forts ne suffit pas (ils volent l'intérêt de la suite) ; mieux vaut **la couper**, ou offrir un **raccourci** (une tente qui transporte plus loin) (p303-304).
- **Fractale** : la même forme dans une séance, dans un niveau, dans une partie de 2 minutes (p304-305).
- **Faire dessiner sa courbe au joueur d'essai** après la partie, et la comparer à celle qu'on voulait (lentille 69, p305-306).
- **3 sources d'intérêt** : l'intérêt de base (ce qui accroche en soi : un risque, de l'inhabituel, un changement fort, une attente avec de l'incertitude ; les événements s'appuient les uns sur les autres, p306-307) ; la **beauté** (p308) ; la **projection** (le joueur s'imagine dedans : empathie, imagination ; **une seule contradiction casse l'immersion** ; Tetris : aucune projection, l'intérêt vient d'ailleurs) (p308-312).

## 3. L'histoire (chapitre 17, p315-339)

- Le mythe du joueur passif : on raconte aussi en faisant agir (p317-318).
- 2 formes : le **collier de perles** (des moments de jeu libres reliés par des passages d'histoire fixes ; la forme la plus courante, p318-319) ; la **machine à histoires** (les règles font naître des histoires que le joueur racontera : plusieurs façons d'atteindre le but, des conflits, personnages et décor à personnaliser ; **plus on écrit d'avance, moins le jeu en produit** ; lentille 73 : « à qui le joueur racontera-t-il sa partie ? », p319-320).
- **5 problèmes de l'histoire à embranchements** : les bonnes histoires ont de l'unité ; l'explosion des combinaisons ; plusieurs fins déçoivent (laquelle est la vraie ? faut-il tout refaire ?) ; pas assez de verbes (courir, sauter, mais pas convaincre) ; pouvoir revenir en arrière rend la tragédie impossible (p321-324).
- **11 conseils** (p324-339) :
  1. **La pile** (Jason Vandenberghe), du moins souple au plus souple : le **rêve** du joueur (ce qu'il rêve d'être ou de faire) → les **actions** qui le réalisent → l'**économie** qui récompense ces actions → le **monde** dont les règles expliquent l'économie → l'**histoire** en dernier. Pixie Hollow : les filles voulaient **voler**, le vol n'était qu'en cinématique. Ne jamais récompenser ce qui contredit le rêve (un ninja qui apprend des pièges par cœur). « On ne peut pas, l'histoire l'interdit » = l'histoire a pris le pouvoir ; **commencer par écrire l'histoire** est l'erreur qui a coulé le plus de jeux (p325-327).
  2. L'histoire au service du jeu : quelques mots changent un défaut en élément (un brouillard vert de la technique devient un gaz toxique, p327-328).
  3. **Le but du héros = le but du joueur** ; les obstacles du héros = les défis du jeu ; ils grandissent (lentille 74, p328-329).
  4. Le rendre réel pour soi (une histoire cachée du lieu, même jamais dite) (p329-330).
  5. **Plus simple et plus fort** : un monde plus simple que le vrai, où le joueur a un pouvoir qu'il n'a pas (lentille 75, p330-331).
  6. **Le voyage du héros** (Campbell 1949, Vogler 1992, 12 étapes) : un **testeur** à passer sur une histoire déjà écrite, jamais une recette (lui-même critiqué comme formule ; Bob Bates ; ⚪ dans `grilles.md`) (lentille 76, p331-333).
  7. **Cohérence** : une seule règle du monde trahie et tout s'écroule (une poche magique qui prend un four mais pas une planche à repasser) (p334).
  8. **Accessible** : le crédible pour ce public plutôt que le vrai (le canon de Jules Verne) ; **annoncer d'avance la chose la plus bizarre** (lentille 77, p334-337).
  9. Des clichés avec mesure : du connu + une touche neuve (p337-338).
  10. Une carte fait naître l'histoire (L'Île au trésor, p338).
  11. Histoire terne = il manque de la surprise ou de l'émotion (p338). Lentille 78 : **le jeu a-t-il vraiment besoin d'une histoire ?** (p339).

## 4. Amener sans forcer : le contrôle indirect (chapitre 18, p341-359)

- Il suffit du **sentiment** de liberté (lentille 79, p343). 6 moyens :
  1. **Contraintes** : « choisis une couleur » paralyse, « rouge, bleu ou vert ? » fait choisir ; 60 parfums font fuir, « nos 6 préférés » font acheter (p344-345).
  2. **Buts** : « trouve les bananes » et il ira vers la porte aux bananes ; inutile de construire ce qu'il ne verra pas ; **plus le but est clair, plus le contrôle indirect marche** (p345-346).
  3. **Interface** : une guitare en plastique ôte l'idée de faire autre chose ; l'avatar aussi (un humain, une libellule, un char n'essaient pas les mêmes choses) (p346).
  4. **Dessin** : l'œil mène les pieds (le château de Disneyland, p348) ; une **ligne rouge au sol** suivie plus de 9 fois sur 10, que les joueurs ne se rappelaient pas avoir vue ; partagée en 3, elle répartit les joueurs (p349-351).
  5. **Personnages** : le joueur aide ceux auxquels il tient (Ico) ; il n'aime pas être jugé (Animal Crossing) (lentille 80, p351-352).
  6. **Musique** : rapide = on se presse ; lente = on s'attarde ; quelle musique pour chercher, foncer, avancer prudemment ? (p353).
- Attention aux attentes qu'on crée sans le vouloir (une salle ronde : « je croyais qu'elle tournerait », p353). Lentille 81 (p354).
- **Complicité** : les personnages ont 2 buts, leur rôle et servir l'expérience (Pirates : les ennemis attaquent puis **fuient vers une île intéressante** ; la grande fin vient au joueur où qu'il soit ; Façade suit une courbe de tension) (lentille 82, p354-359).

## 5. Le monde (chapitre 19, p361-369)

- Les enfants jouaient Star Wars avec d'autres noms et d'autres histoires : c'est le **monde** qui plaît (p362-363). Des « portes » d'entrée (jeu, dessin animé, cartes) qui se contredisent tuent le monde (p363).
- **Effet jumelles** : après des images vives (le dessin animé Pokémon), le joueur voit le jeu pauvre en couleurs avec son imagination (p364).
- Les mondes qui durent (p368-369) : intuitifs, une personne au centre, **assez de place pour beaucoup d'histoires** (aussi celles du joueur), compréhensibles par chaque porte, souvent faits pour **découvrir**, ils **réalisent un souhait**. Lentilles 83 Rêve (p366) et 84 Monde (p369).

## 6. Les personnages (chapitre 20, p371-393)

- Au jeu, les personnages agissent plus qu'ils ne pensent ; plus de profondeur est possible mais difficile (p372-373).
- **L'avatar** : on se projette dans ce qu'on dirige (« il m'a heurté ! », p374). 2 types : la **forme idéale** (ce qu'on rêve d'être) et la **page blanche** (peu de détails = chacun s'y met, McCloud ; personnage simple dans un monde détaillé) ; mettre sa photo sur l'avatar ne prend pas : on joue pour être qui on voudrait être (lentille 85, p374-376).
- 10 conseils (p377-393) : 1) **lister les fonctions** (héros, mentor, aide, tuteur, adversaire…) puis y ranger les personnages, un personnage peut en tenir plusieurs (lentille 86) ; 2) **3 ou 4 traits** qui se voient dans chaque phrase et chaque mouvement (un personnage triste marche au lieu de courir, lentille 87) ; 3) le **cercle des relations** (amical / hostile × dominant / soumis, Isbister, lentille 88) ; 4) la **toile** : ce que chacun pense de chacun (lentille 89) ; 5) le **statut** (Johnstone : qui domine ; regard, posture, place ; les changements de statut intéressent ; lentille 90, ⚠️) ; 6) la voix (enregistrer avant d'animer) ; 7) **le visage, surtout les yeux** (Doom : le visage du héros sert de jauge de vie, il se lit du coin de l'œil mieux qu'un nombre, p388) ; 8) les personnages **changent** (tableau personnages × scènes, lentille 91) ; 9) ils surprennent (une réaction inattendue retient l'attention) ; 10) **la vallée de l'étrange** (Mori) : presque humain = malaise, rester du côté du dessin (p392-393 ; 🟡 : malaise surtout quand des indices se contredisent, `grilles.md`).

## 7. Les espaces (chapitre 21, p395-409)

- L'architecture sert à **régler l'expérience** de ceux qui entrent, comme un jeu, par le contrôle indirect (p396).
- **5 façons d'organiser l'espace** (p397-399) : une ligne, une grille, une toile (des lieux reliés par des chemins), des points dans le vide, un espace découpé comme une carte ; on combine.
- **Des repères** : tout pareil ou tout différent perd autant ; les repères sont ce qu'on retient et raconte (p399-400).
- Christopher Alexander : la qualité « sans nom » ; surtout **aucune contradiction interne** (un jeu fait pour amuser qui ennuie ; lentille 92, p400-401) ; paver là où l'herbe est usée = observer avant de figer (p401) ; 15 propriétés du vivant (buts emboîtés, centres forts, alternance tension / détente, contraste, gradients…) (lentille 93, p402-404).
- Les lieux virtuels peuvent être impossibles sur un plan : seul compte ce qu'on ressent dedans (p404). **L'échelle** : une unité connue (le mètre) ; personnages, portes et textures donnent la taille (p405-406). Vue de dos : agrandir un peu pièce et meubles (Max Payne, p406-408). Le level design = le game design dans le détail (p409).

## 8. La présence (chapitre 22, p411-425 ; surtout casque de réalité virtuelle)

- Présence = sentir que son corps est là. Ce qui la casse : le mal des transports, une interaction contre-intuitive, trop d'intensité, un son absent ou faux, un corps décalé, ne pas savoir qui on est ; ce qui la construit : les mains, les autres, un lieu familier, le son, le corps aligné, **la comédie** (un monde drôle pardonne l'étrange) (p414-422). Maquette en cartons avant de coder (p423). Lentille 93½.
- Ce qui vaut aussi sur tablette : **reconnaître un essai logique du joueur**, même non prévu (le couteau utilisé comme tournevis : au moins une phrase qui le dit, p417-418) ; **le son confirme chaque action** (p418-419) ; un ton drôle tolère les limites (p422). Le reste (images par seconde, caméra) : seulement pour un jeu en casque.

## 9. L'esthétique (chapitre 23, p427-435)

- Un beau jeu : attire, rend le monde solide, fait de **chaque chose nouvelle à voir une récompense**, crée une **atmosphère** (images, sons, musique, règles ensemble), fait pardonner des défauts (p429). Lentille 94 : décrire l'ambiance sans mots (p431).
- Faire dessiner **tôt** : un croquis change la conception ; croquis et prototype se répondent (p432-433). Juste assez de détail : un grand croquis + un seul élément fini (p433). Beau aussi de près ; les « **montagnes lointaines** » de Tolkien : nommer des lieux qu'on ne visite jamais (p433-434).
- **Le son** : plus viscéral que l'image, il imite le toucher (p434). Une étude, non nommée par Schell (❓), aurait trouvé les mêmes images mieux notées avec un meilleur son. **Choisir la musique au tout début** (Kyle Gabler) : si une partie du jeu jure avec elle, c'est la partie qu'on change (p434).
- ❌ « Dessiner avec le cerveau droit » (Betty Edwards, cité p432) : « cerveau gauche logique, cerveau droit créatif » est un mythe (Hodent p10, `hodent-gamers-brain.md` section 2) ; garder seulement « regarder vraiment les formes, couleurs, ombres ».

## 10. Prudence pour un joueur fragile (choix de la boîte, pas de Schell)

- Le **statut** (lentille 90) et le **jugement** (Animal Crossing) font agir par la gêne : jamais pour un joueur fragile.
- **Trop d'intensité** (chapitre 22) : pas de peur ni de surprise brutale ; un son fort se règle.
- Le contrôle indirect sert le joueur (le mener vers ce qui l'intéresse), jamais à le garder plus longtemps qu'il ne veut.
