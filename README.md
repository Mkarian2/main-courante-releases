# Main Courante — Téléchargements

Espace officiel de téléchargement des installateurs **Main Courante** pour **Windows**, **macOS** et **Linux**.

## Télécharger la dernière version

👉 **[Télécharger depuis la dernière release](https://github.com/Mkarian2/main-courante-releases/releases/latest)**

- **Windows** : installez le fichier `.msi` ou `.exe` (*setup*).
  *(Si Windows SmartScreen affiche un avertissement, cliquez sur **Informations complémentaires** puis **Exécuter quand même**.)*
- **macOS** : ouvrez le fichier `.dmg` universel (**universal**, compatible Apple Silicon M1–M4 et Intel).
  *(À la première ouverture, autorisez l'application dans **Réglages Système → Confidentialité et sécurité → Ouvrir quand même**.)*
- **Ubuntu / Linux (`.AppImage` — recommandé, mises à jour automatiques incluses)** :
  ```bash
  chmod +x Main.Courante_*_amd64.AppImage
  ./Main.Courante_*_amd64.AppImage
  ```
  *(Sur Ubuntu 24.04+, si l'AppImage ne se lance pas, installez une fois `sudo apt install libfuse2t64`.)*
- **Ubuntu / Debian (paquet `.deb`)** :
  ```bash
  sudo apt install ./Main.Courante_*_amd64.deb
  ```

## Activation de votre licence

1. Ouvrez **Main Courante**.
2. Cliquez sur **Activer une licence** en haut à droite.
3. Collez votre clé `MC1…` ou importez votre fichier `.mclic`.
