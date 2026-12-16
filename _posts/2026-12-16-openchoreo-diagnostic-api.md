---
layout: post
title: "OpenChoreo : diagnostiquer une API qui ne répond plus, du Pod à la passerelle"
description: "Un mini-TP Express pour isoler une réponse 404 en vérifiant le Pod, le Service et la route HTTP, sans reconstruire l’image."
date: 2026-12-16 09:00:00 +0100
categories: [DevOps, OpenChoreo]
tags: [openchoreo, kubernetes, gateway-api, express, troubleshooting]
author: wahid_hamdi
image:
  path: /assets/img/openchoreo-diagnostic-api/cover.png
  alt: "Diagnostic OpenChoreo : l’API Express répond dans le Pod, mais la requête via la passerelle reçoit une 404."
---

Dans [le TP précédent](/posts/openchoreo-yaml-passerelle/), on a suivi une API Express du manifeste YAML à la passerelle. Cette fois, un collègue signale que l’URL de santé renvoie une **404**. L’API répond pourtant quand on l’appelle directement dans le Pod. Où se trouve le premier écart ?

On garde le même commit, le même digest et la même release. L’idée est de vérifier chaque maillon avant de modifier quoi que ce soit.

![Trois contrôles : vérifier la réponse du Pod, les endpoints du Service, puis l’hôte et le préfixe de la HTTPRoute. Mesurer la réponse de bout en bout après correction.](/assets/img/openchoreo-diagnostic-api/diagnostic-flow.svg)

## 1. Capturer le symptôme

**Prérequis :** le déploiement Express du TP précédent est prêt dans l’environnement de développement. L’API écoute sur le port `3000` et expose `GET /api/health`. Il faut `kubectl`, `curl` et un accès en lecture au cluster d’exécution. Le test par transfert de port exige aussi le droit correspondant sur le Pod.

Copiez l’URL signalée et testez exactement la même requête, sans suivre automatiquement les redirections :

```bash
read -r -p 'URL de santé signalée : ' URL_SIGNALEE
curl -sS -i --max-time 10 "$URL_SIGNALEE"
```

Notez l’URL, le code HTTP et un extrait non sensible du corps. Une **404** indique qu’un serveur HTTP a répondu ; elle ne dit pas si la réponse vient de la passerelle, d’Express ou d’un autre backend. Un délai dépassé, une erreur DNS ou une erreur TLS sont d’autres symptômes : ne les classez pas comme des 404.

Pour reproduire le cas sans modifier le cluster, partez d’une URL de test qui fonctionne et remplacez uniquement son préfixe par un préfixe non utilisé. Dans notre exemple, le client appelle `/portfolio-api-v1/api/health` alors que la règle attend `/portfolio-api-http`. Vérifiez qu’aucune autre règle du TP ne correspond à ce chemin. Gardez le même schéma, hôte et port.

## 2. Vérifier que le Pod sert bien la route interne

Dans OpenChoreo, ouvrez **Deploy → View K8s Artifacts** sur la carte de l’environnement. Relevez le namespace d’exécution et le nom d’un Pod **Ready** de la release testée. Le namespace utilisé pour déclarer les objets OpenChoreo n’est pas forcément celui où tourne l’API. Si les deux plans sont sur des clusters différents, utilisez le contexte du plan d’exécution pour les commandes qui suivent.

Dans un premier terminal :

```bash
kubectl config current-context
read -r -p 'Namespace d’exécution : ' NS
read -r -p 'Nom du Pod Express : ' POD
kubectl -n "$NS" get pod "$POD" -o wide
kubectl -n "$NS" port-forward "pod/$POD" 13000:3000
```

Dans un second terminal :

```bash
curl -sS -i --max-time 10 http://127.0.0.1:13000/api/health
```

**Résultat attendu :** le statut et le corps attendus sur la route interne, par exemple `200` et le JSON de santé de votre API. Si ce contrôle échoue déjà, commencez par le port, le chemin Express et les logs du Pod. S’il passe, vous savez qu’au moins ce Pod répond. Ce transfert de port ne teste ni le Service ni la passerelle. Arrêtez-le avec **Ctrl+C** une fois le contrôle terminé.

## 3. Vérifier les cibles du Service

Dans l’arbre OpenChoreo, relevez le **Service référencé par la route**, pas un Service qui porte seulement un nom ressemblant. Dans le premier terminal, où `NS` est défini :

