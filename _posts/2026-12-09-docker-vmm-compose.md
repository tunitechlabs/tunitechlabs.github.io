---
layout: post
title: "Docker VMM et Docker Compose : quoi tester avant de changer de backend ?"
description: "Un mini-labo pour comparer deux backends Docker Desktop sur les ports, les fichiers partagés et la persistance des volumes."
date: 2026-12-09 09:00:00 +0100
categories: [DevOps, Conteneurs]
tags: [docker, docker-desktop, docker-compose, docker-vmm]
author: wahid_hamdi
image:
  path: /assets/img/docker-vmm-compose/cover.png
  alt: "Docker VMM et Compose : un poste de travail, une VM Docker Desktop et trois vérifications, HTTP, fichier partagé et volume."
---

Vous lancez le même fichier `compose.yaml` avant et après un changement de backend. Le conteneur démarre dans les deux cas. Très bien. Mais est-ce que le port répond, est-ce que les modifications locales arrivent dans le conteneur et est-ce que les données survivent à un redémarrage ? Voilà ce qu’il faut vérifier avant de dire que le changement est réussi.

Dans le [premier article de la série](https://blog.tunitechlabs.com/posts/from-jenkins-to-openchoreo/), nous avons suivi une image jusqu’au premier HTTP 200. Cette fois, on revient au poste de travail : le même test HTTP servira de point de départ, mais on contrôlera aussi les fichiers et les données.

## Ce qui change avec Docker VMM

Docker a annoncé la [disponibilité générale de Docker VMM avec Docker Desktop 4.101](https://www.docker.com/blog/announcing-docker-vmm-ga/). Docker VMM fait tourner la VM Linux de Docker Desktop. **Compose, lui, décrit et lance vos services.** Un changement de backend ne nécessite donc pas de réécrire votre fichier Compose, mais il peut changer la façon dont Docker Desktop monte les fichiers ou utilise les ressources du poste.

Consultez les [prérequis Docker VMM](https://docs.docker.com/desktop/features/vmm/) avant l’essai : Apple silicon sur Mac, Windows x86-64 avec les fonctions de virtualisation requises, ou Docker Desktop sous Linux avec accès à KVM. Docker indique un minimum de 4 Go alloués à la VM. Sur Windows, vos images, conteneurs et volumes **ne sont pas transférés automatiquement** d’un backend à l’autre. Ne faites pas votre premier essai sur un projet contenant une base que vous ne pouvez pas restaurer.

![Parcours du mini-labo : vérifier le port HTTP, modifier un fichier monté, puis recréer le conteneur sans perdre la donnée du volume.](/assets/img/docker-vmm-compose/checks.svg)

## 1. Préparez un projet jetable

Créez un dossier dédié et enregistrez-y ce fichier `compose.yaml`. Les commandes ci-dessous utilisent Bash. Sur Windows, exécutez-les dans un environnement Bash où le CLI Docker fonctionne et où le dossier du labo est accessible à Docker Desktop.

```yaml
services:
  web:
    image: nginx:1.28-alpine
    ports:
      - "127.0.0.1:8088:80"
    volumes:
      - ./index.html:/usr/share/nginx/html/index.html:ro
      - probe-data:/probe-data

volumes:
  probe-data:
```

Créez la page de test avant de lancer Compose :

```bash
printf 'probe-a\n' > index.html
docker compose -p vmm-lab config --quiet
docker compose -p vmm-lab pull
docker compose -p vmm-lab up -d --wait --wait-timeout 30
```

Si le port 8088 est occupé, choisissez un autre port local et gardez-le pour les deux essais. `--wait` attend que le service soit démarré (ou déclaré sain si un healthcheck existe). Ce n’est pas notre preuve HTTP : on la vérifie à l’étape suivante. [Documentation de `docker compose up`](https://docs.docker.com/reference/cli/docker/compose/up/)

## 2. Faites les trois vérifications

**Port.** Le navigateur ou `curl` doit atteindre le service depuis l’hôte. Le corps doit afficher `probe-a`.

```bash
curl -fsS http://127.0.0.1:8088/
```

**Fichier partagé.** Modifiez la page sur l’hôte sans reconstruire l’image ni redémarrer le conteneur. Au prochain appel, le corps doit afficher `probe-b`.

```bash
printf 'probe-b\n' > index.html
curl -fsS http://127.0.0.1:8088/
```

**Volume.** Écrivez une donnée de test, supprimez le conteneur puis recréez-le **sur le même backend**. La dernière commande doit afficher `volume-ok`.

```bash
docker compose -p vmm-lab exec -T web sh -c 'echo volume-ok > /probe-data/check'
docker compose -p vmm-lab down
docker compose -p vmm-lab up -d --wait --wait-timeout 30
docker compose -p vmm-lab exec -T web cat /probe-data/check
```

N’ajoutez pas `-v` à `down` pendant ce test : cette option supprime le volume nommé. Et ne confondez pas **persistance après recréation du conteneur** et **migration des données entre backends**. [Documentation de `docker compose down`](https://docs.docker.com/reference/cli/docker/compose/down/)

## 3. Changez de backend et recommencez

Notez votre backend initial et les versions de Docker Desktop et Compose. Dans les [réglages Docker Desktop](https://docs.docker.com/desktop/features/vmm/#switch-to-docker-vmm), choisissez Docker VMM et appliquez le changement sur le poste de test. Vérifiez que le moteur redémarre, puis répétez les commandes depuis le début, en recréant les données de test si nécessaire. Pour comparer les temps de démarrage, préchargez la même image des deux côtés, idéalement par digest, puis chronométrez trois démarrages dans les mêmes conditions et comparez les médianes. Ne comptez pas le téléchargement de l’image dans le temps de démarrage.

| Preuve | Backend initial | Docker VMM |
| --- | --- | --- |
| HTTP sur `127.0.0.1:8088` | À relever | À relever |
| La modification locale apparaît sans redémarrer | À relever | À relever |
| `volume-ok` après recréation sur le même backend | À relever | À relever |
| Démarrage, médiane de trois essais (facultatif) | À mesurer | À mesurer |

Je commencerais par cette question : **mon TP continue-t-il à fonctionner sans modification ?** Si un test échoue, relevez l’erreur, revenez au backend initial et corrigez ce point avant de changer les postes des étudiants. Une amélioration de temps de démarrage ne compense pas un volume introuvable.

*Prochaine étape : distinguer le tag Git et le digest Docker, pour savoir exactement quelle image on a livrée.*
