
# Mise en place d'un système de supervision réseau avec Zabbix

## 1. Présentation du projet

Ce projet porte sur l'étude, la conception et la mise en place d'une solution de supervision réseau basée sur l'outil open source Zabbix.

L'objectif est de déployer une plateforme centralisée permettant de surveiller les ressources des systèmes informatiques, de collecter les métriques de performance, de détecter les anomalies et de générer des alertes.

La solution repose sur Zabbix Server, Ubuntu Server, MariaDB et Zabbix Agent.

## 2. Objectifs du projet

- Installer et configurer un serveur Zabbix.
- Mettre en place une base de données MariaDB.
- Installer et configurer Zabbix Agent sur une machine distante.
- Surveiller les performances et les ressources système.
- Visualiser les données à travers des tableaux de bord et des graphiques.
- Détecter les anomalies grâce aux déclencheurs (Triggers).
- Mettre en place un système de supervision centralisé.

## 3. Technologies utilisées

| Technologie | Rôle |
|---|---|
| Zabbix 7 | Plateforme de supervision |
| Ubuntu Server | Système d'exploitation du serveur |
| MariaDB | Gestion de la base de données |
| Zabbix Agent | Collecte des métriques |
| VMware Workstation | Environnement de virtualisation |

## 4. Architecture de la solution

L'architecture mise en place repose sur les composants suivants :

- **Zabbix Server :** assure la supervision centralisée et le traitement des données collectées.
- **MariaDB :** assure le stockage des informations de supervision.
- **Interface Web Zabbix :** permet l'administration et la visualisation des données.
- **Zabbix Agent :** collecte les métriques de la machine supervisée et les transmet au serveur.

## 5. Structure du repository

```text
Zabbix-Network-Monitoring/
│
├── docs/
│   ├── 01-Introduction.md
│   ├── 02-Architecture-Reseau.md
│   ├── 03-Installation-Zabbix.md
│   ├── 04-Configuration-Zabbix.md
│   ├── 05-Supervision-et-Monitoring.md
│   ├── 06-Alertes-et-Notifications.md
│   ├── 07-Tests-et-Validation.md
│   └── 08-Conclusion-et-Perspectives.md
│
└── README.md
```

## 6. Documentation du projet

La documentation complète du projet est organisée en huit parties :

1. [Introduction](docs/01-Introduction.md)
2. [Architecture réseau](docs/02-Architecture-Reseau.md)
3. [Installation de Zabbix](docs/03-Installation-Zabbix.md)
4. [Configuration de Zabbix](docs/04-Configuration-Zabbix.md)
5. [Supervision et monitoring](docs/05-Supervision-et-Monitoring.md)
6. [Alertes et notifications](docs/06-Alertes-et-Notifications.md)
7. [Tests et validation](docs/07-Tests-et-Validation.md)
8. [Conclusion et perspectives](docs/08-Conclusion-et-Perspectives.md)

## 7. Conclusion

Ce projet a permis de mettre en pratique les connaissances acquises dans le domaine de l'administration des systèmes et de la supervision réseau.

La solution Zabbix constitue un outil flexible et performant permettant d'améliorer la visibilité sur l'état des infrastructures informatiques, de faciliter la détection des incidents et de contribuer à la disponibilité des services réseau.

## Aperçu du projet

Ce dépôt présente les différentes étapes de mise en place
d'un système de supervision réseau avec Zabbix :
de l'installation et la configuration jusqu'au suivi des
équipements, à la surveillance des ressources et aux alertes.

## Compétences développées

- Installation et configuration de Zabbix.
- Administration d'un serveur Ubuntu.
- Gestion d'une base de données MariaDB.
- Configuration et déploiement de Zabbix Agent.
- Supervision des ressources système.
- Collecte et analyse des métriques.
- Détection des anomalies et gestion des alertes.
- Administration et surveillance des infrastructures réseau.
