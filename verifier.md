# Construire et vérifier

Lu à l'étape 6 (la section 1) et à l'étape 7 (tout). Vérifié le 12 décembre 2026. Niveaux de preuve : `grilles.md`.

## 1. Construire par petits morceaux (étape 6)

- Relire d'abord `lecons.md` : seulement les familles qui touchent ce jeu.
- Un morceau = une chose qu'on peut essayer en 2 minutes (le geste principal d'abord).
- Le code de « ce qui est juste » (règles, calculs, score) séparé de l'habillage (dessin, sons) : changer de style ne casse pas le jeu.
- Avant de coder un outil ou un geste, écrire ses **chemins** : et si le joueur bouge, enlève, annule, se trompe, recharge la page, change d'appareil ? Chaque chemin a une réponse et un test.
- Après chaque morceau : les couches 2 et 6 ci-dessous, en petit, **et le jouer soi-même comme le joueur** (grille « Envie », section 3). Le dire en une ligne à la personne : « Vérifié : … · Trouvé : … · Reste : … ». Elle n'a jamais à demander « vérifie les erreurs, oublis, incohérences ». Avant « fini » : **une 2e passe faite seul** (relire ce qui a changé, regarder, jouer) ; si elle trouve, une 3e. Une personne qui redemande « vérifie » a appris que la 1re passe laissait des erreurs (`lecons.md` famille 9).
- **Le test « le tricheur »** (jeu qui fait apprendre, `lecons.md` famille 0) : un robot vise ce que l'œil voit (la sortie, le plus grand espace) ou joue au hasard ; il doit **perdre** dans tout niveau de calcul. Écrit dès le 1er niveau de calcul, relancé à chaque morceau. Le remettre en échec une fois exprès (vérifier qu'il attrape vraiment).

## 2. Vérifier : les tranches de gruyère (étape 7)

Aucune couche ne voit tout ; empilées, elles laissent passer très peu. L'IA fait les couches 1, 2, 3 et 6, et montre ce qu'elle a vu (captures, résultats).

| Couche | Ce qu'elle attrape | Comment |
|---|---|---|
| 1. Listes d'experts | erreurs connues sur des milliers de jeux | accessibilité : Game Accessibility Guidelines (dont la partie « cognitif »), guides Xbox ; ergonomie : 10 règles de Nielsen et les 7 piliers de Hodent (`livres/hodent-utilisabilite.md`, section 2 : dont **chaque état de chaque élément** se distingue) ; pièges : aucun de la liste de `livres/hodent-methodes-ethique.md`, section 4 ; plaisir et ennui : GameFlow, PLAY (`conception.md`, section 3) ; le joueur : `joueur.md`, section 4 |
| 2. Tests automatiques | textes coupés ou qui se chevauchent, boutons trop petits, écran qui déborde, hors ligne, **le tricheur qui gagne** | l'IA écrit et lance les tests : captures à plusieurs tailles d'écran (petit téléphone, tablette debout et couchée, PC), gestes au doigt simulés |
| 3. Regard à froid | ce que le créateur ne voit plus | une 2e IA relit sans connaître le projet |
| 4. Vrais appareils | ce que les tests sur ordinateur ne voient pas (Safari sur iPhone et iPad, vieille tablette, doigt réel) | la personne ouvre le jeu sur les appareils du joueur |
| 5. Test humain de 2 minutes | ennui, confusion, envie | grille « Envie » (ci-dessous), puis les 6 questions après la partie (section 3) ; comment faire passer le test : section 3 bis |
| 6. Carnet des leçons | les erreurs déjà faites dans ces projets | `lecons.md` ; toute erreur nouvelle y est ajoutée (`ajouter.md`) |

**Les tests passent ≠ le jeu est bon** (le jeu des angles avait « 0 problème » et ennuyait) : regarder les captures, les décrire par écrit, jouer comme le joueur, et dire au moins une chose qui ne va pas. Un retour de la personne : d'abord « le squelette est-il faux ? » (`SKILL.md` section 3).

## 3. Grille « Envie » et questions après la partie

