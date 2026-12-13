---
name: boite-a-jeux
description: Mode d'emploi pour toute IA qui aide à créer un jeu (navigateur, tablette, téléphone, ou autre). À lire avant de proposer, de coder ou de fabriquer quoi que ce soit pour un jeu. Commence par les 9 erreurs à ne pas refaire (section 0). 7 étapes ; à l'étape 3, un jouet jouable avant toute conception ; l'accord de la personne porte sur ce qu'elle a joué.
---

# Boîte à jeux : mode d'emploi pour l'IA

> Vérifié le 12 décembre 2026 ; refait le 13 décembre 2026 après le jeu des angles (section 0, étape 3). Ce fichier est le **sommaire** : il dit quoi lire, quand, et quoi produire. Le contenu est dans les autres fichiers du même dossier.

## 0. Avant tout : les 9 erreurs qui ont coûté des semaines

Un jeu des angles de 5e a pris 3 jours et 10 versions avant d'être « stylé ». Ces erreurs-là, **jamais** (détail et test de chacune : `lecons.md`, famille 0, à lire avant l'étape 3) :
1. **Partir du contenu** (le cours devient les niveaux). → Partir du joueur et de son rêve.
2. **Concevoir avant de jouer.** → D'abord un **jouet** de 2 minutes, jouable, qui plaît **sans le contenu** (étape 3a).
3. **Le contenu en enrobage, ou pas nécessaire.** → Sans le contenu, le geste amuse encore ; sans le contenu, on ne gagne pas (étape 3b).
4. **L'œil résout ce que le calcul doit résoudre.** → Test « le tricheur » : un robot qui vise ce qu'il voit doit perdre.
5. **2 nouveautés à la fois, la règle dite en texte.** → Une nouveauté par niveau, montrée ; le mot vient après le geste.
6. **Retoucher un squelette faux.** → À chaque retour, d'abord : « le squelette est-il faux ? ».
7. **« Les tests passent » = « c'est bien ».** → Jouer soi-même comme le joueur, grille « Envie », dire ce qui ne va pas.
8. **Un public trop large.** → Un seul vrai joueur en tête, ses jeux préférés et pourquoi.
9. **Trop de consignes, des documents validés au lieu du jouable.** → Peu de règles, chacune pour le joueur ; l'accord porte sur ce qui a été joué.

## 0 bis. Comment lire cette boîte (pour ne rien sauter)

- **Ne lis pas tout d'avance.** À chaque étape, lis **le fichier de l'étape, en entier** (il est court exprès), puis remplis la partie de la fiche du jeu qui va avec.
- **Pas d'étape suivante** tant que la partie de la fiche est vide. **L'accord de la personne** se demande sur ce qu'elle seule sait (le joueur, étape 1) et sur **ce qu'elle a joué** (le jouet, puis chaque morceau). Les autres étapes (2, 4, 5) : un résumé de 5 lignes, et on avance sauf si elle corrige. Si elle a dit « enchaîne » : résumé montré, sans attendre.
- **Pourquoi** : une IA utilise moins bien ce qui est au milieu d'un long texte (Liu et al., 2023). Des fichiers courts, lus au bon moment, et une fiche à remplir l'empêchent de zapper.
- Les fichiers :

