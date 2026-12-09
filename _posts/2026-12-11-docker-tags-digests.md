---
layout: post
title: "Docker : du tag au digest, comment livrer deux fois la même image ?"
description: "Résolvez un tag Docker en digest, vérifiez deux exécutions sur la même plateforme et déployez sans reconstruire."
date: 2026-12-11 09:00:00 +0100
categories: [DevOps, Conteneurs]
tags: [docker, jenkins, kubernetes, openchoreo, ci-cd]
author: wahid_hamdi
image:
  path: /assets/img/docker-tags-digests/cover.png
  alt: "Deux exécutions sur la même plateforme utilisent la même référence d’image par digest."
---

Imaginez : en développement, votre API passe tous les tests. En préproduction, vous déployez le même tag, mais le comportement a changé. Avant de chercher une différence dans la configuration, posez-vous cette question : **le registre vous a-t-il servi la même image ?**

Dans le [mini-labo Docker VMM](https://blog.tunitechlabs.com/posts/docker-vmm-compose/), nous avons comparé deux backends avec le même fichier Compose. Cette fois, nous allons fixer l’image elle-même, puis vérifier ce que cela garantit, et ce que cela ne garantit pas.

![Un tag peut désigner un manifeste différent au fil du temps. Une référence avec digest garde le même manifeste si le registre le conserve.](/assets/img/docker-tags-digests/tag-vs-digest.svg)

## 1. Distinguez le nom et le contenu

| Référence | Ce qu’elle désigne |
| --- | --- |
| `nginx:1.28-alpine` | Un tag lisible. Le registre peut faire pointer ce tag vers un autre manifeste. |
| `nginx@sha256:…` | Le manifeste, ou l’index multiarchitecture, identifié par son empreinte. |
| `portfolio-api:git-a1b2c3d4` | Un tag qui aide à retrouver le commit. Par lui-même, il ne rend pas le tag immuable. |

Docker Hub permet de rendre certains tags [non réassignables](https://docs.docker.com/docker-hub/repos/manage/hub-images/immutable-tags/). C’est un garde-fou utile. Gardez quand même le digest dans le dossier de livraison : il identifie l’artefact sans supposer que la même politique est appliquée partout. [Spécification OCI : tags et digests](https://specs.opencontainers.org/distribution-spec/)

## 2. Relevez le digest dans le registre

Reprenez l’image Nginx du mini-labo précédent. Les commandes sont prévues pour **Bash**, avec Docker et Buildx installés. Aucun accès en écriture au registre n’est nécessaire.

```bash
REPO=docker.io/library/nginx
TAG="$REPO:1.28-alpine"

docker buildx imagetools inspect "$TAG"
```

Dans la sortie, copiez la valeur de **`Digest:` en tête de résultat**, avant la section `Manifests:` si elle existe. C’est celle qui décrit la référence consultée. Pour une image multiarchitecture, les digests listés ensuite correspondent aux manifestes enfants. [Documentation de `imagetools inspect`](https://docs.docker.com/reference/cli/docker/buildx/imagetools/inspect/)

```bash
# Collez le digest complet, préfixe sha256: compris.
read -r -p 'Digest du registre : ' DIGEST
[[ "$DIGEST" =~ ^sha256:[a-f0-9]{64}$ ]] || {
  echo 'Digest incomplet. Copiez la ligne Digest de tête.' >&2
  exit 1
}
PIN="$REPO@$DIGEST"
docker buildx imagetools inspect "$PIN"
```

Si le registre refuse la référence, vérifiez le **nom du dépôt** aussi bien que le digest. L’empreinte n’accorde ni accès à un registre privé ni garantie que celui-ci conservera le manifeste.

## 3. Exécutez l’image deux fois et comparez

Choisissez la même plateforme pour les deux exécutions : `linux/amd64` sur un moteur x86-64 ou `linux/arm64` sur un moteur ARM64. Utilisez l’architecture de votre environnement Docker, pas celle d’un autre poste du groupe.

```bash
PLATFORM=linux/amd64  # Remplacez si nécessaire.
docker pull --platform "$PLATFORM" "$PIN"

run_once() {
  local cid rc
  cid=$(docker create --platform "$PLATFORM" "$PIN" nginx -v) || return 1
  docker inspect --format '{{.Image}}' "$cid" || {
    docker rm "$cid" >/dev/null
    return 1
  }
  docker start -a "$cid" >&2
  rc=$?
  docker rm "$cid" >/dev/null || return 1
  return "$rc"
}

ID_1=$(run_once) && ID_2=$(run_once) &&
  test "$ID_1" = "$ID_2" &&
  printf 'Même ID d’image pour les deux exécutions : %s\n' "$ID_1"
```

Ce contrôle compare **les IDs d’image des deux conteneurs**, pas leur identifiant de conteneur. Ne comparez pas cet ID local directement avec le digest du registre : ils n’identifient pas le même objet. Un même digest d’index fixe l’ensemble des variantes, mais une machine ARM et une machine x86 peuvent sélectionner des images enfants différentes. [Spécification OCI sur les index d’images](https://specs.opencontainers.org/image-spec/image-index/)

## 4. Réutilisez la référence dans votre pipeline

Reprenez le [flux Jenkins → OpenChoreo](https://blog.tunitechlabs.com/posts/from-jenkins-to-openchoreo/). Dans Jenkins, construisez et publiez **une seule fois**. Conservez le SHA Git, le tag et le digest publié dans le compte rendu du build. En développement puis en préproduction, utilisez la même référence complète dans `spec.container.image` du Workload ; ne résolvez pas le tag à nouveau dans chaque environnement. Avec un Deployment Kubernetes, le principe est le même dans le champ `image`. [Images dans Kubernetes](https://kubernetes.io/docs/concepts/containers/images/)

Le digest répond à **« quel contenu avons-nous déployé ? »**. Il ne remplace ni un contrôle de provenance, ni un test de santé, ni la vérification de la configuration. Pour le compte rendu du TP, prévoyez quatre lignes : **commit, image par digest, plateforme et résultat du test HTTP**.

*Prochaine étape : suivre la version dans OpenChoreo, du composant jusqu’au ReleaseBinding et à la route HTTP.*
