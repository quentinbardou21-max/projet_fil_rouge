# Compte Rendu — Projet Infrastructure Serveur Média

Étudiant : Quentin Bardou, Ummeyir Colak, Matteo Grange, Loris Espada  
École : Ynov Campus  
Date : Mars 2026  

---

## 1. Présentation du Projet

L'objectif de ce projet était de mettre en place une infrastructure complète de serveur média automatisé, hébergée sur une machine virtuelle Ubuntu Server, entièrement conteneurisée avec Docker. Ce serveur permet de gérer, organiser et diffuser du contenu multimédia (films et séries libres de droits) en accès local et distant, avec une exposition sécurisée sur internet via un tunnel Cloudflare.

---

## 2. Environnement Technique

| Composant | Détail |
|---|---|
| Machine hôte | PC portable Acer Aspire A317-54, Windows 11, 32 Go RAM, 8 cœurs |
| Hyperviseur | VirtualBox |
| Système d'exploitation VM | Ubuntu Server 24.04 LTS |
| Ressources VM | 12 Go RAM, 5 cœurs, 80 Go disque |
| Mode réseau VM | NAT avec redirection de ports |
| Technologie de conteneurisation | Docker 29.0 + Docker Compose v5 |

---

## 3. Installation et Configuration de la VM

### 3.1 Création de la VM VirtualBox
La VM a été créée avec les paramètres suivants :
- RAM : 12 288 Mo
- CPU : 5 cœurs
- Disque : 80 Go (VDI dynamique)
- Réseau : NAT (pour compatibilité maximale avec les réseaux restrictifs comme Ynov)
- EFI : désactivé

### 3.2 Installation d'Ubuntu Server 24.04 LTS
Ubuntu Server a été choisi car c'est la distribution la mieux supportée par Docker et les images LinuxServer.io. L'absence d'interface graphique permet d'économiser des ressources (RAM, CPU) pour les conteneurs.

### 3.3 Configuration du réseau
Après l'installation, la carte réseau `enp0s3` n'était pas configurée automatiquement. Un fichier Netplan a été créé pour activer le DHCP :

`sudo nano /etc/netplan/01-netcfg.yaml`

# Contenu du fichier :
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: true

`sudo netplan apply`
`ip a`

### 3.4 Configuration du clavier en AZERTY
`sudo dpkg-reconfigure keyboard-configuration`
`sudo service keyboard-setup restart`

### 3.5 Accès SSH depuis Windows
Pour faciliter l'administration (copier-coller de commandes), un accès SSH a été configuré.

`sudo apt install -y openssh-server`
`sudo systemctl status ssh`

Redirection de port dans VirtualBox (NAT) :
Nom : SSH | Protocole : TCP | Port hôte : 2222 | Port invité : 22

Fichier de configuration SSH Windows (~/.ssh/config) :
Host serveur-tp
    HostName 127.0.0.1
    User quentin
    Port 2222

Connexion depuis PowerShell Windows
`ssh serveur-tp`

---

## 4. Installation de Docker

# Prérequis
`sudo apt install -y ca-certificates curl gnupg`

# Clé GPG officielle Docker
`sudo install -m 0755 -d /etc/apt/keyrings`
`curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg`
`sudo chmod a+r /etc/apt/keyrings/docker.gpg`

# Ajout du dépôt Docker
`echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null`

# Installation de Docker et Docker Compose
`sudo apt update && sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin`

# Permettre d'utiliser Docker sans sudo
`sudo usermod -aG docker quentin`
`newgrp docker`

# Vérification
`docker --version`
`docker compose version`

---

## 5. Structure des Dossiers

# Création de la structure de dossiers
`sudo mkdir -p /srv/media/config/{plex,sonarr,radarr,qbittorrent,prowlarr}`
`sudo mkdir -p /srv/media/{movies,tv,downloads}`

# Attribution des permissions
`sudo chown -R 1000:1000 /srv/media`

# Structure finale :
 /srv/media/
├── config/
│   ├── plex/
│   ├── sonarr/
│   ├── radarr/
│   ├── qbittorrent/
│   └── prowlarr/
├── movies/
├── tv/
└── downloads/