```bash
read -r -p 'Nom du Service référencé : ' SVC
kubectl -n "$NS" get service "$SVC" -o yaml
kubectl -n "$NS" get endpointslices \
  -l "kubernetes.io/service-name=$SVC" -o yaml
```

Vérifiez que le port du Service correspond à celui visé par la route, que le `targetPort` correspond au port réellement écouté et qu’au moins un endpoint prêt pointe vers un Pod de l’API. Si aucune cible n’est prête, comparez le sélecteur du Service aux labels et à l’état des Pods. Un EndpointSlice correct montre les cibles déclarées ; il ne prouve pas que le trafic y arrive.

Si votre environnement de TP dispose déjà d’un Pod de diagnostic autorisé avec `curl`, testez aussi le Service depuis ce Pod, dans le même namespace, avec **le port du Service** :

```bash
read -r -p 'Nom du Pod de diagnostic : ' DIAG
read -r -p 'Port du Service : ' SVC_PORT
kubectl -n "$NS" exec "$DIAG" -- \
  curl -sS -i --max-time 10 "http://${SVC}:${SVC_PORT}/api/health"
```

Si ce test n’est pas possible, notez « cibles vérifiées, trafic interne non testé ». [Guide Kubernetes : dépanner un Service](https://kubernetes.io/docs/tasks/debug/debug-application/debug-service/).

## 4. Comparer la requête à la HTTPRoute

Retrouvez la route externe dans **View K8s Artifacts**. Dans le TP, elle se trouve avec le Service dans le namespace d’exécution. Utilisez son nom exact :

```bash
kubectl -n "$NS" get httproute
read -r -p 'Nom de la HTTPRoute externe : ' ROUTE
kubectl -n "$NS" get httproute "$ROUTE" -o yaml
```

1. Dans `spec.parentRefs`, identifiez la passerelle associée. Sous `status.parents`, lisez les conditions **du parent qui reçoit la requête** : `Accepted` pour l’acceptation de la route, `ResolvedRefs` pour les références. Si une condition est absente ou négative, relevez le motif au lieu de supposer que la route est active.
2. Comparez l’hôte et le chemin réellement appelés à `spec.hostnames` et à `rules[].matches`. Le `PathPrefix` est le préfixe reconnu à l’entrée.
3. Si la règle contient `URLRewrite`, vérifiez le chemin transmis au backend. Enfin, vérifiez que `backendRefs` désigne le Service et le port examinés à l’étape précédente.

Dans notre exemple, le premier écart est le préfixe. `/portfolio-api-v1/api/health` ne correspond pas à `/portfolio-api-http`. Avec la règle du TP précédent, le bon chemin externe est **`/portfolio-api-http/api/health`** et la réécriture transmet **`/api/health`** à Express. Sur votre installation, lisez la règle réelle au lieu de recopier ce préfixe.

[Diagnostic OpenChoreo](https://openchoreo.dev/docs/developer-guide/deploying-applications/logs-and-troubleshooting/) · [Réécriture de chemin avec Gateway API](https://gateway-api.sigs.k8s.io/guides/user-guides/http-redirect-rewrite/)

## 5. Prouver la correction sans redéployer

Corrigez l’URL utilisée par le client. Ne modifiez pas la route générée par OpenChoreo pour compenser une faute dans l’URL. Relancez ensuite le même test avec l’URL corrigée :

```bash
read -r -p 'URL de santé corrigée : ' URL_CORRIGEE
curl -sS -i --max-time 10 "$URL_CORRIGEE"
```

Validez **le code et le corps**. Dans le scénario, on attend une 404 avant correction, puis un 200 avec le JSON de santé attendu. Si la 404 persiste alors que l’hôte et le préfixe correspondent, comparez le chemin que la passerelle transmet à celui que le Pod accepte. Un 200 d’un autre backend n’est pas la preuve que le problème est réglé.

### À rendre dans le README

| Preuve | À noter |
| --- | --- |
| Version | Commit, digest, plateforme et release/environnement du test. |
| Avant | URL signalée, code HTTP et extrait du corps. |
| Diagnostic | Dernier contrôle réussi, premier écart constaté et champ qui le montre. |
| Après | URL corrigée, code HTTP et extrait du corps attendu, sans données sensibles. |

Le prochain TP reprendra cette fiche pour distinguer une erreur de routage d’une régression après déploiement et vérifier un retour à la version précédente.
