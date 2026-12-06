# API d'analyse de sentiment — mise en production

**Nassim SOUAM**

Mini-projet du module **Big data et architecture d'externalisation (cloud / edge computing)**, Master IA & Data Computing, UPHF.

L'API (FastAPI + scikit-learn, fournie) classe un avis de film en français comme **positif** ou **négatif**. Notre travail porte sur sa mise en production : conteneurisation, CI/CD, déploiement Kubernetes et supervision. Le code de l'application et les modèles n'ont pas été modifiés.


---

## Architecture

```mermaid
flowchart LR
    DEV[Développeur] -->|push / pull request| GH[GitHub]
    GH --> CI[GitHub Actions<br/>lint → tests → build]
    CI -->|push de l'image| REG[(ghcr.io)]
    REG -->|pull| API

    subgraph K8S[Kubernetes - Docker Desktop]
        subgraph S[namespace sentiment]
            SVC[Service LoadBalancer :8080] --> API[API x2 replicas]
            API --> PG[(PostgreSQL + PVC)]
        end
        subgraph M[namespace monitoring]
            ALLOY[Agent Alloy]
        end
        ALLOY -->|/metrics, CPU, mémoire| API
    end

    ALLOY -->|remote write| GC[Grafana Cloud - UE<br/>dashboard + alerte]
    GC -->|email| EQ[Équipe]
```

## Contenu du dépôt

| Chemin | Rôle |
|---|---|
| `Dockerfile`, `.dockerignore` | Image de l'API : multi-stage, non-root, health check, ~670 Mo |
| `docker-compose.yml` | Stack locale : API + PostgreSQL, volume persistant, health checks |
| `.github/workflows/ci.yml` | Pipeline : lint → tests → build → push sur GitHub Container Registry |
| `k8s/` | Manifests Kubernetes : namespace, ConfigMap, PostgreSQL (PVC), API (2 replicas) |
| `monitoring/alloy-values.yaml` | Configuration de l'agent Alloy (Helm) |
| `monitoring/alloy-rbac.yaml` | Droit d'Alloy pour lire le CPU / la mémoire des pods |
| `monitoring/dashboard-sentiment.json` | Dashboard Grafana à importer |
| `app/`, `models/`, `tests/`, `training/` | Application fournie |

> **Aucun secret n'est dans le dépôt.** Le mot de passe de la base et le jeton Grafana Cloud sont créés en ligne de commande dans des Secrets Kubernetes (étapes 3 et 4).

---

## Prérequis

| Outil | Installation | Vérification |
|---|---|---|
| Docker Desktop **avec Kubernetes activé** | *Settings › Kubernetes › Enable Kubernetes › Apply & restart* | `kubectl get nodes` → `docker-desktop   Ready` |
| Git | https://git-scm.com | `git --version` |
| Helm | Windows : `winget install Helm.Helm` — macOS : `brew install helm` | `helm version` |
| Compte Grafana Cloud (gratuit) | https://grafana.com, stack en **région Europe** | — |

Toutes les commandes se lancent **à la racine du dépôt**. Elles sont écrites sur une seule ligne et fonctionnent sous Windows (cmd, PowerShell), macOS et Linux.

```bash
git clone https://github.com/imsyzer/Mini-Projet-Docker-.git
cd Mini-Projet-Docker-
```

---

## Étape 1 — Lancer en local avec Docker Compose

```bash
docker compose up -d --build
```

**Vérifier :**

```bash
docker compose ps
docker images sentiment-api
docker compose exec api whoami
```

