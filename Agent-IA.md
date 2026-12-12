# Agent IA : modéliser en langage naturel

Forma.3D peut être piloté par un assistant IA compatible **MCP** (*Model Context Protocol*), comme Claude Code, Claude Desktop, GitHub Copilot (VS Code) ou Cursor. Vous décrivez la pièce, l'agent la construit **dans le vrai logiciel**, sous vos yeux, avec les mêmes commandes que vous.

> **À retenir** · Le programme ne contient aucune IA et n'appelle aucun service : c'est l'assistant, installé à part, qui commande Forma.3D. Chaque action crée une **étape ordinaire de l'historique**, que vous pouvez modifier, déplacer ou annuler à la main.

## Ce que l'agent sait faire

| Domaine | Exemples |
| --- | --- |
| Projet et fichiers | nouveau projet, ouvrir, enregistrer, importer (STEP, STL, OBJ, 3MF, SVG, image), exporter (STL, OBJ, STEP) |
| Paramètres | créer des noms (`Largeur`, `Epaisseur`…), les lier aux cotes par `=Largeur` |
| Esquisses | tracés sur un plan ou une face, contraintes et cotes, projection, décalage, texte |
| Volumes | boîte, cylindre, sphère, tore, tuyau, spire, extruder, faire tourner, balayer, raccorder, épaissir, nervure, marquer, percer, répéter, copier en miroir |
| Retouches | arrondir, chanfreiner, évider, combiner, couper, déplacer, mettre à l'échelle, retoucher une face |
| Maillage | réparer, simplifier, convertir en volume |
| Historique | annuler, rétablir, modifier une étape ou un paramètre après coup |
| Vérification | captures de la vue 3D, coupes, liste des faces et des arêtes, état et erreurs du projet |

Garde-fous : une étape dont le calcul échoue est annulée ; rien n'est exécuté pendant qu'une esquisse ou une commande est ouverte ; un fichier existant n'est remplacé que sur demande.

## Installer l'agent

1. Lancez l'installateur de Forma Studio (.exe). Après le choix de la langue, il propose **d'installer l'agent IA**.
2. Choisissez le répertoire de travail (par défaut `Documents\Forma Studio Agent`, environ 100 Mo) et **cochez les clients IA à configurer** (plusieurs choix possibles) : Claude Code / Claude Desktop, GitHub Copilot, Cursor, OpenAI Codex, Gemini CLI, Mistral Vibe, Grok Build. L'installateur copie le serveur MCP, un Node.js portable, le manuel et un dossier `Projets`, puis, pour les seuls clients cochés, l'agent « forma3d-modeler » et la déclaration du serveur. Votre choix est conservé à la mise à jour ; décocher un client en relançant l'installateur retire ses fichiers.
3. Pour **Claude Code** : ouvrez un terminal dans ce répertoire et lancez `claude`. Forma Studio démarre tout seul avec son serveur ; s'il est fermé, le serveur le relance.
4. Pour **Claude Desktop** ou un autre client MCP : fusionnez le fichier `claude_desktop_config.json` fourni (serveur en stdio : `node.exe` du dossier, argument `forma-mcp.mjs`, variables `FORMA_EXE` et `FORMA_WORKDIR`).
5. Pour **GitHub Copilot** (VS Code) : voir ci-dessous.
6. Pour **Cursor** : voir plus bas.
7. Pour **OpenAI Codex**, **Gemini CLI**, **Mistral Vibe** ou **Grok Build** : voir plus bas.

### Utiliser GitHub Copilot dans VS Code

L'installateur prépare aussi, dans le même répertoire, la version Copilot de l'agent : `.vscode/mcp.json` (serveur `forma3d`), `.github/agents/forma3d-modeler.agent.md` (agent personnalisé), `.github/skills/` (compétences) et `.github/copilot-instructions.md`.

1. Ouvrez le répertoire de l'agent dans VS Code (version récente, extension GitHub Copilot Chat).
2. Dans la vue Chat, passez en **mode Agent**, puis démarrez le serveur : commande « MCP : Liste des serveurs » › `forma3d` › Démarrer, et acceptez de lui faire confiance.
3. Choisissez l'agent **forma3d-modeler** dans le sélecteur d'agents, et décrivez votre pièce : les prompts ci-dessous fonctionnent tels quels.