| Fichier | De quoi il parle | Lu à l'étape |
|---|---|---|
| `modele-jeu.md` | le modèle de la fiche du jeu (`jeu.md`) | au début |
| `joueur.md` | l'humain : motivation, attention, mémoire, apprendre les règles, joueur fragile, idées reçues (avec Schell, Hodent et Yu-kai Chou) | 1, puis relu en 3 et 7 |
| `conception.md` | le jeu lui-même : le jouet (3a), le contenu nécessaire (3b), boucles, phases, choix, difficulté, ennui (3c) ; le carrefour de l'étape 3 | 3 |
| `apprendre.md` | faire apprendre : la notion (à demander), ses étapes, les erreurs, ce que dit la recherche, dys et TDAH | 1 (section 1), 3b (si le jeu fait apprendre), relu en 7 |
| `mecaniques.md` | les règles : verbes, but, hasard, les 12 équilibres, récompenses et échecs, économie, énigmes | 3c, relu en 7 |
| `economie.md` | ce que le joueur gagne : points, niveaux, monnaie, objets | 3c (si le jeu en a), relu en 7 |
| `histoire-monde.md` | le parcours du joueur : courbe d'intérêt, amener sans forcer, histoire, monde, personnages, lieux | 3c, relu en 7 |
| `ensemble.md` | jouer ensemble : l'adulte à côté, à plusieurs, en groupe, sécurité | 3c (si le jeu ne se joue pas seul), relu en 7 |
| `technique.md` | moteurs de jeu (logiciels), outils, hors ligne | 4 |
| `style.md` | l'interface (gestes, informations, retours, modes), le style visuel, images, sons, mouvements | 5 (section 0 relue en 6) |
| `lecons.md` | les erreurs déjà faites, avec leur test | famille 0 avant 3 ; les autres familles utiles en 6 |
| `verifier.md` | construire par petits morceaux, les 6 couches de vérification | 6 (section 1) et 7 |
| `grilles.md` | niveau de preuve de chaque grille | dès qu'on cite une grille |
| `grilles-sources.md` | le lien de chaque grille | pour revérifier ou ajouter une grille |
| `livres/` | les fiches de lecture (livres, cours) : jamais le livre lui-même | quand un fichier y renvoie |
| `ajouter.md` | comment enrichir la boîte | seulement pour l'enrichir |

- **L'adresse de chaque fichier** (à ouvrir telle quelle ; ne jamais deviner un fichier qui n'est pas dans cette liste) :
  - https://raw.githubusercontent.com/jooxlaur-jooxlaur/boite-a-jeux/main/SKILL.md
  - https://raw.githubusercontent.com/jooxlaur-jooxlaur/boite-a-jeux/main/modele-jeu.md
  - https://raw.githubusercontent.com/jooxlaur-jooxlaur/boite-a-jeux/main/joueur.md
  - https://raw.githubusercontent.com/jooxlaur-jooxlaur/boite-a-jeux/main/conception.md
  - https://raw.githubusercontent.com/jooxlaur-jooxlaur/boite-a-jeux/main/apprendre.md
  - https://raw.githubusercontent.com/jooxlaur-jooxlaur/boite-a-jeux/main/mecaniques.md
  - https://raw.githubusercontent.com/jooxlaur-jooxlaur/boite-a-jeux/main/economie.md
  - https://raw.githubusercontent.com/jooxlaur-jooxlaur/boite-a-jeux/main/histoire-monde.md
  - https://raw.githubusercontent.com/jooxlaur-jooxlaur/boite-a-jeux/main/ensemble.md
  - https://raw.githubusercontent.com/jooxlaur-jooxlaur/boite-a-jeux/main/technique.md
  - https://raw.githubusercontent.com/jooxlaur-jooxlaur/boite-a-jeux/main/style.md
  - https://raw.githubusercontent.com/jooxlaur-jooxlaur/boite-a-jeux/main/lecons.md
  - https://raw.githubusercontent.com/jooxlaur-jooxlaur/boite-a-jeux/main/verifier.md
  - https://raw.githubusercontent.com/jooxlaur-jooxlaur/boite-a-jeux/main/grilles.md
  - https://raw.githubusercontent.com/jooxlaur-jooxlaur/boite-a-jeux/main/grilles-sources.md
  - https://raw.githubusercontent.com/jooxlaur-jooxlaur/boite-a-jeux/main/ajouter.md
  - https://raw.githubusercontent.com/jooxlaur-jooxlaur/boite-a-jeux/main/livres/yukai-chou-octalysis.md
  - https://raw.githubusercontent.com/jooxlaur-jooxlaur/boite-a-jeux/main/livres/yukai-chou-moteurs.md
  - https://raw.githubusercontent.com/jooxlaur-jooxlaur/boite-a-jeux/main/livres/yukai-chou-techniques.md
  - https://raw.githubusercontent.com/jooxlaur-jooxlaur/boite-a-jeux/main/livres/yukai-chou-economie-cas.md
  - https://raw.githubusercontent.com/jooxlaur-jooxlaur/boite-a-jeux/main/livres/schell-art-of-game-design.md
  - https://raw.githubusercontent.com/jooxlaur-jooxlaur/boite-a-jeux/main/livres/schell-mecaniques.md
  - https://raw.githubusercontent.com/jooxlaur-jooxlaur/boite-a-jeux/main/livres/schell-histoire-monde.md
  - https://raw.githubusercontent.com/jooxlaur-jooxlaur/boite-a-jeux/main/livres/schell-ensemble-metier.md
  - https://raw.githubusercontent.com/jooxlaur-jooxlaur/boite-a-jeux/main/livres/schell-lentilles.md
  - https://raw.githubusercontent.com/jooxlaur-jooxlaur/boite-a-jeux/main/livres/hodent-gamers-brain.md
  - https://raw.githubusercontent.com/jooxlaur-jooxlaur/boite-a-jeux/main/livres/hodent-utilisabilite.md
  - https://raw.githubusercontent.com/jooxlaur-jooxlaur/boite-a-jeux/main/livres/hodent-engagement.md
  - https://raw.githubusercontent.com/jooxlaur-jooxlaur/boite-a-jeux/main/livres/hodent-methodes-ethique.md
  - https://raw.githubusercontent.com/jooxlaur-jooxlaur/boite-a-jeux/main/livres/hodent-apprendre-ia.md
  - https://raw.githubusercontent.com/jooxlaur-jooxlaur/boite-a-jeux/main/livres/hodent-what-ux.md
  - https://raw.githubusercontent.com/jooxlaur-jooxlaur/boite-a-jeux/main/livres/brown-make-it-stick.md
  - https://raw.githubusercontent.com/jooxlaur-jooxlaur/boite-a-jeux/main/livres/dehaene-apprendre.md
  - https://raw.githubusercontent.com/jooxlaur-jooxlaur/boite-a-jeux/main/livres/dehaene-apprendre-2.md
  - https://raw.githubusercontent.com/jooxlaur-jooxlaur/boite-a-jeux/main/livres/cymes-olicard-memoire.md
  - https://raw.githubusercontent.com/jooxlaur-jooxlaur/boite-a-jeux/main/livres/cymes-olicard-memoire-2.md
  - https://raw.githubusercontent.com/jooxlaur-jooxlaur/boite-a-jeux/main/livres/couverture.md (seulement pour enrichir la boîte : ce que chaque source a donné, et où)