- `api` et `db` sont `healthy` ;
- l'image fait moins de 800 Mo ;
- `whoami` affiche `appuser` (l'API ne tourne pas en root).

Ouvrir http://localhost:8000, faire une prédiction, puis voir l'historique sur http://localhost:8000/history.

**Arrêter** avant de passer à Kubernetes : `docker compose down` (ajouter `-v` pour effacer aussi les données de la base).


---

## Étape 2 — Pipeline CI/CD

Le pipeline `.github/workflows/ci.yml` tourne **à chaque push**, **à chaque pull request vers `main`** et **à chaque tag `v*`** :

```
lint (ruff check, ruff format --check)  →  test (pytest)  →  build-and-push
```

| Événement | Résultat |
|---|---|
| Push sur une branche / pull request | Lint, tests, et build de l'image **sans publication** |
| Merge dans `main` | Image publiée : `ghcr.io/<compte>/<dépôt>:sha-xxxxxxx` et `:latest` |
| Tag `v1.0.0` | Image publiée : `:1.0.0` et `:1.0` |

L'authentification au registry utilise le `GITHUB_TOKEN` fourni automatiquement par GitHub : aucun jeton n'est stocké.

**Créer une version :**

```bash
git checkout main
git pull
git tag v1.0.0
git push origin v1.0.0
```

**Branche `main` protégée** (*Settings › Rules › Rulesets*, cible : branche par défaut) :
- *Require a pull request before merging* ;
- *Require status checks to pass* : `lint`, `test`, `build-and-push` ;
- *Block force pushes*, *Restrict deletions*, aucune exception.

**Image publique** : sur la page du package, *Package settings › Change visibility › Public*, pour que Kubernetes puisse la télécharger sans identifiants.


---

## Étape 3 — Déployer sur Kubernetes

### 3.1 Namespace et Secret de la base

Choisir un mot de passe (lettres et chiffres uniquement) et l'écrire **deux fois, identique**, à la place de `MOT_DE_PASSE` :

```bash
kubectl apply -f k8s/00-namespace.yaml
```

```bash
kubectl create secret generic sentiment-db -n sentiment --from-literal=POSTGRES_USER=sentiment --from-literal=POSTGRES_PASSWORD=MOT_DE_PASSE --from-literal=DATABASE_URL=postgresql://sentiment:MOT_DE_PASSE@postgres:5432/sentiment
```

### 3.2 Déployer

```bash
kubectl apply -f k8s/
```

### 3.3 Vérifier

```bash
kubectl get pods -n sentiment
kubectl get svc -n sentiment
```

- 3 pods en `1/1 Running` : `postgres-…` et deux `sentiment-api-…` (1 à 2 minutes au premier lancement) ;
- le service `sentiment-api` est de type `LoadBalancer`, sur `localhost:8080`.

Ouvrir http://localhost:8080 et http://localhost:8080/health (`"database": "up"`).

### 3.4 Prouver qu'un pod supprimé ne coupe pas le service

**Terminal 1** : interroger l'API en continu.

PowerShell :
```powershell
while ($true) { try { $r = Invoke-RestMethod http://localhost:8080/health; "$(Get-Date -Format HH:mm:ss) OK $($r.status)" } catch { "$(Get-Date -Format HH:mm:ss) ERREUR" }; Start-Sleep -Milliseconds 200 }
```

macOS / Linux :
```bash
while true; do curl -s -o /dev/null -w "$(date +%T) %{http_code}\n" http://localhost:8080/health; sleep 0.2; done
```

**Terminal 2** : supprimer un pod de l'API.

```bash
kubectl get pods -n sentiment
kubectl delete pod <nom-d-un-pod-sentiment-api> -n sentiment
kubectl get pods -n sentiment
```

**Résultat attendu** : le terminal 1 n'affiche aucune erreur, et Kubernetes recrée un pod pour revenir à 2 replicas.


---

## Étape 4 — Supervision avec Grafana Cloud

### 4.1 Récupérer les identifiants Grafana Cloud

Sur https://grafana.com › **My Account** :

1. Carte **Prometheus › Details** : noter le **Remote Write Endpoint** (il se termine par **`/api/prom/push`**) et le **Username / Instance ID**.
2. **Security › Access Policies › Create access policy** : realm = votre stack, scope **metrics : Write**, puis **Add token**. Copier le jeton `glc_…`.

### 4.2 Créer le Secret et installer Alloy

```bash
kubectl create namespace monitoring
```

```bash
kubectl create secret generic grafana-cloud -n monitoring --from-literal=url=REMOTE_WRITE_ENDPOINT --from-literal=username=INSTANCE_ID --from-literal=token=JETON_GLC
```

```bash
kubectl apply -f monitoring/alloy-rbac.yaml
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update
helm install alloy grafana/alloy -n monitoring -f monitoring/alloy-values.yaml
```

**Vérifier :**

```bash
kubectl get pods -n monitoring
```

Le pod `alloy-…` est en `2/2 Running`. Puis, dans Grafana : **Explore**, source `grafanacloud-…-prom`, mode **Code** :

| Requête | Résultat attendu |
|---|---|
| `up{job="sentiment-api"}` | 1 pour chaque pod de l'API |
| `up{job="kubelet-resource"}` | 1 |

### 4.3 Importer le dashboard

**Dashboards › New › Import › Upload dashboard JSON file** → `monitoring/dashboard-sentiment.json`, puis choisir la source `grafanacloud-…-prom`.

| Niveau | Indicateurs |
|---|---|
| Technique | Latence p95 de `/predict` (seuil 500 ms), taux d'erreur (seuil 5 %), disponibilité, pods en ligne, CPU et mémoire par pod |
| Machine learning | Confiance moyenne des prédictions, répartition par version du modèle |
| Métier | Nombre de prédictions, part d'avis positifs, prédictions par minute |

### 4.4 Créer l'alerte

1. **Alerting › Contact points › + Create contact point** : nom `email-equipe`, intégration **Email**, adresse d'un **membre de l'organisation Grafana** (Grafana Cloud refuse les autres adresses).
2. **Alerting › Alert rules › + New alert rule** :

| Champ | Valeur |
|---|---|
| Nom | `Taux d'erreur /predict > 5 %` |
| Requête (source `…-prom`, mode Code) | `100 * (sum(rate(http_requests_total{job="sentiment-api",route="/predict",status=~"5.."}[5m])) or vector(0)) / sum(rate(http_requests_total{job="sentiment-api",route="/predict"}[5m]))` |
| Condition | `IS ABOVE 5` |
| Dossier / groupe | `Mini-projet` / `api`, évaluation toutes les `1m` |
| Pending period | `5m` |
| Contact point | `email-equipe` |

3. **Save rule and exit** : la règle apparaît en état **Normal**.


---

## Étape 5 — Simuler une panne et déclencher l'alerte

**1. Envoyer du trafic** (laisser tourner) :

PowerShell :
```powershell
$avis = @("Un film magnifique, je le recommande !", "Une perte de temps, ennuyeux et mal joue."); $i=0; while ($true) { try { Invoke-RestMethod -Method Post -Uri http://localhost:8080/predict -ContentType "application/json" -Body (@{text=$avis[$i % 2]} | ConvertTo-Json) | Out-Null; "OK" } catch { "ERREUR" }; $i++; Start-Sleep -Milliseconds 500 }
```

macOS / Linux :
```bash
while true; do curl -s -o /dev/null -w "%{http_code}\n" -X POST http://localhost:8080/predict -H "Content-Type: application/json" -d '{"text":"Un film magnifique, je le recommande !"}'; sleep 0.5; done
```

**2. Provoquer 30 % d'erreurs :**

```bash
kubectl set env deployment/sentiment-api -n sentiment FAULT_ERROR_RATE=0.3
```

Kubernetes redémarre les pods avec ce réglage. Pour tester la latence à la place : `FAULT_LATENCY_MS=800`.

**3. Observer :**
- sur le dashboard, le taux d'erreur monte vers 30 %, au-dessus de la ligne des 5 % ;
- l'alerte passe en **Pending**, puis en **Firing** après 5 minutes ;
- un email `[FIRING]` est envoyé.

**4. Revenir à la normale :**

```bash
kubectl set env deployment/sentiment-api -n sentiment FAULT_ERROR_RATE- FAULT_LATENCY_MS-
```

Le `-` final retire la variable : les pods reprennent la valeur de la ConfigMap (`0`). Environ 5 minutes plus tard, l'alerte repasse en **Normal** et un email `[RESOLVED]` est envoyé.

---

## Tout supprimer

```bash
helm uninstall alloy -n monitoring
kubectl delete -f monitoring/alloy-rbac.yaml
kubectl delete namespace monitoring
kubectl delete namespace sentiment
docker compose down -v
```

`kubectl delete namespace sentiment` efface aussi le volume et les données de la base.

---

## Dépannage

| Symptôme | Cause | Solution |
|---|---|---|
| Pods de l'API bloqués en `0/1` | Mot de passe différent dans `POSTGRES_PASSWORD` et `DATABASE_URL` | `kubectl delete secret sentiment-db -n sentiment`, le recréer (3.1), puis `kubectl rollout restart deployment sentiment-api -n sentiment` |
| `ImagePullBackOff` | Image privée ou mauvais nom | Rendre le package public, vérifier l'image dans `k8s/20-api.yaml` |
| Logs Alloy : `404 Not Found` | URL de lecture au lieu de l'URL d'envoi | L'URL doit finir par `/api/prom/push` |
| Logs Alloy : `401 invalid scope` | Jeton sans droit d'écriture | Nouveau jeton avec le scope `metrics:write` |
| CPU / mémoire vides, `403 Forbidden` | Droit `nodes/proxy` manquant | `kubectl apply -f monitoring/alloy-rbac.yaml` |
| Contact point email refusé | Adresse hors de l'organisation Grafana | Utiliser l'adresse d'un membre, ou l'inviter |
| Pipeline : `invalid reference format` | Nom d'image invalide (majuscules, tiret final) | Géré par le pipeline (minuscules, suppression du tiret final) |
| `git add .dockerignore` échoue sous Windows | Le point a été retiré au téléchargement | `ren dockerignore .dockerignore` |

Logs d'Alloy : `kubectl logs -n monitoring deployment/alloy -c alloy --tail=30`
Interface de debug d'Alloy : `kubectl port-forward -n monitoring deployment/alloy 12345:12345`, puis http://localhost:12345
