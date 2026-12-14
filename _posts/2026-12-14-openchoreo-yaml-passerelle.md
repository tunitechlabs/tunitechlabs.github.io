---
layout: post
title: "Du YAML à la passerelle : lire un déploiement OpenChoreo"
description: "Un mini-TP sur une API Express : suivre une image Docker par digest, retrouver la release déployée et vérifier la route HTTP exposée."
date: 2026-12-14 09:00:00 +0100
categories: [DevOps, OpenChoreo]
tags: [openchoreo, kubernetes, docker, gateway-api, express]
author: wahid_hamdi
image:
  path: /assets/img/openchoreo-yaml-passerelle/cover.png
  alt: "Du YAML à la passerelle : une API Express déployée avec OpenChoreo, puis vérifiée par HTTP"
---

Dans le [TP Jenkins et OpenChoreo](/posts/from-jenkins-to-openchoreo/), on a publié une image Docker pour notre API Express. Dans [l’article sur les digests](/posts/docker-tags-digests/), on a vu comment retrouver cette image sans dépendre d’un tag. Aujourd’hui, on reprend la même API et on répond à deux questions : **quelle version tourne en développement, et par quelle URL peut-on l’appeler ?**

On garde le même dépôt et la même image. Il n’est pas nécessaire de relancer Jenkins pour ce TP : OpenChoreo sait déployer une [image préconstruite](https://openchoreo.dev/docs/tutorials/deploy-prebuilt-image/).

## 1. Lire les quatre objets dans le bon ordre

| Objet | Ce qu’on y vérifie |
| --- | --- |
| `Component` | Le nom de l’API, son projet et le modèle de déploiement choisi. |
| `Workload` | L’image à exécuter, son digest, le port et la visibilité du point d’accès. |
| `ComponentRelease` | L’instantané de la configuration utilisée pour une release. |
| `ReleaseBinding` | La release ciblée, son environnement et l’état du déploiement. |

Le `ClusterComponentType` est le modèle fourni par la plateforme. Celui du TP produit les ressources Kubernetes nécessaires au service. Le `ComponentRelease` fige la configuration ; le `ReleaseBinding` rattache une release à un environnement. Le résultat s’observe côté exécution : des Pods, un Service et, pour l’accès externe du TP, une `HTTPRoute`. [Voir les relations entre les ressources dans OpenChoreo.](https://openchoreo.dev/docs/concepts/resource-relationships/)

![Deux lectures du déploiement : la configuration va du Component et du Workload au ReleaseBinding ; en exécution, la passerelle suit la règle HTTPRoute vers le Service et les Pods Express.](/assets/img/openchoreo-yaml-passerelle/deployment-flow.svg)

## 2. Déclarer l’image et le port

**Prérequis :** un cluster de TP avec OpenChoreo v1.3.x, le projet `default`, une passerelle externe configurée pour l’environnement de développement et une image Express accessible depuis le cluster. Dans cet exemple, l’API écoute sur `0.0.0.0:3000` et expose `GET /api/health`. Adaptez le port à votre application, et vérifiez le contexte Kubernetes avant d’appliquer le fichier.

Créez `portfolio-api.yaml`. Remplacez la valeur de `image` par la **référence complète** relevée dans votre registre, de la forme `registre/dépôt@sha256:…`. Si vous réutilisez un composant du premier TP, adaptez les noms à l’existant plutôt que de créer une seconde copie.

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
  parameters: {}
---
apiVersion: openchoreo.dev/v1alpha1
kind: Workload
metadata:
  name: portfolio-api-workload
  namespace: default
spec:
  owner:
    projectName: default
    componentName: portfolio-api
  container:
    image: "REGISTRE/DEPOT@sha256:REMPLACER_PAR_LE_DIGEST"
  endpoints:
    http:
      type: HTTP
      port: 3000
      visibility: [project, external]
```

```bash
kubectl config current-context
kubectl apply -f portfolio-api.yaml
kubectl -n default get component portfolio-api
kubectl -n default get workload portfolio-api-workload \
  -o jsonpath='{.spec.container.image}{"\n"}'
```

**Contrôle :** la référence retournée doit être celle relevée dans le registre. Le port du `Workload` doit être celui sur lequel Express écoute **dans** le conteneur ; le port du navigateur ou de la passerelle peut être différent. Ici, `external` permet de tester depuis l’extérieur du projet via la passerelle configurée. Sur un cluster de TP local, cela ne veut pas dire que l’API est exposée sur Internet.

## 3. Retrouver la release en développement

Avec `autoDeploy: true`, OpenChoreo lance le déploiement vers le premier environnement du pipeline. Dans Backstage, ouvrez l’onglet **Deploy** du composant et relevez l’environnement, le nom de la release, l’image et l’état affiché. En ligne de commande, partez du binding de ce composant et de cet environnement (remplacez la valeur de `BINDING` par son nom réel) :

```bash
kubectl -n default get releasebindings
BINDING='NOM_DU_BINDING_DE_DEVELOPPEMENT'
kubectl -n default describe releasebinding "$BINDING"

RELEASE=$(kubectl -n default get releasebinding "$BINDING" \
  -o jsonpath='{.spec.releaseName}')
printf 'Release ciblée : %s\n' "$RELEASE"
kubectl -n default get componentrelease "$RELEASE" \
  -o jsonpath='{.spec.workload.container.image}{"\n"}'
```

**Contrôle :** le binding indique la version **demandée**. En cours de déploiement, une ancienne version peut encore répondre. Attendez que le déploiement soit prêt, puis vérifiez l’image déclarée dans le Deployment et l’état de ses Pods dans **View K8s Artifacts**. Ne confondez pas le digest d’un index multiarchitecture avec le digest de l’image enfant utilisée par un nœud, ni avec l’ID d’image local.

## 4. Suivre la route jusqu’à Express

Dans la carte d’environnement, partez de l’URL d’endpoint et ouvrez **View K8s Artifacts**. Inspectez la `HTTPRoute` **externe** du composant, puis suivez ces trois champs :

1. `hostnames` et `rules[].matches` : quel nom d’hôte et quel préfixe accepte la passerelle ?
2. `rules[].filters` : une règle `URLRewrite` retire-t-elle ou remplace-t-elle ce préfixe avant l’appel à Express ?
3. `rules[].backendRefs` : quel Service reçoit la requête ? Ce Service sélectionne-t-il bien les Pods de l’API ?

```bash
kubectl get httproute -A -l openchoreo.dev/component=portfolio-api
# Dans le namespace d’exécution, remplacez les deux valeurs :
kubectl -n NAMESPACE_EXECUTION get httproute NOM_ROUTE_EXTERNE -o yaml
```

Si le plan d’exécution se trouve sur un autre cluster, utilisez son contexte Kubernetes ou passez par la vue Backstage. Prenez le schéma, l’hôte et le port dans **l’URL de l’endpoint**, et vérifiez le chemin dans la règle. Par exemple, avec un préfixe externe `/portfolio-api-http` réécrit vers `/`, le chemin envoyé par le client est `/portfolio-api-http/api/health` ; Express reçoit `/api/health`. Si la règle diffère, adaptez le test en conséquence. [Exemple de réécriture dans un ComponentType.](https://openchoreo.dev/docs/platform-engineer-guide/component-types/overview/)

```bash
# Copiez l’URL complète de santé calculée à partir de votre route.
URL_SANTE='URL_COMPLETE_DE_SANTE'
curl -sS --max-time 10 -i "$URL_SANTE"
```

**Contrôle :** relevez le statut HTTP et le corps attendu par votre API. Un `200` sur la mauvaise URL n’est pas une preuve : comparez aussi le résultat reçu à celui de `GET /api/health` lors du TP précédent.

## À rendre : une fiche par déploiement

| Champ | Preuve à conserver |
| --- | --- |
| Commit | SHA Git construit par Jenkins. |
| Image | Référence complète `registre/dépôt@sha256:…`. |
| Plateforme | OS et architecture du nœud d’exécution, par ex. `linux/amd64`. |
| Release | Nom issu du binding, environnement et état observé. |
| Route | URL de santé complète réellement appelée. |
| Test HTTP | Statut et extrait du corps, sans données sensibles. |

Gardez cette fiche. Dans le prochain article, on reprendra la même API lorsqu’elle ne répond plus et on cherchera **le premier contrôle qui échoue**, du Pod à la passerelle.
