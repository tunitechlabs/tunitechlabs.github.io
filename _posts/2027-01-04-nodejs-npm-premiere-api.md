---
layout: post
title: "Node.js et npm : du README à une API Express reproductible"
description: "Comprendre le runtime, les dépendances, les scripts et le lockfile en exécutant et en testant une première API Express."
date: 2027-01-04 09:00:00 +0100
categories: [DevOps, Node.js]
tags: [nodejs, npm, express, devsecops, formation]
author: wahid_hamdi
image:
  path: /assets/img/nodejs-npm-premiere-api/cover.png
  alt: "Node.js et npm : du manifeste et du lockfile à une API Express testée."
---

*Formation DevSecOps · Semaine 3 · Cours*

Dans le [mini-TP GitHub](/posts/github-mini-tp-premiere-pr/), on a fait relire une ligne du README : la réponse attendue de `GET /api/health` devait être `{"status":"ok"}`. On n'avait encore ni serveur ni test.

Aujourd'hui, on passe de cette intention à une API exécutable. **Comment s'assurer qu'un autre développeur pourra installer les mêmes dépendances et vérifier la même réponse ?**

## 1. Node.js, npm et Express : trois rôles différents

| Outil | Rôle dans notre projet |
| --- | --- |
| Node.js | Exécuter le JavaScript côté serveur. |
| npm | Gérer les packages du projet et lancer ses scripts. |
| Express | Définir les routes HTTP et les réponses de l'API. |

