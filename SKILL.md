---
name: boite-a-jeux
description: Mode d'emploi pour toute IA qui aide à créer un jeu (navigateur, tablette, téléphone, ou autre). À lire avant de proposer, de coder ou de fabriquer quoi que ce soit pour un jeu. 7 étapes dans un ordre fixe ; à chaque étape, le fichier de l'étape à lire, une partie de la fiche du jeu à remplir, l'accord de la personne avant la suite.
---

# Boîte à jeux : mode d'emploi pour l'IA

> Vérifié le 12 décembre 2026. Ce fichier est le **sommaire** : il dit quoi lire, quand, et quoi produire. Le contenu est dans les autres fichiers du même dossier.

## 0. Comment lire cette boîte (pour ne rien sauter)

- **Ne lis pas tout d'avance.** À chaque étape, lis **le fichier de l'étape, en entier** (il est court exprès), puis remplis la partie de la fiche du jeu qui va avec.
- **Pas d'étape suivante** tant que la partie de la fiche est vide ou que la personne n'a pas dit oui. Si elle a dit « enchaîne » : tu montres quand même le résumé, sans attendre.
- **Pourquoi** : une IA utilise moins bien ce qui est au milieu d'un long texte (Liu et al., 2023). Des fichiers courts, lus au bon moment, et une fiche à remplir l'empêchent de zapper.
- Les fichiers :

| Fichier | De quoi il parle | Lu à l'étape |
|---|---|---|
| `modele-jeu.md` | le modèle de la fiche du jeu (`jeu.md`) | au début |
| `joueur.md` | l'humain : motivation, attention, mémoire, apprendre les règles, joueur fragile, idées reçues (avec Schell, Hodent et Yu-kai Chou) | 1, puis relu en 3 et 7 |
| `conception.md` | le jeu lui-même : boucles, phases, choix, difficulté, ennui ; le carrefour de l'étape 3 | 3 |
| `apprendre.md` | faire apprendre : la notion (à demander), ses étapes, les erreurs, ce que dit la recherche, dys et TDAH | 1 (section 1), 3 (après `conception.md`, si le jeu fait apprendre), relu en 7 |
| `mecaniques.md` | les règles : verbes, but, hasard, les 12 équilibres, récompenses et échecs, économie, énigmes | 3 (après `conception.md`, et `apprendre.md` s'il est lu), relu en 7 |
| `economie.md` | ce que le joueur gagne : points, niveaux, monnaie, objets | 3 (après `mecaniques.md`, si le jeu en a), relu en 7 |
| `histoire-monde.md` | le parcours du joueur : courbe d'intérêt, amener sans forcer, histoire, monde, personnages, lieux | 3 (après `mecaniques.md`, et `economie.md` s'il est lu), relu en 7 |
| `ensemble.md` | jouer ensemble : l'adulte à côté, à plusieurs, en groupe, sécurité | 3 (après `histoire-monde.md`, si le jeu ne se joue pas seul), relu en 7 |
| `technique.md` | moteurs de jeu (logiciels), outils, hors ligne | 4 |
| `style.md` | l'interface (gestes, informations, retours, modes), le style visuel, images, sons, mouvements | 5 (section 0 relue en 6) |
| `lecons.md` | les erreurs déjà faites (seulement les familles utiles) | 6 |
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
7. **Un petit morceau à la fois**, jouable, montré avant le suivant (sauf « enchaîne »).
8. **À chaque nouveau jeu, demander** (jamais supposé d'un jeu à l'autre) : doit-il marcher hors ligne ? des données de joueurs (prénom, réponses, photos) peuvent-elles quitter l'appareil ?
9. **Budget** : payant possible ; toujours dire le prix et l'option gratuite s'il y en a une.
10. **Tout ce qui est décidé va dans `jeu.md`** : une autre conversation, un autre compte ou une autre IA repart de là sans tout redemander.

## 3. Les 7 étapes

Chaque étape : lire → proposer → la personne dit oui ou corrige → écrire dans `jeu.md` → étape suivante.

| Étape | Lire | Produire (dans `jeu.md`) |
|---|---|---|
| **1. Le joueur et le besoin** | `joueur.md` (et `apprendre.md` section 1 si le jeu fait apprendre) | qui joue, ce qu'il aime (et pourquoi), ce qu'il rêve d'être ou de faire, quel genre de joueur, ce qu'il doit ressentir (les moteurs de motivation qui le font bouger), ce qui le fait décrocher, où et comment, le but, la notion (si le jeu fait apprendre : demandée, jamais inventée), hors ligne, vie privée, budget |
| **2. Ça existe déjà ?** | ce fichier (juste en dessous) | les jeux proches trouvés et la décision : tel quel, adapter, s'inspirer, créer |
| **3. Concevoir le jeu** | `conception.md`, puis `apprendre.md` (si le jeu fait apprendre), puis `mecaniques.md`, puis `economie.md` (si points, niveaux, monnaie ou objets), puis `histoire-monde.md`, puis `ensemble.md` (si le jeu ne se joue pas seul), puis la section « Vérifier une idée » de `joueur.md` | le tableau de bord (5 cases), les moteurs de motivation choisis (1 ou 2 forts, par phase), boucle courte, boucle longue, les 4 phases, les choix du joueur, la difficulté et l'échec, ce qui fait revenir ; les règles (verbes, but, hasard, équilibres, récompenses, énigmes) ; points, niveaux, monnaie, objets ; la courbe d'intérêt, comment on amène le joueur, histoire, monde, personnages, lieux ; jouer ensemble |
| **4. La technique** | `technique.md` | 2 ou 3 options comparées, le choix et sa raison |
| **5. Le style et les ressources** | `style.md` | l'interface (gestes, informations, états de chaque élément, retours, modes, 3C si jeu d'action, musique de référence), 3 planches, le style choisi, la liste des ressources, `CREDITS.md` |
| **6. Construire par petits morceaux** | `verifier.md` section 1, `style.md` section 0, puis `lecons.md` (familles utiles) | le journal : ce qui est fait, ce qui reste |
| **7. Vérifier** | `verifier.md`, puis `joueur.md` (et `apprendre.md` sections 4 à 6 si le jeu fait apprendre ; `mecaniques.md` si le jeu ennuie, frustre ou se « résout » ; `economie.md` s'il gagne trop vite, trop lentement, ou si ce qu'il gagne ne sert à rien ; `histoire-monde.md` si le joueur s'ennuie à un moment précis ou se perd ; `ensemble.md` si on joue à plusieurs ou avec l'adulte) | ce qui a été vu, les réponses du joueur, a-t-il appris, ce qui est corrigé, ce qui reste |

**Étape 2. Ça existe déjà ?**
- Chercher des jeux du même genre : itch.io, magasins d'applications, Steam, sites de jeux éducatifs, Game UI Database (captures et vidéos d'écrans de vrais jeux).
- Pour chacun : nom, où le trouver, prix, ce qu'il fait bien, ce qui ne va pas pour **ce** joueur.
- Décision (règle d'or 1). Même si on crée : noter ce qu'on lui prend.

**Revenir en arrière est permis** : un essai (étape 7) qui montre que la boucle ennuie renvoie à l'étape 3, pas à un meilleur dessin.

## 4. Après le jeu

- Une erreur nouvelle qui peut revenir dans un autre jeu → `lecons.md`.
- Une idée trouvée (livre, article, essai) → le bon fichier, avec son niveau de preuve.
- Comment faire, dans les 2 cas : `ajouter.md`.
