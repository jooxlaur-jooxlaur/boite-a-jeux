# Enrichir la boîte

Lu **seulement** pour ajouter quelque chose à la boîte (pas pour créer un jeu). Écrit le 12 décembre 2026.

## 1. Où ranger une nouvelle chose

Se demander **de quoi elle parle**, pas d'où elle vient (un même livre donne des idées pour plusieurs fichiers) :

| Elle parle de… | Fichier |
|---|---|
| la tête du joueur : motivation, attention, mémoire, émotions, idées reçues | `joueur.md` |
| le jeu lui-même : boucles, phases, choix, difficulté, ennui | `conception.md` |
| faire apprendre : la notion, ses étapes, les erreurs et leur retour, la science d'apprendre et de retenir, dys et TDAH | `apprendre.md` |
| les règles : verbes, but, hasard, équilibre, récompenses et punitions, énigmes | `mecaniques.md` |
| ce que le joueur gagne : points, niveaux, monnaie, objets | `economie.md` |
| le parcours du joueur : courbe d'intérêt, amener sans forcer, histoire, monde, personnages, lieux | `histoire-monde.md` |
| jouer ensemble : l'adulte à côté, à plusieurs, en groupe, sécurité | `ensemble.md` |
| travailler avec la personne (comprendre sa demande, proposer une idée) | `SKILL.md` section 1 (quelques lignes seulement) |
| un outil, un moteur de jeu (logiciel), du code, le hors ligne | `technique.md` |
| un moteur de **motivation** (Yu-kai Chou) | sa fiche `livres/yukai-chou-moteurs.md` ; la règle courte dans `joueur.md` ou `conception.md` |
| l'interface (gestes, informations, retours, modes), l'apparence, les images, les sons, les mouvements | `style.md` |
| construire, tester, vérifier | `verifier.md` |
| une technique de jeu toute prête (boss, série, boîte mystère…) | le catalogue de sa source dans `livres/` (avec la colonne « Fragile ») ; une ligne dans `conception.md` seulement si elle sert à presque tous les jeux |
| une erreur déjà faite, qui peut revenir dans un autre jeu | `lecons.md` |
| une grille, une méthode ou une étude citée | une fiche dans `grilles.md` et son lien dans `grilles-sources.md` (en plus du fichier où elle sert) |
| ce qu'il faut faire à chaque étape | `SKILL.md` (le sommaire : y toucher le moins possible) |

## 2. Les règles pour chaque ajout

1. **Vérifier d'abord** : la source ouverte ou trouvée par une vraie recherche. Sinon, elle va dans « À vérifier avant de s'en servir (⏳) » du fichier, jamais dans le reste.
2. **Le niveau de preuve** (🟢 🟡 ⚪ ❌ ❓ ⏳) et la **date** de vérification ; sa fiche dans `grilles.md`, son lien dans `grilles-sources.md`.
3. **Ce que ça change dans le jeu**, en une phrase (« Dans le jeu : … »). Une idée qui ne change rien à ce qu'on fait n'a pas sa place.
4. **Court** : un fichier ne dépasse pas environ 150 lignes (sauf `lecons.md`, dont on ne lit que les familles utiles : au-delà de 300 lignes, un fichier par famille). Au-delà, le couper en 2 fichiers par sujet, et ajouter le nouveau fichier au tableau de `SKILL.md` (section 0) avec l'étape où il se lit.
5. **Pas de doublon** : chercher le mot dans tous les fichiers avant d'écrire. Une idée vit à un seul endroit ; les autres fichiers renvoient vers elle.
6. **Une décision qui change** : corriger l'ancien texte partout, jamais 2 versions qui se contredisent.
7. **Jamais** de donnée de joueur (prénom, photo, copie d'élève), ni de mot de passe, ni de clé.
8. **Relire à froid** avant d'enregistrer : chiffre recompté par un outil, citation exacte, interprétation dite comme telle.

## 3. Une leçon (`lecons.md`)

- Seulement après une **vraie** erreur, qui (1) n'est pas déjà dans les listes d'experts, (2) peut revenir dans un autre jeu.
- Dans sa famille. 4 lignes : la situation (en gras, avec la date), le piège, la parade, le test qui l'attrape.

## 4. Un livre ou un cours (fiche de lecture)

- **Le livre ou le cours lui-même n'entre jamais dans la boîte** (droits d'auteur ; le dépôt est public), ni les notes qu'on en a prises. Ni copie, ni longs passages.
- Une fiche par livre : `livres/<auteur>-<titre-court>.md` : titre, auteur, édition, année ; puis les idées **dites avec ses propres mots**, chacune avec son numéro de page, de chapitre ou de leçon.
- Chaque idée utile est **rangée dans le bon fichier** (section 1), en une ou 2 lignes, avec un renvoi à la fiche (exemple, pour une fiche qui n'existe pas encore : « Hodent, p. 40 ; fiche : livres/hodent-gamers-brain.md »).
- **Avant de relire une source déjà lue** (Schell, Hodent, Yu-kai Chou, *Make It Stick*, Dehaene, Cymes et Olicard) : ouvrir `livres/couverture.md` (ce qui est déjà pris, où, et ce qui est laissé de côté avec la raison) ; on complète, on ne refait pas. Une nouvelle source = ses lignes dans ce fichier.
- Un livre n'est pas une étude : niveau 🟡 (pratique de pros) en général, sauf si l'auteur cite une étude qu'on a vérifiée.
- Un fichier protégé contre la copie (DRM) ne peut pas être lu ; ne jamais enlever la protection.

## 5. Après l'ajout

- Mettre à jour la date « Vérifié le » en tête du fichier touché.
- Si un fichier ou une étape change : mettre à jour le tableau de `SKILL.md` **et sa liste d'adresses** (une IA n'ouvre que les adresses écrites).

