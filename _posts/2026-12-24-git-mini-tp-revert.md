---
layout: post
title: "Mini-TP Git : modifier un README et annuler le changement sans effacer l’historique"
description: "Créez une branche, choisissez ce qui entre dans le commit, puis vérifiez le résultat de git revert."
date: 2026-12-24 09:00:00 +0100
categories: [DevOps, Git]
tags: [git, devsecops, formation, mini-tp]
author: wahid_hamdi
image:
  path: /assets/img/git-mini-tp-revert/cover.png
  alt: "Mini-TP Git : modifier, fusionner, annuler et vérifier."
---

*Formation DevSecOps · Semaine 1 · Mini-TP*

Dans le [cours de lundi](/posts/git-commits-branches-revert/), on a vu comment une modification entre dans l’historique. Cette fois, votre mission est de corriger le README de notre future API Express, puis d’annuler cette correction en gardant une trace des deux décisions.

**Durée :** 25 à 30 minutes. **Prérequis :** Git et un terminal Bash (Git Bash sous Windows). Pas de compte GitHub, pas de serveur et pas besoin de lancer l’API.

## 1. Préparer le dépôt

Si `git --version` ne fonctionne pas, installez Git. Sous Windows, lancez ensuite **Git Bash** depuis le menu Démarrer. Sous macOS, vous pouvez installer les outils de ligne de commande avec `xcode-select --install`. Sous Debian ou Ubuntu, utilisez `sudo apt update && sudo apt install git`. Rouvrez le terminal et vérifiez avec `git --version`.

```bash
git --version
mkdir portfolio-api
cd portfolio-api
git init -b main
```

Avant le premier commit, exécutez `git var GIT_AUTHOR_IDENT` pour vérifier le nom et l’adresse que Git utilisera. Si la commande échoue ou si vous ne souhaitez pas utiliser cette adresse dans un historique qui pourrait être publié plus tard, configurez une identité pour ce dépôt seulement :

```bash
git config --local user.name "Votre nom"
git config --local user.email "etudiant@example.invalid"
git var GIT_AUTHOR_IDENT
```

L’adresse d’exemple convient au TP local, mais n’est pas destinée à associer vos commits à un compte GitHub. Avant de publier le dépôt la semaine prochaine, vérifiez l’identité présente dans les commits : changer la configuration ne modifie pas les commits déjà créés. Ne joignez pas de capture de ces paramètres au rendu.

Créez le README de départ et conservez la référence du commit initial :

```bash
printf '# Portfolio API\n\nAPI Express du projet fil rouge.\n' > README.md
git add README.md
git commit -m "Initialiser le README"
baseline=$(git rev-parse HEAD)
```

Gardez ce terminal ouvert pour conserver la variable `baseline`. Si vous le rouvrez, récupérez-la avec `baseline=$(git rev-list --max-parents=0 main)` dans ce dépôt de TP.

## 2. Créer une branche et choisir le contenu du commit

```bash
git switch -c doc/health
printf '\nEndpoint de santé : GET /api/health\n' >> README.md
printf 'Note de travail fictive\n' > notes-locales.txt
git status --short
git diff
git add README.md
git diff --staged --name-only
git diff --staged
git status --short
```

**Point de contrôle :** seul `README.md` est dans l’index. `notes-locales.txt` apparaît avec `??` : il reste non suivi. Dans un vrai projet, vérifiez aussi que des fichiers locaux comme `.env` sont ignorés avant de les ajouter. Ici, la note n’est pas un secret, elle sert à vérifier votre sélection.

```bash
git commit -m "Documenter le chemin /api/health"
change=$(git rev-parse HEAD)
git show --stat --oneline "$change"
```

## 3. Fusionner, puis annuler

Revenez sur `main`, fusionnez et vérifiez que le README contient l’endpoint. Imaginez ensuite que cette documentation a été ajoutée trop tôt : annulez le commit sans réécrire l’historique.

```bash
git switch main
git merge --ff-only doc/health
grep -F 'GET /api/health' README.md
git revert --no-edit "$change"
```

Dans ce dépôt, la fusion est une avance rapide : `main` pointe sur le commit de la branche. Si vous avez rouvert le terminal après la fusion et avant le revert, retrouvez le SHA du changement avec `git log --oneline main` et passez ce SHA à `git revert --no-edit`.

![Sur main : README initial, ajout de l’endpoint, puis commit de revert. Le README initial et final est identique, mais les trois commits restent visibles.](/assets/img/git-mini-tp-revert/revert-flow.svg)

## 4. Rendre deux preuves

```bash
git log --oneline --graph main
git diff --exit-code "$baseline" HEAD -- README.md && echo "README identique au départ"
```

1. **Historique :** copiez la sortie de `git log`. Elle doit montrer le commit de départ, la modification et le commit de revert.
2. **Contenu :** copiez le résultat de la comparaison. Le message confirme que le README versionné correspond au départ.

Vérifiez aussi `git status --short` : seule la note fictive créée pour l’exercice doit rester non suivie. Vous pouvez retirer ce fichier de test avec `rm notes-locales.txt`, puis vérifier que la commande n’affiche plus rien. Un dossier de travail propre ne prouve pas à lui seul que vous avez fait le revert : c’est le rôle des deux preuves ci-dessus.

**À retenir :** `git revert` ajoute un commit qui inverse un changement. Il n’efface pas le commit initial et ne redéploie pas une application. Gardez ce dépôt local et son historique : vous les réutiliserez pendant la semaine GitHub.