Grille maison (⚪, `grilles.md`). La personne, en 2 minutes de jeu :
1. À quelle minute je m'ennuie ?
2. Combien de vraies décisions en 2 minutes ?
3. Ai-je eu envie de refaire, ou de voir la suite ?
4. Ai-je eu un peu peur de rater ? (le suspense du jeu, pas la peur d'être jugé)
5. Qu'est-ce qui est à moi à la fin ?

**Après la partie, au joueur, dans cet ordre** (Shawn Patton, repris par Schell : 🟡, fiche `livres/schell-art-of-game-design.md`) : le moment le plus agaçant ? le moment préféré ? ce que tu voulais faire et ne pouvais pas ? avec une baguette magique, tu changerais quoi ? tu faisais quoi ? comment tu raconterais ce jeu à tes proches ?

**La courbe d'intérêt** (Schell, 🟡, `histoire-monde.md` section 1) : faire dessiner au joueur (ou à l'adulte qui l'a regardé) une ligne « intéressant / pas intéressant » au fil de la partie, puis la comparer à la courbe voulue (`jeu.md` partie 3). Un creux trop long : le couper ou offrir un raccourci (`histoire-monde.md` section 1).

## 3 bis. Faire passer un test à un joueur

Règles de Celia Hodent (🟡, pratique de métier ; fiche `livres/hodent-methodes-ethique.md`, section 1) :
- Avant : écrire **la question** du test (« trouve-t-il seul comment construire ? »). Un joueur qui **ne connaît pas** le jeu ; si possible pas un proche (il se force pour faire plaisir).
- Lui dire : **« C'est le jeu qu'on teste, pas toi. Tout ce qui te gêne nous aide. »** Sinon il cache ce qu'il ne comprend pas.
- Pendant : ne pas aider, ne pas réagir (ni rire, ni soupir, ni « bravo »). Lui demander de **dire à voix haute** ce qu'il pense ; s'il pose une question, ne pas répondre : « qu'en penses-tu ? » ; s'il s'arrête au milieu d'une phrase, redire ses derniers mots (ne pas la finir pour lui).
- **Noter ce qu'on voit, pas ce qu'on devine** : « reste 20 secondes sur le menu », pas « le menu est trop dur ».
- Grille d'observation du flow (Tordet et al., 2021, 🟡) : concentration de 0 à 4 (4 = absorbé, il parle au jeu), plaisir de 0 à 3 (« oui ! »), frustration de 0 à 3 (« non ! »). Validée sur des adultes (50 joueurs) ; avec un enfant, un repère, pas une mesure.
- Après : des **questions précises**, jamais « c'était clair ? » (presque tous disent oui, Hodent p180) : « à quoi sert ce bouton ? », « quel est ton but maintenant ? » ; jamais « tu l'achèterais ? » (on prévoit mal ce qu'on fera).
- Peu de joueurs : **corriger après chaque joueur**, le suivant teste la version corrigée (méthode RITE, Medlock et al., 2002).
- Le compte rendu : chaque problème, **sa cause** (quel pilier), une piste, sa gravité (bloquant, gênant, détail) ; et **ce qui marche**, à ne pas casser.
- Un résultat sur 3 joueurs est un **indice**, pas une preuve : le dire comme ça dans `jeu.md`.

Ce qu'ajoute Jesse Schell (🟡, ch. 28 ; fiche `livres/schell-ensemble-metier.md`, section 5) :
- **Tester tôt et souvent** : dès le papier ou l'écran gris (on critique plus franchement un jeu laid), au moins une fois par semaine pendant la construction.
- **Qui** : les proches veulent faire plaisir ; un joueur neuf voit ce qu'on ne voit plus, mais seulement des joueurs neufs = un jeu qui plaît la 1re fois et lasse ensuite : faire rejouer aussi quelqu'un qui le connaît.
- **Où** : chez le joueur, sur son appareil, dans ses vraies conditions (la classe, le soir).
- **Ce qu'on dit avant** : l'écrire, le même pour chaque joueur ; à force de l'améliorer, il devient l'aide du début du jeu.
- **Avoir des attentes écrites** (« il trouvera le bouton en 10 s ») pour **remarquer les surprises**, puis creuser chacune.
- **Regarder son visage**, pas l'écran.
- **La personne teste souvent son propre jeu** (Hodent préfère que le créateur ne soit pas face au joueur ; Schell l'accepte s'il reste neutre) : elle reste neutre, ou un autre adulte fait passer le test.
- Questions : seul à seul ; **lui donner la permission de critiquer** (« ça m'aide beaucoup si tu me dis ce qui ne va pas ») ; demander pendant le jeu plutôt que de tester sa mémoire après ; **ne pas lui demander la solution** (« plus dur, ce serait mieux ? ») mais ce qu'il a vécu (« il y a eu des moments ennuyeux ? ») ; demander **les 3** moments les moins aimés. Un questionnaire : peu de questions, des images, 5 cases avec un mot chacune plutôt qu'une note de 1 à 10.

**Jeu éducatif : a-t-il appris ?** Du plus faible au plus solide (Schell) : « on dirait que ça marche », quelques anecdotes, l'avis d'un expert (l'enseignant), un petit test avant / après, une étude. Écrire dans `jeu.md` le niveau atteint, sans l'enjoliver. Vérifier aussi **hors du jeu** (la même sorte de question sur papier, un autre jour) : ce qu'on apprend dans un jeu ne passe pas tout seul ailleurs (`apprendre.md`, sections 3 et 6).

## 4. La sortie de l'étape 7

La partie 7 de `jeu.md` : les couches passées, ce qu'elles ont trouvé, ce qui est corrigé, ce qui reste. Un problème de fond (ennui, boucle, but pas clair, on gagne sans le savoir) renvoie à l'étape 3a ou 3b, pas à une retouche du dessin.