## 6. Chantier en cours (pour reprendre dans une autre conversation)

Demande de la personne (12 décembre 2026) : que **tous** les enseignements importants de Schell, Yu-kai Chou et Hodent soient dans la boîte, pour les **jeux** (pas les autres outils), rangés par sujet et branchés (`SKILL.md`). Fait en plusieurs passes ; chaque passe relit le texte du livre (la personne le renvoie : il n'est jamais dans le dépôt), écrit une fiche dans `livres/` avec les pages, range les règles dans le fichier d'étape, branche, vérifie.

| Passe | Contenu | Fichiers | État |
|---|---|---|---|
| 1 | Schell ch. 10-14 : tête du joueur, motivation, mécaniques, équilibre, énigmes | `livres/schell-mecaniques.md`, `mecaniques.md` | fait (12/12/2026) |
| 2 | Schell ch. 15-23 : interface, courbe d'intérêt, histoire, contrôle indirect, monde, personnages, espaces, esthétique | `livres/schell-histoire-monde.md`, `histoire-monde.md`, `style.md` section 0 (interface, esthétique) | fait (12/12/2026) |
| 3 | Schell ch. 24-35 : jouer à plusieurs, communauté, équipe, essais, technique, jeux qui transforment, responsabilité, client, présentation d'une idée (l'argent : laissé de côté, raison écrite dans la fiche, section 9) | `livres/schell-ensemble-metier.md`, `ensemble.md` ; travailler avec la personne dans `SKILL.md` section 1 ; essais dans `verifier.md` 3 bis ; technique, argent, responsabilité dans `technique.md`, `mecaniques.md` section 5, `joueur.md` section 4 | fait (12/12/2026) |
| 4 | Yu-kai Chou : les 8 moteurs un par un, quadrants, cultures | `livres/yukai-chou-moteurs.md` | fait (12/12/2026) : règles dans `conception.md` (sections 0, 2), `joueur.md` (sections 1, 4), `mecaniques.md` (5), `histoire-monde.md` (3), `ensemble.md` (3) |
| 5 | Yu-kai Chou : économie du jeu, études de cas | `livres/yukai-chou-economie-cas.md` et `economie.md` | fait (12/12/2026) : renvois dans `mecaniques.md` (5), `conception.md`, `ensemble.md` (5), `modele-jeu.md`, `SKILL.md` |
| 6 | Couverture (chaque chapitre ou leçon → où il est rangé, ou pourquoi il est laissé) pour les 3 auteurs ; Hodent ch. 1-13 relu si besoin ; test à froid avec 2 demandes de jeux | `livres/couverture.md` | fait (12/12/2026) : ajouts âge, lieu, filles-garçons (`joueur.md` 1), 7 piliers de Hodent (`style.md` 0), exemples L34 ; test à froid : section « Essai à froid » ci-dessous |

