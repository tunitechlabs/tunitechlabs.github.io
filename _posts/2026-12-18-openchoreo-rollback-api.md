---
layout: post
title: "OpenChoreo : publier une v2 et revenir à la v1 sans reconstruire l’image"
description: "Mini-TP Express : même URL et trois réponses HTTP 200. Vérifiez le contrat JSON et le digest pour prouver le retour à la v1."
date: 2026-12-18 09:00:00 +0100
categories: [DevOps, Platform Engineering]
tags: [openchoreo, kubernetes, docker, rollback]
author: wahid_hamdi
image:
  path: /assets/img/openchoreo-rollback-api/cover.png
  alt: "Trois étapes sur la même URL : v1 conforme, v2 avec champ manquant, puis v1 restaurée sans rebuild."
---

La nouvelle version de votre API Express répond `200 OK`. Pourtant, le client ne retrouve plus le champ qu’il attend. Si votre contrôle ne lit que le code HTTP, cette régression passe inaperçue.

Dans le [TP précédent](/posts/openchoreo-diagnostic-api/), l’image restait la même et on corrigeait le chemin de l’URL. Cette fois, on fait l’inverse : **on garde l’URL et le routage identiques, et on change seulement la version déployée.**

![Trois phases du test : v1 conforme, v2 en régression et v1 restaurée.](/assets/img/openchoreo-rollback-api/rollback-flow.svg)

## Préparer le terrain

