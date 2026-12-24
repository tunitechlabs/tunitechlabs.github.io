---
layout: post
title: "GitHub : de la branche locale à la pull request"
description: "Proposez une modification du README, relisez le diff et comprenez ce qui protège la branche main."
date: 2026-12-28 09:00:00 +0100
categories: [DevOps, GitHub]
tags: [git, github, devsecops, formation]
author: wahid_hamdi
image:
  path: /assets/img/github-premiere-pull-request/cover.png
  alt: "D’une branche locale à main : pousser, relire la pull request, puis fusionner."
---

*Formation DevSecOps · Semaine 2 · Cours*

Lundi dernier, on a choisi ce qui devait entrer dans un commit. Dans le [mini-TP Git](/posts/git-mini-tp-revert/), on a ensuite modifié le README de notre future API Express, puis annulé le changement sans effacer son historique. Aujourd’hui, la question change : **comment un camarade peut-il relire ce qu’on propose avant que cela arrive dans `main` ?**

## 1. Git enregistre, GitHub permet de relire à plusieurs

Git enregistre l’historique dans votre dépôt local. GitHub héberge une copie du dépôt et permet à une équipe de discuter des changements. Un **push** envoie des commits vers une branche distante. Une **pull request** (PR) propose d’intégrer les changements de cette branche à une autre. Un push ne crée pas à lui seul une PR, et une PR ouverte ne modifie pas `main`.

Pour notre exemple, on garde le dépôt `portfolio-api`. Sur une nouvelle branche `doc/health-response`, on ajoute au README une seule ligne :

> Exemple de réponse attendue pour `GET /api/health` : `{"status":"ok"}`.

C’est une **proposition de documentation**, pas la preuve que l’API fonctionne. Nous n’avons pas encore lancé de serveur.

![Schéma : branche locale, push vers GitHub, relecture de la PR, puis fusion vers main.](/assets/img/github-premiere-pull-request/pr-flow.svg)

## 2. Lire la PR : d’où vient le changement et où va-t-il ?

Pour notre PR, la branche **base** est `main` (destination) et la branche **compare** est `doc/health-response` (source). Avant de lire le texte de la PR, vérifiez ces deux noms. Vous devez proposer votre branche de travail **vers** `main`, et non l’inverse.

Lors du mini-TP Git, `git diff --staged` montrait ce qui allait entrer dans le prochain commit. Sur GitHub, **Files changed** montre un autre périmètre : ce que l’ensemble de la PR introduit depuis le point commun des branches. Dans notre exemple, on s’attend à voir un seul fichier, `README.md`, et une seule ligne ajoutée.

**À regarder en deux minutes.** Ouvrez les [fichiers modifiés de la PR du cours Git](https://github.com/tunitechlabs/tunitechlabs.github.io/pull/7/files). Repérez le Markdown dans `_posts/`, puis ouvrez le [cours rendu sur le blog](/posts/git-commits-branches-revert/). Le diff montre la modification proposée ; le statut de la PR indique qu’elle a été fusionnée ; la page du blog montre ce que les lecteurs ont effectivement reçu. Ce sont trois vérifications différentes.

## 3. Relire avant de fusionner

Une bonne description de PR répond à deux questions : **pourquoi cette modification ?** et **comment la vérifier ?**

> **Pourquoi :** préciser la réponse attendue de l’endpoint de santé.  
> **Vérification :** seul le README change ; la réponse est présentée comme un exemple, pas comme un résultat de test.

Le rôle du relecteur est de comparer cette description avec le diff. Si la ligne dit « l’API renvoie… », il peut demander de remplacer cette formulation par « réponse attendue ». L’auteur pousse alors un nouveau commit sur **la même branche** : la PR se met à jour, sans en ouvrir une deuxième. Une auto-relecture dans **Files changed** est utile quand on travaille seul, mais ne compte pas comme une approbation indépendante.

Sur un dépôt d’équipe, une règle de protection peut exiger une PR, une approbation ou des vérifications automatiques avant la fusion dans `main`. Par exemple : exiger une relecture et un test réussi avant de livrer un changement de code. La disponibilité de ces règles dépend de la visibilité du dépôt et de l’offre GitHub ; inutile de rendre public un dépôt de cours pour activer une option.

## 4. Deux vérifications avant le push

**Vérifier l’historique, pas seulement le fichier courant.** Avant le premier push, contrôlez en local les adresses d’auteur et de committer dans l’historique de la branche que vous comptez publier, par exemple avec `git log --format='%h %ae %ce'`. N’incluez pas cette sortie dans le rendu. GitHub fournit une adresse `noreply` dans les paramètres d’e-mail pour les nouveaux commits. Changer `git config` ne modifie pas les commits déjà créés. Si l’historique contient une adresse que vous ne voulez pas partager, ne le poussez pas en l’état. Vérifiez aussi qu’aucun secret, comme une clé API ou un vrai fichier `.env`, n’a été commité : un fichier supprimé du dernier commit peut rester dans les précédents. Si un secret a déjà été publié, révoquez-le et remplacez-le.

**Créer une nouvelle branche depuis `main`.** Le `revert` de la semaine dernière a annulé le contenu du commit, pas son entrée dans l’historique de `main`. L’ancienne branche `doc/health` peut donc avoir un README différent, sans aucun commit nouveau à proposer. Dans le dépôt du TP, `git log --oneline main..doc/health` ne doit rien afficher si les branches n’ont pas bougé. Une fois votre nouvelle modification enregistrée, `git log --oneline main..HEAD` doit au contraire montrer le nouveau commit, à condition d’être sur la nouvelle branche et de comparer à un `main` local à jour.

**À retenir.** Avant de fusionner, vérifiez la destination, lisez le diff et demandez une preuve à la mesure du changement. Pour une ligne de documentation, une relecture suffit à vérifier le texte ; elle ne teste pas l’API.

**Jeudi :** on reprendra le dépôt local pour pousser une branche, ouvrir une PR d’une ligne et la faire relire. La preuve attendue sera le lien de la PR et le diff du README, sans serveur à démarrer.

### Documentation

- [Comparaison de branches et diff d’une pull request](https://docs.github.com/en/pull-requests/reference/branches)
- [Protection de branches sur GitHub](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)
- [Bloquer les pushes qui exposent une adresse privée](https://docs.github.com/en/account-and-profile/how-tos/email-preferences/blocking-command-line-pushes-that-expose-your-personal-email-address)

