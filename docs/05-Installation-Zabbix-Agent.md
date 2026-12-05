# 05 – Installation et configuration de l'agent Zabbix

## 1. Introduction

Après la mise en place du serveur Zabbix, l'étape suivante consiste à installer l'agent Zabbix sur la deuxième machine virtuelle Ubuntu 22.04.

L'agent joue un rôle essentiel dans l'architecture de supervision. Il permet de collecter les informations relatives aux performances et à l'état du système client afin de les rendre disponibles au serveur Zabbix.

## 2. Installation de Zabbix Agent

L'installation de l'agent est réalisée sur la machine cliente à l'aide de la commande suivante :

```bash
sudo apt install zabbix-agent
```

Cette commande permet d'installer le paquet nécessaire au fonctionnement de l'agent Zabbix.

## 3. Configuration de l'agent

Après l'installation, le fichier de configuration de l'agent est modifié afin de définir les paramètres de communication avec le serveur.

Le fichier concerné est :

```bash
/etc/zabbix/zabbix_agentd.conf
```

Deux paramètres principaux sont configurés :

### 3.1. Paramètre Server

```ini
Server=IP_du_serveur_Zabbix
```

Ce paramètre indique l'adresse IP du serveur Zabbix autorisé à interroger l'agent.

### 3.2. Paramètre Hostname

```ini
Hostname=nom_de_la_VM_client
```

Ce paramètre définit le nom de la machine cliente. Il doit correspondre au nom utilisé lors de son enregistrement dans l'interface Web Zabbix.

## 4. Redémarrage du service

Après la modification du fichier de configuration, le service Zabbix Agent est redémarré afin d'appliquer les changements :

```bash
sudo systemctl restart zabbix-agent
```

## 5. Vérification du fonctionnement

Pour vérifier que l'agent fonctionne correctement, son état est consulté à l'aide de la commande suivante :

```bash
sudo systemctl status zabbix-agent
```

Cette vérification permet de s'assurer que le service est correctement démarré.

## 6. Rôle de l'agent dans l'architecture

Une fois installé et configuré, l'agent permet au serveur Zabbix de récupérer les métriques de la machine cliente et de suivre son état de fonctionnement.

Cette communication constitue une étape essentielle pour assurer la supervision centralisée de l'environnement.

## 7. Conclusion

L'installation et la configuration de Zabbix Agent permettent d'intégrer la machine cliente dans l'infrastructure de supervision. Le serveur Zabbix peut ainsi accéder aux informations nécessaires au suivi des performances et à la détection des anomalies.
