# 07 – Supervision, tests et gestion des alertes

## 1. Introduction

Après l'installation et la configuration des composants de Zabbix, cette étape consiste à vérifier le fonctionnement de la solution de supervision à travers un test de charge CPU artificielle.

L'objectif est d'observer la consommation des ressources système et de vérifier la capacité de Zabbix à détecter une situation anormale.

## 2. Test de charge CPU

Pour générer une charge CPU artificielle, la commande suivante est exécutée dans le terminal de la machine Ubuntu :

```bash
yes > /dev/null &
```

Cette commande permet de lancer un processus qui génère une activité CPU continue.

Le symbole `&` permet d'exécuter le processus en arrière-plan afin de pouvoir continuer à utiliser le terminal.

## 3. Observation des performances

Après le lancement du test, les informations de supervision sont consultées depuis le tableau de bord Zabbix.

Les éléments observés comprennent :

- Le taux d'utilisation du processeur.
- Les informations relatives à la disponibilité de l'hôte.
- Les problèmes détectés par la plateforme.
- Les alertes associées aux ressources surveillées.

## 4. Détection d'une anomalie

La capture réalisée pendant le test montre une utilisation CPU de 100 % pour le serveur Zabbix.

Le tableau de bord affiche également un problème intitulé :

`Linux: Load average is too high (per CPU load over 1.5 for 5m)`

Cette notification indique que la charge moyenne du système a dépassé le seuil configuré pendant la durée prévue par la règle de supervision.

Ce résultat illustre la capacité de Zabbix à identifier une situation nécessitant une attention particulière.

## 5. Résultat du test

Le test permet de constater que :

- La consommation CPU est visible depuis le tableau de bord.
- Les informations de performance sont collectées et affichées.
- Une anomalie liée à la charge du système est détectée.
- Le problème apparaît dans la section des problèmes en cours de Zabbix.

La capture d'écran de la page 8 de la présentation constitue une preuve visuelle de ce test.

## 6. Conclusion

Ce test confirme le fonctionnement du mécanisme de supervision et de détection des problèmes de Zabbix. La plateforme permet de suivre l'utilisation des ressources système et de signaler les situations qui dépassent les seuils définis.