**Essai à froid** (12/12/2026) : 2 demandes suivies depuis `SKILL.md` comme une IA neuve. (1) « jeu de fractions sur tablette, élève de 6e dyscalculique, un adulte à côté » : chemin complet (joueur fragile, `economie.md` si étoiles, `ensemble.md`) ; manquait à l'étape 5 les états de chaque élément (piliers de Hodent) → ajoutés à `style.md` 0 et `modele-jeu.md`. (2) « jeu de plateforme pour un neveu de 8 ans » : l'âge, le lieu, filles-garçons manquaient à l'étape 1 → `joueur.md` 1 ; la sensation de manier (3C, coyote time) n'était que dans les fiches → `style.md` 0. À refaire après chaque grosse passe.

**Passe 7** (12/12/2026, demande de la personne : « les fichiers suffisent-ils pour des jeux qui font apprendre ? ») : `apprendre.md` (la notion demandée à l'adulte, découpage, recherche sur apprendre et retenir, erreurs, dys et TDAH, mesurer) ; 11 lignes dans `grilles.md`. Choix de la personne : tous les âges ; les règles de l'Atelier des angles sur l'erreur (aide en 3 temps, question ratée qui revient…) **pour le joueur fragile seulement** (`apprendre.md` section 4). Pas encore : retours de terrain de la personne (à ajouter s'ils viennent, notés « terrain »).

**Passe 8** (12/12/2026) : *Make It Stick* lu → `livres/brown-make-it-stick.md` ; règles dans `apprendre.md` (sections 1, 3, 4, 6) ; Dehaene (4 piliers, résumés publics), Éduscol, IREM, APMEP dans `apprendre.md` ; 4 lignes dans `grilles.md`. Erreurs typiques d'une notion précise (ex. les angles en 5e) : dans le dossier du jeu, pas dans la boîte.

**Passe 9** (12/12/2026) : *Apprendre !* (Dehaene) lu en entier → `livres/dehaene-apprendre.md` et `livres/dehaene-apprendre-2.md` (fiche coupée en 2 : plus de 150 lignes) ; règles dans `apprendre.md` (sections 2, 3, 4, 7), `ensemble.md` (section 2), `modele-jeu.md` (« Si éducatif ») ; 15 études revérifiées dans `grilles.md` ; `livres/couverture.md` section 5. Liens de `grilles.md` sortis dans `grilles-sources.md` (plus de 150 lignes).

**Passe 10** (12/12/2026) : *Mémoire : vous avez le pouvoir !* (Cymes et Olicard) lu en entier → `livres/cymes-olicard-memoire.md` et `livres/cymes-olicard-memoire-2.md` ; livre grand public (⚪ / 🟡) : 21 idées revérifiées (`grilles.md`, dont 3 corrigées : la mémoire de travail fait environ 4 paquets, pas 7 ; l'écriture à la main et l'« effet Google » ont donné peu ou rien quand on a refait les études) ; règles dans `apprendre.md` (sections 3, 5, 6, 7), `apprendre.md` section 2 (une langue), `joueur.md` (sections 1, 3 et 4 : moins de 2 ans, notifications, défilement sans fin), `conception.md` (« Ce qui fait revenir »), `ensemble.md` (sections 2 et 3 : raconter ensemble, écrans et tout-petits), `modele-jeu.md` (« Si éducatif ») ; `livres/couverture.md` section 6.

Règles de la passe : pages vérifiées sur le texte (le numéro de page d'un PDF est souvent en **bas** de page : le texte qui précède le numéro est sur cette page) ; une idée vit à un seul endroit ; chaque nouveau fichier entre dans le tableau de `SKILL.md` **et** sa liste d'adresses ; ce tableau se met à jour à la fin de chaque passe.

**Refonte du 13 décembre 2026** (demande de la personne : « je ne veux plus jamais qu'un de mes jeux tombe dans ces erreurs ») : le jeu des angles a pris 3 jours et 10 versions ; ses 9 erreurs vont dans `lecons.md` famille 0, en tête de `SKILL.md` (section 0) ; l'étape 3 commence par un **jouet jouable** (3a), puis le contenu nécessaire pour gagner (3b, test « le tricheur »), puis le jeu entier (3c) ; l'accord de la personne porte sur ce qu'elle a joué. Garder cet ordre : il est la leçon la plus chère de la boîte.
