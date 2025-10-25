# Jenkins (installation Docker / Vagrant)

Ce dépôt contient des scripts et une configuration pour lancer Jenkins (et l'environnement associé) via Docker ou Vagrant.

## Description

- Scripts d'installation : `install-docker.sh`, `install-jenkins.sh`
- Machine virtuelle : `Vagrantfile`
- Workspace Docker : le dossier `dockerworkspace/` contient `docker-compose.yml` et `Dockerfile` pour lancer les services avec Docker Compose.

Ce README explique rapidement comment démarrer l'environnement sur une machine de développement (Windows / WSL / Git Bash / Linux).

## Prérequis

- Docker Desktop (ou Docker Engine) installé
- Docker Compose (la commande peut être `docker compose` ou `docker-compose` selon votre installation)
- Git Bash ou WSL (recommandé sur Windows pour exécuter les scripts `.sh`), ou un shell compatible POSIX
- (optionnel) Vagrant + VirtualBox si vous voulez utiliser `Vagrantfile`

## Installation rapide

1) Vérifier Docker

```powershell
# PowerShell
docker --version
docker compose version
```

2) Démarrer les services Docker Compose (depuis le dossier `dockerworkspace`)

```powershell
cd 'c:\Users\HP 1030\IdeaProjects\isi\jenkins\dockerworkspace'
# Si vous avez la nouvelle syntaxe (docker CLI)
docker compose up -d
# Ou, si vous utilisez l'ancien binaire docker-compose
# docker-compose up -d
```

3) (Optionnel) Exécuter les scripts d'installation

Les scripts `install-docker.sh` et `install-jenkins.sh` sont des scripts shell. Sur Windows, exécutez-les depuis Git Bash ou WSL :

```bash
# Dans Git Bash ou WSL
./install-docker.sh
./install-jenkins.sh
```

Sur Windows PowerShell pur, vous pouvez lancer via WSL si disponible :

```powershell
wsl ./install-docker.sh
wsl ./install-jenkins.sh
```

## Structure du dépôt

- `install-docker.sh` - script d'installation/setup pour Docker (à lire avant exécution)
- `install-jenkins.sh` - script d'installation/setup pour Jenkins
- `Vagrantfile` - configuration Vagrant (machine virtuelle)
- `dockerworkspace/`
  - `docker-compose.yml` - configuration des services Docker
  - `Dockerfile` - image Docker personnalisée (si présente)

## Notes & conseils (Windows)

- Préférez WSL2 ou Git Bash pour exécuter les scripts `.sh` : PowerShell ne gère pas nativement les scripts Bash.
- Assurez-vous que Docker Desktop est configuré pour utiliser WSL2 (si vous utilisez WSL2).
- Si des ports sont déjà utilisés (ex. 8080 pour Jenkins), ajustez `docker-compose.yml` ou arrêtez le service prenant le port.

## Dépannage

- Logs Docker Compose :

```powershell
cd 'c:\Users\HP 1030\IdeaProjects\isi\jenkins\dockerworkspace'
docker compose logs -f
```

- Voir les conteneurs en cours :

```powershell
docker ps
```

- Supprimer et recréer les conteneurs :

```powershell
docker compose down --volumes --remove-orphans
docker compose up -d --build
```

## Contribution

- Ouvrez une issue pour tout bug ou demande d'amélioration.
- Créez une branche descriptive pour vos changements et proposez une pull request.

## Licence

Ajoutez ici la licence que vous souhaitez utiliser (ex. MIT) ou supprimez la section si non applicable.

---

Si vous voulez, je peux :
- adapter le README pour documenter des étapes spécifiques dans `docker-compose.yml` (ports/volumes) ;
- ajouter un script PowerShell équivalent pour Windows si vous préférez ne pas utiliser WSL/Git Bash.