- OpenChoreo v1.3.x et sa CLI `occ`, avec accès au composant du TP dans le **premier environnement, development**, et une passerelle accessible. Prévoyez aussi `kubectl`, `curl` et `jq`.
- Deux images Express déjà publiées et conservées dans le registre, chacune référencée par son digest `@sha256:…`. Conservez l’association commit → digest pour les deux builds. Le rollback ne relancera pas Jenkins.
- Deux `ComponentRelease` existantes, une par image. Si vous partez du [TP image préconstruite](https://openchoreo.dev/docs/tutorials/deploy-prebuilt-image/), partez du manifeste Workload de la v1. Pour préparer la v2, ne changez que la référence d’image dans le manifeste versionné et relevez la nouvelle release. Faites cette préparation dans un environnement de TP dédié : selon la configuration, une nouvelle release peut être déployée automatiquement. Ne commencez les mesures qu’une fois la v1 redéployée et stabilisée.
- Le TP suppose un pilotage manuel du déploiement. Si un contrôleur GitOps gère le binding, revenez à la référence voulue dans Git plutôt que de modifier l’état en parallèle. Ne faites pas cet exercice en production.

Dans les deux images, Express écoute sur `0.0.0.0:3000` et répond à `GET /api/health`. Voici les réponses de démonstration :

| Image | Réponse HTTP | Corps |
| --- | --- | --- |
| v1 | 200 | `{"status":"ok","service":"portfolio-api"}` |
| v2 | 200 | `{"status":"ok"}` |

La v2 omet volontairement `service`, un champ que notre client utilise. Une `ComponentRelease` garde un instantané du Workload ; le `ReleaseBinding` indique quelle release est demandée pour l’environnement. [Référence ComponentRelease](https://openchoreo.dev/docs/reference/api/runtime/componentrelease/)

## 1. Identifier les deux releases

Les noms ci-dessous sont des variables à renseigner avec vos valeurs. `NS` désigne le namespace OpenChoreo, pas celui des Pods du data plane.

```bash
NS=default
PROJECT=default
COMPONENT=portfolio-api
occ componentrelease list --namespace "$NS" --project "$PROJECT" --component "$COMPONENT"
occ releasebinding list --namespace "$NS" --project "$PROJECT" --component "$COMPONENT"

R1='<nom exact de la release v1>'
R2='<nom exact de la release v2>'
BINDING='<nom exact du binding development>'
URL='https://votre-passerelle.example/portfolio-api-http/api/health'
```

Inspectez les deux releases avec `kubectl -n "$NS" get componentrelease "$R1" "$R2" -o yaml`. Dans l’instantané de chaque Workload, identifiez l’image du conteneur Express et notez son digest. Vérifiez que les paramètres de port et d’endpoint n’ont pas changé. L’URL d’exemple doit être remplacée par l’URL exacte relevée dans votre environnement.

## 2. Utiliser le même test à chaque étape

Gardez le code HTTP et le corps en fichiers séparés pour comparer les étapes. Le test attend **HTTP 200**, `status: "ok"` et `service: "portfolio-api"`.

```bash
evidence=$(mktemp -d)

verifier() {
  local phase="$1" code corps
  corps="$evidence/$phase.json"
  if ! code=$(curl -sS --max-time 10 -o "$corps" -w '%{http_code}' "$URL"); then
    printf '%s : requête impossible\n' "$phase" >&2
    return 2
  fi
  printf '%s : HTTP %s\n' "$phase" "$code"
  cat "$corps"; printf '\n'
  if [[ "$code" == 200 ]] && jq -e -s '
    length == 1 and .[0].status == "ok" and .[0].service == "portfolio-api"
  ' "$corps" >/dev/null; then
    printf '%s : contrat OK\n' "$phase"
  else
    printf '%s : contrat KO\n' "$phase" >&2
    return 1
  fi
}
```

## 3. Déployer la v1, puis la v2

L’option `--release` permet de choisir une release déjà créée, au lieu de déployer implicitement la dernière. Dans ce TP, sans `--to`, on cible le premier environnement. [Déployer et promouvoir une release](https://openchoreo.dev/docs/developer-guide/deploying-applications/deploy-and-promote/)

```bash
deployer() {
  occ component deploy "$COMPONENT" --namespace "$NS" --project "$PROJECT" --release "$1"
}

etat_binding() {
  kubectl -n "$NS" get releasebinding "$BINDING" -o json |
    jq '{environment: .spec.environment, release: .spec.releaseName,
         conditions: [.status.conditions[]? | {type, status, reason}]}'
}
```

1. Exécutez `deployer "$R1"`. Vérifiez avec `etat_binding` que le binding de `development` demande la v1. Dans l’onglet **Deploy**, suivez l’état et les artefacts Kubernetes : attendez la fin du déploiement, puis confirmez la référence image dans les Pods qui servent la route. Lancez `verifier avant-v1`.
2. Exécutez `deployer "$R2"` et refaites les mêmes contrôles pour la v2. Puis lancez `verifier regression-v2` : le résultat attendu est **200 / contrat KO**. Si vous obtenez une 404 ou que le déploiement n’est pas prêt, vous n’avez pas reproduit la régression JSON ; reprenez le diagnostic avant de conclure.

Ne validez pas une phase sur `Ready` seul : un ancien Pod peut encore répondre le temps du remplacement. Vérifiez la convergence du déploiement et l’image des Pods actifs. Pour une image multi-architecture, notez la plateforme : le digest d’index dans la référence peut différer de l’identifiant rapporté par le runtime. [Tags et digests Docker](/posts/docker-tags-digests/)

## 4. Revenir à la v1, sans rebuild

```bash
deployer "$R1"
etat_binding
# Après convergence et vérification des Pods sur le digest v1 :
verifier retour-v1
```

Ne modifiez ni le Workload ni la règle HTTPRoute à cette étape. Le rollback redéploie la release v1 existante et réutilise son image ; elle doit donc toujours être disponible dans le registre. [Procédure de rollback OpenChoreo](https://openchoreo.dev/docs/developer-guide/deploying-applications/logs-and-troubleshooting/#rollback)

## À rendre dans le README

Indiquez l’environnement, la plateforme et l’URL exacte (commune aux trois mesures). Complétez ensuite le tableau avec vos propres valeurs :

| Phase | Commit / release / digest observé | HTTP | Champ `service` | Verdict |
| --- | --- | --- | --- | --- |
| Avant | SHA v1 / release v1 / digest v1 | 200 | `portfolio-api` | OK |
| Régression | SHA v2 / release v2 / digest v2 | 200 | absent | KO |
| Retour | SHA v1 / release v1 / digest v1 | 200 | `portfolio-api` | OK |

Les trois codes HTTP sont identiques. **Le retour est démontré quand le digest v1 est de nouveau déployé et que le même test externe retrouve le champ attendu.** Dans un système avec base de données, cette vérification ne prouve pas qu’une migration a été annulée : la compatibilité des données demande son propre contrôle.

