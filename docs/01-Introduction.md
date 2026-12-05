# 01 – Introduction

## 1. Présentation du projet

Dans le cadre du module *Conception des Réseaux*, ce projet consiste à mettre en place une solution de supervision réseau basée sur **Zabbix**, une plateforme open-source permettant de surveiller les infrastructures informatiques et les ressources système.

L'objectif principal est de déployer un environnement de supervision composé de deux machines virtuelles Ubuntu : un serveur Zabbix chargé de centraliser les données de surveillance et une machine cliente équipée de l'agent Zabbix pour collecter les informations relatives à ses performances.

## 2. Objectifs du projet

Ce projet vise à :

- Déployer et configurer un serveur Zabbix.
- Mettre en place une base de données MariaDB pour stocker les données de supervision.
- Installer et configurer l'agent Zabbix sur une machine cliente.
- Ajouter la machine cliente comme hôte supervisé.
- Surveiller les performances et l'état des ressources système.
- Tester le mécanisme de détection des anomalies à travers une charge CPU artificielle.
- Visualiser les informations collectées depuis l'interface Web Zabbix.

## 3. Technologies utilisées

| Technologie | Rôle |
|---|---|
| Zabbix | Plateforme de supervision |
| Ubuntu 22.04 | Système d'exploitation des machines virtuelles |
| MariaDB | Stockage des données de supervision |
| Zabbix Agent | Collecte des métriques de la machine cliente |
| VMware Workstation | Environnement de virtualisation |

## 4. Environnement de travail

Le laboratoire repose sur deux machines virtuelles Ubuntu 22.04 :

- **VM 1 – Serveur de supervision :** héberge Zabbix Server et MariaDB.
- **VM 2 – Machine cliente :** héberge Zabbix Agent et transmet les informations nécessaires à la supervision.

## 5. Résultat attendu

À la fin du projet, l'environnement doit permettre de centraliser les informations de supervision, de suivre les performances de la machine cliente et de détecter les situations nécessitant une intervention à travers les mécanismes d'alerte de Zabbix.
