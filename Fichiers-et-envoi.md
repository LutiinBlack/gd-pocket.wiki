# Fichiers et envoi sur GitHub

<img src="https://raw.githubusercontent.com/wiki/LutiinBlack/gd-pocket/images/fichiers.jpg" alt="Panneau des fichiers" width="260"> <img src="https://raw.githubusercontent.com/wiki/LutiinBlack/gd-pocket/images/verifier-envoi.jpg" alt="Vérifier avant d'envoyer" width="260">

## Le panneau 📁
- **Dépôt** : le dépôt affiché (et ⏳ Synchroniser si des actions attendent).
- **Actions** : ＋ Nouveau script, ↻ Actualiser, Hors ligne, 📂 Ouvrir un fichier de l'appareil, 💾 Télécharger l'onglet.
- **Recherche** et **Filtres** : tout ou par dossier, tri (nom, type, récents), types de fichiers (scripts, + scènes et textes, tous).
- Dans la liste : toucher = ouvrir, ✏️ renommer / déplacer, 🗑 supprimer.

## Envoyer
**Envoyer** ouvre **Vérifier avant d'envoyer** : lignes ajoutées (vert) et supprimées (rouge), erreurs restantes, message du commit. Les autres onglets modifiés du même dépôt peuvent partir dans **le même commit**.

## Créer, renommer, supprimer
- **Nouveau script** : dossier (ou **＋ Nouveau dossier…**), nom, modèle `extends`. Il est créé sur GitHub au premier envoi.
- **Renommer / déplacer** : un seul commit ; le fichier `.gd.uid` de Godot 4.4+ suit le script, et les `preload()` / `load()` des autres scripts qui citent l'ancien chemin sont corrigés (avec ton accord).
- **Supprimer** : avec le `.gd.uid` ; le fichier reste récupérable dans l'historique Git.

## Historique et conflits
- **🕘** : les 30 dernières versions du fichier, comparaison avec ton onglet, restauration (annulable avec ↶).
- **↻** recharge l'onglet depuis GitHub ; les onglets changés ailleurs se mettent à jour seuls (ou ⟳ si tu as des modifications).
- Si le fichier a changé sur GitHub depuis son ouverture, GD Pocket prévient avant d'écraser.

## Avec Godot sur l'ordinateur
1. Envoie depuis GD Pocket.
2. Sur l'ordinateur (GitHub Desktop, Git…), fais un **pull** avant de modifier.
3. Un nouveau script doit encore être attaché à un nœud dans Godot.
