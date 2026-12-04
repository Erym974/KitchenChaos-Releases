# Kitchen Chaos

Jeu de gestion de restaurant en coopération (1 à 4 joueurs). Ce dépôt ne contient que les versions jouables du jeu, pas son code source.

**[⬇ Télécharger la dernière version](https://github.com/Erym974/KitchenChaos-Releases/releases/latest)** · **[📜 Nouveautés (changelog)](https://github.com/Erym974/KitchenChaos-Releases/releases)**

## Installation

### Windows
1. Télécharger `build_windows.zip` depuis la [dernière version](https://github.com/Erym974/KitchenChaos-Releases/releases/latest).
2. Extraire le zip dans un dossier **où tu as le droit d'écrire** (par exemple `Documents\Jeux\KitchenChaos`). Évite `Program Files`, sinon la mise à jour automatique ne pourra pas remplacer les fichiers.
3. Lancer `KitchenChaos.exe`.
   Si Windows SmartScreen affiche « Windows a protégé votre ordinateur », clique sur **Informations complémentaires** puis **Exécuter quand même** (le jeu n'est pas signé).

### Linux (x86_64)
```bash
mkdir -p ~/Games/KitchenChaos
tar xzf build_linux.tar.gz -C ~/Games/KitchenChaos
~/Games/KitchenChaos/KitchenChaos.x86_64
```

## Mises à jour

À chaque lancement, le jeu vérifie s'il existe une version plus récente. Si c'est le cas, il la télécharge, la vérifie, se ferme, installe la mise à jour puis redémarre tout seul. Tes sauvegardes ne sont pas touchées : elles sont rangées à part (`%USERPROFILE%\AppData\LocalLow\DefaultCompany\KitchenChaos` sous Windows, `~/.config/unity3d/DefaultCompany/KitchenChaos` sous Linux).

Hors ligne, le jeu se lance normalement sans mise à jour. En multijoueur, tous les joueurs doivent avoir la même version.

La liste des nouveautés de chaque version est sur la [page des versions](https://github.com/Erym974/KitchenChaos-Releases/releases) et dans le jeu (menu principal → **Nouveautés**).

## Problème ?

Si une mise à jour échoue, le jeu se relance dans sa version précédente et le détail est écrit dans `update.log` (dossier temporaire : `%TEMP%` sous Windows, `/tmp` sous Linux). Tu peux toujours réinstaller à la main depuis la [dernière version](https://github.com/Erym974/KitchenChaos-Releases/releases/latest).
