# Forma.3D · Manuel d'utilisation

*Modeleur 3D paramétrique pour l'impression 3D · version 2.0.7*

## Nouveautés de la version 2.0.7

- Évolution : **Choix des clients IA à l’installation** : l’installateur demande quels clients configurer (Claude, GitHub Copilot, Cursor, Codex, Gemini CLI, Mistral Vibe, Grok Build), plusieurs choix possibles, et n’installe que leurs fichiers.

## 1. L'interface

![Fenêtre principale de Forma.3D](images/fr/interface.jpg)

*La fenêtre principale avec une boîte sélectionnée.*

- **Barre du haut** : nom du projet (point orange : modifications non enregistrées), menus *Fichier* et *Aide*, **onglets des projets ouverts**, bouton *Nouveau projet*, annuler / rétablir, affichage de l'arbre du projet et thème clair ou sombre.
- **Onglets d'espace de travail**, sous la barre du haut : *Modèle* (conception 3D), *Maillage* (corps de maillage, voir [le mode Maillage](#9-le-mode-maillage)) et, pendant une esquisse, *Esquisse*.
- **Barre d'outils** : groupes ESQUISSE, VOLUMES, RETOUCHES, REPÈRES, IMPORT et CONTRÔLE. En mode Maillage, VOLUMES et RETOUCHES sont remplacés par les barres MAILLAGES, PRÉPARATION et RETOUCHES du maillage.
- **Outils de vue** (en haut à gauche de la vue) et sélecteurs *Pivot* et *Vue*.
- **Unité de longueur**, en haut à droite de la vue : la bascule **mm / in** affiche et fait saisir les longueurs en millimètres ou en pouces (voir [Préférences](#16-aide-préférences-et-à-propos)).
- **Arbre du projet** et **étapes** à gauche ; le panneau se déplace en le faisant glisser par son titre.
- **Cube de navigation** en haut à droite.
- **Aide-mémoire** des gestes de souris en bas de la vue. Dans une esquisse, il est remplacé par l'aide de l'outil actif.
- **Barre d'état**, en bas de la fenêtre : nombre d'étapes actives, unité de longueur et version du programme.

## 2. Naviguer dans la vue 3D

| Geste | Action |
| --- | --- |
| Clic molette + glisser | Déplacer la vue (panoramique), en 3D comme en 2D. |
| `Maj` + clic molette + glisser | Tourner la vue autour du pivot, sans butée (on peut passer sous la pièce et continuer). |
| Molette | Zoomer / dézoomer. |

Le **pivot de rotation** est le centre de l'objet sélectionné, sinon le centre de l'ensemble des objets, sinon le centre de la scène. Le sélecteur *Pivot* permet de choisir *Centre global* ou *Objet sélectionné* ; le sélecteur *Vue* choisit la projection *Isométrique* ou *Perspective*. À sa droite, le sélecteur *Affichage* choisit le **mode d'affichage** ; ce sélecteur et le menu du bouton cube proposent les mêmes quatre modes.

![Cube de navigation](images/fr/viewcube.jpg)

*Le cube de navigation.*

### Le cube de navigation

- Clic sur une **face** (HAUT, AVANT, DROITE…) : vue de face correspondante.
- Clic sur une **arête** : rotation de 45° autour de cette arête.
- Clic sur un **angle** (point d'attache) : vue de trois-quarts sur cet angle.
- Les axes X, Y, Z indiquent l'orientation de la scène. Leur origine 0,0,0 est l'angle arrière-gauche-bas du cube, masqué dans la vue par défaut : chaque axe longe une arête cachée et sort du cube à l'angle opposé.

### Outils de vue

![Outils de vue](images/fr/view-tools.jpg)

*Sélection, sélection d'arêtes, rotation, grille, mode d'affichage et repère d'origine.*

Le bouton **Mode d'affichage** (cube) ouvre un menu de quatre modes ; la touche `W` les fait défiler dans cet ordre :

- *Ombré* (mode par défaut) : faces ombrées, sans aucun trait ;
- *Ombré, arêtes visibles* : les mêmes faces, avec les arêtes visibles en trait fin ;
- *Filaire, arêtes visibles* : les faces ne sont pas peintes mais masquent toujours les arêtes situées derrière elles ;
- *Filaire* : toutes les arêtes, avant et arrière, pièces internes comprises, du même trait continu.

Les traits sont les arêtes réelles des corps (arêtes vives, limites des congés avec les faces planes, contours des surfaces courbes, qui suivent la rotation de la vue) et, pour les objets maillage, toutes les arêtes du maillage. La limite entre deux surfaces courbes qui se raccordent sans angle n'est pas tracée. Faces et arêtes restent sélectionnables dans les quatre modes. Le mode est enregistré avec le projet.

![Menu des modes d'affichage](images/fr/display-modes.jpg)

*Les quatre modes, depuis le bouton cube.*

La **grille** (bouton de grille) a deux niveaux de carreaux : les petits (traits fins) valent un dixième des grands (traits épais) ; les deux restent nettement distincts à tous les niveaux de zoom. En zoomant, le pas change par puissances de 10 (0,1 → 1 → 10 → 100…) pour que les carreaux gardent la même taille à l'écran : quand les petits carreaux deviennent trop serrés, ils s'effacent, les traits épais deviennent les traits fins et les traits dix fois plus espacés deviennent les traits épais. L'unité est celle de la bascule **mm / in**.

![Grille adaptative](images/fr/grid.jpg)

*Grille adaptative : petits carreaux d'une unité, grands carreaux de dix.*

Le **repère d'origine** (axes, plans centraux, point central) est masqué par défaut ; il apparaît automatiquement quand il faut choisir un plan (esquisse, plan de construction, forme), et le dernier bouton l'affiche à la demande.

## 3. Sélectionner

| Geste | Sélection |
| --- | --- |
| Clic sur un objet | La face cliquée (et son objet). |
| Clic près d'une arête vive | L'arête (survol en bleu, trait plus épais ; sélection en orange, trait plus épais encore). Une arête courbe est sélectionnée en entier, quel que soit le nombre de segments de son tracé : cercle d'un cylindre, bord d'un perçage, raccord de deux surfaces de révolution, bord d'un congé. Dans l'historique, l'arête suit les modifications des étapes précédentes. |
| Clic près d'un angle | L'angle (point orange). |
| `Ctrl` ou `Maj` + clic | Ajoute ou retire une face, une arête, un angle ou une courbe d'esquisse : la multi-sélection mélange les trois sur un même corps. |
| Clic gauche + glisser | Cadre de sélection : sélectionne les objets entièrement contenus dans le cadre. |
| Clic droit + glisser | Lasso : tracez une boucle, les objets entièrement entourés sont sélectionnés. |
| `Ctrl` + clic dans l'arbre du projet | Ajoute ou retire un objet de la sélection multiple. |

![Multi-sélection de deux faces](images/fr/multi-selection.jpg)

*Deux faces sélectionnées avec `Ctrl` + clic.*

### Sélection par rectangle et par lasso

Dans la barre de la vue (et, en esquisse, à côté des actions de sélection), la commande *Sélection* propose trois modes : **Clic** (par défaut, inchangé), **Rectangle** et **Libre** (lasso). Choisissez un mode en cliquant son bouton ; le cliquer de nouveau, `Échap` hors tracé ou le choix d'un autre outil revient au mode Clic. Le mode choisi reste actif après chaque sélection. Il existe dans les trois modes de travail : esquisse, volumes et maillages.

| Mode | Geste | Éléments retenus |
| --- | --- | --- |
| Rectangle | Glisser de **gauche à droite** | Les éléments **entièrement contenus** (contour plein). |
| Rectangle | Glisser de **droite à gauche** | Les éléments **touchés**, même en partie (contour en pointillés, autre teinte). |
| Libre | Dessiner un contour à main levée | Les éléments touchés par la région entourée ; le contour est refermé automatiquement (trait en pointillés) et les boucles d'un tracé qui se recoupe comptent toutes. |

- Sans touche, la zone **remplace** la sélection ; avec `Ctrl` ou `Maj`, elle s'y **ajoute**. Une zone vide vide la sélection (ou la laisse inchangée avec la touche).
- Un appui suivi d'un très petit déplacement est un clic simple. En mode Rectangle ou Libre, un glissement commence toujours une zone, même au-dessus d'un objet (il n'est pas déplacé) ; un glissement qui démarre sur un manipulateur, une flèche ou une poignée agit sur eux.
- `Échap` pendant le tracé annule la zone : la sélection précédente et l'outil restent. Les éléments qui seraient sélectionnés sont mis en évidence en direct.
- Seuls les éléments **visibles** sont retenus. L'option **À travers** (modes Rectangle et Libre, vue 3D) inclut aussi ceux qui sont cachés derrière d'autres objets ; les objets masqués et la partie coupée par un plan de coupe ne sont jamais retenus.
- En esquisse, la zone retient les points, segments, arcs, cercles et courbes ; une surface fermée n'est retenue que si elle est entièrement contenue, même en mode « touché ». Dans la vue 3D et en mode Maillage, la zone retient des objets entiers.

## 4. La barre d'outils

![Barre d'outils](images/fr/toolbar.jpg)

*La barre d'outils : les commandes grisées ne peuvent pas s'exécuter avec la sélection actuelle (leur info-bulle indique ce qu'il faut sélectionner).*

**État des commandes.** Sans rien de sélectionné, toutes les commandes sont accessibles (sauf *Supprimer*, qui exige un objet). Une commande qui agit sur la sélection, lancée à vide, devient **active** (icône colorée) et **attend** un objet compatible : un message dit lequel (« Chanfreiner : sélectionnez une arête… »), sans panneau ni poignées. Dès qu'une sélection compatible apparaît, la commande démarre et son panneau et ses poignées s'affichent ; une sélection incompatible est refusée avec un message qui précise le type attendu, et la commande reste en attente. Avec une sélection préalable, seules les commandes qui acceptent ce type d'objet, et cette combinaison de types, restent actives ; les autres sont grisées, avec la raison en info-bulle. Barres, menus, menu contextuel et raccourcis (`E`, `Maj`+`F`, `M`, `Suppr`…) suivent les mêmes règles. `Échap`, même pendant une saisie numérique, quitte la commande : aperçu, poignées, panneau et icône active disparaissent, et la sélection d'avant revient.

Les menus **VOLUMES** et **RETOUCHES** (sous les groupes) donnent accès à toutes les commandes, rangées par sections. L'info-bulle de chaque commande dit ce qu'elle fait.

![Menu Volumes](images/fr/menu-create.jpg)

*Le menu Volumes.*

![Menu Retouches](images/fr/menu-modify.jpg)

*Le menu Retouches.*

### Personnaliser la barre

- **Ajouter** une commande : ouvrez le menu et faites glisser un item vers la barre ; un emplacement s'ouvre là où elle sera insérée.
- **Déplacer** une icône : faites-la glisser dans sa barre.
- **Retirer** une icône : faites-la glisser hors de la barre.
- Le nombre d'icônes n'est limité que par la largeur de la fenêtre ; si elle rétrécit, les dernières icônes sont masquées puis réapparaissent.
- Les mêmes gestes (ajouter depuis un menu, déplacer, retirer hors de la barre) fonctionnent dans le **mode Maillage** (disposition mémorisée) et dans l'**éditeur d'esquisse**.

![Glisser une commande dans la barre](images/fr/toolbar-drag.jpg)

*Glisser « Sphère » depuis le menu : l'emplacement d'insertion s'ouvre.*

## 5. Créer des formes

Les formes se créent au tracé, en trois étapes au plus. `Échap` ou *Annuler* abandonne à tout moment.

### La boîte

1. **Choisir le plan de base** : cliquez un plan central, un plan de construction ou une face plane. Si une face ou un plan est déjà sélectionné, cette étape est sautée. Le repère d'origine apparaît pour choisir le plan.
2. **Tracer le rectangle** : cliquez le premier coin puis le coin opposé. Les cotes s'affichent au milieu des côtés ; tapez une valeur pour la fixer, `Tab` passe à l'autre cote, `Entrée` valide. Le rectangle suit la souris (pas de 1 mm) ; les cotes sont modifiables.
3. **Donner la hauteur** : tirez la flèche ou tapez la valeur dans la saisie flottante, puis `Entrée` ou ✓. Une valeur négative construit la boîte de l'autre côté du plan. La flèche de hauteur et sa saisie.

Sur un plan parallèle aux axes, la boîte reste paramétrique : ses cotes X, Y, Z se modifient dans l'historique. Y la fait grandir depuis sa base, qui reste sur son plan ; les opérations posées sur une face déplacée (extrusion, perçage) la suivent.

### Cylindre, sphère, tore, tuyau, spire

Même principe : choisissez le plan, cliquez le **centre**, puis fixez le **rayon** (clic ou saisie).

![Rayon d'un cylindre](images/fr/cylinder-radius.jpg)

*Le rayon suit la souris ; la saisie flottante permet de taper la valeur.*

| Forme | Après le rayon |
| --- | --- |
| Sphère | Créée aussitôt, posée sur le plan. |
| Tore | Second tracé : rayon du tube ; créé couché sur le plan. |
| Cylindre | Flèche de hauteur (2 × rayon par défaut). |
| Tuyau | Second tracé : épaisseur de paroi, puis flèche de hauteur. |
| Spire | Flèche de hauteur (4 × rayon par défaut). |

Les formes se placent du côté positif du plan choisi et suivent sa normale, quel que soit le plan.

## 6. Les esquisses

Cliquez **Esquisse**, puis le plan (plan central, plan de construction ou face). Au survol d'un plan central ou d'une face plane, la **grille s'affiche dans ce plan** (les faces courbes n'en montrent pas) ; un clic ouvre l'esquisse sur ce plan. La vue 3D se place alors **face au plan d'esquisse** et reste calée sous le dessin : zoom molette et déplacement agissent sur les deux à la fois. Les objets affichés restent visibles, devant comme derrière le plan, sauf l'ancien tracé de l'esquisse en cours de modification ; les clics portent toujours sur l'esquisse.

![Grille au survol d'une face](images/fr/sketch-grid-preview.jpg)

*Choix du plan : la grille apparaît sur la face survolée.*

Quand une commande utilise l'esquisse (Extruder, Faire tourner, Percer, Balayer…), l'esquisse est **masquée** une fois la commande validée. Elle reste dans l'arbre du projet : l'œil la réaffiche. Si la commande est annulée ou échoue, l'esquisse reste visible ; annuler l'étape (`Ctrl`+`Z`) la réaffiche.

### Esquisse sur une face d'objet

Sélectionnez une face plane puis cliquez **Esquisse** (ou cliquez la face pendant le choix du plan) :

- l'objet qui porte la face reste affiché sous le dessin, mis en évidence, avec le reste de la scène ;
- les contours de la face (contour extérieur et trous) **et de toutes les autres faces situées dans le même plan**, sur le même objet ou sur d'autres objets, sont repris comme **segments, arcs et cercles** ordinaires de l'esquisse ;
- ces contours restent **liés aux objets** : quand un paramètre du projet change (épaisseur de paroi d'un évidage, par exemple), ils sont relus d'après les corps recalculés, l'esquisse est résolue de nouveau et les extrusions qui en dépendent suivent. Les éléments projetés (formes ordinaires, identifiants `proj-n`) ne sont relus qu'au changement d'un paramètre ; un élément projeté supprimé réapparaît alors ;
- ces éléments ne sont pas liés aux objets : on peut les modifier, les contraindre ou les **supprimer** (`Suppr`). Un élément supprimé ne revient pas : l'objet correspondant n'a plus aucune incidence sur l'esquisse ;
- chaque contour repris forme **une forme 2D d'un seul tenant** : ses segments restent reliés, les côtés horizontaux ou verticaux le restent et les angles droits restent droits. Une **cote imposée** sur un de ses côtés modifie donc toute la forme, qui **se détache de l'objet 3D d'origine** (l'objet, visible dessous, n'est pas modifié). Les contours de faces différentes restent indépendants.

![Éditeur d'esquisse](images/fr/sketch.jpg)

*L'éditeur d'esquisse avec un rectangle.*

- **TRACÉS** : ligne, ligne centrale, rectangle, cercle, arc, polygone, ellipse, spline, point, texte, coter.
- **Arc 3 points** (*Tracés › Arc › Arc 3 points*) : cliquez le **début**, puis la **fin** : un segment est tracé. **Tirez** ensuite un point du segment (appuyez, déplacez, relâchez) : le segment se courbe en arc qui passe par le point tiré, des deux côtés du segment. Sans tirer, un clic sur le segment puis un clic ailleurs valide l'arc de la même façon. `Échap` annule sans rien créer ; si le point reste sur le segment, aucun arc n'est créé et un message l'indique.
- **RETOUCHES** : sélectionner, déplacer / pivoter, arrondir un angle, chanfreiner un angle.
- **CONTRAINTES** : horizontale / verticale, coïncidence, tangente, longueur égale, parallèle, perpendiculaire, bloquer, milieu, concentrique, symétrie, géométrie de construction.
- Couleurs : les éléments non sélectionnés sont orange, l'élément cliqué passe en bleu (pour un rectangle ou une polyligne, seul le côté cliqué).
- Sélection : clic, `Ctrl`/`Maj` + clic pour ajouter, double-clic pour sélectionner tout un contour ; un clic sur un **point d'intersection** (petit rond orange) le sélectionne, et le bouton *Point* de la barre d'options y crée un point seul (sans point d'intersection sélectionné, ce bouton ouvre l'outil Point) ; `Ctrl` + clic près d'un **angle** sélectionne l'angle (rond orange) : les outils Arrondir un angle et Chanfreiner un angle traitent alors tous les angles sélectionnés.
- **Grille** : deux familles de lignes, les **unités** (traits principaux) et leurs **dixièmes** (traits secondaires), comme dans la vue 3D. En zoomant, les lignes secondaires deviennent les unités et de nouveaux dixièmes apparaissent ; en dézoomant, les dixièmes s'effacent, les unités deviennent les dixièmes et de nouvelles unités, dix fois plus espacées, apparaissent (pas en puissances de 10 de l'unité affichée, avec un fondu continu). Le coin du dessin indique le pas des lignes secondaires et celui des lignes principales.
- *Aimant* : la case accroche le curseur à la grille. L'**accrochage sur la géométrie** fonctionne, lui, que la case soit cochée ou non, et passe avant la grille : à moins de 8 pixels d'écran, quel que soit le zoom, le curseur se place exactement sur le point, qui reste accroché jusqu'à 11 pixels. Sont visés : les **angles et extrémités** (carré orange : sommets d'un rectangle, d'une polyligne ou d'un polygone, jonctions d'un oblong, bouts d'une ligne, d'un arc ou d'une courbe), les **intersections** (croix en X), les **centres** des cercles, des arcs, des ellipses et des arcs d'ellipse (croix cerclée verte, avec « Centre », même en zone vide), les **milieux** des côtés et des arcs (triangle) et, à défaut de tout point précédent, n'importe quel point d'une forme (« Sur la forme »). Le plus proche du curseur l'emporte ; à distance égale : angle, intersection, centre, puis milieu. Pour une intersection ou un centre, les formes concernées sont entourées d'un halo. Les formes de construction comptent aussi. Les outils de dessin profitent de tous ces points ; *Étirer* (en tirant un sommet) et le *Point de centre* de *Répéter en cercle* également. Le **centre d'un polygone** dessiné avec la commande Polygone est lui aussi un point d'accrochage, tant que le polygone reste régulier (déplacé, tourné, symétrisé ou mis à l'échelle uniformément) ; il disparaît si vous déformez le contour. Les polygones des anciens projets et les contours réguliers tracés à la main n'en ont pas. `Ctrl`+`C` / `Ctrl`+`V` pour copier-coller.
- **Valider** enregistre l'esquisse dans le projet ; **Annuler** l'abandonne.

### Saisir les dimensions dans le dessin

Pendant un tracé, une **saisie flottante** propose les valeurs du **prochain point**. Elles suivent la souris tant que vous ne tapez rien : le tracé à la souris seule fonctionne comme avant.

- **Taper** : tapez directement un chiffre depuis le dessin (ou `Tab`), sans cliquer le champ. Une valeur saisie est **verrouillée** et l'aperçu se met à jour ; les autres champs continuent de suivre la souris. Effacer un champ le libère.
- `Tab` et `Maj`+`Tab` passent d'un champ à l'autre. `Entrée` (ou ✓) pose le point ; un clic dans le dessin le pose aussi, en respectant les valeurs verrouillées. `Échap` (ou ✕) annule le tracé en cours.
- La virgule et le point sont acceptés ; les longueurs sont dans l'unité du document (mm ou in), les angles en degrés, positifs dans le sens antihoraire.
- **Premier point** (et point isolé) : coordonnées **X** et **Y**. **Points suivants** des lignes, polylignes et courbes : **longueur** et **angle** depuis le point précédent. Dans une polyligne ou une courbe, `Entrée` sans rien saisir termine la forme.

| Tracé | Valeurs proposées après le premier point |
| --- | --- |
| Ligne, ligne de construction, ligne centrale | Longueur, angle (ligne centrale : longueur totale) |
| Demi-droite, ligne de référence, axe | Angle |
| Rectangle 2 points et par le milieu, ellipse | Largeur, hauteur |
| Rectangle 3 points | Longueur et angle du premier côté, puis hauteur |
| Cercle | Rayon (centre) ou diamètre et angle (2 points) ; 3 points : corde, puis rayon |
| Arc 3 points | Longueur et angle de la corde, puis rayon |
| Arc par le centre, arc concentrique | Rayon et angle de départ, puis angle de l'arc (jusqu'à 360°, négatif dans le sens horaire) et rayon |
| Arc elliptique | Grand rayon et orientation, petit rayon, angle de départ, angle de l'arc (180° au plus) |
| Polygone | Rayon, angle, nombre de côtés (3 à 64) |
| Rainure droite, rainure courbe | Longueur et angle entre les points, puis largeur |

**Place de la saisie** : elle s'accroche au dernier point posé, du côté opposé à la souris, et évite les formes, les aperçus, les cotes, les repères et les poignées. Elle ne bouge que si le tracé vient dessous, et reste en place quand la souris s'en approche ; ses libellés et ses marges laissent passer les clics vers le dessin. Sur un dessin très chargé, elle se range en bordure. Pour un cercle qui grandit vers la saisie, préférez la frappe directe ou `Tab`.

- **Déplacer / Pivoter** : ΔX, ΔY et l'angle sont proposés dès le lancement, avec un **aperçu** ; `Entrée` applique, une seconde fois (sans changement) termine. Cliquer une flèche, le carré ou la poignée ronde ne garde que ses champs. Après `Ctrl`+`V`, la même saisie place la copie.
- **Étirer** : tirez comme d'habitude, ou **cliquez** un sommet ou un côté sans le glisser, saisissez ΔX et ΔY puis `Entrée`.
- Dans les panneaux de répétition et les formulaires *Contrainte par type…*, *Motif paramétrique…* et *Courbe par équation*, `Entrée` valide comme le bouton.

![Saisie flottante d'un rectangle](images/fr/sketch-input.jpg)

*Rectangle en cours : la largeur est saisie, la hauteur suit la souris.*

### Coter une esquisse

Choisissez *Coter* (règle), cliquez l'élément à coter (un clic *près* du segment, de l'arc ou du cercle suffit ; près d'un **angle** entre deux côtés, entouré en bleu au survol, on obtient une **cote d'angle**), déplacez la souris pour placer la cote puis cliquez. La cote porte sur **un seul élément** : s'il est déjà sélectionné avant de lancer la commande, il suffit de placer la cote ; avec plusieurs éléments sélectionnés, la commande demande d'en cliquer un seul. Une fois la cote placée, l'outil Sélectionner reprend la main (la nouvelle cote est sélectionnée). Une cote placée se déplace en la faisant glisser. Le **type de cote**, dans la barre d'options, vaut *Automatique* par défaut :

| Élément cliqué | Cote automatique | Autres types possibles |
| --- | --- | --- |
| Segment, côté de rectangle ou de polyligne | Longueur (ex. `50`) | Angle par rapport à l'horizontale (ex. `26,6°`) |
| Cercle | Diamètre (ex. `Ø30`) | Rayon |
| Arc ou arrondi d'un contour | Rayon (ex. `R15`) | Diamètre, longueur d'arc (ex. `⌒47,12`), corde (Longueur) |

Les cotes suivent la norme de dessin industriel (ISO 129-1) : lignes d'attache légèrement détachées de l'objet et dépassant la ligne de cote, flèches pleines (ramenées à l'extérieur quand la place manque), valeur au-dessus de la ligne de cote et lisible depuis le bas ou la droite, sans unité (les cotes sont en millimètres). Pour un diamètre ou un rayon, placez la cote à l'extérieur du cercle pour reporter la valeur sur le prolongement de la ligne de cote.

![Cotes d'esquisse](images/fr/sketch-dimensions.jpg)

*Longueurs, angle, diamètre Ø, rayons R (dont celui d'un arrondi) et longueur d'arc ⌒.*

### Contraintes : couleur, logos et verrouillage

Un segment, un arc, un cercle ou un sommet tenu par une **contrainte** ou une **cote** s'affiche en **violet**. Il ne peut plus être déplacé, étiré, pivoté, raccourci, arrondi ni chanfreiné directement : un avis rappelle alors comment le libérer. Seule la partie tenue est verrouillée : sur un rectangle dont seul le côté bas est coté, ce côté est violet et les autres restent libres tant qu'ils ne le déplacent pas.

**Indicateur de liberté** : en haut, au centre de la zone de dessin, un cartouche indique en permanence si l'esquisse est *entièrement contrainte*, ou combien de degrés de liberté il lui reste (« 1 degré de liberté » : une cote manque encore). Si deux cotes se contredisent, il passe en rouge et nomme les contraintes en conflit (« Sur-contrainte »).

![Indicateur de degrés de liberté](images/fr/sketch-freedom.jpg)

*L'indicateur de liberté en haut de la zone de dessin : ici, 11 degrés de liberté restent à contraindre.*

- **Modifier une cote** : double-cliquez la cote, tapez la valeur puis `Entrée`. La cote devient *imposée* (violette) et la géométrie est recalculée. Les longueurs, les angles et les diamètres / rayons de cercles peuvent être imposés ; le rayon ou la longueur d'un arc de contour restent des cotes de lecture.
- **Sélection attendue par contrainte** : *Horizontale / verticale*, *Bloquer* : 1 élément ; *Coïncidence* (extrémités les plus proches), *Tangente* (ligne/cercle ou deux cercles), *Longueur égale*, *Distances égales*, *Parallèle*, *Perpendiculaire*, *Concentrique*, *Rayon égal* : 2 éléments ; *Milieu* : un point et une ligne ; *Symétrie* : deux éléments (axe X ou Y le plus proche) ou deux éléments puis la ligne d'axe.
- **Appliquer une contrainte** : sélectionnez les éléments (pour deux côtés d'un même rectangle : clic sur le premier, `Ctrl`+clic sur le second), puis cliquez l'icône de la contrainte dans la barre *Contraintes* : elle est appliquée immédiatement et un bandeau bleu sous la barre indique le résultat (cliquez-le pour le fermer). L'icône *Horizontale / verticale* rend horizontal un élément plutôt couché et vertical un élément plutôt dressé. Le menu *Contraintes* (sous la barre) reste disponible pour toutes les variantes (Rayon égal, Distances égales…).
- **Logos des contraintes** : chaque contrainte géométrique affiche, à côté de l'objet contraint, un petit logo propre à son type :

| Logo | Contrainte | Logo | Contrainte |
| --- | --- | --- | --- |
| — | Horizontale | \| | Verticale |
| ∥ | Parallèle | ⊥ | Perpendiculaire |
| = | Longueur égale | ◎ | Concentrique |
| ⊃ sur une droite | Tangente | ○○ | Coïncidence |
| ◇ sur une droite | Milieu | cadenas | Point bloqué |
| ▷\|◁ | Symétrie | ∠ | Angle |

- **Supprimer une contrainte** : cliquez son logo (il devient violet foncé et l'objet contraint s'éclaircit), puis `Suppr` ou le petit ✕ rouge. Pour une cote : cliquez-la puis `Suppr`. L'objet libéré reprend sa couleur d'origine et redevient modifiable.
- Le survol d'un logo affiche le nom de la contrainte.

![Contraintes d'esquisse](images/fr/sketch-constraints.jpg)

*Ligne horizontale (logo —), côté du rectangle et cercle cotés : éléments contraints en violet ; logo sélectionné avec son ✕ de suppression.*

### Arrondir et chanfreiner un angle d'esquisse

Choisissez *Arrondir un angle* ou *Chanfreiner un angle* : un cercle repère chaque coin possible. Cliquez les coins à traiter (un second clic retire un coin), ou cliquez deux côtés qui se touchent. Dès le premier coin, une **saisie flottante** apparaît à côté du coin et l'aperçu se met à jour :

- **Arrondir un angle** : tapez le rayon **R**, puis `Entrée` (ou ✓). `Échap` (ou ✕) annule.
- **Chanfreiner un angle** : choisissez *Distance égale*, *Deux distances* (D1 sur le premier côté, D2 sur le second) ou *Distance et angle*, tapez les valeurs puis `Entrée`.
- Le nombre affiché (×2, ×3…) est le nombre de coins traités ensemble ; une valeur impossible (côtés trop courts) est signalée en rouge sous la saisie.
- Les angles déjà sélectionnés (`Ctrl` + clic dans l'outil Sélectionner) sont repris à l'ouverture de l'outil.

![Arrondi d'esquisse](images/fr/sketch-fillet.jpg)

*Arrondir un angle : coin choisi, rayon tapé dans la saisie flottante, aperçu en pointillés.*

![Chanfrein d'esquisse](images/fr/sketch-chamfer.jpg)

*Chanfreiner un angle : deux distances.*

### Décaler une forme

*Décalage* (menu *Retouches*) crée une copie parallèle d'une ligne, d'un arc, d'une courbe, d'un cercle, d'un rectangle ou d'un contour. La forme d'origine et ses cotes ne sont pas modifiées.

- **Forme** : sélectionnez-la avant la commande (plusieurs formes possibles), ou lancez *Décalage* puis cliquez-la. Le contour d'une face repris dans l'esquisse se décale d'un seul tenant, angles raccordés, quand tous ses segments sont sélectionnés ; un segment seul est décalé seul.
- **Au pointeur** : placez la souris du côté voulu. L'aperçu en pointillés et la distance de la **saisie flottante** suivent le pointeur ; la saisie se tient près de la forme sans la masquer ; la distance est négative à l'intérieur d'une forme fermée. Un clic crée le décalage.
- **Au clavier** : tapez la distance (décimales acceptées, dans l'unité affichée). Dès la première frappe, le côté est conservé ; l'aperçu se met à jour. Sans signe, le côté du pointeur est gardé. Pour une forme fermée, **-** décale vers l'intérieur et **+** vers l'extérieur ; pour une forme ouverte, **-** passe du côté opposé.
- `Entrée`, ✓ ou un clic dans le dessin valident ; `Échap` ou ✕ annulent. La copie est sélectionnée et l'outil *Sélectionner* revient.
- **Distance pilotée** : tapez `=Nom` (ou `=Nom/2 + 1`) à la place d'un nombre pour piloter la distance par un paramètre du projet. La copie reste alors **liée à sa forme d'origine** : quand le paramètre ou la forme d'origine change (cote, congé de la projection…), elle est recalculée, du même côté, et les extrusions qui en dépendent suivent. Une copie liée est recalculée seule : ne lui ajoutez pas de cote.
- Avec une distance numérique, la copie est **indépendante** : modifier ensuite une cote de la forme d'origine ne la déplace pas. Elle a ses propres côtés, que les autres commandes d'esquisse utilisent comme n'importe quelle forme. Quand deux contours s'entourent, un clic à l'intérieur du plus petit le choisit ; un clic entre les deux choisit la surface qui les sépare.

![Décalage d'esquisse](images/fr/sketch-offset.jpg)

*Décalage extérieur de 5 mm : aperçu en pointillés et distance saisie près de la forme.*

![Décalage piloté par un paramètre](images/fr/sketch-offset-parameter.jpg)

*Distance saisie sous la forme `=Paroi` : la copie reste liée à son paramètre.*

### Régions d'une esquisse et extrusion

Les contours fermés d'une esquisse délimitent des **régions**. Deux contours imbriqués en donnent deux : l'intérieur du plus petit, et la bande qui le sépare du plus grand, percée d'un trou.

- **Choisir** : un clic dans une région la sélectionne seule ; `Ctrl` (ou `Maj`) + clic en ajoute ou en retire une. Le geste est le même dans l'esquisse et dans la vue 3D. Les régions choisies au moment de *Valider* sont proposées à *Extruder*.
- **Extruder** : toutes les régions choisies sont extrudées en une seule étape ; le panneau indique leur nombre. Avec *Nouveau solide*, chaque région donne son propre corps ; le panneau indique *Corps créés : n* et, quand des régions se touchent par un contour (un cadre et sa région intérieure), propose *Fusionner les régions contiguës* (cochée par défaut) pour n'en faire qu'un seul corps. Les trous d'une région restent vides. Le groupe *Régions de l'esquisse* liste toutes les régions de l'esquisse (numéro, aire, largeur) : cochez-en une sans la cliquer, ce qui permet de choisir une région trop étroite pour le clic. Les *lamelles* (largeur moyenne sous 0,3 mm, souvent le résidu de contours presque confondus) sont signalées, dans la liste et par un avertissement quand l'une est sélectionnée.
- **Modifier l'esquisse ensuite** : les extrusions sont recalculées d'après leur région, désignée par les éléments de ses contours. Si la région n'existe plus (élément supprimé, contours qui se croisent désormais), un message nomme l'étape : son extrusion garde sa dernière forme. Si le recalcul empêchait une étape suivante de se calculer, l'esquisse est modifiée mais les extrusions gardent leur forme, et la raison est affichée.

![Extrusion de deux régions](images/fr/sketch-regions.jpg)

*Un rectangle et son décalage : les deux régions sélectionnées sont extrudées ensemble.*

![Liste des régions de l'esquisse](images/fr/extrude-regions.jpg)

*Le panneau Extruder liste les régions de l'esquisse (aire, largeur moyenne) : on les coche sans cliquer dans le dessin.*

![Corps créés et fusion des régions contiguës](images/fr/extrude-merge.jpg)

*Bas du panneau : nombre de corps créés et fusion des régions contiguës.*

### Insérer du texte

La commande *Texte* (menu *Tracés*) affiche ses réglages dans un **panneau à droite de la zone de dessin**, sans recouvrir les barres d'outils. Réglage par défaut : **Arial 12 pt Normal**.

- **Dans le dessin** : cliquez à l'emplacement voulu, puis tapez. Le texte s'affiche aussitôt, avec un **curseur clignotant** ; `←`, `→`, `Début`, `Fin`, `Retour arrière` et `Suppr` corrigent la saisie, `Entrée` valide et `Échap` annule. Un nouveau clic déplace le texte.
- **Dans le panneau** : le champ *Texte à insérer* montre le même texte ; saisir dans le champ met le dessin à jour en temps réel.
- **À la validation**, le texte est transformé en **formes 2D fermées** : chaque lettre devient une ou plusieurs surfaces (avec leurs trous : o, a, e…) que les commandes de volume utilisent comme n'importe quel profil. La police du système n'est lue que cette fois-là (le navigateur peut demander l'autorisation d'accéder aux polices) ; si elle est illisible, les lettres sont dessinées avec Atkinson Hyperlegible et l'esquisse le signale. Un **double-clic sur une lettre** rouvre la commande avec le texte et ses réglages : la validation remplace les lettres.
- **Police** : la liste propose les polices installées sur l'ordinateur, chaque nom écrit dans sa propre police ; le champ de recherche filtre la liste.
- **Hauteur (pt)** et **style** : liste des hauteurs en points ; boutons *Normal*, **G** (gras), *I* (italique), <ins>S</ins> (souligné) et ~~B~~ (barré). *Mise en page* règle l'espacement, l'angle et les alignements.

![Commande Texte de l'esquisse](images/fr/sketch-text.jpg)

*Commande Texte : le texte et son curseur dans le dessin, le panneau des réglages à droite.*

### Réglages de l'esquisse : où les trouver

Le bouton « Autres paramètres » n'existe plus : ses réglages sont rangés là où ils appartiennent.

- Les **paramètres de l'esquisse en cours** (nom, expression, unité) se trouvent dans *Projet › Paramètres du projet*, section « Paramètres de l'esquisse en cours ». Ils s'appliquent tout de suite.
- Le **pas minimal de la grille**, indépendant du projet, se règle dans *Fichier › Préférences*.
- Les formulaires *Contrainte par type…* et *Motif paramétrique…* s'ouvrent depuis les menus *Contraintes* et *Tracés*.
- Le nombre de côtés d'un polygone se saisit dans la saisie flottante du tracé ; les bornes d'une courbe d'équation s'affichent sous la barre avec la commande.

### Poignées et saisie flottante des commandes d'esquisse

Comme les commandes 3D, les commandes d'esquisse à valeurs affichent dans le dessin des **flèches** (tailles, distances, pas, quantités) et des **pastilles** (angles) à tirer : rayon d'un arrondi ; distances et angle d'un chanfrein ; angle et quantité de *Répéter en cercle* ; distances de *Répéter en grille* (une distance négative place les copies dans le sens opposé ; le nombre de copies de chaque direction se saisit avec sa distance, dans la saisie flottante) ; hauteur, espacement et angle d'un texte. Cliquer ou tirer une poignée ouvre à côté d'elle une **saisie flottante** : `Entrée` valide la commande, `Échap` l'annule. Les poignées gardent la même taille à l'écran quel que soit le zoom, et le panneau de la commande reste synchronisé avec elles.

**Répéter en cercle** : le bouton *Point de centre* du panneau, puis un clic dans l'esquisse, place le centre du réseau (accrochage sur les points, extrémités, milieux, centres de formes, intersections et l'origine). Sans choix, le centre est l'origine (0, 0). Un double-clic sur une copie d'un réseau existant le rouvre pour le modifier.

Les copies créées par *Copier en miroir*, *Répéter en cercle* et *Répéter en grille* prennent le **mode de tracé actif** (construction ou normal).

## 7. Commandes du menu Volumes

### Marquer un texte ou un dessin

La commande *Marquer* (menu *Volumes*) imprime en **relief** (ajout de matière) ou en **creux** (retrait) les surfaces d'une esquisse visible : lettres d'un texte, profils fermés. Elle est disponible dès qu'un corps fermé et une esquisse visible à surfaces fermées existent.

- **Esquisse ou texte à marquer** : sélectionnez avant la commande, ou pendant, une lettre ou une surface (un texte est pris en entier ; `Ctrl` + clic ajoute des surfaces). Sans surface choisie, tout ce qui est dessiné est marqué.
- **Face de projection** : cliquez la face plane du corps qui reçoit le dessin. Il y est projeté dans le sens de l'esquisse, comme une ombre ; une esquisse perpendiculaire à la face est refusée. Sans face, le dessin est imprimé dans le plan de l'esquisse posée sur le corps.
- **Type** et **hauteur ou profondeur** : mesurée depuis la face, le long de sa normale (poignée dans la vue ou saisie flottante).
- **Texte en miroir** : inverse le dessin de gauche à droite (utile pour une face vue de l'autre côté).

![Marquer un texte sur la face d'un corps](images/fr/emboss-text.jpg)

*Marquer : le texte « F3D » est projeté en relief sur la face haute de la boîte ; le panneau demande l'esquisse, la face, le type et la hauteur.*

### Régler les paramètres : poignées et saisie flottante

Les commandes à paramètres (mettre à l'échelle, répéter, copier en miroir, faire tourner, raccorder, percer, épaissir, nervure, marquer, évider, incliner une face, faces…) n'ouvrent plus de fenêtre : chaque valeur se règle **directement dans la vue 3D**.

- **Flèche** pour une distance, une translation, une épaisseur, un facteur d'échelle ou un nombre de copies ; **arc** pour un angle de rotation. Tirez la poignée : la valeur change et s'affiche à côté.
- **Cliquer une poignée** la sélectionne (orange) et affiche la **saisie flottante** près d'elle, sur l'objet, pour taper la valeur voulue (avec ✓ pour valider et × pour annuler). Cliquer une autre poignée ne crée pas de deuxième saisie : la même saisie passe à cette valeur, et la précédente reste mémorisée.
- Les **paramètres complexes** (axe, plan, côté, type, point de base…) ne chargent pas la saisie flottante : ils sont regroupés dans le **cadre des options**, en bas à droite de la vue. Une commande qui n'a que des choix (Combiner des corps, Aligner, Couper en deux…) n'affiche que ce cadre, avec *Valider* et *Annuler*.
- Quand le cadre a plusieurs sortes de champs, il les range en sections, toujours dans cet ordre : **Réglages** (listes de choix), **Mesures** (valeurs sans poignée) et **Résultat** (nouveau corps, ajouter au corps, retirer du corps). Une **ligne d'aide** sous un champ donne sa consigne (par exemple « Valeur négative : sens inverse. »).
- **Aperçu** : toutes les commandes de Volumes et de Retouches montrent leur résultat pendant le réglage, dès l'ouverture, et le recalculent à chaque changement (flèche, arc, saisie, choix). Le résultat est exactement celui que donnera *Valider* ; rien n'est ajouté aux étapes ni à l'arbre du projet avant la validation, et les clics continuent de porter sur les corps d'origine. Un corps retouché est remplacé à l'écran par son aperçu ; un corps créé, ou la matière ajoutée, apparaît en teinte éclaircie ; la matière retirée (coupe, perçage) apparaît en transparence.
- **Valeur impossible ou en cours de frappe** (« - », « 12. ») : le champ est entouré de rouge, l'aperçu garde le dernier résultat valide et *Valider* est bloqué tant que la valeur n'est pas calculable. Une flèche ou un arc tiré trop loin s'arrête à la dernière valeur possible.
- **Arcs** : chaque angle a sa pastille sur un arc tracé dans le plan de la rotation, avec un trait qui repère l'angle zéro ; la pastille suit la souris sans sauter, même au-delà d'un demi-tour. Nouveaux réglages par la vue : l'angle de dépouille, l'épaisseur de paroi et la seconde distance d'*Extruder* ; l'angle de pointe, l'angle de fraisure et la profondeur du lamage de *Percer*.
- `Entrée` ou *Valider* applique la commande ; `Échap`, *Annuler* ou × l'abandonne. La vue reste orientable pendant le réglage.

![Poignées de Mettre à l'échelle et saisie flottante](images/fr/parameter-handles.jpg)

*Mettre à l'échelle : une flèche par facteur X, Y, Z ; la saisie flottante est posée près de la flèche active (orange), le point de base est dans le cadre des options.*

| Commande | Rôle et prérequis |
| --- | --- |
| Nouvelle esquisse | Ouvre l'éditeur d'esquisse sur un plan. |
| Depuis un profil ou une face |  |
| Extruder | Extrude le profil fermé d'une esquisse ou une face plane d'un corps. La flèche, qui part du **centre de la surface** à extruder (son centre de gravité ; sur une surface courbe, le milieu de la surface), et la saisie près d'elle règlent la distance ; le **panneau Extrusion**, en périphérie de la vue, donne dans l'ordre :**Pousser / tirer** (case à cocher, `E`) : la face se déplace et le corps qui la porte grandit (distance positive) ou rétrécit (distance négative) ; Type, Sens et Opération ne s'appliquent pas. Sur une surface que l'extrusion ne sait pas traiter (flanc d'un cylindre, surface courbe), la case est **cochée d'office** et la flèche règle le rayon ou le décalage ;**Type** : *Extrusion* (profil plein) ou *Extrusion fine* (seule une paroi d'épaisseur donnée suit le contour, à l'intérieur, à l'extérieur ou centrée) ;**Surfaces** : nombre de profils et de faces extrudés. Pendant la commande, un clic sur un profil d'esquisse ou une face plane l'ajoute, un second clic le retire. Les profils d'esquisse sélectionnés par `Ctrl`/`Maj` + clic avant de lancer la commande sont tous repris ;**Sens** : *Une direction*, *Deux directions* (seconde distance de l'autre côté du plan) ou *Symétrique* (la distance est extrudée de chaque côté) ;**Mesure** : *Distance*, ou *Jusqu'à l'objet* : cliquez une surface ou un plan parallèle de destination, la distance est calculée jusqu'à lui (une surface non parallèle est refusée) ;**Angle de dépouille** (°) : positif, le profil se resserre en s'éloignant du plan ; négatif, il s'évase ;**Opération** : *Nouveau solide*, *Fusion* ou *Coupe*. Le programme la propose : l'extrusion ne touche aucun corps → nouveau solide ; elle s'appuie sur un corps vers l'extérieur → fusion ; elle pénètre dans un corps → coupe. Un choix fait à la main n'est plus recalculé.L'aperçu se met à jour à chaque réglage. La commande *Pousser / Tirer* du menu Retouches est fusionnée dans Extruder.Extruder une face : flèche, saisie de la distance et panneau Extrusion. |
| Faire tourner | Révolution : fait tourner le profil fermé d'une esquisse autour de l'**axe de rotation** choisi : axe X ou Y de l'esquisse, ou une ligne (ou un axe de construction) de l'esquisse ; le profil doit rester d'un seul côté de l'axe. Arc pour l'angle (négatif : autre sens). Si l'esquisse est posée sur un corps, le **résultat** est un nouveau corps, ou la matière est ajoutée au corps ou retirée du corps. |
| Balayer | Fait suivre à un profil fermé une trajectoire ouverte de la même esquisse. Esquisse posée sur un corps : nouveau corps, ajouter au corps ou retirer du corps. |
| Raccorder | Relie plusieurs esquisses à profil fermé (sélection multiple), ou une esquisse vers une section mise à l'échelle. |
| Épaissir | Donne une épaisseur à une face ou à une surface fermée d'esquisse. |
| Formes prêtes |  |
| Boîte, Cylindre, Sphère, Tore, Spire | Formes au tracé (voir § 5). |
| Tuyau | Sans esquisse sélectionnée : tuyau au tracé (voir § 5). Avec une esquisse contenant **une trajectoire ouverte** sélectionnée : tuyau qui suit la trajectoire, section **circulaire, carrée ou triangulaire**, taille (diamètre ou côté), **creux** (épaisseur de paroi) ou plein. |
| Détails |  |
| Percer | Sélectionnez une face plane d'un corps (ou une esquisse avec des points ou un cercle : un perçage sur chaque point ou cercle), puis *Percer*. Pendant le réglage, le corps percé est **légèrement transparent** : le perçage se voit à travers lui. Dans la vue :les deux **flèches vertes** déplacent le perçage sur la face ; un clic sur une autre face plane l'y place. Le **centre de la face** (centre du cercle d'une face circulaire ou annulaire, centre de gravité d'une autre face plane) est repéré par une croix cerclée : le perçage s'y **accroche** à moins de 14 pixels d'écran, au clic comme en tirant les flèches, et la croix devient pleine et verte ; en s'éloignant, il se détache. Ce repère n'est qu'un affichage ;les **flèches bleues** règlent la profondeur, le diamètre (en *Jeu*, *Taraudé* ou *Conique*, elle choisit la taille de vis la plus proche) et, pour un perçage lamé ou fraisé, le **diamètre de la tête** ; la pastille règle l'angle de pointe (ou de fraisure).cliquer une flèche ou une pastille ouvre, près d'elle, la **saisie flottante** de sa valeur (comme pour le cylindre) : la valeur tapée, jamais arrondie ni aimantée, met aussitôt à jour le panneau, la flèche et l'aperçu ; pour une flèche verte, c'est la distance dont le perçage est déplacé depuis sa position au moment du clic. `Entrée` ou la coche valide, `Échap` ou la croix rétablit la valeur d'avant sans fermer la commande ; une valeur invalide est refusée avec le même message que dans le panneau.Le **panneau Perçage** donne : **Face** (la face percée), puis les **Paramètres de forme** : *Étendue* (distance ou *À travers tout* ; le bouton à côté inverse le sens), *Type de perçage* (simple, lamé, fraisé), *Type de taraudage* (simple ; *Jeu* : perçage de passage d'une vis M3 à M36, ajustement serré, moyen ou large selon ISO 273 ; *Taraudé* : listes en cascade, chaque choix mettant à jour les suivantes : **Type de filetage** (profil métrique ISO par défaut, filetages unifiés ANSI UNC / UNF / UNEF, trapézoïdaux métriques ISO, ACME, tuyaux ISO, BSP et DIN en G cylindrique), **Taille** (diamètre nominal, « 30,0 mm » ou désignation en pouces « 1/4 »), **Désignation** (variantes de pas de cette taille, le pas gros ou la série courante en tête et par défaut), **Classe** de tolérance du filetage intérieur (6H par défaut en métrique ISO, 2B en unifié, 7H en trapézoïdal, 2G en ACME ; grisée pour les filetages G, sans classe), **Direction** (à droite par défaut ou à gauche) ; un champ garde sa valeur si elle existe encore pour le nouveau choix. La case **Mémoriser la taille** propose le même choix à la prochaine utilisation de Percer, même après redémarrage (préférence de l'utilisateur, pas une donnée du projet) ; décochée, la commande revient aux valeurs par défaut. L'avant-trou est percé au diamètre de la table des filetages et les filets modélisés suivent le profil (60°, 55°, 30° ou 29°), le pas et le diamètre majeur ; la classe est enregistrée mais la géométrie reste aux dimensions nominales. Un projet enregistré avec l'ancienne liste « Norme / Taille » s'ouvre à l'identique ; un filetage sans équivalent exact dans les nouveaux types est signalé à l'ouverture et conservé tel quel ; *Conique* : taraudage conique 1:16 ; en taraudé ou conique, la case **Filets modélisés** creuse les filets dans l'alésage, décochée elle garde une représentation symbolique, plus légère : hélice dessinée, géométrie lisse), *Extrémité* (plate ou en pointe, angle réglable) et les cotes à côté du schéma (profondeur, diamètre, diamètre et profondeur de la tête) ; enfin les **Objets à couper** : les corps traversés par l'axe sont cochés d'office, on peut en cocher ou décocher d'autres. *OK* valide, *Annuler* (ou `Échap`) abandonne. Un profil d'esquisse non circulaire donne un perçage simple à fond plat.Percer : flèches de déplacement (vertes), de profondeur et de diamètre (bleues), panneau Perçage. |
| Nervure / Multi-nervures | Crée une paroi le long d'une courbe ouverte (une seule pour la nervure, plusieurs pour les multi-nervures). |
| Marquer | Imprime un dessin ou un **texte** d'esquisse visible, en relief ou en creux, **projeté sur la face plane choisie** d'un corps (voir [Marquer un texte ou un dessin](#marquer-un-texte-ou-un-dessin)). |
| Copies |  |
| Répéter | Répéter en grille (rangées), en cercle, ou sur une trajectoire d'esquisse. **Répartition** : *Espacement* (le pas sépare deux occurrences) ou *Étendue* (le pas, ou l'angle, est la distance totale ; 360° répartit sur un tour). **Occurrences à supprimer** : saisissez leurs numéros (« 3, 5-6 » ; 1 est l'original). **Mode Opérations** : au lieu d'un corps, reproduit des étapes de l'historique (voir les nouveautés). |
| Copier en miroir | Copie symétrique d'un corps par rapport à un plan global (position réglable par flèche), à la **face plane sélectionnée** du corps, ou à un **plan de construction**. **Mode Opérations** : reproduit des étapes de l'historique de l'autre côté du plan. |
| Entre projets |  |
| Transférer des corps | Avec des corps sélectionnés : les envoie dans un **nouveau projet** (fichier .forma.json, géométrie figée), ou importe ici les corps d'un autre projet. Sans sélection : importe les corps d'un autre projet Forma.3D. |

## 8. Commandes du menu Retouches

| Commande | Rôle et prérequis |
| --- | --- |
| Faces |  |
| Décaler la face | Fait glisser une face plane le long de sa normale, dans un sens ou dans l'autre ; les faces voisines s'allongent (ce n'est pas une extrusion). Quand la surface sélectionnée est faite de **plusieurs facettes non coplanaires** (surface courbe d'un corps converti depuis un maillage), **toute la surface sélectionnée** est décalée le long de ses normales, et pas seulement la facette cliquée. |
| Déformer une face | *Déplacer la face* (X, Y, Z ; les faces voisines suivent) ou *Bomber la face* : la face devient une grille de faces (finesse 1 à 6) soulevée en forme libre lisse, hauteur au centre réglable par flèche (négative : creux). |
| Aligner la face sur un plan | Ramène une face plane sur un plan global ou un plan de construction. |
| Incliner une face | Incline une face plane d'un angle donné (dépouille). |
| Arêtes |  |
| Chanfreiner `Shift`+`C` | Chanfreine les arêtes sélectionnées ou celles d'un angle (sélectionnez d'abord au moins une arête ou un angle : une face seule laisse la commande grisée ; une fois le panneau ouvert, cliquer une face ajoute les arêtes qui l'entourent) ; cochez **Arrondir** dans le panneau pour un arrondi (congé). La commande *Arrondir* est fusionnée dans Chanfreiner. |
| Corps |  |
| Évider | Creuse un corps fermé en gardant une épaisseur de paroi, avec ou sans ouverture de la face sélectionnée. **Direction** de la paroi : intérieur (dimensions extérieures conservées), extérieur (le corps devient la cavité) ou les deux côtés. |
| Mettre à l'échelle | Met un corps à l'échelle (facteurs X, Y, Z, autour de son centre ou de l'origine). |
| Combiner des corps | Réunit deux corps fermés, retire le corps outil du corps cible ou garde leur partie commune. Le **corps outil** se désigne avec le bouton *Sélectionner* du panneau puis un clic sur le corps, dans la vue ou dans l'explorateur ; le bouton affiche alors son nom et la croix le désélectionne. *Réunir* deux corps qui se touchent ou se recouvrent les fusionne en un seul, qui garde le nom du corps cible : le corps outil ne subsiste pas. |
| Découpes |  |
| Couper en deux | Sépare un corps en deux corps, par un plan. |
| Diviser les faces / Diviser par silhouette | Trace une limite sur les faces, selon un plan ou selon le contour vu depuis une direction, sans séparer le corps. *Diviser les faces* se règle avec deux boutons : la face à diviser et le plan de coupe. |
| Couper un objet | Coupe une esquisse (objet 2D) le long d'un plan de construction, d'une face plane ou d'une surface d'esquisse, prolongé à l'infini. |
| Placement |  |
| Déplacer / Copier | Translation et rotation par poignées ou par valeurs. |
| Aligner | **Face sur face** : `Ctrl`+clic sur une face de l'objet à déplacer, puis sur la face d'arrivée d'un autre objet ; l'objet vient se poser dessus (faces en contact ou, avec *Inverser*, dans le même sens), avec un écart et un angle autour de la normale réglables par poignées. Avec plusieurs objets sélectionnés (sans faces) : aligne leurs minimums, centres ou maximums sur un objet de référence. |
| Suppression |  |
| Supprimer `Suppr` | Supprime l'objet sélectionné. |

### Décaler la face

![Décaler une face](images/fr/stretch.jpg)

*Décaler la face : la flèche sur la face, la saisie de la distance à son bout et, en bas à droite, le cadre des options (Jusqu'à une surface) ; la face glisse, les faces voisines s'allongent.*

### Bomber une face

![Face bombée](images/fr/face-bulge.jpg)

*Déformer une face › Bomber la face : la face avant est devenue une surface lisse, soulevée de 6 mm au centre.*

### Arrondir et chanfreiner

Sélectionnez des arêtes, des faces et/ou des angles, puis *Chanfreiner*. La case **Arrondir** du panneau choisit le résultat : cochée, un arrondi de *rayon* donné ; décochée, un chanfrein (*à distance égale*, *angle et distance* ou *à deux distances*). Le panneau et les **poignées de la vue**, posées sur la première arête, suivent la case : flèche du rayon pour l'arrondi ; flèche de la distance le long d'une face, seconde flèche le long de l'autre face (deux distances) ou arc de l'angle pour le chanfrein. La touche `Maj`+`F` ouvre Chanfreiner avec la case Arrondir cochée, `Maj`+`C` en mode Chanfrein. Pendant le choix, cliquer une arête, une face ou un angle ajoute ses arêtes (un second clic les retire). Arête saillante : la matière est retirée ; arête rentrante : elle est ajoutée ; trois arêtes arrondies qui se rejoignent forment un coin sphérique. Le résultat s'affiche en **aperçu** dès la première arête, avec la valeur par défaut, et suit la flèche ou la saisie ; la flèche s'arrête à la plus grande valeur possible, et une valeur trop grande saisie est signalée dans le panneau (l'aperçu garde alors le dernier résultat valide). Les arêtes choisies restent tracées à leur place d'origine et se cliquent toujours sur le corps d'origine. *Valider* enregistre exactement ce que montre l'aperçu, *Annuler* ou `Échap` le retire.

![Panneau Arrondir](images/fr/fillet-panel.jpg)

*Chanfreiner, case Arrondir cochée : nombre d'arêtes, rayon et aperçu de l'arrondi.*

![Résultat de l'arrondi](images/fr/fillet-result.jpg)

*Le résultat, avec coins sphériques.*

## 9. Le mode Maillage

Un **corps de maillage** est fait de triangles, comme un fichier STL : il n'a pas d'historique de forme exacte. Les fichiers STL, OBJ et 3MF importés en sont, comme les corps produits par les commandes ci-dessous. Ils gardent leur **teinte dorée** dans tous les modes ; les corps Modèle gardent leur couleur habituelle, même en mode Maillage ou Esquisse.

![Onglets Modèle, Maillage, Esquisse](images/fr/workspace-tabs.jpg)

*Les onglets d'espace de travail : ici l'esquisse est en attente pendant que l'onglet Modèle est affiché.*

- Cliquez l'onglet **Maillage** : les barres MAILLAGES, PRÉPARATION et RETOUCHES du maillage remplacent VOLUMES et RETOUCHES. Chaque barre montre toutes ses commandes ; son titre ouvre le menu (miniatures et libellés).
- Une commande ouvre un **panneau** à droite : corps concerné, état du maillage (nombre de faces, fermé ou ouvert, groupes), paramètres, puis *Valider*. Chaque commande est une étape : `Ctrl`+`Z` l'annule.
- **Un corps de maillage ne se modifie qu'avec les commandes de l'onglet Maillage.** Dans l'onglet Modèle, dès qu'un corps de maillage (ou une de ses faces) fait partie de la sélection, les commandes Volumes et Retouches qui agiraient dessus sont grisées et leur info-bulle l'explique ; les raccourcis (`E`, `Maj`+`F`, `M`, `Suppr`…) affichent le même message, et *Déplacer* et *Supprimer* sont désactivés dans le menu contextuel de l'arbre du projet. Une esquisse posée sur un maillage reste possible, mais son extrusion crée toujours un nouveau corps. Restent utilisables : formes prêtes, esquisse, transfert des corps, plan, import, vue en coupe, copie et export. Pour transformer le maillage en corps Modèle, utilisez *Retouches › Convertir en corps Modèle* de l'onglet Maillage.
- **Esquisse en attente** : pendant une esquisse, cliquer *Modèle* ou *Maillage* l'interrompt sans la perdre ; l'onglet *Esquisse* (« en attente ») la reprend exactement dans son état. Seuls *Annuler* et *Valider* la ferment.

![Barres du mode Maillage](images/fr/mesh-toolbar.jpg)

*Les barres du mode Maillage et le groupe Sélection.*

### Sélectionner dans un maillage

Le groupe **SÉLECTION** règle ce que sélectionne un clic sur un corps de maillage : *Corps entier* (par défaut : les commandes s'appliquent à tout le corps), *Triangle*, *Région* (faces voisines dont la normale reste dans l'angle indiqué) ou *Groupe de faces*. `Ctrl`+clic ajoute ou retire une région. Les commandes qui portent sur des faces (créer un groupe, créer un pont, poser sur un plan…) passent d'elles-mêmes en sélection de faces. *Groupes* affiche les groupes de faces en couleur.

![Menu Maillages](images/fr/mesh-menu-create.jpg)

*Menu Maillages.*

![Menu Préparation du maillage](images/fr/mesh-menu-prepare.jpg)

*Menu Préparation.*

### Maillages

| Commande | Rôle |
| --- | --- |
| Importer un objet 3D | Commande **unique** pour les fichiers **STEP** (`.step`, `.stp` : AP203, AP214, AP242, déjà en mm), **STL, OBJ et 3MF**. Le fichier est analysé : les triangles reliés entre eux forment un objet, et chaque objet détecté est inséré comme **corps de maillage séparé** (« Maillage 1 », « Maillage 2 »… ; un objet unique garde le nom du fichier). Choisissez l'**unité** de la conception d'origine (mm, cm, m, pouces, pieds) pour STL, OBJ et 3MF, qui n'en contiennent pas. Pour un design Fusion 360, exportez-le d'abord en STEP. |
| Convertir en maillage | Convertit un corps Modèle (solide ou surface) en corps de maillage. Finesse grossière, moyenne, fine ou personnalisée (longueur d'arête maximale) ; le corps d'origine peut être conservé. |
| Esquisse de coupe | Crée une esquisse contenant la **ligne de coupe** du corps par un plan (plan XY, XZ ou YZ passant par le centre du corps, plan d'origine, face sélectionnée ou plan de construction, avec un décalage). La simplification réduit le nombre de points ; l'esquisse s'ouvre pour y tracer la géométrie voulue. |

### Préparation

| Commande | Rôle |
| --- | --- |
| Réparer | *Fermer les trous*, *Assembler et nettoyer* (soudure des sommets, doublons, triangles nuls, orientation des faces), *Fermer les trous avec remplissage lissé* ou *Reconstruire* : le corps est revoxelisé en un volume fermé (densité et décalage réglables). |
| Détecter les groupes de faces | Découpe le corps en groupes d'après l'**angle entre faces voisines** (méthode rapide) ou en faces planes (méthode précise) ; les groupes plus petits que le rapport de surface minimal rejoignent leur voisin. |
| Fusionner des groupes de faces | Réunit en un seul les groupes sélectionnés (mode de sélection *Groupe de faces*, `Ctrl`+clic). |
| Créer un groupe de faces | Crée un groupe avec les faces sélectionnées. |

![Groupes de faces et panneau Réparer](images/fr/mesh-groups.jpg)

*Les groupes de faces du bloc en couleur, et le panneau Réparer sur la sphère ouverte (1 trou).*

### Retouches

![Menu Retouches du maillage](images/fr/mesh-menu-modify.jpg)

*Menu Retouches.*

![Panneau Relief d'après une image](images/fr/mesh-panel.jpg)

*Le panneau d'une commande : Relief d'après une image.*

| Commande | Rôle |
| --- | --- |
| Remailler | Affine ou désaffine les faces autour d'une **longueur d'arête cible** (boutons *Affiner ×2*, *Désaffiner ×2*), sur le corps ou les faces sélectionnées ; les arêtes vives sont conservées. |
| Simplifier | Réduit le nombre de faces (proportion gardée ou nombre de faces) en préservant la forme et les bords. |
| Couper par un plan | *Découper* (garder un côté), *Scinder le corps* (deux corps) ou *Scinder les faces* (deux groupes de faces) ; le remplissage *Plat* bouche la coupe pour garder un corps hermétique. |
| Évider | Creuse le corps : épaisseur et direction (intérieure, extérieure, symétrique). |
| Combiner des corps | Réunit le corps sélectionné avec les corps outils, en retire les autres corps ou garde leur partie commune (`Ctrl`+clic) ; les corps doivent être fermés. |
| Lisser | Lisse les zones rugueuses : *Lisse* (conserve le volume), *Laplacien* (plus fort) ou *Subdivision puis lissage* (arrondi) ; intensité et nombre d'itérations. |
| Lisser les bords | Adoucit le contour des faces sélectionnées, ou les bords ouverts du corps. |
| Retourner les faces | Retourne les faces sélectionnées (ou tout le corps). |
| Reboucher | Supprime les faces sélectionnées et comble le trou par une pièce raffinée et lissée ; sans sélection, comble tous les perçages du corps. |
| Créer un pont | Relie deux régions situées de part et d'autre d'un trou (clic sur la première, `Ctrl`+clic sur la seconde) par une bande de faces ; la densité règle le nombre de rangées. |
| Poser sur un plan | Pose la face sélectionnée sur un plan (le corps tourne autour de la face puis glisse jusqu'au plan) ; *Inverser* la retourne. |
| Relief d'après une image | Relief (ou gravure) d'après la luminosité d'une **image** projetée sur les faces sélectionnées ou le corps : distance, résolution, échelle, rotation, décalage, répétition en grille, projection. |
| Séparer | Sépare les zones non reliées en corps distincts, détache les faces sélectionnées, ou fait un corps de chaque groupe de faces. |
| Déplacer / Pivoter | Même manipulateur que les volumes : flèches (axe), carrés (plan), anneaux (rotation) ou saisie de la distance selon X, Y, Z ; case *Copier* pour déplacer une copie. Pas de panneau intermédiaire. |
| Mettre à l'échelle | Échelle uniforme ou par axe, depuis le centre du corps, le centre de sa base ou l'origine. |
| Supprimer `Suppr` | Supprime les faces sélectionnées ; sans face sélectionnée, supprime les corps sélectionnés. |
| Convertir en volume | Convertit un corps de maillage **fermé** en volume (corps du mode Volumes) ; la commande a maintenant son icône dans la barre Maillage (méthode *Facettes*, ou *Prismatique* qui aplanit exactement les groupes de faces plans). Un maillage ouvert est refusé : réparez-le d'abord. |

![Relief d'après une image](images/fr/mesh-texture.jpg)

*Relief d'après une image : un damier en relief sur le dessus du bloc.*

## 10. Repères, Import, Contrôle

- **Plan** : crée un plan de construction sur la face ou le plan sélectionné ; sinon, choisissez le plan d'origine dans le repère. Le plan se place ensuite **comme un volume** : flèches (déplacement selon un axe), carrés (déplacement dans un plan), anneaux (rotation) ou saisie d'une distance selon X, Y ou Z ; le bouton « ⋯ » ouvre les valeurs de translation et de rotation. La copie est réservée aux volumes.
- **Image** : importe une image de référence. **Objet 3D** : se trouve désormais dans l'onglet [Maillage](#9-le-mode-maillage), commande *Importer un objet 3D*. **Dessin SVG** : importe un dessin vectoriel SVG.
- **Coupe** : crée un **plan de coupe visuel** à partir du plan de l'origine, du plan de construction ou de la face plane sélectionnés. La coupe s'applique en aperçu ; la flèche perpendiculaire au plan, le panneau et la saisie flottante règlent le décalage (une valeur négative est acceptée) et le bouton du panneau inverse le côté masqué ; *Valider* crée le plan, *Annuler* ou `Échap` ne crée rien. C'est un effet d'affichage : les objets, l'historique, les mesures et les exports restent ceux de la scène entière. La section des volumes fermés est couverte d'une surface hachurée jaune et noire (ce n'est pas une face réelle : elle n'est ni sélectionnable ni support d'esquisse). La partie masquée n'existe plus pour la souris : un clic la traverse et atteint ce qui est visible derrière (faces intérieures, corps enfermés), et toutes les commandes restent utilisables. Les plans sont listés dans l'explorateur, groupe *Plans de coupe* : œil pour afficher ou masquer (un seul plan actif à la fois), double-clic pour modifier, clic droit pour modifier, renommer ou supprimer. Le plan suit son plan de départ s'il est déplacé ; s'il est supprimé, le plan de coupe garde sa dernière position. Sans plan sélectionné, le bouton masque le plan actif.

## 11. L'arbre du projet

![Arbre du projet](images/fr/navigator.jpg)

*L'arbre du projet.*

![Menu contextuel d'un objet](images/fr/context-menu.jpg)

*Clic droit sur un objet.*

- L'arbre du projet liste les paramètres du document, l'origine, les corps, les esquisses, les plans et les images ; l'œil masque ou affiche un objet.
- Le **clic droit** sur un objet propose : Déplacer, **Convertir en volume** (corps de maillage fermé seulement), Copier, Coller et Supprimer (l'export au clic droit est réservé aux volumes).
- L'ascenseur n'apparaît qu'au survol de l'arbre du projet.

## 12. Les étapes

![Menu des étapes](images/fr/history-menu.jpg)

*Clic droit dans la liste des étapes : fusionner la sélection.*

- Chaque étape est une ligne. **Clic droit › Modifier** (ou double-clic) rouvre les paramètres de la commande d'origine dans le cadre d'options (par exemple rayon, épaisseur de paroi et hauteur d'un tube) : le modèle complet, étapes suivantes comprises, est recalculé en direct à l'écran. **Valider** ou `Entrée` applique la modification et rejoue toutes les étapes suivantes, sans perdre aucune étape ni créer de branche ; `Échap` abandonne.
- **Modification incompatible** : si une étape suivante ne peut plus être recalculée (corps disparu, arête introuvable, chanfreins qui se chevauchent…), le cadre nomme la première étape en cause et la raison, la validation est bloquée et l'historique reste exactement tel qu'il était. Les étapes annulées ou fusionnées ne se modifient pas.
- `Ctrl`+`Z` / `Ctrl`+`Y` annulent et rétablissent. Annuler une commande qui avait masqué son esquisse la réaffiche.
- **Clic droit** : *Fusionner la sélection* (au moins deux commandes consécutives cochées ; un clic droit sur une commande la coche), *Modifier*, *Tout désélectionner*.

## 13. Menu Projet : les paramètres

![Gestionnaire des paramètres](images/fr/parameters.jpg)

*Projet › Paramètres : le tableau Nom / Valeur du projet affiché.*

- **Ajouter** : le bouton *+* crée une ligne (nom, valeur, unité). Le nom commence par une lettre (les accents sont permis : `Épaisseur`), sans espace, et n'est ni un nom réservé (`pi`, `sin`, `mm`…) ni déjà pris, y compris par un paramètre local d'esquisse. La valeur est un nombre ou une expression (`Largeur/2 + 5 mm`).
- **Modifier** : double-clic sur le nom ou la valeur d'une ligne validée. Renommer ne change pas la géométrie : les champs affichent le nouveau nom et les cotes d'esquisse sont mises à jour. Changer l'unité conserve la grandeur (120 mm devient 12 cm). Changer la valeur recalcule toutes les étapes liées.
- **Utilisation** : chaque ligne indique le nombre d'étapes qui l'emploient ; cliquer ce nombre en déplie la liste.
- **Supprimer** : *×*. Si le paramètre est employé, un avertissement liste les étapes concernées ; après confirmation elles sont marquées en erreur (« paramètre supprimé »), jamais remplacées par zéro, et gardent leur dernier résultat valide.
- **Valider** : une seule transaction. Si une étape ne peut plus être calculée (par exemple une paroi plus épaisse que la pièce), rien n'est modifié et le message nomme l'étape en cause et les étapes bloquées en aval.
- **Utiliser un paramètre** : saisissez `=Nom` (ou `=Nom/2 + 5 mm`) dans un champ de longueur, d'angle ou de nombre, *à la création* (saisie flottante, y compris largeur, longueur et rayon pendant le tracé d'une forme (boîte sur un plan oblique exceptée), cadre d'options, hauteur ou profondeur du panneau d'extrusion, rayon, distances et angle du panneau Arrondir / Chanfreiner, profondeur, diamètres et angles du panneau Percer, y compris la hauteur d'une boîte ou d'un cylindre) comme dans clic droit › *Modifier*. L'objet porte la valeur résolue et sa liaison dans une seule étape (pastille *=*) ; la poignée 3D d'un champ lié ne se tire pas. Un paramètre de longueur n'entre pas dans un champ d'angle, et inversement. **Pas encore** : les commandes dont le champ n'a pas d'équivalent dans l'éditeur d'étape : un message l'indique, saisissez une valeur fixe puis liez-la avec *Modifier*. Dans une cote d'esquisse, écrivez directement le nom du paramètre.

> **Astuce** · Annuler (`Ctrl`+`Z`) défait une modification de paramètres comme n'importe quelle étape. Limite : sur les corps encore calculés par l'ancien moteur (étiquette *Maillage* dans l'arbre), les arêtes d'un congé ou d'un chanfrein sont mémorisées par leurs coordonnées ; un paramètre qui les déplace peut changer le résultat, mais un avertissement s'affiche quand le congé n'est plus certain de retrouver ses arêtes. Sur les corps du nouveau noyau, elles sont retrouvées par leur nom.

## 14. Projets et exports

![Menu Fichier](images/fr/export.jpg)

*Le menu Fichier.*

- **Nouveau** (`Ctrl`+`N`), **Ouvrir** (`Ctrl`+`O`), **Enregistrer** (`Ctrl`+`S`), **Enregistrer sous** : projets au format `.forma.json`.
- **Quitter** (`Alt`+`F4`), dernière entrée du menu Fichier : ferme l'application. S'il reste des modifications non enregistrées, la fenêtre de confirmation décrite plus bas s'affiche.
- **Exporter en STL** (binaire), **en OBJ** ou **en STEP** (ISO 10303-21, en mm : surfaces exactes et nom des corps pour les pièces calculées par le nouveau noyau, solide facetté pour les autres : l'arbre du projet marque d'une étiquette *Maillage* les corps concernés, et un message demande confirmation avant un export STEP qui en contient) : la sélection si des objets sont sélectionnés, sinon toute la scène visible. Le fichier porte le nom du premier objet sélectionné, sinon celui du projet enregistré, sinon *scene-forma*. Le **clic droit sur un volume** (ni maillage, ni esquisse) propose aussi Export STL, Export OBJ et Export STEP (toute la sélection si le volume en fait partie).

> **Astuce** · Les coordonnées exportées sont en millimètres, dans le repère de la scène. Les formes courbes non retouchées (sphère, cylindre, cône, tore, spire, tuyau) sont exportées à la [précision d’export](#préférences) choisie dans les Préférences.

### Onglets de projets

- **Nouveau projet** (ou **+** à droite des onglets) ouvre un projet vierge dans un nouvel onglet ; le projet en cours reste ouvert dans le sien.
- **Ouvrir** place le projet dans un nouvel onglet. Si l'onglet affiché est vierge, il est réutilisé ; si le fichier est déjà ouvert, son onglet est simplement affiché.
- Cliquez un onglet pour l'afficher : chaque projet garde son historique, annuler / rétablir et son esquisse en cours.
- Le **point orange** dans un onglet (et à côté du nom du projet) signale des modifications non enregistrées. Changer la vue ou les panneaux ne compte pas comme une modification.
- **×** ferme l'onglet ; une confirmation est demandée s'il n'est pas enregistré.

### Fermer l'application

Si un projet ouvert n'est pas enregistré, la croix de la fenêtre ne ferme pas l'application : une fenêtre liste les projets concernés et propose *Enregistrer et quitter* (quand seul le projet affiché est concerné), *Quitter sans enregistrer* ou *Annuler*. Pour enregistrer les autres projets, affichez leur onglet puis `Ctrl`+`S`.

**Fichier › Quitter** et `Alt`+`F4` suivent le même chemin que la croix de la fenêtre, y compris quand le curseur est dans un champ de saisie.

## 15. Raccourcis clavier

Les raccourcis à une lettre sont ignorés quand le curseur est dans un champ de saisie ou quand une fenêtre est ouverte. Une commande indisponible ne fait rien et sa raison s’affiche dans la barre d’état. Avec un clavier AZERTY, les lettres suivent la disposition du clavier ; `AltGr`+lettre (`€`, `@`…) ne déclenche jamais de commande. Réservés pour plus tard (inactifs) : `Alt`+`A`, `Alt`+`T`, `Ctrl`+`M`. Inchangés : `Alt`+`F4`, `F1`, `Échap`, `Entrée`, `Tab`.

### Mode Modèle (hors esquisse)

| Raccourci | Action |
| --- | --- |
| `Ctrl`+`N` / `Ctrl`+`O` / `Ctrl`+`S` | Nouveau / Ouvrir / Enregistrer |
| `Ctrl`+`Maj`+`E` | Exporter : ouvre le menu Fichier sur les entrées d’export |
| `Ctrl`+`Z` / `Ctrl`+`Y` | Annuler / Rétablir |
| `Ctrl`+`T` | Afficher ou masquer l’arbre du projet |
| `Ctrl`+`Maj`+`P` | Projet › Paramètres |
| `S` | Nouvelle esquisse |
| `E` | Extruder (Pousser / tirer) ; dans le panneau, coche ou décoche Pousser / tirer |
| `P` | Extruder en mode Couper |
| `Maj`+`R` | Faire tourner |
| `B` | Balayer |
| `Maj`+`L` | Raccorder |
| `H` | Percer |
| `Maj`+`F` | Chanfreiner, case Arrondir cochée |
| `Maj`+`C` | Chanfreiner (chanfrein) |
| `Maj`+`H` | Évider |
| `Maj`+`D` | Incliner une face |
| `Alt`+`L` / `Alt`+`C` | Répéter en grille / en cercle |
| `M` | Copier en miroir |
| `Alt`+`P` | Plan de construction |
| `Alt`+`U` / `Alt`+`S` / `Alt`+`I` | Combiner : Réunir / Soustraire / Intersecter |
| `Ctrl`+`Maj`+`X` | Vue en coupe (activer / désactiver) |
| `0 (pavé num.)` | Vue isométrique |
| `F` | Zoom ajusté : cadre les objets visibles |
| `W` | Mode d'affichage suivant |
| `Suppr` | Supprimer l’objet sélectionné (en mode Maillage : les faces sélectionnées, sinon le corps) |

### Éditeur d’esquisse

| Raccourci | Action |
| --- | --- |
| `L` | Ligne |
| `R` | Rectangle 2 points |
| `C` | Cercle centre et rayon |
| `A` | Arc par le centre |
| `Maj`+`S` | Spline interpolante |
| `K` | Ouvre le menu Contraintes (n’applique rien seul) |
| `D` | Coter |
| `Ctrl`+`Z` / `Ctrl`+`Y` / `Ctrl`+`C` / `Ctrl`+`V` | Annuler, rétablir, copier, coller |

### Mode Maillage

Seule la touche `Suppr` est conservée.

### Pilotage par une IA

Un assistant compatible MCP (*Model Context Protocol*), comme Claude Code, GitHub Copilot (VS Code), Cursor, OpenAI Codex, Gemini CLI, Mistral Vibe ou Grok Build, peut modéliser dans Forma.3D : paramètres ; esquisses sur un plan ou une face, avec contraintes et cotes ; tous les volumes et les retouches (extruder, faire tourner, balayer, raccorder, percer, répéter, copier en miroir, arrondir, chanfreiner, évider, combiner, couper…) ; les commandes du mode Maillage ; la modification des étapes de l’historique ; l’ouverture, l’enregistrement, l’import et l’export de fichiers ; des images de la vue 3D pour vérifier son travail. Chaque action de modélisation crée une étape ordinaire de l’historique, modifiable à la main. Une étape dont le calcul échoue est annulée ; rien n’est exécuté pendant qu’une esquisse ou une commande est ouverte ; un fichier existant n’est remplacé que sur demande. Le programme ne fait lui-même aucun appel à une IA.

**Installation de l’agent** : l’installateur (.exe) propose, après le choix de la langue, d’installer l’agent IA. Il vous demande dans quel répertoire de travail le copier (par défaut « Documents\\Forma Studio Agent », environ 100 Mo) et **quels clients IA configurer**, plusieurs choix étant possibles : Claude Code / Claude Desktop, GitHub Copilot (VS Code), Cursor, OpenAI Codex, Gemini CLI, Mistral Vibe, Grok Build. Il copie le serveur MCP, un Node.js portable, le manuel, un dossier `Projets` et, pour chaque client coché seulement, l’agent « forma3d-modeler » et la déclaration du serveur : `.claude/`, `.mcp.json` et `claude_desktop_config.json` (Claude), `.github/` et `.vscode/mcp.json` (Copilot), `.cursor/` (Cursor), `.codex/config.toml` (Codex), `.gemini/settings.json` et `GEMINI.md` (Gemini CLI), `.vibe/config.toml` (Vibe), `.grok/config.toml` (Grok Build), avec `AGENTS.md` et les compétences `.agents/skills` pour les clients qui les lisent. Votre choix est conservé lors d’une mise à jour ; relancer l’installateur et décocher un client retire ses fichiers. Forma Studio démarre ensuite avec son serveur disponible ; s’il est fermé, le serveur le relance. Pour l’utiliser avec Claude Code, ouvrez un terminal dans ce répertoire et lancez `claude`.

**Avec GitHub Copilot** : ouvrez le répertoire de l’agent dans VS Code (extension GitHub Copilot Chat), passez la vue Chat en mode Agent, démarrez le serveur « forma3d » (commande « MCP : Liste des serveurs ») et acceptez de lui faire confiance, puis choisissez l’agent « forma3d-modeler » dans le sélecteur d’agents. La version Copilot est générée à partir de celle de Claude ; son comportement dépend du modèle choisi dans Copilot.

**Avec Cursor** : ouvrez le répertoire de l’agent dans Cursor. Il y trouve la déclaration du serveur (`.cursor/mcp.json`), le sous-agent « forma3d-modeler » (`.cursor/agents/`), les consignes (`AGENTS.md`) et les compétences (`.agents/skills`). Ouvrez les paramètres de Cursor, rubrique MCP, et activez le serveur « forma3d » ; puis, dans le chat en mode Agent, demandez une pièce ou invoquez le sous-agent « forma3d-modeler ». Cette configuration suit la documentation et des guides de Cursor, mais n’a pas été essayée avec lui.

**Avec Codex, Gemini CLI, Mistral Vibe ou Grok Build** : GPT, Gemini, Mistral et Grok sont des modèles ; ce qui compte est le client en ligne de commande qui les fait tourner. Ces quatre clients lisent les consignes du répertoire (`AGENTS.md`, ou `GEMINI.md` pour Gemini) : ils n’ont pas besoin d’un agent dédié, car ces fichiers contiennent les consignes complètes de l’agent « forma3d-modeler ». Les compétences sont dans `.agents/skills` ; si le client ne les charge pas, les consignes lui demandent de lire `.agents/skills/forma3d-mcp/SKILL.md` avant de modéliser. Dans tous les cas, lancez le client depuis le répertoire de l’agent. Ces configurations suivent la documentation de chaque client mais n’ont pas été essayées avec chacun.

#### OpenAI Codex

- Configuration du serveur : `.codex/config.toml` (table `[mcp_servers.forma3d]`). Codex ne charge la configuration d’un dossier que si vous l’avez approuvé (« trusted »).
- Consignes : `AGENTS.md` ; compétences : `.agents/skills`, chargées par Codex.
- Lancez `codex` dans le répertoire de l’agent, puis tapez `/mcp` : le serveur « forma3d » doit apparaître connecté, avec ses outils.

#### Gemini CLI

- Configuration du serveur : `.gemini/settings.json` (clé `mcpServers`). Consignes : `GEMINI.md`.
- Lancez `gemini` dans le répertoire de l’agent, puis `/mcp` pour vérifier que « forma3d » est connecté.
- Le chargement automatique des compétences n’est pas vérifié : les consignes demandent de lire `forma3d-mcp/SKILL.md` avant de modéliser.
- Google indique que Gemini CLI est remplacé par Antigravity CLI pour certains comptes depuis le 18 juin 2026 : ce client range sa configuration ailleurs, et l’installateur ne la prépare pas.

#### Mistral Vibe

- Configuration du serveur : `.vibe/config.toml` (entrée `[[mcp_servers]]`, `transport = "stdio"`). Consignes : `AGENTS.md` ; compétences : `.agents/skills`.
- Vibe ne charge la configuration, les consignes et les compétences d’un dossier que si vous l’avez approuvé (« trusted folder »).
- Lancez `vibe` dans le répertoire de l’agent ; la commande `/mcp` affiche les serveurs et permet de les activer ou de les masquer.

#### Grok Build

- Configuration du serveur : `.grok/config.toml` (table `[mcp_servers.forma3d]`). Consignes : `AGENTS.md` (sa lecture par Grok Build n’est pas vérifiée).
- Lancez `grok` dans le répertoire de l’agent ; `grok mcp list` affiche les serveurs déclarés et `grok mcp doctor forma3d` diagnostique la connexion.
- Le chargement des compétences n’est pas vérifié : les consignes demandent de lire `forma3d-mcp/SKILL.md` avant de modéliser.

Activer l’agent ouvre un port de débogage local (127.0.0.1:9333) que les programmes de cet ordinateur peuvent utiliser. Pour le désactiver, supprimez le fichier `agent.txt` du dossier d’installation de Forma Studio ; la désinstallation retire aussi l’agent et conserve le dossier `Projets`. Le paquet MSI n’installe pas l’agent.

Limites : les outils de retouche d’esquisse (ajuster, prolonger, décaler, miroir, projection d’arêtes) et les préférences d’affichage ne sont pas pilotables : l’assistant fournit directement le tracé final.

## 16. Aide, Préférences et À propos

![Menu Aide](images/fr/menu-help.jpg)

*Le menu « Aide ».*

![Fenêtre À propos](images/fr/about.jpg)

*La fenêtre À propos.*

Le menu **Aide** ouvre ce manuel (*Manuel*, `F1`), dans la langue de l’interface, et la fenêtre *À propos*, qui indique le nom du programme, son numéro de version et la date de la build installée.

### Préférences

*Fichier › Préférences* règle :

- la **langue de l’interface** : français, anglais britannique ou anglais américain. La nouvelle langue s’applique au redémarrage de l’interface : le bouton *Redémarrer l’interface* le fait aussitôt, si tous les projets sont enregistrés. La langue est d’abord celle choisie à l’installation (installateur *.exe*), sinon celle de Windows ;
- l’**unité de longueur** : millimètres (système métrique) ou pouces (système impérial), comme la bascule **mm / in** en haut à droite de la vue. Le changement s’applique aussitôt ;
- la **qualité d’affichage des surfaces courbes** : basse (plus rapide), moyenne ou haute (plus lisse). Sphères, cylindres, cônes, tores, spires et tuyaux sont affinés automatiquement quand on zoome et allégés quand on dézoome, pour que leur contour reste lisse sans ralentir la vue. Seul l’affichage change ;
- la **précision des exports STL, OBJ et STEP** : écart maximal entre les facettes exportées et les surfaces courbes exactes (standard 0,05 mm, fine 0,01 mm, très fine 0,002 mm), indépendant de la qualité d’affichage.
- le **pas minimal de la grille d'esquisse** (de 0,001 mm à 10 mm), commun à toutes les esquisses et à tous les projets.

> **Astuce** · Le modèle est toujours calculé et enregistré en millimètres : passer d’une unité à l’autre ne modifie aucune pièce. Dans une esquisse, un nombre saisi est lu dans l’unité affichée ; une expression qui utilise des paramètres (« largeur / 2 ») reste calculée en millimètres.
