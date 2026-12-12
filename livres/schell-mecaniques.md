# Fiche de lecture : Jesse Schell, *The Art of Game Design*, chapitres 10 à 14 (la tête du joueur, la motivation, les mécaniques, l'équilibre, les énigmes)

Source : 3e édition, CRC Press, 2019 ; lu sur l'exemplaire de la personne, **pas dans ce dépôt**. Tout est **dans mes mots**, avec la page du livre (pXX). Lu et résumé le 12 décembre 2026.
Niveau de preuve : 🟡 (livre de métier). Quand Schell cite une recherche, son niveau est dit à part (fiches dans `grilles.md`).
Les autres fiches Schell : `schell-art-of-game-design.md` (l'idée du livre, la méthode, les jeux qui transforment, la prudence) et `schell-lentilles.md` (les 116 lentilles). **Ce qu'il faut en faire dans un jeu** : `mecaniques.md` (étape 3).

## 1. L'expérience est dans la tête du joueur (chapitre 10, p139-152)

- Le joueur ne vit pas le jeu mais un **modèle** simplifié qu'il s'en fait (p141-144). Un jeu = un modèle « prédigéré », comme un dessin fait de traits : moins de travail pour le cerveau, donc reposant ; il entraîne à manier des modèles simples avant le monde réel (p143).
- **4 capacités** rendent le jeu possible : modéliser, se concentrer, se mettre à la place de l'autre, imaginer (p141).
- **Flow** (Csikszentmihalyi ; 🟢, `grilles.md`) : buts clairs ; pas de distraction (la tête **et** les mains occupées) ; retour immédiat ; défi continu, ni trop facile (ennui) ni trop dur (anxiété) (p145-147).
- **Monter en vagues plutôt qu'en ligne droite** : le défi monte, une récompense (souvent plus de pouvoir) rend la suite plus facile un moment, puis ça remonte : « tendre, relâcher » (p147-148).
- Le flow ne se voit pas en 10 minutes ; souvent le joueur se tait et répond mal si on lui parle. Guetter **le moment qui le fait sortir** du flow, et le corriger au prototype suivant (p149).
- **Imagination** : le joueur complète lui-même les détails ; tout l'art est de savoir quoi montrer et quoi laisser (p151-152). On s'attache à un personnage dessiné comme à une personne ; dans un jeu, on lui prête aussi ses décisions (p149-150).

## 2. La motivation (chapitre 11, p153-163)

- **Maslow** (p154-155) : Schell s'en sert pour expliquer la force du jeu à plusieurs (besoin d'appartenance, plus « bas » que l'estime de soi). ⚪ La hiérarchie stricte n'est pas soutenue par les études (`grilles.md`).
- **Autodétermination** (Deci et Ryan, 🟢) : se sentir capable, libre, relié (p155-156). Le jeu doit **tenir** cette promesse, pas seulement la faire : sinon le joueur part (p156).
- **Intrinsèque / extrinsèque n'est pas tout ou rien** : une échelle, de « pour être payé » à « pour le plaisir », en passant par « parce que je l'ai promis », « parce que c'est important », « parce que je suis comme ça » (p157). Une motivation peut **pousser sur une autre**, comme une vigne sur un treillage (p157).
- Des enfants récompensés pour dessiner arrêtent dès que la récompense s'arrête (p157-158) : ajouter points, badges et récompenses à une activité déjà aimée peut **vider** l'envie. (Schell simplifie l'étude ; le résultat et ses limites : `joueur.md` section 3, Deci et al. 1999 🟢.)
- **« J'ai envie » ou « je dois »** : chercher le plaisir et éviter la douleur sont **2 circuits** différents (p158). Un jeu qu'on gagne d'un seul bouton serait le pire jeu ; des impôts faits d'un bouton, un rêve (p158). Les jeux gratuits glissent du plaisir vers l'obligation (revenir à l'heure, sinon perdre) : « on ne les arrête pas, on divorce » (Sheri Graner Ray, p159). Grille 2 × 2 : interne / externe × chercher / éviter (p159).
- **Nouveauté** (p160-161) : la plus forte fait **penser autrement** (Portal) ; il faut un mélange de neuf et de connu ; la nouveauté seule ne retient pas.
- **Être jugé** (p162) : on ne déteste pas être jugé, seulement **injustement** ; un jeu est un juge objectif. (Pour un joueur fragile, ce jugement porte sur le geste, jamais sur la personne : `joueur.md`, section 2.)

## 3. Les mécaniques (chapitre 12, p165-210)

Ce qui reste quand on enlève décor, histoire et technique (p166). 7 familles :
- **Espace** (p167-172) : cases ou continu, combien de dimensions, zones reliées ; espaces emboîtés (la ville dans la carte). Le décor trompe : le Monopoly est une ligne de 40 cases en boucle.
- **Temps** (p172-174) : tour par tour ou en continu ; horloges et courses ; pause, accélérer, revenir en arrière. Une limite de temps peut irriter : s'en passer ? plusieurs petites manches ?
- **Objets, attributs, états** (p174-176) : **ce qui se comporte pareil se ressemble, ce qui se comporte autrement a l'air autre** (p175). Dessiner le diagramme des états ; trop d'états à suivre submerge.
- **Secrets** (p176-179) : qui sait quoi (tous, certains, un seul, le jeu seul, personne encore). Changer ce qui est caché change tout le jeu ; un secret qui se révèle = un moment fort.
- **Actions** (p179-183) : les verbes. Peu d'actions de base, beaucoup d'actions **stratégiques qui en émergent** (protéger, sacrifier). 5 graines d'émergence (p180-181) : plus de verbes (peu, mais qui interagissent) ; **un verbe qui agit sur beaucoup d'objets** ; **un but qu'on atteint de plusieurs façons** ; plusieurs pièces à diriger ; des effets de bord qui changent les contraintes. « Quelle action le joueur voudrait faire et ne peut pas ? » (p183).
- **Règles** (p184-190) : la mécanique la plus fondamentale. **« Comment le joueur apprendra-t-il à jouer ? » : réponse obligatoire** (p185). Peu de **modes**, toujours dire dans lequel on est ; **ne jamais rester si longtemps dans un sous-jeu qu'on oublie le jeu principal** (règle de Sid Meier, p186). Si les joueurs **croient** qu'on peut tricher, le jeu perd sa valeur (p187).
- **Le but** (p187-189) : la règle la plus importante. Bon but = **concret** (on sait le dire), **atteignable** (on croit pouvoir), **gratifiant** (et on le sait avant). Buts proches et lointains. Les règles s'écrivent à la fin, en essayant ; **noter chaque trou de règle vu pendant les essais** (p190).
- **Compétences** (p190-193) : physiques, mentales, sociales. **Compétence réelle** (celle du joueur) ≠ **compétence virtuelle** (celle du personnage, qui monte même si le joueur ne progresse pas) : sensation de puissance, mais creuse si elle remplace l'autre. Piège : un jeu « de réflexes » qui est en fait « par cœur » (p192).
- **Hasard** (p193-210) : la surprise fait plaisir, mais l'intuition des probabilités se trompe (4 lancers pour obtenir un 6 : 51,8 % de chances, pas 67 % ; p194 et p199). 10 règles de calcul (p195-203), dont : additionner 2 dés donne une **courbe en cloche** (beaucoup de 7, un seul 12) ; simuler des milliers de parties ; demander à quelqu'un qui sait. **Espérance** = la valeur moyenne d'un choix ; compter la valeur **réelle** (40 dégâts contre 15 points de vie = 15) (p203-205). **Chance ressentie ≠ chance réelle** : après 3 échecs, « ça ne marche jamais » (p205). On craint plus de perdre qu'on n'aime gagner (Kahneman et Tversky, 🟢) ; certains jeux gratuits en profitent : payer pour ne pas perdre son butin (p205-206). Lentille 36 : le hasard donne-t-il de l'excitation ou de l'**impuissance** ? (p209).

## 4. L'équilibre (chapitre 13, p211-250)

Équilibrer = ajuster jusqu'à l'expérience voulue ; Schell compte **la moitié du temps de création** (p216). Les 12 sortes :
1. **Équité** (p212-218) : symétrique (un petit avantage, comme jouer en premier, va au moins fort) ou asymétrique (pour égaliser des niveaux différents : handicap au golf). Une valeur par caractéristique, puis **tester** et corriger le modèle.
2. **Défi et réussite** (p217-220) : plus dur après chaque réussite ; passer vite les parties faciles si l'on est fort ; **couches de défi** (réussir pour passer, mieux réussir pour les forts) ; aider ceux qui sont derrière. « Quel pourcentage doit finir ? » ; **quelques réussites tôt** donnent confiance (p219).
3. **Des choix qui comptent** (p220-222) : un choix change la suite. **Stratégie dominante** = une façon toujours meilleure : le jeu est « résolu ». Plus de choix que d'envies = débordé ; moins = frustré ; autant = libre (Mateas, p221).
   - **Triangularité** (p222-225) : choisir entre petit risque / petit gain et gros risque / gros gain ; Schell estime que 8 prototypes « pas amusants » sur 10 en manquent (p222). Le gain doit suivre le risque (2 fois plus risqué = 2 fois plus de points).
4. **Adresse et hasard** (p225-226) : alterner (on tire les cartes au hasard, on les joue avec adresse). Ennuyeux ? un peu de hasard ; trop aléatoire ? plus d'adresse.
5. **Tête et mains** (p226-227) : alterner les moments ; **annoncer clairement le dosage** (un jeu qui a l'air d'action et demande de réfléchir déçoit tout le monde, p226).
6. **Contre ou ensemble** (p227-230) : jouer ensemble permet de voir, sans risque, comment les autres réagissent. Coopération : des tâches **impossibles seul**, des rôles différents, qui obligent à se parler (lentille 44).
7. **Court ou long** (p230-231) : la fin du jeu règle sa durée. Des débutants ne peuvent pas perdre pendant les 90 premières secondes (Spy Hunter, p231).
8. **Récompenses** (p231-234) : félicitations, points, jeu prolongé, **une porte vers un lieu nouveau**, spectacle, s'exprimer (déco, tenues), pouvoirs, ressources, statut, tout finir. Les mêler, et le plus de sortes possible. On s'habitue : les faire grandir au fil du jeu. **Une récompense variable retient plus qu'une fixe** (🟢 chez l'animal ; c'est aussi la mécanique des machines à sous : `grilles.md`). **Une récompense qu'on ne comprend pas ne vaut rien** (p234).
9. **Punitions** (p234-237) : elles donnent du prix à ce qu'on a et du sel au risque. Sortes : honte, perte de points (rare : elle dévalue les points gagnés), vie perdue, fin, **retour en arrière** (placer les points de sauvegarde : sensé, pas injuste), pouvoir perdu (seulement pour un temps), ressources perdues (p235). **Récompenser marche mieux que punir** : la faim, corvée punie, devenue un petit bonus (p236). **Toute punition doit être comprise et évitable** ; sinon « injuste », et le joueur arrête (p236-237). Effacer 100 heures de jeu : les joueurs éteignaient l'ordinateur pour y échapper (p237).
10. **Liberté et parcours guidé** (p238) : enlever les décisions ennuyeuses ; guider là où tous veulent aller de toute façon (personne ne le remarque).
11. **Simple et complexe** (p238-242) : complexité **innée** (des règles pleines de « sauf », « à moins que », « même si ») ou **émergente** (des règles simples qui créent des situations sans fin, comme au go). Équilibre **naturel** : « moins ils sont, plus ils vont vite » rend la fin plus dure sans règle en plus (p240). **Élégance** = compter les rôles d'un élément (les pastilles de Pac-Man en ont 5) ; demander « que faut-il **enlever** ? » (p241). Mais un défaut aimé donne du **caractère** (p242).
12. **Détail et imagination** (p243-245) : ne détailler que ce qu'on fait bien (une voix de synthèse sonne robot ; un sous-titre laisse imaginer une voix) ; donner les détails qui aident à comprendre (le cavalier des échecs est un cheval : il saute) ; un gros plan au début, et le joueur garde l'image (« effet jumelles »).

**Méthodes** (p245-247) : énoncer le problème avant de corriger ; **doubler ou diviser par 2** une valeur plutôt que changer de 10 % (Sid Meier, via Brian Reynolds) ; deviner un nombre exact pour entraîner son intuition ; **écrire son modèle** et le corriger ; **prévoir de régler** (valeurs faciles à changer, même pendant le jeu) ; laisser le joueur tout régler échoue souvent (il veut le défi **et** gagner facilement ; un million de vies ennuie), sauf des niveaux de difficulté.
**Économie** (p247-249) : 2 choix, **comment je gagne** l'argent du jeu, **comment je le dépense** (« argent » = tout ce qui s'échange, même des points de compétence). La boucle gagner / dépenser fait avancer « comme marcher sur 2 jambes » (p248). La vérifier avec les 9 premières sortes d'équilibre (acheter un objet qui rend tout trop facile ? gagner trop lentement ?). Une monnaie, ou plusieurs ?
**Difficulté qui s'adapte toute seule** (p249) : 3 problèmes : le monde semble moins vrai ; on peut jouer mal exprès pour se faciliter la suite ; on prive de progresser (des ennemis affaiblis après des échecs ont vexé des joueurs). Pas impossible, mais pas simple.
Lentille 53, la dernière question : « mon jeu donne-t-il la bonne sensation ? » (p250).

