# 03 – Installation et configuration du serveur Zabbix

## 1. Introduction

Cette étape consiste à installer le serveur Zabbix sur la première machine virtuelle Ubuntu 22.04. Ce serveur constitue le composant principal de l'infrastructure de supervision. Il assure la collecte, le traitement et la gestion des informations provenant des machines surveillées.

## 2. Préparation de l'environnement

Avant de commencer l'installation, la machine virtuelle Ubuntu est préparée afin de recevoir les différents composants nécessaires au fonctionnement de Zabbix.

Les principales opérations consistent à :

- Vérifier la connexion réseau.
- Mettre à jour les paquets du système.
- Installer les dépendances nécessaires.
- Préparer l'environnement pour l'installation de Zabbix.

## 3. Installation des composants Zabbix

L'installation nécessite la mise en place de plusieurs composants :

- **Zabbix Server :** assure la gestion centrale de la supervision.
- **Zabbix Frontend :** fournit l'interface Web permettant d'administrer la plateforme.
- **Serveur Web :** permet l'accès à l'interface graphique.
- **Composants PHP :** assurent le fonctionnement du frontend.

Les paquets nécessaires sont installés à partir du référentiel officiel de Zabbix.

## 4. Configuration du serveur

Après l'installation, le fichier de configuration principal `zabbix_server.conf` est ajusté afin de permettre au serveur de communiquer avec la base de données.

Cette configuration comprend notamment :

- Les paramètres de connexion à la base de données.
- Les informations nécessaires au fonctionnement du serveur.
- Les paramètres de gestion des processus de supervision, notamment `StartPollers`.

## 5. Activation des services

Une fois la configuration terminée, les services nécessaires sont démarrés et activés afin d'assurer leur fonctionnement.

Le démarrage du serveur Zabbix et du serveur Web permet ensuite de poursuivre la configuration depuis l'interface graphique.

## 6. Vérification de l'installation

La vérification consiste à s'assurer que les composants installés fonctionnent correctement et que le serveur est prêt à recevoir les informations des hôtes supervisés.

## 7. Conclusion

L'installation du serveur Zabbix constitue une étape fondamentale dans la mise en place de l'infrastructure de supervision. Elle permet de disposer d'une plateforme centrale prête à être configurée et connectée aux machines clientes.
