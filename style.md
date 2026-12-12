# L'interface, le style et les ressources

Lu à l'étape 5 ; la section 0 est relue à l'étape 6 avant de coder chaque écran. Vérifié le 12 décembre 2026. Niveaux de preuve : `grilles.md`.

## 0. L'interface et le ressenti (Schell, 🟡, fiche `livres/schell-histoire-monde.md` sections 1, 8, 9)

À décider **avant** les 3 planches (elles montrent ces choix) ; réponses dans la partie 5 de `jeu.md`. Lentilles : n° 59 à 67½, 71, 93½, 94 de `livres/schell-lentilles.md`.
- **Le joueur doit se sentir maître** de ce qui se passe ; la meilleure interface se fait oublier (p268, p274-275).
- **Les gestes** : écrire, pour chaque verbe de `mecaniques.md`, le geste réel (toucher, glisser, appui long) et ce qu'il fait à l'écran ; dessiner pour **l'appareil réel** (un doigt n'est pas une souris, p291). Pour un enfant : accepter les gestes à peu près justes (Schell : les 2 boutons de la souris font la même chose, p294).
- **La liste des informations** (p283-287) : tout ce que le joueur doit savoir, classé par importance ; la plus importante sur le canal le plus visible (place, taille, couleur, son). Un même canal peut dire 2 choses (couleur et taille).
- **Une réponse à chaque geste en moins d'un dixième de seconde** (p279) ; à chaque instant, le joueur sait ce qui s'est passé et ce qu'il peut faire (lentille 63, p275-278).
- **Le son confirme** chaque action (il remplace le toucher, p291 ; entendre, c'est croire, p418-419). Toujours un réglage du volume.
- **Le moins de modes possible**, chacun avec un air différent ; **ce qui a l'air différent agit différemment** (p288-290, p293). Le rare se range sous un bouton (des couches, p292).
- **Un essai logique non prévu** du joueur (toucher un objet « qui devrait marcher ») reçoit au moins une réponse, jamais un silence (p417-418).
- **L'atmosphère** : la décrire sans mots ; images, sons, musique et règles la servent ensemble (lentille 94, p429-431). **Choisir une musique de référence dès maintenant** : une partie du jeu qui jure avec elle est à changer (Kyle Gabler, p434).
- **Le détail au bon endroit** : beau aussi de près là où le joueur regarde ; des lieux nommés jamais visités font paraître le monde plus grand (p433-434). Chaque chose nouvelle à voir est une récompense (p429).
- **Tester l'interface tôt, sur papier**, avant de la coder (p294) ; un ton drôle pardonne plus de limites qu'un ton sérieux (p422).
- **Boîte** : rien de trop intense pour un joueur fragile (pas de peur ni de surprise brutale, son fort réglable) ; règles d'accessibilité : `verifier.md`, couche 1.

## 1. Le style : 3 planches

- Méthode « Style Tiles » (Samantha Warren, 2012) : **3 planches très différentes**, chacune avec de vrais éléments du jeu (un bouton, un texte, un personnage ou un objet, un retour de réussite, un retour d'erreur), pas une image d'ambiance.
- Chaque planche part du joueur et de la conception (`jeu.md`, parties 1 et 3) et dit pourquoi.
- Ensuite seulement : les exemples que la personne aime, pour départager (règle d'or 6 : pas d'ancrage).
- Le style choisi est écrit au format **design tokens** (format stable du groupe Design Tokens du W3C, 2025.10) : couleurs, polices, tailles, arrondis, ombres, durées d'animation. Changer de style = changer ce fichier.
- Les règles du style dépendent du joueur. Exemple, joueur fragile : erreur en orange, jamais en rouge ; la réponse juste dite par une forme et un mot, pas seulement une couleur.

## 2. Les ressources (images, sons, mouvements)

Demander d'abord à la personne : packs existants, images fabriquées par IA, ou les deux ? Puis, dans cet ordre : packs existants, fabrication par IA si rien ne convient (règle d'or 1).
- **Objets 3D, décors, personnages** : Kenney, KayKit, Quaternius (libres de droits, CC0 : relire la licence de chaque pack) ; Poly Pizza (licence différente selon l'objet).
- **Images 2D, sons, musiques** : Kenney (CC0) ; itch.io (filtre CC0) ; OpenGameArt et Freesound (licence différente selon la ressource).
- **Sons fabriqués sur mesure** : jsfxr (on choisit « explosion », « saut »… et on écoute).
- **Mouvements** : easings.net (chaque courbe de mouvement est animée ; projet ouvert, code sur GitHub `ai/easings.net`, vérifié le 12/12/2026).
- **Fabriqués par IA** (payant possible ; vérifié le 12/12/2026, à revérifier : les offres changent) :
  - Scenario (images 2D) : formule gratuite = usage personnel et essai seulement ; pour un jeu diffusé, une formule payante, et refaire les images dessus.
  - Meshy (objets 3D) : formule gratuite = licence CC BY 4.0 (citer Meshy dans `CREDITS.md`), téléchargements limités ; payante = les objets sont à soi.
  - Partout : vérifier la licence d'usage et que les images vont ensemble ; le droit d'auteur sur une image faite par IA reste incertain.
- **« Juice »** (secousses, éclats, rebonds qui rendent un geste agréable) : une dose moyenne ; ni rien, ni trop (3 018 joueurs : les 2 font jouer moins). À tester sur le joueur (`grilles.md`).

## 3. Garder les ressources

- Chaque ressource gardée est **téléchargée dans le projet** (un site peut la retirer).
- Notée dans `CREDITS.md` : nom, auteur, lien, licence.

## 4. La sortie de l'étape 5

La partie 5 de `jeu.md` : l'interface (gestes, informations classées et leurs canaux, sons de retour, modes, musique de référence), les 3 planches (captures), celle choisie et pourquoi, le fichier du style, `CREDITS.md`. La personne dit oui.
