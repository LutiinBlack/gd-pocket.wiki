# Outils de code

## Modèles de code 🧩
- **25 modèles fournis** : en-tête de script, `func`, `_ready`, `_process`, `_physics_process`, `_input`, signaux (déclarer, émettre, connecter), `@export`, `@onready`, `const`, `enum`, `if / elif / else`, `for`, `while`, `match`, `await`, `preload`, instancier une scène… Insérés à la ligne du curseur, avec la bonne indentation.
- **⭐ Mes modèles** : sélectionne du code (double / triple toucher, **Sél** + flèches), touche 🧩 puis **＋ Enregistrer la sélection comme modèle**. Sans sélection, GD Pocket propose les lignes de la fonction où se trouve le curseur (ou tape par exemple `230-250`). ✏️ renommer, 🗑 supprimer ; tes modèles sont inclus dans la 💾 sauvegarde des réglages.

<img src="https://raw.githubusercontent.com/wiki/LutiinBlack/gd-pocket/images/mes-modeles.jpg" alt="Mes modèles" width="260">

## 🎯 Aller à la définition
Place le curseur sur un nom (fonction, variable, signal, constante, classe) et touche **🎯** (ou **F12**, ou **Ctrl + clic**) :
- une variable locale ou un paramètre de la fonction en cours d'abord ;
- sinon sa déclaration dans le script ;
- sinon dans les **autres scripts du dépôt** (si plusieurs scripts le déclarent, une liste te laisse choisir).

## Noms inconnus en orange
Un nom utilisé comme variable mais **déclaré nulle part** (ni dans le script, ni dans tes autres scripts, ni parmi les noms Godot connus ou les autoloads) est souligné en vagues orange : c'est un **doute** (faute de frappe ?), pas une erreur. Désactivable dans **🎨 Affichage**.

<img src="https://raw.githubusercontent.com/wiki/LutiinBlack/gd-pocket/images/noms-inconnus.jpg" alt="Nom inconnu souligné en orange" width="260">

## Recherche dans tout le projet
**📁 › 🔎 Chercher dans le contenu des scripts**, ou **⧉ Projet** dans la recherche de l'éditeur : résultats par fichier et par ligne ; un toucher ouvre le script à la bonne ligne. Marche aussi hors ligne avec la copie locale.

<img src="https://raw.githubusercontent.com/wiki/LutiinBlack/gd-pocket/images/recherche-projet.jpg" alt="Recherche dans le projet" width="260">
