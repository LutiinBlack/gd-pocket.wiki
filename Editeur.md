# L'éditeur

<img src="https://raw.githubusercontent.com/wiki/LutiinBlack/gd-pocket/images/editeur.jpg" alt="L'éditeur" width="260"> <img src="https://raw.githubusercontent.com/wiki/LutiinBlack/gd-pocket/images/erreur.jpg" alt="Une erreur signalée en direct" width="260"> <img src="https://raw.githubusercontent.com/wiki/LutiinBlack/gd-pocket/images/lignes-modifiees.jpg" alt="Lignes modifiées dans la marge" width="260">

## En haut
| Bouton | Rôle |
|---|---|
| 📁 | fichiers du dépôt et Réglages |
| ↶ ↷ | annuler / rétablir |
| ☰ | plan du script (func, signal, const, @export…) : un toucher amène à la ligne |
| 🔍 | rechercher dans le script (▲ ▼, **Aa** = majuscules, **⇄** remplacer, **⧉ Projet** = tout le projet) |
| **Envoyer** | envoie le fichier sur GitHub (voir [Fichiers et envoi](Fichiers-et-envoi)) |

## Les onglets
- Chaque fichier ouvert a son onglet ; **＋** crée ou ouvre un script.
- **Changer l'ordre** : appui long sur un onglet, puis glisse-le à gauche ou à droite (un repère rose montre où il va tomber). À la souris, glisse directement. L'ordre est gardé.
- ● orange = modifié, pas encore envoyé · ⟳ = changé sur GitHub · ⏳ = en attente d'Internet.

## ⛶ Plein écran
Le bouton **⛶** à droite des onglets cache l'en-tête pour laisser toute la place au code ; les onglets et la barre de touches restent. Le même bouton, devenu **⤡**, ramène l'en-tête. Sur Android, l'appli passe aussi en vrai plein écran (la barre du téléphone disparaît).

<img src="https://raw.githubusercontent.com/wiki/LutiinBlack/gd-pocket/images/plein-ecran.jpg" alt="Éditeur en plein écran" width="260">

## Écrire du GDScript
- Couleurs de l'éditeur de Godot 4 (thème **Godot** ou **Dracula**).
- Autocomplétion pendant la frappe (mots-clés, types, fonctions, mots du fichier).
- Tabulations, indentation automatique après une ligne finie par `:`.

## La marge
- ● **rouge** : erreur sur la ligne (touche-la pour l'explication). Repère les `:` oubliés, parenthèses / guillemets non fermés, indentation incohérente, bloc vide, `=` au lieu de `==`.
- ● **orange** : ligne nouvelle ou modifiée ; ▸ orange : lignes supprimées ici. Tout disparaît après l'envoi.

## La barre de touches
| Touche | Rôle |
|---|---|
| 🧩 | [modèles de code](Outils-de-code#modèles-de-code-) |
| 🎯 | [aller à la définition](Outils-de-code#-aller-à-la-définition) |
| **Sél** | allumée (orange), les flèches **agrandissent la sélection** |
| ← ↑ ↓ → | déplacer le curseur (appui long = continu) |
| ⇥ `:` `(` `)` `_` `"` `$` `@` `=` `.` `[` `]` `{` `}` `->` `#` | caractères utiles ; `"` `(` `[` `{` ouvrent la paire — à choisir toi-même dans [Réglages › ⌨️ Touches](Reglages) |

**Sélectionner au doigt :** double toucher = un mot, triple toucher = une ligne, puis **Sél** + flèches pour agrandir.

<img src="https://raw.githubusercontent.com/wiki/LutiinBlack/gd-pocket/images/selection.jpg" alt="Sélection avec la touche Sél" width="260">

## La barre du bas
État du fichier et messages ; 🕘 historique, ↻ recharger depuis GitHub, ▾ replier la barre. Les messages importants s'affichent aussi dans un bandeau en haut (✔ vert disparaît seul, ⚠ / ⛔ restent jusqu'à **OK**).
