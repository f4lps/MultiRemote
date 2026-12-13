# MultiRemote

Télécommande radioamateur développée par **F4LPS** : piloter un poste **Icom, Yaesu ou Kenwood** depuis ce PC ou depuis un autre PC, **à distance avec le son**, sous **Windows, Linux et Mac**.

Ce dépôt ne contient que les installateurs (page [Releases](../../releases)) : le code n'est pas publié.

## Ce que fait MultiRemote

- **PC radio et PC opérateur** : le PC où le poste est branché partage le poste ; un autre PC (à la maison ou par internet) le pilote et l'écoute. Liaison **chiffrée** par une clé réseau, son **Opus**, coupure de l'émission au bout de 3 s si la liaison tombe.
- **Plusieurs postes** sur le même PC radio (par exemple IC-7300 et IC-705) : le PC opérateur choisit le poste, le PC radio le met en service.
- **Rig contrôle** : fréquence au vernier, VFO A / B, split, modes, bandes, filtres, niveaux, S-mètre, puissance, ROS, spectre (scope Icom), PTT. Encodeur **Icom RC-28** et manettes de jeu.
- **Ports COM** : partager le poste avec WSJT-X, SatSSTV, MultiDigi, un carnet de trafic… par des ports COM virtuels.
- **Relais** : liste à la main, par fichier ou trouvée sur internet ; un clic règle le poste (décalage, CTCSS, ISS en crossband).
- **APRS** : modem AFSK 1200 du PC (son du poste), carte OpenStreetMap avec les symboles des stations (maison, voiture, piéton…), radar, messages avec accusé de réception, balise.
- **Son USB de l'IC-705** réglé par CAT (CI-V), après lecture et vérification.
- **Application Android** incluse : se télécharge depuis le programme par un QR code.
- **Notice** intégrée (onglet *Notice*), mise à jour signalée au lancement, 5 langues (français, anglais, allemand, italien, espagnol).

## Installation

| Système | Fichier à télécharger dans [Releases](../../releases) |
|---|---|
| Windows 10 / 11 (64 bits) | `MultiRemote_Setup_X.Y.Z.exe` : l'installateur, sans droits administrateur |
| Linux (Ubuntu, Debian, Mint…) | `multiremote_X.Y.Z_amd64.deb` (`sudo apt install ./multiremote_X.Y.Z_amd64.deb`) ou `MultiRemote-X.Y.Z-x86_64.AppImage` (rendre exécutable, puis lancer) |
| Mac Apple Silicon (M1, M2…) | `MultiRemote-X.Y.Z-mac-arm64.dmg` |
| Mac Intel | `MultiRemote-X.Y.Z-mac-x86_64.dmg` |

**Mac** : MultiRemote n'est pas signé par Apple. Au premier lancement, clic droit sur MultiRemote › **Ouvrir**, puis **Ouvrir**.

**Linux** : pour le port série du poste, ajoutez votre compte au groupe `dialout` (`sudo usermod -aG dialout $USER`, puis fermez la session).

## Mise en route

1. Sur le **PC radio** : onglet **Serveur**, ajouter le poste (liaison, port COM, débit, adresse CI-V), le mettre en service, **Partager ce poste : OUI**, générer une **clé réseau**, choisir la carte son du poste.
2. Sur le **PC opérateur** : onglet **Client**, l'adresse du PC radio, le port (9000) et la même clé, puis **Connecter**.
3. Le détail est dans la notice : onglet **Notice** du programme.

---

**English** — MultiRemote remotely controls Icom, Yaesu and Kenwood rigs with the sound, over the local network or the internet (encrypted link), on Windows, Linux and Mac. It also shares the rig with other programs through virtual COM ports, keeps repeater lists, does APRS, and comes with an Android app. Download the installer of your system from the [Releases](../../releases) page; the English manual is in the *Notice* tab of the program.

MultiRemote · F4LPS
