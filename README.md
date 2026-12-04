<p align="center"><img src="logo.png" alt="Kouizine" width="560"></p>

Jeu de gestion de restaurant en coopération (1 à 4 joueurs). Ce dépôt ne contient que les versions jouables du jeu, pas son code source.

**[⬇ Télécharger la dernière version](https://github.com/Erym974/Kouizine-Releases/releases/latest)** · **[📜 Nouveautés (changelog)](https://github.com/Erym974/Kouizine-Releases/releases)**

## Installation

### Windows
1. Télécharger `build_windows.zip` depuis la [dernière version](https://github.com/Erym974/Kouizine-Releases/releases/latest).
2. Extraire le zip dans un dossier **où tu as le droit d'écrire** (par exemple `Documents\Jeux\Kouizine`). Évite `Program Files`, sinon la mise à jour automatique ne pourra pas remplacer les fichiers.
3. Lancer `Kouizine.exe`.
   Si Windows SmartScreen affiche « Windows a protégé votre ordinateur », clique sur **Informations complémentaires** puis **Exécuter quand même** (le jeu n'est pas signé).

### Linux (x86_64)
```bash
mkdir -p ~/Games/Kouizine
tar xzf build_linux.tar.gz -C ~/Games/Kouizine
~/Games/Kouizine/Kouizine.x86_64
```

## Mises à jour

À chaque lancement, le jeu vérifie s'il existe une version plus récente. Si c'est le cas, il la télécharge, la vérifie, se ferme, installe la mise à jour puis redémarre tout seul. Tes sauvegardes ne sont pas touchées : elles sont rangées à part (`%USERPROFILE%\AppData\LocalLow\DefaultCompany\Kouizine` sous Windows, `~/.config/unity3d/DefaultCompany/Kouizine` sous Linux).

Hors ligne, le jeu se lance normalement sans mise à jour. En multijoueur, tous les joueurs doivent avoir la même version.

La liste des nouveautés de chaque version est sur la [page des versions](https://github.com/Erym974/Kouizine-Releases/releases) et dans le jeu (menu principal → **Nouveautés**).

> **Tu avais la 0.1.6 (« KitchenChaos ») ?** Le jeu a changé de nom : installe la nouvelle version à la main dans un nouveau dossier, une seule fois. Au premier lancement, Kouizine reprend tes sauvegardes et tes réglages ; tu peux ensuite supprimer l'ancien dossier.

## Problème ?

Si une mise à jour échoue, le détail est écrit dans `update.log` (dossier temporaire : `%TEMP%` sous Windows, `/tmp` sous Linux). Réinstalle alors le jeu à la main (tes sauvegardes sont conservées) depuis la [dernière version](https://github.com/Erym974/Kouizine-Releases/releases/latest).
