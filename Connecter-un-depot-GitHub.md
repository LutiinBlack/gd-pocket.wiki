# Connecter un dépôt GitHub

GD Pocket lit et envoie tes scripts avec un **jeton GitHub**. Il faut le créer une fois sur GitHub, puis le coller dans l'appli.

## 1. Créer le jeton sur GitHub
1. Va sur **https://github.com/settings/personal-access-tokens/new** (jeton *fine-grained*).
2. **Repository access** : *Only select repositories* → choisis le ou les dépôts de ton projet Godot.
3. **Permissions › Repository permissions › Contents** : **Read and write** (Metadata passe tout seul en lecture).
4. Choisis une **date d'expiration**, puis **Generate token** et copie le jeton (`github_pat_…`).

> Un même jeton peut servir à plusieurs dépôts : coche-les tous en le créant.

## 2. Ajouter le dépôt dans GD Pocket
<img src="https://raw.githubusercontent.com/wiki/LutiinBlack/gd-pocket/images/nouveau-depot.jpg" alt="Formulaire Nouveau dépôt" width="260">

1. Ouvre **📁 › Réglages › 📦 Dépôts GitHub**.
2. **Propriétaire du dépôt** : ton nom GitHub (ex. `MonPseudoGitHub`).
3. **Nom du dépôt** : par exemple `mon-jeu-godot`.
4. **Branche** : laisse vide pour la branche principale (souvent `main`).
5. **Jeton GitHub** : « ＋ Nouveau jeton… », donne-lui un nom (ex. « Téléphone — tous mes projets ») et colle le jeton.
6. **Enregistrer et tester** : « Connexion réussie ✔ » et la liste des fichiers s'affiche dans 📁.

## Plusieurs dépôts et jetons
- **＋ Ajouter un dépôt** pour en ajouter d'autres ; le menu en haut de 📁 passe de l'un à l'autre.
- **🔑 Jetons** liste tes jetons : renommer, remplacer (à l'expiration, tous ses dépôts sont mis à jour), supprimer.
- Conseil : un jeton par appareil, pour pouvoir en révoquer un seul.

Plus de détails : [Sécurité du jeton](Securite-du-jeton)
