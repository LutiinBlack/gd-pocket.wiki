# Sécurité du jeton

<img src="https://raw.githubusercontent.com/wiki/LutiinBlack/gd-pocket/images/jetons.jpg" alt="Réglages › Jetons" width="260">

- **Un jeton limité** : jeton *fine-grained*, limité aux seuls dépôts voulus, avec uniquement **Contents : Read and write**, et une date d'expiration.
- **Où il est gardé** : uniquement sur ton appareil (stockage de l'appli). Il n'est envoyé qu'à `api.github.com`, en HTTPS.
- **Ce que l'appli ne fait jamais** : pas de serveur GD Pocket, pas de compte, pas de statistiques, pas de publicité ; le code est public dans ce dépôt. La 💾 sauvegarde et 🐞 Signaler n'incluent jamais le jeton.
- **Téléphone perdu ou vendu** : révoque le jeton sur GitHub (Settings › Developer settings › Personal access tokens), puis crées-en un nouveau.
- **Expiration** : crée un nouveau jeton et colle-le dans **🔑 Jetons › Remplacer** : tous ses dépôts sont mis à jour.
- **Limite** : sur un appareil partagé ou sans verrouillage, quelqu'un qui ouvre l'appli peut utiliser le jeton. Un jeton par appareil permet d'en révoquer un seul.

Page complète : [SECURITE.md](https://github.com/LutiinBlack/gd-pocket/blob/main/SECURITE.md) · [SECURITY.md (English)](https://github.com/LutiinBlack/gd-pocket/blob/main/SECURITY.md)
