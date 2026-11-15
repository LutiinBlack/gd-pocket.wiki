# FAQ et dépannage

**« Jeton refusé » ou « Accès refusé »**
Le jeton a expiré, a été mal copié, ou n'a pas la permission **Contents : Read and write** sur ce dépôt. Crée-en un nouveau et colle-le dans **🔑 Jetons › Remplacer**.

**« Introuvable »**
Vérifie le propriétaire, le nom du dépôt, la branche, et que le jeton donne bien accès à ce dépôt.

**Je ne vois pas mon nouveau fichier dans la liste**
Touche **↻ Actualiser** dans 📁, et vérifie le filtre « Fichiers » (Scripts / + Scènes, textes / Tous).

**Je n'arrive pas à sélectionner du texte sur Android**
Double toucher = un mot, triple toucher = une ligne, puis la touche **Sél** + les flèches pour agrandir la sélection.

**Des mots disparaissent quand je tape (clavier Samsung)**
Vérifie que **🎨 Affichage › Saisie compatible Android** est cochée.

**L'icône de l'appli installée n'a pas changé après une mise à jour**
Sur Android, c'est Chrome qui met à jour l'icône, parfois après plusieurs jours. Sinon : 💾 exporter les réglages, désinstaller puis réinstaller l'appli.

**La fenêtre « Nouvelle version » n'apparaît pas**
GitHub Pages peut mettre une dizaine de minutes. Vérifie le numéro de version en haut du panneau 📁.

**iPad bloqué sur une ancienne version (iOS 12)**
Réglages de l'iPad › Safari › Avancé › Données de sites › supprimer `github.io` (le jeton est alors à recoller).

**J'ai modifié le même fichier sur le PC et dans GD Pocket**
GD Pocket prévient avant d'écraser. Hors ligne, la fenêtre **Synchroniser** signale ⚠ et te laisse choisir.

**Mon nouveau script n'apparaît pas dans Godot**
Fais un **pull** sur l'ordinateur, puis attache le script à un nœud dans Godot.

**Ce qui n'est pas (encore) vérifié par l'appli**
Les erreurs de type et les appels de fonction mal écrits : seul Godot les repère. L'autocomplétion est faite par mots, sans analyse des types.

D'autres questions : [Issues](https://github.com/LutiinBlack/gd-pocket/issues).
