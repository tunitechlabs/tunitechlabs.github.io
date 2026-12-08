---
layout: post
title: "De Jenkins à OpenChoreo : déployer une API Express depuis une image Docker"
description: "Construire une image dans Jenkins, la déployer avec OpenChoreo et vérifier le résultat côté Kubernetes et côté HTTP."
date: 2026-12-07 09:00:00 +0100
categories: [DevOps, Platform Engineering]
tags: [jenkins, docker, openchoreo, kubernetes, express]
author: wahid_hamdi
image:
  path: /assets/img/from-jenkins-to-openchoreo/cover.png
  alt: "De Jenkins à OpenChoreo : une image Docker passe du pipeline CI au cluster Kubernetes."
---

Imaginez : votre pipeline Jenkins est au vert et l’image est déjà dans Docker Hub. Vous ouvrez l’API… et elle ne répond pas. Où chercher ? Dans le registre, dans le cluster ou dans l’application ?

Dans ce mini-TP, nous partons d’une API Express et suivons sa livraison jusqu’au premier HTTP 200. À chaque étape, vous aurez une vérification simple à faire.

Le [correctif OpenChoreo 1.3.4](https://openchoreo.dev/docs/changelog/) est sorti le 2 décembre 2026. C’est l’occasion de reprendre un cas pratique avec la branche 1.3 : déployer une image déjà construite. Le [mode Bring Your Own Image](https://openchoreo.dev/docs/tutorials/deploy-prebuilt-image/) existe déjà ; il n’a pas été introduit par ce correctif. Il permet de garder Jenkins pour les builds et de découvrir OpenChoreo sans installer son module de build.

![Quatre étapes : Jenkins teste et publie, le registre conserve l’image, OpenChoreo déploie, puis un appel HTTP vérifie l’API.](/assets/img/from-jenkins-to-openchoreo/pipeline.svg)

## 1. Faites de l’image le lien entre Jenkins et OpenChoreo

Partez d’une API Express dotée d’un Dockerfile, d’un fichier de verrouillage npm et d’un test pour `GET /api/health`. Dans le conteneur, l’application écoute sur `0.0.0.0:3000`. La route de santé renvoie un HTTP 200 et, dans cet exemple, `{"status":"ok"}`. Elle ne divulgue ni configuration ni secret.

Dans [Jenkins](https://www.jenkins.io/doc/book/pipeline/jenkinsfile/), gardez quatre étapes : **Checkout → Test → Build → Push**. Après récupération du code, exécutez `npm ci` et `npm test` dans le dossier de l’API. Le build et la publication n’ont lieu que si le test réussit.

Une fois le registre authentifié par Jenkins, les étapes Build et Push peuvent utiliser ces commandes. Remplacez `VOTRE_COMPTE` par votre compte de registre :

```bash
TAG="$(git rev-parse --short=12 HEAD)"
IMAGE="docker.io/VOTRE_COMPTE/portfolio-api:${TAG}"
docker build -t "$IMAGE" .
docker push "$IMAGE"
printf 'Image livrée : %s\n' "$IMAGE"
```

Stockez le jeton du registre dans **Jenkins Credentials**, jamais dans le dépôt ni dans le Dockerfile. Pour ce laboratoire, une image publique sans donnée sensible simplifie le déploiement. Retenez deux identifiants : le tag donne un lien lisible vers le commit, tandis qu’une référence `image@sha256:…` fige précisément le contenu. Conservez le digest renvoyé par le registre et utilisez-le quand la reproductibilité prime. [Documentation Docker sur les digests](https://docs.docker.com/dhi/core-concepts/digests/)

## 2. Décrivez le déploiement, sans refaire le build

Utilisez un cluster de laboratoire préparé avec le [Quick Start OpenChoreo](https://openchoreo.dev/docs/getting-started/quick-start-guide/). L’exemple s’appuie sur son projet `default` et son environnement `development`. Le `Component` choisit le type de service ; le `Workload` porte l’image, le port et l’endpoint. Le point d’accès externe est destiné ici à la passerelle **du labo**, pas à un service public de production.

Enregistrez ce manifeste sous `portfolio-api.yaml`. La référence d’image est illustrative : remplacez-la par celle de votre pipeline avant l’application.

```yaml
apiVersion: openchoreo.dev/v1alpha1
kind: Component
metadata:
  name: portfolio-api
  namespace: default
spec:
  owner:
    projectName: default
  autoDeploy: true
  componentType:
    kind: ClusterComponentType
    name: deployment/service
---
apiVersion: openchoreo.dev/v1alpha1
kind: Workload
metadata:
  name: portfolio-api-workload
  namespace: default
spec:
  owner:
    componentName: portfolio-api
    projectName: default
  container:
    image: docker.io/mon-compte/portfolio-api:a1b2c3d4e5f6
  endpoints:
    http:
      type: HTTP
      port: 3000
      visibility: [external]
```

## 3. Vérifiez le déploiement et la réponse réelle

Vérifiez le contexte Kubernetes avant toute commande qui modifie le cluster :

```bash
kubectl config current-context
kubectl apply -f portfolio-api.yaml
kubectl wait -n default --for=condition=Ready component/portfolio-api --timeout=180s
kubectl get releasebinding portfolio-api-development -n default
kubectl get deploy,svc,httproute -A -l openchoreo.dev/component=portfolio-api
```

Le `ReleaseBinding` indique quelle révision est associée à l’environnement de développement. Dans le portail OpenChoreo, relevez l’URL de l’endpoint HTTP, puis ajoutez `/api/health` à cette URL. Ne déduisez pas le préfixe de la route du seul nom de l’API : il dépend de la passerelle et de la configuration du déploiement. [Guide OpenChoreo : du composant aux ressources Kubernetes](https://openchoreo.dev/docs/getting-started/deploy-and-explore/)

```bash
# Remplacez cette valeur par l’URL relevée dans le portail.
ENDPOINT="URL_DE_L_ENDPOINT_HTTP"
curl -fsS "${ENDPOINT%/}/api/health"
```

| Ce que vous voyez | Ce qu’il faut vérifier |
| --- | --- |
| L’image ne se télécharge pas | Référence de l’image, accès au registre et événements du Pod. |
| Le Pod tourne mais la passerelle renvoie une erreur | Port du service, adresse d’écoute de l’API et état de la route. |
| La route répond, mais le JSON est inattendu | Version réellement déployée et comportement de l’endpoint. |

À la fin, gardez trois preuves : **le SHA et le digest de l’image**, **le ReleaseBinding de développement**, et **la réponse HTTP de l’API**. Elles permettent de distinguer un build vert d’un déploiement vérifié.

*Dans le prochain article, nous préparerons le poste de travail du labo avec un test de compatibilité Docker Compose, sans confondre annonces de performance et mesures locales.*
