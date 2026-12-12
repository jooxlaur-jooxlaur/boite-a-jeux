# Fiche de lecture : Celia Hodent, *The Gamer's Brain* (tester, chiffres, stratégie, éthique)

Source et niveau de preuve : voir `hodent-gamers-brain.md` (2e édition, 2026 ; lu sur l'exemplaire de la personne, **pas dans ce dépôt** ; dans mes mots, pXX = page du livre). Chapitres 14 à 17. Résumé le 12 décembre 2026.
Ce qu'elle tire de son métier = 🟡. Les études qu'elle cite sont nommées ici ; leur ligne est dans `grilles.md` quand un fichier de la boîte s'en sert ; sinon : citées par Hodent, pas revérifiées par la boîte.
Son 2e livre (*What UX Is Really About*) redit ces chapitres plus court ; ce qu'il ajoute : `hodent-what-ux.md`.

## 1. Tester avec des joueurs (ch. 14, p199-214)

**L'esprit** (p199-202)
- Partir d'une **hypothèse** qu'on peut contredire (« ceux qui apprennent en faisant meurent moins la 1re heure que ceux qui lisent le tutoriel »), pas d'une envie de prouver qu'on a raison (p200).
- **Piège de la cause cachée** (p200-201) : ceux qui apprennent en faisant avancent plus lentement, donc croisent moins d'ennemis, donc meurent moins. Ce n'est peut-être pas l'apprentissage qui joue.
- Recherche « **assez bonne** » (Livingston 2016, p202) : un studio n'a ni le temps ni les joueurs d'une étude publiée. Décider avec 80 % de confiance vaut mieux que décider sans donnée, à condition de **le dire**.

**Les règles d'un test** (p203-204)
- Des joueurs **comme le public visé** ; jamais les créateurs face à eux ; chacun seul (il ne voit pas les autres jouer).
- **Dire au joueur que c'est le jeu qu'on teste, pas lui** ; que chaque gêne, même petite, aidera ; et que celui qui l'observe n'a pas fait le jeu (il peut tout dire sans le vexer). Sinon il cache ce qu'il n'a pas compris pour ne pas paraître nul.
- Les observateurs restent **neutres** : pas de rire, de soupir, de « bravo » quand il réussit.
- **Noter ce qu'on voit, pas ce qu'on devine** : « est resté longtemps sur l'écran du nom », pas « l'écran du nom est trop dur » (il réfléchissait peut-être à un nom drôle).
- Les créateurs attendent le compte rendu avant de conclure (biais de confirmation).

**Les méthodes** (p204-212)

| Méthode | Pour quoi | Combien de joueurs (p) |
|---|---|---|
| **Analyse de tâche** | Une action précise (viser, construire un paquet de cartes ; avant de coder, des cartes en papier à trier) ; on mesure le temps, les erreurs ; salle d'essai vide (« gym level ») | Au moins 15 conseillés, seul à seul (p205) |
| **Test d'utilisabilité** | Une partie du jeu ; ce qui manque peut être **sur papier** | ~6, ensemble (p205) |
| **Penser à voix haute** | Ce qu'il comprend en voyant l'écran. Dire « il n'y a pas de mauvaise façon » ; il peut poser ses questions, on n'y répond pas : « qu'en penses-tu ? » ; s'il s'arrête au milieu d'une phrase, **redire ses derniers mots** (ne pas la finir pour lui). Parler aide à réussir : noter **le temps**, pas la réussite | ~6, seul à seul (p205-206) |
| **Partie complète** | L'envie de jouer sur la durée, où il lâche | Le plus possible, plusieurs jours (p206) |
| **Essai par l'équipe** | Ce n'est pas un test : une « revue de conception interne » (Fullerton) | (p206) |
| **RITE** (Medlock et al. 2002) | On corrige **après chaque joueur**, le suivant teste la version corrigée | Peu ; entre collègues = plus biaisé (p211-212) |
| **Évaluation par expert** | Les heuristiques, sans joueur ; ne remplace pas un test | (p211) |

- **Outils** (p208-209) : une **fiche d'observation** préparée d'après le but du test ; enregistrer l'écran et le visage (OBS, libre) ; suivi du regard (**regarder n'est pas voir** : l'œil passe sur un objet sans que l'attention le prenne) ; capteurs du corps : peu utiles. **Groupes de discussion** : à éviter sans chercheur très entraîné (pression du groupe, p209).
- **Questionnaires** (p210-211) : l'introspection trompe. Questions **précises** : les 3 choses aimées et les 3 détestées, et pourquoi ; « comment le décrirais-tu à un ami ? » ; **questions de connaissance** (« à quoi sert cet élément ? », sur une capture d'écran). Une question à la fois, jamais orientée, échelle de 1 à 7 (ou 1 à 5). Questionnaires déjà prêts : PXI, FSS, GEQ, IEQ, PENS (payant) ; les 3 derniers mesurent à peu près la même chose (Denisova et al. 2016). Court, avec une barre de progression.
- **Compte rendu** (p209-210) : chaque problème = ce qui s'est passé, **sa cause** (quel pilier, `hodent-utilisabilite.md`), des pistes (pas des ordres), sa **gravité** (bloquant, moyen, faible ; plus grave s'il touche le cœur du jeu). Dire aussi **ce qui marche**. Fêter les corrections.
- **Personas** (Cooper 2004, p212) : un joueur type inventé d'après des **vraies observations**, pour garder en tête pour qui on fait. Pièges : en faire un cliché ; le réutiliser d'un jeu à l'autre (Goodwin 2009) ; prendre un « type de joueur » pour un persona. Un « anti-persona » dit pour qui on ne fait pas.
- **Tester soi-même** (p213) : avec des **inconnus**, pas amis ni famille : ils t'apprécient, donc ils font plus d'efforts pour comprendre et critiquent moins.

