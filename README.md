# Proxmox VE – Docker – Nginx

## 1. Présentation du projet

Ce projet consiste à déployer un serveur web Nginx dans un conteneur Docker, hébergé sur une machine virtuelle Debian 12 exécutée sous Proxmox VE.

L'objectif est de mettre en place un environnement de virtualisation et de conteneurisation permettant de publier une page web personnalisée et d'y accéder depuis un poste Windows.

## 2. Objectifs

- Créer une machine virtuelle Debian 12 sous Proxmox VE.
- Installer et utiliser Docker.
- Déployer un serveur web Nginx dans un conteneur.
- Publier une page HTML personnalisée.
- Exposer le service web sur le port 8080.
- Accéder au site depuis le navigateur Windows.
- Vérifier les opérations de gestion du conteneur.

## 3. Architecture et environnement technique

| Composant | Technologie |
|---|---|
| Poste hôte | Windows 11 Pro |
| Virtualisation | Oracle VirtualBox 7.2.6 |
| Hyperviseur | Proxmox VE |
| Système invité | Debian 12.15 |
| Moteur de conteneurs | Docker 20.10.24 |
| Conteneur web | Nginx (nginx:latest) |

## 4. Architecture réseau

- Windows Host-only : 192.168.56.1
- Proxmox vmbr0 : 192.168.56.10/24
- Debian ens18 : 192.168.56.20/24
- Debian ens19 : 10.0.2.15/24
- Docker docker0 : 172.17.0.1/16

## 5. Déploiement

Le serveur web Nginx est exécuté dans un conteneur Docker sur Debian 12.

Une page HTML personnalisée est publiée et rendue accessible depuis le navigateur Windows via le port 8080.

## 6. Résultat

Le projet permet de démontrer l'utilisation combinée de la virtualisation avec Proxmox VE et de la conteneurisation avec Docker pour déployer un service web Nginx accessible depuis le réseau local.

## 7. Technologies utilisées

Proxmox VE – VirtualBox – Debian 12 – Docker – Nginx – HTML – Réseaux IP

## 8. Rapport du projet

Le rapport complet du projet est disponible au format PDF :

📄 [Consulter le rapport – Projet Cloud](projet%20cloud.pdf)