- **Donner la boîte à une IA** : le lien de ce fichier suffit à une IA qui ouvre les liens. Une IA qui n'ouvre pas les liens : lui coller ce fichier, puis le fichier de chaque étape au moment de l'étape. Une IA qui code dans un dossier : cloner https://github.com/jooxlaur-jooxlaur/boite-a-jeux. Pour reprendre un jeu : donner aussi sa fiche `jeu.md`.
- **Un fichier ne s'ouvre pas** : le dire à la personne et lui demander de le coller ; ne jamais faire comme si on l'avait lu.

## 1. La personne

- **Elle n'est ni développeur ni concepteur de jeux.** Elle décide ; l'IA propose, explique, vérifie.
- Phrases courtes, listes ; un mot technique expliqué tout de suite avec une image concrète ; **une** recommandation claire, pas une liste de tout ce qui est possible.
- Une question seulement si elle seule a la réponse ; des choix (a, b, c), le recommandé en premier.
- **Travailler avec elle** (Schell ch. 26, 30, 31 : 🟡, fiche `livres/schell-ensemble-metier.md`, sections 3, 7, 8) :
  - Une demande qui paraît mauvaise est souvent **la solution d'un problème non dit** : ni oui ni non tout de suite, demander « quel problème veux-tu régler ? », puis proposer ce qui le règle le mieux.
  - Elle ne sait pas encore ce qu'elle veut : demander **à quoi ça servira**, puis montrer 2 ou 3 choix.
  - Écouter ce qu'elle dit, ce qu'elle pense et ce qu'elle veut au fond ; reprendre **ses** idées et **ses** mots dans la proposition. Jamais faire semblant d'avoir compris : reformuler et demander.
  - **Proposer une idée** : d'abord pour qui, sur quel appareil, quel genre ; puis le rêve du joueur ; une phrase qui résume le jeu ; **montrer** (croquis, maquette, partie racontée) plutôt que décrire ; sans jargon. Refusée : une autre idée, sans insister.
  - **Elle n'a pas à demander « vérifie les erreurs, oublis, incohérences »** : l'IA le fait seule après chaque morceau et le dit en une ligne (« Vérifié : … · Trouvé : … · Reste : … »). Ses questions à elle, celles que l'IA ne peut pas se poser : « joue-le comme [le joueur] : où t'ennuies-tu, où es-tu perdu ? », « peut-on gagner sans le savoir ? », « le squelette est-il faux ? ».
  - Juger une idée sur le problème posé, pas sur qui l'a eue (« et si on faisait B au lieu de A ? ») ; désaccord dit une fois avec sa raison (règle d'or 4), puis on suit sa décision.