## 2. Les chiffres du jeu en ligne (ch. 15, p215-224)

- Les **données disent ce qui se passe, pas pourquoi** ; le test avec des joueurs dit pourquoi, pas combien. Les deux ensemble (p220).
- Pièges (p216-219) :
  - échantillon pas représentatif (les premiers testeurs sont des passionnés) ;
  - 2 moyennes égales cachent des écarts différents ;
  - **lien ≠ cause** (ceux qui règlent longtemps leur arme meurent moins : ce sont peut-être juste les meilleurs) ;
  - **une donnée fausse est pire que pas de donnée** (un abandon jamais enregistré gonfle le taux de réussite) ;
  - pas de groupe à comparer ;
  - **biais du survivant** (seuls ceux qui sont restés répondent au questionnaire) ;
  - **prophétie qui se réalise** (on fait le jeu pour un public, l'autre ne vient pas, « on avait raison ») ;
  - biais de confirmation.
- **Effet leurre** (Ariely 2008, p219) : une 3e offre que personne ne prend fait choisir la plus chère. Le retirer « parce que personne ne le prend » change les choix ; s'en servir exprès est **contraire à l'éthique**.
- **Éclairé par les données, pas mené par elles** (p219-220) : écrire ses **hypothèses avant** de collecter (« celui qui perd son 1er match revient moins »), puis seulement mesurer ce qui y répond (p221).
- Exemple (p223) : une classe de personnages choisie par tous semblait trop forte ; en réalité les autres manquaient de signes visuels et sonores. Les chiffres seuls auraient fait corriger la mauvaise chose.

## 3. Mettre l'UX dans un projet (ch. 16, p225-233)

- **Plus un problème est vu tôt, moins il coûte** (p225). Tester à chaque étape : idée → papier → prototype → jeu complet → en ligne (p227-229).
- **Compte rendu court** pour une équipe pressée : le gros rapport, puis les **5 problèmes urgents** (p226).
- **Zoom avant, zoom arrière** (Guesdon, p228) : savoir passer vite du pourquoi (la vision) au comment (les systèmes) au quoi (la liste des tâches). Une grande affiche du jeu entier aide l'équipe à garder le tout en tête (p227).
- **Toujours demander « pourquoi le joueur s'en soucierait ? »** avant d'ajouter une fonction (p232).
- Maturité d'une équipe (modèle Keikendo, Carraro 2014, p229-231) : sans le vouloir → « on est comme nos joueurs » → un expert seul → plusieurs rôles → l'UX au même rang que le reste. Avancer par **petites victoires**, pas en « police de l'utilisabilité » (p231).

## 4. Éthique (ch. 17, p235-249)

- **Un dessin n'est jamais neutre** : il pousse toujours vers quelque chose (Thaler et Sunstein 2008). Ce qui compte : **l'intention et l'effet** (p235, p238).
- **4 cas** (p239) :
  - **piège** (« dark pattern », Brignull) : tromper au profit de l'entreprise ;
  - **coup de pouce** (« nudge ») : pousser vers ce qui est bon pour la personne ou pour tous ;
  - **mauvaise UX** : gêne non voulue. **Si on la voit et qu'on ne la corrige pas, elle devient un piège** ;
  - **bonne UX** : gagnant-gagnant.
- Exemples (p238-239) : dans *World of Warcraft*, taper « DELETE » pour effacer son personnage = éviter une erreur (bonne UX) ; **si** le personnage **pleurait** pendant qu'on l'efface, ce serait culpabiliser (piège ; exemple imaginé par Hodent). La culpabilité au service d'une œuvre (le jeu de plateau *Train*, B. Romero) n'est pas un piège.
- **Biais du statu quo** (p237) : presque personne ne change un réglage par défaut. Case à cocher pour **recevoir** (on choisit) = respect ; case à cocher pour **ne pas recevoir** = piège.
- **Règle simple** (p241) : la pression sert-elle **le jeu**, et le joueur la connaît-il ? (perdre ses âmes dans *Dark Souls* : oui, et le joueur le sait). Ou sert-elle **à faire payer ou revenir** ? Alors c'est un piège.
- **Pièges à refuser, surtout pour les moins de 18 ans** (p241) :
  - culpabiliser celui qui veut arrêter ou ne pas acheter ;
  - faire perdre ce qu'il a gagné s'il ne paie pas ;
  - la peur de rater (objet d'une saison qui ne reviendra « jamais ») ;
  - **punir l'absence** (série de jours qui se casse) ;
  - payer pour gagner, sans le dire avant ;
  - payer pour sauter l'attente ou la corvée ;
  - les **coffres au hasard** payants ;
  - la partie suivante qui se lance seule.
- Catégories de pièges dans les jeux (Zagal et al. 2013, p239) : temps (corvée, rendez-vous pour arroser ses plantes), argent, liens sociaux (parrainage, le jeu qui écrit aux amis au nom du joueur), biais (rareté inventée). Les joueurs citent aussi la monnaie du jeu qui cache le vrai prix (Petrovskaya et Zendle 2022, p240).
- Le cerveau de l'enfant contrôle moins ses envies : le cortex préfrontal mûrit jusque vers 25 ans (p244). D'où : **encourager les pauses** (dans *World of Warcraft*, celui qui revient après une pause gagne plus d'expérience pendant un temps, p245) ; rejouer = un **choix**, jamais par défaut.
- **Coffres au hasard** : liés au jeu d'argent problématique (Zendle et Cairns 2018 ; Xiao et al. 2021, p240, p245). Réglementés dans quelques pays (Belgique).
- **« Addiction » aux jeux** (p242-244) : seul le **jeu d'argent** est une addiction reconnue sans produit (DSM-5) ; le « trouble du jeu vidéo » (CIM-11 de l'OMS, 2019) reste **débattu** ; jouer beaucoup est souvent une façon de faire face à autre chose (anxiété, dépression ; Plante et al. 2019). Dopamine : jouer l'augmente d'environ 100 % (Koepp et al. 1998), manger 150 à 300 %, une drogue (méthamphétamine) plus de 1 000 %. « Shoot de dopamine » = du **neuro-charabia**. Rester vigilant quand même, et consulter si le jeu abîme le sommeil, l'école, les amis.
- **Violence** (p245) : pas de lien établi entre jeux violents et agressivité des ados (Przybylski et Weinstein 2019 ; Ferguson et Olson 2013). Mais un jeu dit ce qu'il **récompense** : s'il récompense le mal sans permettre le bien, c'est un choix (Sicart 2009, p246).
- Amendes réelles (p235-236) : FTC contre Epic Games, environ un demi-milliard de dollars (2023 ; données d'enfants, pièges d'achat) ; Amazon, 2,5 milliards (2025 ; abonnement Prime caché derrière le gros bouton).
- **Pour un code de conduite** (p247-249) : inclusif et accessible ; aucun piège ; **respecter le temps, l'argent et le bien-être** ; protéger des comportements toxiques ; règles bien plus strictes s'il y a des enfants ; dire quand on utilise une IA générative.

## 5. Pour la boîte (choix de la boîte, pas de Hodent)

- Les **règles du test** (« c'est le jeu qu'on teste », noter ce qu'on voit, neutralité, inconnus) et la **fiche d'observation** vont dans `verifier.md`.
- Avant de mesurer : **une hypothèse écrite** ; un résultat sur 3 essais se dit « indice », pas « preuve » (`ajouter.md`).
- La **liste des pièges** est une ligne rouge de la boîte, en germe dans `joueur.md` (section 3, « Joueur fragile ou enfant ») ; ici, la liste complète, les raisons et des exemples.
