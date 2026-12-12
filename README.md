# Warframe Prime Planner — Releases

Dépôt public des installateurs Windows signés et des manifestes de mise à jour de Warframe Prime Planner.

## Rôle du dépôt

Ce dépôt distribue les versions installables de l’application. Il ne contient pas son code source.

## Artefacts publiés

Chaque release peut contenir l’installateur Windows `.exe`, sa signature `.sig` et le manifeste Tauri `latest.json`. Les fichiers sont joints aux [releases](https://github.com/jdtaccounts-create/warframe-prime-planner-releases/releases), pas au dossier de code source.

## Mises à jour

Warframe Prime Planner récupère le manifeste et les installateurs depuis ce dépôt public. L’application n’a pas besoin d’une connexion GitHub pour vérifier ou télécharger une mise à jour.

## Dépôt source

Le code privé est conservé dans [jdtaccounts-create/warframe-prime-planner](https://github.com/jdtaccounts-create/warframe-prime-planner). GitHub Actions y construit les installateurs signés et les publie ici.

## Données

Le catalogue est généré localement par la version actuelle de l’application à partir des sources officielles. Aucune base de données de catalogue n’est distribuée dans ce dépôt.