Pour le fil rouge, on utilise **Node.js 24 LTS** et Express 5. Après installation de [Node.js](https://nodejs.org/en/download), vérifiez les outils disponibles :

```bash
node -v
npm -v
```

Gardez la version exacte utilisée dans le README. Lors des prochains modules, on devra retrouver cette version dans le conteneur et dans le pipeline.

## 2. Trois éléments à distinguer dans un projet npm

![Le manifeste déclare ; le lockfile verrouille ; npm ci installe ; npm test vérifie.](/assets/img/nodejs-npm-premiere-api/npm-flow.svg)

| Élément | Fonction | À versionner ? |
| --- | --- | --- |
| `package.json` | Nom, version, dépendances directes et scripts | Oui |
| `package-lock.json` | Versions résolues, y compris les dépendances transitives | Oui |
| `node_modules/` | Packages installés sur la machine | Non |

Par exemple, une dépendance `"express": "^5.3.0"` accepte les versions compatibles de la branche majeure 5, alors que le lockfile précise la version résolue et l'ensemble de l'arbre des dépendances. Les dépendances d'Express sont installées elles aussi : on parle de dépendances transitives.

Les **scripts npm** donnent un nom aux commandes du projet. `npm start` lance le serveur ; `npm test` lance le test. Les outils nécessaires uniquement au développement ou aux tests peuvent être déclarés dans `devDependencies` ; ici, le lanceur de tests est déjà fourni par Node.js.

## 3. Un exemple : créer la première version de portfolio-api

On conserve le dépôt des semaines précédentes. Si votre PR documentaire est toujours ouverte, ne la fusionnez pas simplement pour commencer Node.js : elle reste une preuve de relecture. Partez de votre branche `main` à jour, après avoir vérifié l'absence de modifications locales ; on travaillera dans une nouvelle branche `tp/node-npm`.

Dans cet exemple, notre dépôt ne contient encore qu'un README. Le package Express sera placé **à la racine** (pas de frontend ni de sous-dossier à installer).

```bash
git status --short
git switch main
git switch -c tp/node-npm
npm init -y
npm pkg set private=true --json
npm pkg set 'scripts.start=node server.js' 'scripts.test=node --test' 'engines.node=24.x'
npm install express@5
```

Dans un fichier `.gitignore`, ajoutez `node_modules/` et `.env`. Ne copiez pas les secrets dans Git. Le champ `private` empêche une publication npm accidentelle ; il ne protège pas les fichiers d'un push GitHub. Le champ `engines` documente la version majeure attendue ; vérifiez toujours `node -v` sur la machine.

Créez `server.js` :

```js
const express = require('express');
const { version } = require('./package.json');

const app = express();

app.get('/api/health', (req, res) => {
  res.json({ status: 'ok' });
});

app.get('/api/version', (req, res) => {
  res.json({ version });
});

if (require.main === module) {
  app.listen(3000, '0.0.0.0', () => {
    console.log('API disponible sur le port 3000');
  });
}

module.exports = app;
```

`app.get()` associe une route GET à une fonction qui construit la réponse. La première route renvoie l'état de l'API, la seconde la version du projet. On exporte l'application pour pouvoir la tester sans lancer automatiquement le serveur principal.

```bash
npm start
```

Dans un autre terminal :

```bash
curl -i http://localhost:3000/api/health
curl -i http://localhost:3000/api/version
```

Résultats attendus : HTTP 200 avec `{"status":"ok"}` et HTTP 200 avec `{"version":"1.0.0"}` (la version initiale du manifeste). Arrêtez le serveur avec Ctrl+C. Pour ce cours, le serveur est utilisé en local, sans exposition publique.

## 4. Installer n'est pas tester

`npm install` sert notamment à ajouter ou mettre à jour les dépendances. Il peut mettre à jour le lockfile. `npm ci` exige un lockfile cohérent avec le manifeste, repart d'une installation propre et ne les réécrit pas. C'est la commande que nous utiliserons dans la CI.

Mais une installation réussie ne prouve pas que l'API fonctionne. Écrivons un test dans `server.test.js` :

```js
const { test } = require('node:test');
const assert = require('node:assert/strict');
const { once } = require('node:events');
const app = require('./server');

test('GET /api/health renvoie 200 et status ok', async (t) => {
  const server = app.listen(0, '127.0.0.1');
  t.after(() => new Promise((resolve, reject) => {
    server.close(error => error ? reject(error) : resolve());
  }));

  await once(server, 'listening');
  const response = await fetch(
    'http://127.0.0.1:' + server.address().port + '/api/health'
  );
  assert.equal(response.status, 200);
  assert.deepEqual(await response.json(), { status: 'ok' });
});
```

Le test démarre le serveur sur un port libre, fait une vraie requête HTTP et vérifie le code 200 **et** le contenu JSON. Le serveur de test est fermé automatiquement à la fin.

```bash
npm test
```

On doit retrouver un test nommé `GET /api/health renvoie 200 et status ok` qui passe. Un HTTP 200 avec un contenu inattendu ferait échouer ce test.

## 5. Reproduire le résultat sur une autre machine

Pour partager cette version, on versionne le code, le test, le manifeste et le lockfile, pas `node_modules`. Après avoir poussé la branche du travail, un développeur peut cloner le dépôt en sélectionnant **cette branche** plutôt que de supposer que le code est déjà sur `main` :

```bash
# Remplacez VOTRE_COMPTE par votre compte GitHub.
git clone --branch tp/node-npm https://github.com/VOTRE_COMPTE/portfolio-api.git portfolio-api-verification
cd portfolio-api-verification
git rev-parse HEAD
node -v
npm -v
npm ci
npm test
```

Le commit testé, les versions Node.js/npm et le résultat du test forment une preuve utile. Un lockfile facilite la reproduction des dépendances, mais ne garantit pas à lui seul le même environnement système ni l'absence de vulnérabilités.

**Réflexe DevSecOps :** avant de retenir une version, consultez `npm audit` et l'origine des packages. Étudiez les alertes avant de mettre à jour ; n'appliquez pas automatiquement `npm audit fix --force`, qui peut introduire des changements incompatibles. Les scripts d'installation des dépendances peuvent exécuter du code : n'installez pas un package inconnu sans vérification.

*Exemple vérifié avec Node.js 24.24.0, npm 11.21.3 et Express 5.3.0 : dans un clone local neuf de la branche de travail, `npm ci` puis `npm test` ont réussi ; les deux routes ont aussi renvoyé les réponses HTTP attendues.*

Jeudi, le mini-TP reprendra ce même dépôt. On installera Node.js, créera et versionnera l'API, puis on reproduira l'installation et le test à partir d'un clone neuf. C'est cette API que l'on conteneurisera avec Docker la semaine suivante.

### Documentation

- [Versions de Node.js](https://nodejs.org/en/about/previous-releases)
- [Express : exemple de démarrage](https://expressjs.com/en/starter/hello-world/)
- [npm ci](https://docs.npmjs.com/cli/commands/npm-ci/)
- [npm : package.json](https://docs.npmjs.com/cli/configuring-npm/package-json/)
- [Node.js : lanceur de tests](https://nodejs.org/docs/latest-v24.x/api/test.html)
