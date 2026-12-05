# 02 – Architecture de la solution de supervision

## 1. Introduction

L'architecture mise en place dans ce projet repose sur un modèle client-serveur permettant de centraliser la supervision d'une machine cliente à l'aide de Zabbix.

L'environnement de travail est composé de deux machines virtuelles Ubuntu 22.04, chacune ayant un rôle spécifique dans le processus de supervision.

## 2. Présentation des machines virtuelles

### 2.1. VM 1 – Serveur de supervision

Cette machine constitue le cœur de l'infrastructure. Elle assure la centralisation et le traitement des données collectées.

Ses principales caractéristiques sont :

- Système d'exploitation : Ubuntu 22.04.
- Serveur de supervision : Zabbix Server.
- Base de données : MariaDB.
- Interface Web : accès à la plateforme de supervision.

### 2.2. VM 2 – Machine cliente

Cette machine représente le système surveillé. Elle est équipée de l'agent Zabbix chargé de collecter les informations relatives à son fonctionnement.

Ses principales caractéristiques sont :

- Système d'exploitation : Ubuntu 22.04.
- Composant installé : Zabbix Agent.
- Rôle : collecte des métriques de performance et de santé du système.

## 3. Principe de fonctionnement

Le fonctionnement de l'architecture repose sur les étapes suivantes :

1. L'agent Zabbix est installé sur la machine cliente.
2. L'agent est configuré pour communiquer avec le serveur Zabbix.
3. La machine cliente est ajoutée comme hôte dans l'interface Web.
4. Le serveur Zabbix assure la supervision de l'hôte et centralise les informations collectées.
5. Les données de supervision sont stockées dans MariaDB.
6. Les informations peuvent être consultées depuis le tableau de bord Zabbix.

## 4. Schéma de l'architecture

```text
       ENVIRONNEMENT DE VIRTUALISATION
              VMware Workstation

    ┌──────────────────────────────┐
    │       VM 1 : Ubuntu 22.04    │
    │                              │
    │        Zabbix Server         │
    │              │               │
    │           MariaDB            │
    │                              │
    │         Interface Web        │
    └──────────────┬───────────────┘
                   │
          Communication avec
             l'agent Zabbix
                   │
    ┌──────────────▼───────────────┐
    │       VM 2 : Ubuntu 22.04    │
    │                              │
    │         Zabbix Agent         │
    │                              │
    │     Collecte des métriques   │
    │        du système            │
    └──────────────────────────────┘
```

## 5. Avantages de cette architecture

Cette architecture présente plusieurs avantages :

- **Centralisation :** les informations de supervision sont regroupées au niveau du serveur Zabbix.
- **Modularité :** chaque machine possède un rôle bien défini.
- **Simplicité d'administration :** la supervision est accessible depuis une interface Web centralisée.
- **Évolutivité :** il est possible d'ajouter d'autres hôtes à l'infrastructure.

## 6. Conclusion

L'architecture client-serveur adoptée permet de mettre en place un environnement de supervision fonctionnel et organisé. La séparation entre le serveur central et la machine cliente facilite la collecte, le stockage et la consultation des données de supervision.