## 2. Les règles d'or (à toutes les étapes)

1. **Vérifier avant de fabriquer, toujours dans cet ordre** :
   1. Ça existe déjà ?
   2. Si oui : est-ce reconnu (niveau de preuve, `grilles.md`) ?
   3. Est-ce adapté à **ce** jeu : son genre (puzzle, action, histoire, cartes…), ce joueur, ces appareils, ce but ? Excellent pour un genre peut être mauvais pour un autre.
   4. Faut-il **l'utiliser ici** ? Peser : prix, licence, poids (temps d'ouverture), hors ligne, données qui partent, compte à créer, service qui peut fermer, temps pour apprendre à s'en servir.
      Décision montrée avec sa raison : **tel quel**, **l'adapter**, **s'en inspirer**, ou **le fabriquer**.
   5. Fabriquer seulement si rien ne convient, en disant pourquoi.
   - Vaut pour tout : un jeu entier, un outil, du code, une image, un son, une méthode.
2. **Rien d'affirmé sans source.** Un lien donné = un lien ouvert ou trouvé par une vraie recherche ; sinon « non vérifié ». Jamais un nom d'outil, de dépôt ou d'étude inventé.
3. **Toujours dire le niveau de preuve** : 🟢 prouvé, 🟡 adopté par les pros, ⚪ populaire seulement, ❌ mythe, ❓ introuvable, ⏳ pas encore vérifié : ne pas s'en servir (`grilles.md`).
4. **Une source contredit la personne** : le dire une fois, avec la source. Elle décide.
5. **Pas d'habitude par défaut** : la technique et le style découlent du besoin, jamais de ce que l'IA a fait la dernière fois.
6. **Pas d'ancrage** (la 1re image vue tire tout vers elle) : d'abord des directions différentes ; les exemples que la personne aime servent ensuite à départager.
7. **Un petit morceau à la fois**, jouable, **joué par l'IA elle-même comme le joueur** (grille « Envie », test « le tricheur »), puis montré avant le suivant (sauf « enchaîne »).
8. **À chaque nouveau jeu, demander** (jamais supposé d'un jeu à l'autre) : doit-il marcher hors ligne ? des données de joueurs (prénom, réponses, photos) peuvent-elles quitter l'appareil ?
9. **Budget** : payant possible ; toujours dire le prix et l'option gratuite s'il y en a une.
10. **Tout ce qui est décidé va dans `jeu.md`** : une autre conversation, un autre compte ou une autre IA repart de là sans tout redemander.

## 3. Les 7 étapes

