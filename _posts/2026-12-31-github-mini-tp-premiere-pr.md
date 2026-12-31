---
layout: post
title: "Mini-TP GitHub : ouvrir et faire relire sa première pull request"
description: "Publiez votre dépôt Git local, proposez une ligne de README et faites-la relire avant de fusionner."
date: 2026-12-31 09:00:00 +0100
categories: [DevOps, GitHub]
tags: [git, github, devsecops, formation, mini-tp]
author: wahid_hamdi
image:
  path: /assets/img/github-mini-tp-premiere-pr/cover.png
  alt: "Mini-TP GitHub : pousser une branche, ouvrir une pull request et faire relire le README."
---

*Formation DevSecOps · Semaine 2 · Mini-TP*

Dans le [cours GitHub de lundi](/posts/github-premiere-pull-request/), on a distingué une modification proposée d’une modification intégrée. Votre mission : **reprendre votre dépôt Git et faire relire une seule ligne de README dans une pull request avant qu’elle n’entre dans `main`**.

**Durée :** 30 à 40 minutes, compte GitHub et Git déjà configurés.  
**Prérequis :** le dépôt local `portfolio-api` du [mini-TP Git](/posts/git-mini-tp-revert/), Git et un terminal Bash (Git Bash sous Windows), un compte GitHub, et un camarade désigné pour la relecture si vous travaillez en binôme. Aucun serveur à démarrer : on vérifie la documentation, pas l’API.

![Déroulement : pousser main, créer une nouvelle branche, proposer le README et faire relire la PR.](/assets/img/github-mini-tp-premiere-pr/review-flow.svg)

## 1. Vérifier le dépôt avant de le publier

Placez-vous dans le dossier `portfolio-api` du mini-TP précédent, puis vérifiez l’état et l’historique :

```bash
git switch main
git status --short
git log --oneline -3
git log --format='%h %ae %ce' main
git remote -v
```

Vous devez retrouver le commit initial, la modification et son annulation. Si une modification ou un fichier non suivi apparaît, identifiez-le avant de continuer et ne l’ajoutez pas au TP.

Vérifiez les adresses d’auteur et de committer. L’adresse d’exemple `etudiant@example.invalid` du TP local ne donne pas d’attribution sur GitHub. Pour les nouveaux commits, si vous souhaitez protéger votre adresse personnelle, utilisez l’adresse `noreply` indiquée dans [les paramètres d’e-mail GitHub](https://github.com/settings/emails) avec `git config --local user.email "VOTRE_ADRESSE_NOREPLY"`. Ce réglage ne modifie pas les commits existants. Si un commit déjà présent contient une adresse à ne pas partager ou un secret, ne poussez pas cet historique en l’état. Vérifiez aussi les changements passés avec `git log -p main` dans ce petit dépôt. Un secret déjà publié doit être révoqué et remplacé. Ne joignez jamais ces contrôles d’identité au rendu.

## 2. Publier d’abord la branche main existante

Sur GitHub, créez un dépôt `portfolio-api` **vide**, sans README, licence ni fichier `.gitignore` généré. Gardez-le privé sauf consigne de votre enseignant. Pour HTTPS, [Git Credential Manager](https://docs.github.com/en/get-started/git-basics/caching-your-github-credentials-in-git) peut ouvrir la connexion GitHub dans le navigateur. Vous pouvez aussi utiliser SSH si vous l’avez déjà configuré. Ne mettez pas de jeton dans l’URL.

Si `git remote -v` ne liste pas déjà de remote `origin`, ajoutez-le avec l’URL copiée depuis votre propre dépôt. Adaptez l’exemple avant de l’exécuter :

```bash
git remote add origin https://github.com/VOTRE_COMPTE/portfolio-api.git
git remote get-url origin
git push -u origin main
```

Si `origin` existe, ne le recréez pas. Vérifiez d’abord qu’il pointe bien vers le dépôt prévu, puis exécutez le push de `main` uniquement si c’est le bon dépôt. Si GitHub montre déjà un historique différent ou si Git refuse le push, n’utilisez pas `--force` : vérifiez le dépôt distant et demandez de l’aide si nécessaire.

**Contrôle :** sur GitHub, `main` affiche le README de départ et les trois commits. Dans un dépôt privé, donnez accès uniquement au relecteur prévu, selon les consignes du cours, et demandez-lui de vérifier qu’il peut ouvrir le dépôt avant la relecture.

## 3. Créer une branche neuve pour la ligne à proposer

Ne réutilisez pas `doc/health` : son commit est déjà dans l’historique de `main`, même si son effet a été annulé. Créez une nouvelle branche et ajoutez une seule ligne :

```bash
git switch main
git switch -c doc/health-response
printf '%s\n' 'Exemple de réponse attendue pour GET /api/health : {"status":"ok"}.' >> README.md
git add README.md
git diff --staged --name-only
git diff --staged -- README.md
git commit -m "Documenter la réponse attendue de l’endpoint de santé"
git log --oneline main..HEAD
git diff --name-only main...HEAD
git push -u origin doc/health-response
```

Avant de faire le commit, vous devez voir uniquement `README.md` dans l’index. Avant de pousser la branche, vérifiez qu’un seul nouveau commit apparaît et que le diff depuis le point de branchement ne contient que le README. Si ce n’est pas le cas, arrêtez-vous et identifiez la différence.

## 4. Ouvrir la pull request et faire une vraie relecture

Dans le dépôt GitHub, ouvrez une nouvelle pull request. Choisissez **base : `main`**, **compare : `doc/health-response`**. Donnez-lui un titre précis, par exemple « Documenter la réponse attendue de l’endpoint de santé », et indiquez que la PR ne contient aucun test ni code d’API. Une fois ouverte, vérifiez dans **Files changed** qu’un seul fichier et une seule ligne ont été ajoutés. La PR est ouverte ; `main` n’a pas changé.

**Question au relecteur :** « Est-ce clair que ce JSON est un exemple de réponse attendue, sans affirmer qu’on a testé l’API ? » Demandez-lui de laisser un court commentaire dans la PR, avec ce qu’il a effectivement lu. Si une correction est nécessaire, faites un nouveau commit sur la même branche et poussez-le : la PR se met à jour. Si vous travaillez seul, notez votre réponse en la nommant **auto-relecture**. Elle ne remplace pas une revue par un pair.

**Après la relecture :** gardez la PR ouverte pour le rendu, sauf si votre enseignant vous demande de la fusionner. Ne poussez pas directement le changement dans `main` pour contourner une règle de protection.

## À rendre

- **Le lien de la PR**, accessible à la personne qui évalue. Le diff doit montrer un changement limité à `README.md`.
- **La trace de la relecture** dans la PR : le commentaire du pair ou, en solo, votre note d’auto-relecture clairement identifiée.
- Si le lien privé n’est pas accessible, vérifiez d’abord les droits avec l’enseignant. Si un extrait du diff sans données privées est accepté, il montre la modification, mais pas qu’un pair l’a relue. N’ouvrez pas le dépôt au public pour contourner le problème.

**À retenir :** le push rend une branche disponible sur GitHub ; la PR rend une proposition visible et discutable. Ni l’un ni l’autre ne prouve qu’un serveur a répondu. Gardez votre dépôt : le module Node.js et npm y ajoutera la première version exécutable.

### Documentation

- [Ajouter un dépôt local à GitHub](https://docs.github.com/en/migrations/importing-source-code/using-the-command-line-to-import-source-code/adding-locally-hosted-code-to-github)
- [Créer une pull request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request)
- [Examiner les modifications d’une pull request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/reviewing-changes-in-pull-requests/about-pull-request-reviews)

