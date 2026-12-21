---
layout: post
title: "Git : suivre une modification, créer une branche et revenir en arrière"
description: "Premier cours DevSecOps : comprendre le dossier de travail, l’index, les commits et le revert avec un seul fichier d’exemple."
date: 2026-12-21 09:00:00 +0100
categories: [DevOps, Git]
tags: [git, devsecops, formation]
author: wahid_hamdi
image:
  path: /assets/img/git-commits-branches-revert/cover.png
  alt: "Schéma Git : choisir les changements avec git add, puis les enregistrer avec git commit."
---

*Formation DevSecOps · Semaine 1 · Cours*

Vous modifiez la documentation d’une API. Au même moment, vous ajoutez des notes personnelles dans un autre fichier. Vous voulez enregistrer la correction sans embarquer les notes, puis pouvoir retirer cette correction si elle s’avère fausse. Git vous donne un moyen de faire les deux et de garder une trace de vos décisions.

Pour ce premier cours, pas besoin de lancer l’API. On travaille sur son `README.md` et on suit une seule information : le chemin de l’endpoint de santé.

## 1. Quand une modification entre-t-elle dans l’historique ?

| Zone | Ce qu’elle contient | Comment la lire |
| --- | --- | --- |
| Dossier de travail | Les fichiers que vous modifiez. | `git status --short` ; `git diff` pour les changements non indexés des fichiers suivis. |
| Index | Le contenu sélectionné pour le prochain commit. | `git diff --staged` |
| Historique | Les commits déjà créés. | `git log --oneline` ; `git show HEAD` pour le dernier commit et son changement. |

![Le dossier de travail contient le README et les notes. Seul le README passe dans l’index et dans le commit.](/assets/img/git-commits-branches-revert/staging-flow.svg)

Dans un dépôt de démonstration qui contient déjà un premier commit, voici deux modifications :

```text
 M README.md
?? notes-locales.txt
```

Le premier espace dans ` M` compte : Git voit la modification du README dans le dossier de travail, mais elle n’est pas dans l’index. Les deux points d’interrogation indiquent un fichier que Git ne suit pas encore.

Pour enregistrer seulement la correction du chemin :

```bash
git add README.md
git diff --staged
git commit -m "Documenter le chemin /api/health"
git status --short
```

Relisez le diff **avant** de faire le commit. Après le commit, `notes-locales.txt` doit toujours apparaître avec `??` : c’est la preuve qu’il n’a pas été ajouté. Si vous modifiez à nouveau le README après `git add`, relancez `git add README.md` uniquement si la nouvelle modification doit aussi entrer dans le commit. [Documentation Git : enregistrer les modifications](https://git-scm.com/book/en/v2/Git-Basics-Recording-Changes-to-the-Repository)

> **Réflexe DevSecOps :** commencez par nommer les fichiers à indexer. Ajoutez les fichiers locaux contenant des secrets, comme `.env`, au `.gitignore` avant de les indexer. Un fichier déjà suivi n’est pas masqué par cette règle. Si un secret a été publié, révoquez-le ou faites-le tourner : un commit qui le retire ne l’efface pas de l’historique.
{: .prompt-tip }

## 2. À quoi sert une branche ?

Une branche est un nom qui pointe vers un commit et avance quand vous créez un nouveau commit dessus. Elle permet d’isoler une modification pendant que `main` reste sur sa version de référence.

Pour essayer un changement sur le README, créez la branche **avant** de faire la correction :

```bash
git switch -c doc/health
# Modifiez README.md, puis indexez et commitez la correction.
git log --graph --oneline --decorate --all
```

Juste après la création, `main` et `doc/health` pointent sur le même commit. Après un nouveau commit sur `doc/health`, cette branche avance ; `main` ne bouge pas. Le journal permet de le vérifier. Si on fusionne ensuite la branche et que `main` n’a pas avancé, Git peut simplement avancer le pointeur de `main` : c’est une fusion *fast-forward*. [Documentation Git : comprendre les branches](https://git-scm.com/book/en/v2/Git-Branching-Branches-in-a-Nutshell)

## 3. Comment retirer un changement déjà partagé ?

Supposons que la documentation de `/api/health` ait été fusionnée, mais que le changement doive être annulé. Sur la branche qui contient le commit, identifiez son SHA, vérifiez que votre dossier de travail est propre et créez le commit inverse :

```bash
git log --oneline
git status --short
git revert SHA_DU_COMMIT
git log -3 --oneline
```

Remplacez `SHA_DU_COMMIT` par le SHA relevé. Pour cet exemple, choisissez le **commit ordinaire** qui modifie le README, pas un commit de fusion. `git revert` ne supprime pas le commit initial : il enregistre un nouveau commit qui annule ses changements. Dans le journal, on doit donc voir la correction et son annulation. Si une modification ultérieure touche les mêmes lignes, un conflit peut nécessiter une résolution. [Documentation de git revert](https://git-scm.com/docs/git-revert)

## Vérifiez que vous savez lire votre dépôt

- **Vous avez modifié le README. Est-il dans le prochain commit ?** Regardez `git diff --staged`, pas seulement le fichier ouvert dans l’éditeur.
- **Vous avez commité sur `doc/health`. Est-ce que `main` a changé ?** Regardez les deux noms dans `git log --graph --oneline --decorate --all`.
- **Vous avez annulé la correction. Peut-on prouver qu’elle a existé ?** Oui : l’historique conserve le commit d’origine et celui créé par `revert`.

**Jeudi, place au mini-TP.** Vous installerez Git si nécessaire, créerez le dépôt local de notre API et remettrez un extrait de l’historique montrant la branche, la fusion et l’annulation. GitHub viendra la semaine suivante : ce premier exercice ne demande aucun compte ni dépôt distant.