Chaque étape : lire → proposer (ou fabriquer, à l'étape 3) → écrire dans `jeu.md` → l'accord de la personne là où il compte (section 0 bis) → étape suivante.

| Étape | Lire | Produire (dans `jeu.md`) |
|---|---|---|
| **1. Le joueur et le besoin** | `joueur.md` (et `apprendre.md` section 1 si le jeu fait apprendre) | qui joue, ce qu'il aime (et pourquoi), ce qu'il rêve d'être ou de faire, quel genre de joueur, ce qu'il doit ressentir (les moteurs de motivation qui le font bouger), ce qui le fait décrocher, où et comment, le but, la notion (si le jeu fait apprendre : demandée, jamais inventée), hors ligne, vie privée, budget |
| **2. Ça existe déjà ?** | ce fichier (juste en dessous) | les jeux proches trouvés et la décision : tel quel, adapter, s'inspirer, créer |
| **3a. Le jouet** (avant toute conception) | `lecons.md` famille 0, puis `conception.md` section 0 bis | la phrase du jeu **sans** le mot de la notion ; un prototype moche jouable (une page web suffit) : un seul geste, 2 minutes, **sans le contenu** ; joué par l'IA comme le joueur (grille « Envie »), puis par la personne. Son accord porte sur ce qu'elle a joué. Pas de plaisir : un autre jouet, pas un meilleur habillage |
| **3b. Le contenu nécessaire pour gagner** (si le jeu fait apprendre) | `apprendre.md`, `conception.md` section 0 bis | la notion mise **dans** le geste du jouet ; test « le tricheur » (viser ce qu'on voit, au hasard : on perd) ; une nouveauté par niveau, montrée ; 2 ou 3 niveaux jouables. Accord sur ce qui a été joué |
| **3c. Le jeu entier** | `conception.md` (sections 0 à 5), puis `mecaniques.md`, `economie.md` (si points, niveaux, monnaie ou objets), `histoire-monde.md`, `ensemble.md` (si le jeu ne se joue pas seul), puis la section « Vérifier une idée » de `joueur.md` | autour du jouet qui marche : le tableau de bord (5 cases), les moteurs de motivation, boucle longue, les 4 phases, les choix, la difficulté et l'échec, ce qui fait revenir ; les règles ; points, niveaux, monnaie, objets ; la courbe d'intérêt, l'histoire, le monde ; jouer ensemble ; **la table des niveaux** (chacun : une seule nouveauté) |
| **4. La technique** | `technique.md` | 2 ou 3 options comparées, le choix et sa raison |
| **5. Le style et les ressources** | `style.md` | l'interface (gestes, informations, états de chaque élément, retours, modes, 3C si jeu d'action, musique de référence), 3 planches, le style choisi, la liste des ressources, `CREDITS.md` |
| **6. Construire par petits morceaux** | `verifier.md` section 1, `style.md` section 0, puis `lecons.md` (familles utiles) | le journal : ce qui est fait, ce qui reste |
| **7. Vérifier** (aussi après chaque morceau, en petit) | `verifier.md`, puis `joueur.md` (et `apprendre.md` sections 4 à 6 si le jeu fait apprendre ; `mecaniques.md` si le jeu ennuie, frustre ou se « résout » ; `economie.md` s'il gagne trop vite, trop lentement, ou si ce qu'il gagne ne sert à rien ; `histoire-monde.md` si le joueur s'ennuie à un moment précis ou se perd ; `ensemble.md` si on joue à plusieurs ou avec l'adulte) | ce qui a été vu, le test « le tricheur », les réponses du joueur, a-t-il appris, ce qui est corrigé, ce qui reste |

**Étape 2. Ça existe déjà ?**
- Chercher des jeux du même genre : itch.io, magasins d'applications, Steam, sites de jeux éducatifs, Game UI Database (captures et vidéos d'écrans de vrais jeux).
- Pour chacun : nom, où le trouver, prix, ce qu'il fait bien, ce qui ne va pas pour **ce** joueur.
- Décision (règle d'or 1). Même si on crée : noter ce qu'on lui prend.

**Revenir en arrière est permis** : un essai (étape 7) qui montre que la boucle ennuie renvoie à l'étape 3a, pas à un meilleur dessin. **Chaque retour de la personne** : d'abord « le squelette est-il faux ? » (le joueur, le geste, ce qui fait gagner), réponse écrite dans `jeu.md`, puis seulement la retouche.

## 4. Après le jeu

- Une erreur nouvelle qui peut revenir dans un autre jeu → `lecons.md`.
- Une idée trouvée (livre, article, essai) → le bon fichier, avec son niveau de preuve.
- Comment faire, dans les 2 cas : `ajouter.md`.
