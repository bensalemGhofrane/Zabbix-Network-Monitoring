# 04 – Configuration de la base de données MariaDB

## 1. Introduction

Dans le cadre de la mise en place de la solution de supervision Zabbix, MariaDB est utilisée comme système de gestion de base de données. Elle permet de stocker les informations nécessaires au fonctionnement du serveur Zabbix, notamment les données collectées, les configurations des hôtes et l'historique de supervision.

## 2. Installation de MariaDB

La première étape consiste à installer le serveur MariaDB sur la machine virtuelle hébergeant Zabbix Server.

Après l'installation, le service de base de données est démarré afin de permettre la création et la configuration de la base dédiée à Zabbix.

## 3. Création de la base de données

Une base de données spécifique est créée pour Zabbix afin de séparer les données de supervision des autres éventuelles données du système.

Cette opération comprend :

- La création de la base de données Zabbix.
- La création d'un utilisateur dédié.
- L'attribution des privilèges nécessaires à cet utilisateur.
- La préparation de la base pour recevoir le schéma Zabbix.

## 4. Importation du schéma initial

Après la création de la base, le schéma initial fourni par Zabbix est importé.

Cette opération permet de créer les tables nécessaires au stockage et à l'organisation des informations utilisées par la plateforme de supervision.

## 5. Configuration de la connexion

Le fichier de configuration `zabbix_server.conf` est ajusté afin de renseigner les paramètres de connexion à MariaDB.

Ces paramètres permettent au serveur Zabbix d'accéder à sa base de données et d'assurer le stockage des informations de supervision.

## 6. Vérification

Après la configuration, il est nécessaire de vérifier :

- Le bon fonctionnement du service MariaDB.
- L'existence de la base de données Zabbix.
- La présence des tables importées.
- La connexion entre Zabbix Server et MariaDB.

## 7. Conclusion

La configuration de MariaDB permet de mettre en place un espace de stockage dédié aux informations de supervision. Elle constitue un élément essentiel de l'architecture Zabbix et assure la conservation des données nécessaires au suivi de l'infrastructure.