## 5. Les énigmes (chapitre 14, p251-265)

- Une énigme = ce qui fait **s'arrêter et réfléchir** ; « un jeu avec une stratégie dominante » : une fois trouvée, on ne rejoue plus (p252-253).
- Les bonnes énigmes sont **dans le monde** du jeu (le but de l'énigme = le but du personnage), pas plaquées au milieu (p254).
- Les 10 principes (p255-264) :
  1. **But compris d'un coup d'œil** (un jouet génial aux buts flous s'est mal vendu, p256).
  2. **Facile de commencer** : « pour faire une bonne énigme, fais d'abord un bon jouet » (Scott Kim, p257).
  3. **Progrès visible** : une devinette est un mur ; une énigme laisse s'approcher pas à pas (« 20 questions » transforme une devinette en énigme) (p258). Schell cite une recherche : le progrès visible est le 1er moteur de l'humeur au travail (sans la nommer ; c'est Amabile et Kramer, 🟡, `grilles.md`).
  4. **On sent que c'est faisable** (le Rubik's Cube est vendu résolu : on le mélange soi-même, p259).
  5. **Difficulté qui monte doucement** ; laisser le joueur choisir l'ordre (mots croisés : on commence par les plus faciles) (p259-260).
  6. **Plusieurs défis en parallèle** : on se repose de l'un en faisant l'autre ; pas de goulot où tout bloque (p260-261).
  7. **Pyramide** : des petites énigmes qui donnent des indices pour une grande (p261-262).
  8. **Des indices**, de plus en plus clairs (p263).
  9. **Donner la réponse** si le joueur est vraiment bloqué : le « ah ! » vient aussi en la voyant (p263-264).
  10. Les énigmes **à déclic** (on voit ou on ne voit pas) : rien entre les deux, et de la honte si l'on échoue ; avec parcimonie (p264).

## 6. Prudence pour un joueur fragile (choix de la boîte, pas de Schell)

- **Honte, perte de points, retour loin en arrière, pouvoir perdu** : jamais (`joueur.md`, section 2). Seulement des échecs **dans** le jeu, courts, compris et évitables.
- **Récompense variable, peur de perdre, triangularité** : du sel, pas la base ; jamais avec de l'argent réel, jamais un hasard qui fait perdre ce qu'on a gagné (pièges : `hodent-methodes-ethique.md`, section 4).
- **Énigmes** : toujours les principes 8 et 9 (indices, réponse) ; pas de déclic seul.
- **Difficulté qui s'adapte** : Schell met en garde ; pour un élève, adapter l'**aide** à la vue de tous (le joueur choisit, ou l'aide s'efface quand il réussit) plutôt qu'affaiblir les obstacles en cachette.
