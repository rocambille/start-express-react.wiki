## Introduction

La structure par défaut d'une application StartER est un point de départ. Vous êtes libre d'organiser votre application comme bon vous semble. StartER n'impose aucune contrainte quant à l'emplacement d'un élément, tant que vous adaptez le code à votre organisation : vous avez la main !

## Le répertoire racine

### Le fichier `.env.sample`

### Les fichiers Docker

Dockerfile

compose.prod.yaml	

compose.yaml

### Le fichier `server.ts`

### Le fichier `index.html`

## Le répertoire `src`

La majeure partie de votre application est hébergée dans le répertoire `src`. Par défaut, le répertoire `src` contient les répertoires :

* `database`,
* `express`,
* `react`,
* `types`.

Les répertoires `express` et `react` sont expliqués plus en détail dans leurs sections respectives, mais considérez-les comme le cœur de votre application. Le répertoire `express` contient toutes vos routes backend, tandis que le répertoire `react` contient toutes vos routes frontend.

Le répertoire `database` contient votre schéma de base de données ainsi qu'un code client pour se connecter au service "database" dans le réseau Docker de votre application.

Le répertoire `types` contient les définitions de types TypeScript partagées par l'ensemble de votre application.

## Le répertoire `tests`