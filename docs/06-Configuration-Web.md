# 06 – Configuration et accès à l'interface Web Zabbix

## 1. Introduction

Après l'installation et la configuration du serveur Zabbix ainsi que de son agent, l'étape suivante consiste à accéder à l'interface Web de la plateforme.

Cette interface graphique permet d'administrer l'environnement de supervision, de gérer les hôtes et de consulter les informations collectées.

## 2. Accès à l'interface Web

L'accès à la plateforme s'effectue depuis un navigateur Web en utilisant l'adresse IP du serveur Zabbix.

Dans notre environnement, l'URL utilisée est :

```text
http://192.168.117.135/zabbix
```

Cette adresse permet d'afficher la page de connexion à l'interface Zabbix.

## 3. Authentification

Une fois sur la page de connexion, l'accès à la plateforme nécessite une authentification avec le compte administrateur.

Les identifiants utilisés lors de la première connexion dans le laboratoire sont :

- **Nom d'utilisateur :** Admin
- **Mot de passe initial :** zabbix

Ces identifiants correspondent aux paramètres initiaux de connexion de Zabbix.

## 4. Ajout de la machine cliente

Après l'accès à l'interface, la machine cliente est enregistrée comme nouvel hôte dans la plateforme.

Cette opération consiste à :

- Définir le nom de l'hôte.
- Renseigner son adresse IP.
- Configurer l'interface de communication avec l'agent Zabbix.
- Associer les paramètres nécessaires à sa supervision.

L'ajout de cet hôte permet au serveur Zabbix de commencer à récupérer les informations relatives à la machine cliente.

## 5. Vérification de la connexion

Après l'enregistrement de l'hôte, il est nécessaire de vérifier que la communication entre le serveur et l'agent fonctionne correctement.

Cette vérification permet de confirmer que la machine cliente est correctement intégrée à l'environnement de supervision.

## 6. Conclusion

L'interface Web constitue le point central d'administration de la solution Zabbix. Elle facilite la gestion des hôtes, la consultation des données collectées et le suivi de l'état des machines supervisées.
