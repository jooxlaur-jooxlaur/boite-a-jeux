# Fiche de lecture : points, niveaux, monnaie, objets, et études de cas (cours de Yu-kai Chou)

- **Source** : les vidéos de Yu-kai Chou (Octalysis Prime, cours Udemy), lues à travers les notes de la personne (export du 28/11/2026). Les notes et les vidéos **ne sont pas** dans ce dépôt (cours payant) ; ici, seulement des idées dites avec d'autres mots. « L84 » = la leçon 84 des notes.
- **Niveau de preuve** : ⚪ / 🟡 (méthode de praticien, `grilles.md`). Les chiffres de réglage (60 %, 300 points par jour…) sont des **points de départ** de Yu-kai, pas des résultats d'étude : on les vérifie en faisant jouer.
- **Ce que cette fiche ajoute** : comment calculer et équilibrer ce que le joueur gagne et dépense ; les études de cas du cours, gardées pour ce qu'elles apprennent sur un jeu. La technique en une ligne reste dans le catalogue `yukai-chou-techniques.md` (n° 1, 75, 85, 101, 31, 112, 113, objets virtuels) ; les moteurs dans `yukai-chou-moteurs.md`.
- **Où c'est rangé** : `economie.md` (fichier d'étape, lu à l'étape 3 si le jeu a des points, des niveaux, une monnaie ou des objets à gagner) ; `mecaniques.md` section 5 (y renvoie) ; `conception.md` sections 0 et 2 (études de cas : buts classés, rythme visé, prise en main) ; `ensemble.md` section 5 (l'essai plutôt que le cadeau, la course entre équipes).
- Les parts « argent réel », revente, investisseurs ne sont pas gardées (section 9). Fiche faite le 12 décembre 2026.

## 1. Faut-il des points ou une monnaie ? (L7, L50, L51)

- **Ne jamais partir de la technique** (« il faut une monnaie ») : partir du but, du joueur et des actions désirées (L7). La plupart des expériences réussies **n'ont pas de monnaie** ; certaines n'ont même aucun point.
- **2 sortes de points, à ne jamais confondre** (L50) :
  - **points de statut** (expérience, « XP ») : ils montent avec l'action voulue et **ne baissent pas** ; ils montrent où on en est et ouvrent des **pouvoirs durables** (plus d'outils, plus de choix) ; moteur 2 ;
  - **points à dépenser** (monnaie) : on les dépense, les échange, les offre ; achats ponctuels ; moteurs 4 et 6.
  - Les mélanger oblige à **perdre du statut pour dépenser** : séparer « total gagné » et « ce qu'il me reste ». La plupart des jeux ont les 2.
- **Points du travail ou de la réussite** (L51) : gagnés en **répétant** (mille clics), ils ne donnent pas le sentiment d'avoir réussi, seulement d'avoir trimé ; gagnés en **faisant bien**, ils en donnent un. S'il n'en faut qu'une sorte : la réussite. Souvent : l'XP pour l'effort, la monnaie pour la réussite.
- **Une monnaie coûte cher** à faire (boutique, équilibre, triche) et peut tuer le plaisir de faire (moteurs, section 3) (L7). Une activité ennuyeuse ne se répare pas par des points : la rendre d'abord intéressante (créer, les autres, la surprise), puis ajouter points et badges.
- Trop de monnaie et rien d'intéressant à acheter : elle ne vaut plus rien (L50). Un objet **très cher et seulement décoratif** montre la réussite et retire beaucoup de monnaie du jeu (L50).

## 2. Les niveaux : un calcul, pas une intuition (L84, L101)

- Un niveau est un **statut** : il ne se dépense pas, ne fait que monter, donne des pouvoirs. Il sert chaque phase : la curiosité au début, de nouveaux pouvoirs ensuite, le statut à la fin (L84).
- **Combien de niveaux** : selon la durée du parcours (quelques semaines, une année).
- **Chaque niveau un peu plus dur que le précédent** : par exemple 60 % de plus pour une dizaine de niveaux, 20 % pour une soixantaine (fourchette donnée : 40 à 80 %).
- **Les nombres se calculent** : à partir des points que rapporte chaque action désirée, estimer les points gagnés par jour.
- **Tester avec 2 joueurs imaginaires** : celui qui joue normalement et celui qui joue énormément (Yu-kai : environ 300 et 2 000 points par jour). **Personne n'atteint le dernier niveau** ; le grand joueur reste vers le milieu ou le haut, sans finir.
- **Les 2 ou 3 premiers niveaux tombent en quelques minutes**, chacun annoncé (une fête à la bonne taille).
- **Ligues** (L101) : au lieu d'un seul classement (un gagnant, mille perdants), des groupes de joueurs de même niveau ; chacun garde une chance (« optimisme urgent » : je peux gagner si j'essaie maintenant). Changer de ligue marque bien plus que gagner 2 places. Niveaux = plutôt l'effort ; ligues = plutôt la réussite.