---

## 6. Architecture des Conteneurs Docker

### 6.1 Fichier docker-compose.yml
Créé dans ~/projetfilrouge/docker-compose.yml avec les services Plex, Sonarr, Radarr, Prowlarr, qBittorrent et FlareSolverr.

### 6.2 Rôle de chaque conteneur
- `Plex` (port 32400) : Serveur de streaming multimédia
- `Sonarr` (port 8989) : Gestionnaire automatique de séries TV
- `Radarr` (port 7878) : Gestionnaire automatique de films
- `Prowlarr` (port 9696) : Agrégateur d'indexers torrents
- `qBittorrent` (port 8080) : Client de téléchargement torrent
- `FlareSolverr` (port 8191) : Contournement protection Cloudflare

### 6.3 Lancement des conteneurs
`cd ~/projetfilrouge`
`docker compose up -d`
`docker ps`

---

## 7. Redirection de Ports VirtualBox

Configuration > Réseau > Carte 1 (NAT) > Avancé > Redirection de ports :
- `Plex` : TCP 32400
- `Sonarr` : TCP 8989
- `Radarr` : TCP 7878
- `qBittorrent` : TCP 8080
- `Prowlarr` : TCP 9696
- `FlareSolverr` : TCP 8191
- `qBT P2P` : TCP/UDP 6881

---

## 8. Configuration de Prowlarr

### 8.1 Configuration de FlareSolverr comme proxy
Dans Prowlarr > Settings > Indexers > Proxies, ajouter `http://flaresolverr:8191`.

### 8.2 Ajout des indexers
Ajout de `EZTV`, `TorrentGalaxy`, `Torrent9`, `NorTorrent` et `World-torrent` avec le tag `flaresolverr`.

### 8.3 Connexion aux applications
Utilisation des hostnames Docker : `http://sonarr:8989` et `http://radarr:7878`.

---

## 9. Configuration de Radarr et Sonarr

### 9.1 Dossiers racine
Configuration des dossiers `/movies` et `/tv`.

### 9.2 Client de téléchargement qBittorrent
Host : `qbittorrent` | Port : `8080`.
En cas d'erreur d'authentification : `docker restart qbittorrent`.

---

## 10. Configuration de Plex

### 10.1 Association du serveur
Utilisation du token `PLEX_CLAIM` dans le fichier `docker-compose.yml`.
`docker compose up -d --force-recreate plex`

### 10.2 Accès distant
Configuration de l'URL personnalisée via le tunnel Cloudflare.

---

## 11. Exposition Publique via Cloudflare Tunnel

### 11.1 Installation de cloudflared
`curl -L https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64.deb -o cloudflared.deb`
`sudo dpkg -i cloudflared.deb`
`cloudflared --version`

### 11.2 Création et configuration du Tunnel
`cloudflared tunnel login`
`cloudflared tunnel create serv-media`
`cloudflared tunnel route dns serv-media plex.quentin-ynov.com`

### 11.3 Exécution du tunnel en service
`sudo cloudflared service install`
`sudo systemctl start cloudflared`
`sudo systemctl enable cloudflared`

---

## 12. Tests et Validation du Workflow

Le workflow complet a été validé : recherche sur `Radarr`, indexation par `Prowlarr`, téléchargement par `qBittorrent`, renommage automatique et diffusion finale sur `Plex`.

---

## 13. Tableau des Difficultés et Solutions

| Problème rencontré | Cause identifiée | Solution apportée |
| :--- | :--- | :--- |
| Permissions Denied | Dossiers appartenant à root. | `sudo chown -R 1000:1000 /srv/media` |
| Échec API Prowlarr | IP locales instables. | Utilisation du DNS interne Docker. |
| Débit Torrent lent | Ports P2P bloqués. | Ouverture du port `6881` en TCP/UDP. |
| Erreurs Auth qBT | Protection anti-brute-force. | `docker restart qbittorrent`. |

---

## 14. Conclusion

L'infrastructure est stable, isolée via Docker et accessible de n'importe où grâce au tunnel Cloudflare, tout en respectant les contraintes réseau du campus.

---