> **À savoir** · La version Copilot est générée à partir de l'agent Claude et n'a pas été éprouvée sur des pièces complexes : les outils `forma_*` sont les mêmes, mais le comportement dépend du modèle choisi dans Copilot. Si les outils n'apparaissent pas, vérifiez que le serveur `forma3d` est démarré et coché dans la liste des outils du Chat.

> **Sécurité** · Activer l'agent ouvre un port de débogage local (127.0.0.1:9333) que les programmes de cet ordinateur peuvent utiliser. Pour le désactiver, supprimez le fichier `agent.txt` du dossier d'installation de Forma Studio. La désinstallation retire l'agent et conserve `Projets`.

### Utiliser Cursor

L'installateur prépare, dans le répertoire de l'agent, `.cursor/mcp.json` (serveur `forma3d`) et le sous-agent `.cursor/agents/forma3d-modeler.md`. Cursor lit aussi `AGENTS.md` et les compétences de `.agents/skills`.

1. Ouvrez le répertoire de l'agent dans Cursor.
2. Dans les paramètres de Cursor, rubrique **MCP**, activez le serveur `forma3d`.
3. Dans le chat en mode Agent, demandez votre pièce ou invoquez le sous-agent `forma3d-modeler`.

**Exemple de prompt pour Cursor** (pièce symétrique : l'agent modélise une moitié, la copie en miroir et réunit les deux corps) :

> Utilise le sous-agent forma3d-modeler. Crée un nouveau projet Forma.3D et modélise un support en U symétrique : largeur totale 80 mm (paramètre `Largeur`), hauteur 40 mm, profondeur 30 mm, épaisseur 4 mm. Perce deux trous de 5 mm sur chaque aile, à 10 mm du bord supérieur. Arrondis les angles du fond avec un rayon de 3 mm. Fais une capture isométrique et donne-moi les encombrements.

L'agent doit construire une seule aile, la copier avec `forma_mirror`, réunir les corps avec `forma_combine`, puis arrondir à la fin. Cet exemple n'est pas illustré : il n'a pas été essayé dans Cursor.

> **À savoir** · Cette configuration suit des guides et la documentation de Cursor mais n'a pas été essayée avec lui : le format exact des sous-agents n'a pas été vérifié dans la documentation officielle.

### Utiliser Codex (GPT), Gemini CLI, Mistral Vibe ou Grok Build

GPT, Gemini, Mistral et Grok sont des modèles : ce qui compte est le **client** qui les fait tourner. Ces quatre clients en ligne de commande lisent un fichier de consignes (`AGENTS.md`, ou `GEMINI.md` pour Gemini), ils n'ont donc pas besoin d'un agent dédié : l'installateur y place les consignes complètes de l'agent « forma3d-modeler », avec ses compétences dans `.agents/skills/` et la déclaration du serveur propre à chaque client.

| Client | Configuration écrite | Consignes |
| --- | --- | --- |
| OpenAI Codex | `.codex/config.toml` | `AGENTS.md`, compétences `.agents/skills` |
| Gemini CLI | `.gemini/settings.json` | `GEMINI.md` |
| Mistral Vibe | `.vibe/config.toml` | `AGENTS.md`, compétences `.agents/skills` |
| Grok Build | `.grok/config.toml` | `AGENTS.md` |

Lancez le client dans le répertoire de l'agent et acceptez-le comme **dossier de confiance** s'il le demande (Codex et Vibe ignorent la configuration d'un dossier non approuvé). Vérifiez ensuite que le serveur `forma3d` est connecté (`/mcp` dans Codex, Gemini et Vibe).

> **À savoir** · Ces configurations suivent la documentation de chaque client mais n'ont pas été essayées avec chacun. Gemini CLI et Grok Build ne chargent pas forcément les compétences d'eux-mêmes : les consignes demandent alors de lire `.agents/skills/forma3d-mcp/SKILL.md` avant de modéliser. Les modèles GPT, Gemini ou Grok sont aussi disponibles dans GitHub Copilot : l'agent Copilot ci-dessus les utilise sans rien changer.

## Bien écrire un prompt

- **Donnez les dimensions en mm** et l'usage de la pièce (fixation, emboîtement, impression FDM…).
- **Demandez des paramètres** pour les cotes qui peuvent changer : « avec des paramètres nommés ».
- **Nommez les corps** : cela facilite les consignes suivantes (« perce l'équerre… »).
- **Procédez par étapes** : une pièce simple d'abord, puis des retouches (« arrondis… », « ajoute… »).
- **Demandez une vérification** : « vérifie avec une capture et une coupe », « donne les encombrements ».
- Les faces et arêtes se désignent par numéros qui **changent quand la géométrie change** : l'agent les relit avant chaque retouche ; vous pouvez aussi les décrire (« la face du dessus », « l'arête du coin intérieur »).

## Exemples de prompts

### 1. Une équerre de fixation, avec perçages et congé

> Crée un nouveau projet. Modélise une équerre de fixation en L : semelle de 60 mm, hauteur 50 mm, épaisseur 5 mm, largeur 40 mm, avec un paramètre `Largeur` et un paramètre `Epaisseur`. Perce deux trous lamés de 5 mm (lamage 9 mm, profondeur 2 mm) dans la semelle, à 10 mm des bords, et deux trous de 5 mm dans la patte verticale. Arrondis le coin intérieur avec un rayon de 4 mm. Termine par une capture isométrique.

![Équerre de fixation construite par l'agent](images/agent/equerre.jpg)

*Résultat : six étapes ordinaires de l'historique (paramètres, esquisse du profil en L, extrusion liée à `Largeur`, deux perçages, congé).*

### 2. Modifier une cote après coup

> Passe `Largeur` à 70 mm et montre-moi le résultat.

![Même équerre après changement du paramètre Largeur](images/agent/equerre-parametre.jpg)

*L'extrusion, liée au paramètre par `=Largeur`, se recalcule ; une étape « Paramètres du projet » s'ajoute à l'historique. Les perçages restent aux coordonnées données au départ : pour qu'ils suivent aussi, demandez-les « liés au paramètre ».*

### 3. Un vase par révolution

> Dessine sur le plan XY le demi-profil d'un vase de 120 mm de haut : fond de 4 mm, ventre de 84 mm de diamètre vers 55 mm de hauteur, col évasé de 22 mm de rayon intérieur, paroi d'environ 4 mm. Fais-le tourner autour de l'axe Y et nomme le corps « Vase ».

![Vase obtenu par révolution d'un profil](images/agent/vase.jpg)

*Le profil fermé (paroi comprise) est une seule région : une révolution complète donne directement un corps creux, sans évidage.*

### 4. Autres demandes courantes

Ces prompts s'appuient sur les mêmes outils ; ils ne sont pas illustrés ici.

| Besoin | Prompt |
| --- | --- |
| Boîte avec couvercle | « Crée une boîte de 80 × 50 × 30 mm, évidée à 2 mm, ouverte sur le dessus, puis un couvercle qui s'emboîte avec 0,3 mm de jeu. » |
| Trous répétés | « Perce un trou de 4 mm au coin de la plaque et répète-le en grille 3 × 2 avec un pas de 20 mm. » |
| Texte gravé | « Écris “FORMA” en relief de 1 mm sur la face du dessus de la plaque (marquage). » |
| Pièce filetée | « Perce un taraudage M6 de 12 mm de profondeur dans la face du dessus, filet modélisé. » |
| Contrôle | « Fais une coupe de la pièce par le plan YZ et donne-moi l'épaisseur de paroi minimale visible. » |
| Réparation | « Importe `piece.stl`, répare le maillage, simplifie-le à 50 000 triangles et convertis-le en volume si possible. » |
| Impression | « Exporte en STL précision fine et en STEP dans le dossier Projets. » |
| Correction | « La dernière étape est en erreur : explique pourquoi et propose une correction. » |

## Si le résultat n'est pas celui attendu

- Demandez à l'agent **d'annuler la dernière étape** (`forma_history`), ou annulez vous-même avec `Ctrl`+`Z` : c'est la même pile.
- Un trou ou un congé au mauvais endroit vient souvent d'une **face ou d'une arête mal désignée** : précisez-la (« face du dessus », « arête au point X, Y, Z »).
- Double-cliquez sur une étape de l'historique pour **la modifier à la main** : l'agent n'a aucun droit particulier.
- Un serveur MCP déjà lancé garde son ancien schéma d'outils jusqu'au redémarrage de Claude Code.

Voir aussi : [Manuel utilisateur](Manuel-utilisateur-FR).