## 3. Équilibrer une monnaie (L85)

- **Ce qui la fait entrer** (sources), par ordre d'importance : **l'effort** (jouer), **la chance**, **la compétence** (bien jouer rapporte plus) ; (l'achat avec de l'argent réel : non gardé, section 9).
- **Ce qui la fait sortir** (puits) : ce qu'on peut obtenir avec. **Sans sortie, la monnaie gonfle et ne vaut plus rien.**
- **Une monnaie ne vaut que ce qu'elle permet d'obtenir** : ce qu'on achète doit respecter la façon dont on l'a gagnée (gagnée en jouant bien, elle achète ce qui aide à jouer mieux ou à s'exprimer).
- **L'échange entre joueurs** rend tout vivant mais complexe et ouvre la triche : un curseur, à limiter (quantité, même rareté).
- **Ne pas deviner** : écrire les nombres (500 ou 550 ?), les poser dans un tableau de réglages, faire jouer, corriger (même conseil chez Schell, `mecaniques.md` section 4).
- **La confiance** compte : le joueur doit croire que ce qu'il gagne gardera sa valeur (rien ne disparaît, les prix ne s'envolent pas).

## 4. Les objets à gagner (L42, L99, L6)

- **Fonctionnel** (il fait quelque chose : c'est un booster, il donne de la stratégie) ou **décoratif** (il montre son style, son statut). Le décoratif n'attire presque personne au début ; il accroche une fois dans le jeu (L42).
- La valeur vient du **contexte** : difficulté, rareté, usage, ce que les autres en pensent. **Le pire objet** : un objet collectionné qu'on ne montre jamais et qui ne fait réagir personne (L42).
- **Les doublons** (avoir 2 fois le même) déçoivent : le joueur croit avoir perdu son temps (L6). 2 réponses (L99) : les **transformer en éclats** (une monnaie pour choisir ce qu'on veut : du choix, donc créer) ; les **fusionner** (3 pareils = un plus fort : simple, mais plus répétitif). Un doublon devient alors attendu.
- **Surveiller les règles détournables** : les joueurs malins trouvent les failles ; une règle simple les ferme (L6).
- **Chaque action désirée mène à un moment de victoire** qui rend le joueur plus content (L6).

## 5. Les boosters en détail (L3, L105)

- Un booster **rend l'action elle-même plus efficace** ; un gain qui s'ajoute (plus de pièces) n'en est pas un (L3). Il donne de la **stratégie** (quand, lequel, avec quoi) : moteur 3, haut et intrinsèque.
- **Quand il s'active** : après une action ; après une étape franchie (enchaîner, finir, dépasser) ; dans une situation (le joueur est en difficulté, ou en pleine forme) (L105).
- **Le booster de faiblesse** aide celui qui est en difficulté (une seconde chance, un coup de pouce pour revenir dans la course) : utile pour un joueur fragile.
- **Ce qu'il fait** : d'abord temporaire (pousse à agir tout de suite) ou permanent (petit gain durable, sans pression) ; puis sur la force, le temps (raccourcir ce qui est pénible), la chance, ou les ressources.
- Un booster qui baisse le risque d'un malheur est rare : un malheur au hasard est vécu comme une punition (L105).
- **Après un grand pas, donner un booster** pour la suite plutôt qu'une récompense qui ferme l'expérience (L3).

## 6. Dessiner la boucle d'un jeu riche (L8)

- Relier par des flèches **toutes** les ressources, activités et récompenses : d'abord les ressources au centre, puis les liens évidents, puis la prise en main, puis le reste.
- Chercher **les flèches qui renforcent** (boosters) et **les fins** (ce qui ne mène à rien : titres, décorations). Une fin est acceptable si c'est un but vraiment désiré ; une ressource ne doit jamais être une fin (sinon ce n'est qu'un nombre à l'écran).
- Un élément sans utilité de jeu peut quand même servir : occuper un temps d'attente.
- Une partie qu'on ne maîtrise pas : demander à ceux qui la connaissent. La plupart des jeux « gamifiés » s'arrêtent à « action, points, badge, fin » : très loin d'un vrai jeu.

## 7. Études de cas : ce qu'elles apprennent à un jeu

- **Les fléchettes de l'atelier** (L80) : au lieu d'un petit cadeau pour chaque bonne participation (on arrête dès qu'on l'a), **chaque bonne participation donne une fléchette** ; à la fin, un jeu de fléchettes : plus de fléchettes = plus d'essais, mais il faut encore bien viser ; un seul score par personne (le meilleur). Chance (7), ensemble (5), adresse (3). **Un lancer d'essai pour tous** enlève la peur du ridicule. Test : « mon dispositif apporte-t-il créer, les autres, la surprise ? » Utile pour un jeu en classe.
- **La course de 2 équipes** (L58) : 2 équipes qui se voient avancer finissent avant l'échéance, mais sabotent et bâclent. La compétition va pour un effort **court, avec une fin** ; jamais pour durer ; seulement si la qualité ne baisse pas.
- **Les insignes de l'école militaire** (L37) : un badge vaut **ce qu'il représente** (l'effort, le sens), pas l'objet ; un badge pour tout ne vaut plus rien. La rareté motive certains et fait décrocher d'autres (« je m'en fiche »). Derrière les titres, une vraie progression (suivre, puis diriger).
- **La bougie** (L9) : promettre plus pour un problème qui demande de voir autrement (une boîte de punaises devient un support) a ralenti les gens (Glucksberg, 1962 ; 🟡, une étude ancienne, non retrouvée dans un essai de 2014). Prudence : une grosse récompense sur une énigme peut gêner.
- **La plateforme de Yu-kai et une appli de santé** (L32, L88, L90) : la méthode complète, de bout en bout. Ce qui sert à un jeu :
  - classer les buts **par vraie importance** : s'inscrire (créer un compte) n'est jamais le n° 1, il ne sert qu'à la suite ; un but peut être une aspiration (« il se sent capable ») et orienter quand même tout ;
  - un but « tient plus d'un an » oblige à des mécaniques qui durent ;
  - **peu de choix au début** (50 fonctions d'un coup = aucune utilisée), on en ouvre au fur et à mesure ;
  - **toujours dire quoi faire** au moment du doute (c'est là qu'on part) ; repérer où il pourrait se sentir **bête ou seul**, et en faire un moment de victoire ;
  - **ne pas demander d'inviter des amis avant la 1re victoire** ;
  - dessiner l'écran **comme le débutant le voit** (vide), pas rempli ;
  - **montrer qu'il y a une suite** (une case grisée, une barre pas encore remplie) ;
  - une progression **non linéaire** (choisir l'ordre, des pouvoirs qui se combinent) donne de la stratégie ;
  - une série de jours est risquée : si on en met une, une façon de la récupérer, des pauses, une fin possible (boîte : jamais une série punie, `yukai-chou-moteurs.md` section 8) ;
  - viser un **rythme** (une fois par semaine, 2 fois par semaine, chaque jour) : on ne conçoit pas pareil.

## 8. Ce que la boîte en garde pour un joueur fragile ou un enfant (boîte)

- **Pas de monnaie si le jeu peut s'en passer** ; des points de statut qui ne baissent jamais ; points gagnés en **faisant bien** (la notion), pas en répétant.
- Niveaux calculés et testés avec 2 joueurs (normal, beaucoup) ; les premiers vite. Jeu avec une fin (une notion, quelques séances) : le joueur normal atteint la fin à la date prévue (la règle « personne ne finit » de Yu-kai vaut pour un jeu sans fin) ; jamais un dernier niveau hors d'atteinte montré comme un échec.
- Pas de classement unique ; si on compare, des ligues ou se battre contre soi (`yukai-chou-octalysis.md` section 6).
- Pas de coffre au hasard comme base ; si une surprise, gagnée en jouant, et les doublons servent.
- Aucun argent réel, aucun échange avec des inconnus.

## 9. Non gardé

- Monnaie liée à l'argent réel, achat de puissance, revente en argent réel, spéculation (L85) : hors de la boîte (`mecaniques.md` section 5).
- Les chiffres d'apparition d'un jeu précis (30 % commun, 1 % très rare, L6) : propres à ce jeu.
- Les détails de l'entreprise et de l'appli de santé (L88), les étapes internes de l'agence de Yu-kai (L90) : seule la méthode est gardée.
