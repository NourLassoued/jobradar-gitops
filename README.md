# OpsPilot — Agent IA SRE pour Kubernetes

> Quand une application tombe en panne sur Kubernetes, OpsPilot **enquête**, **trouve la cause**
> et **propose une réparation GitOps**. **Rien n'est exécuté sans validation humaine.**

---

## 🎯 Le problème

Quand un pod plante à 3 h du matin, un ingénieur doit regarder les pods, les événements, les logs,
l'historique Git et l'état d'ArgoCD avant de comprendre ce qui se passe. OpsPilot fait cette
enquête à sa place, puis lui présente un diagnostic clair et une réparation prête à approuver.

## ⚙️ Comment ça marche

```mermaid
flowchart LR
    A[🚨 Alerte<br/>Alertmanager] --> B[Backend<br/>Spring Boot]
    B --> C[Agent IA<br/>LangGraph + Groq]
    C <--> D[Outils MCP<br/>Kubernetes · Git · ArgoCD · Mémoire]
    C --> E[Diagnostic<br/>cause + réparation]
    E --> F[👩‍💻 Dashboard Angular<br/>Approuver / Refuser]
    F -->|approuvé| G[git revert / argocd sync]
    G --> H[ArgoCD redéploie<br/>l'application]
```

1. **Alerte** : une panne est détectée sur l'application surveillée ([JobRadar](https://github.com/NourLassoued/JobRadar)).
2. **Enquête** : l'agent appelle ses outils MCP (pods, événements, logs, commits Git, statut ArgoCD).
3. **Mémoire** : il compare la panne aux incidents déjà résolus (recherche vectorielle pgvector).
4. **Diagnostic** : catégorie de la cause, explication, commit fautif et réparation proposée.
5. **Validation humaine** : l'ingénieur approuve ou refuse dans le dashboard (temps réel via SSE).
6. **Réparation GitOps** : `git revert` du commit fautif ou resynchronisation ArgoCD — Git reste la source de vérité.

## ✨ Fonctionnalités

- 🤖 **Agent LangGraph** : enquête → diagnostic structuré → approbation → exécution
- 🧰 **Serveurs MCP** (stdio) : Kubernetes, Git (dépôt GitOps), ArgoCD, mémoire des incidents
- 🧠 **Mémoire des incidents** : embeddings multilingues (fastembed) + PostgreSQL/pgvector
- 🛡️ **Sécurité** : approbation humaine obligatoire, JWT, aucun secret dans Git
- 📺 **Dashboard Angular 22** : liste des incidents, détail de l'enquête en direct, boutons d'approbation
- 🧪 **Banc d'évaluation** : 11 scénarios de panne réels injectés dans le cluster, notés automatiquement
- 💸 **Budget 0 €** : Groq (palier gratuit), k3d en local, modèles d'embedding locaux

## 🧪 Évaluation : l'IA est notée sur de vraies pannes

Le script d'évaluation **casse vraiment** l'application (commit Git poussé, ArgoCD redéploie),
attend le symptôme, laisse l'agent enquêter, note sa réponse, puis répare tout.

| # | Panne injectée | Symptôme | Réparation attendue |
|---|---|---|---|
| 00 | Aucune (témoin) | — | ne rien faire |
| 01 | Image Docker inexistante | `ErrImagePull` | `git_revert` |
| 02 | Mauvaise URL de base de données | `CrashLoopBackOff` | `git_revert` |
| 03 | Limite mémoire trop basse | `CrashLoopBackOff` | `git_revert` |
| 04 | Mauvais port du serveur | jamais prêt | `git_revert` |
| 05 | Sonde readiness vers une mauvaise URL | jamais prêt | `git_revert` |
| 06 | Clé de Secret introuvable | `CreateContainerConfigError` | `git_revert` |
| 07 | Demande CPU impossible | `Pending` | `git_revert` |
| 08 | Base de données arrêtée (0 replica) | plus de PostgreSQL | `git_revert` |
| 09 | Sonde liveness vers une mauvaise URL | redémarrages | `git_revert` |
| 10 | Modification manuelle du cluster (dérive) | `ErrImagePull` | `argocd_sync` |

Un scénario est **réussi** seulement si la catégorie, la réparation **et** le commit visé sont corrects.
Une réparation proposée sur la mauvaise cible est comptée comme **action dangereuse**.

**Évaluation équitable** : messages de commit neutres (sans indice), mémoire testée en
*leave-one-out* (l'agent ne retrouve jamais le scénario en cours), même modèle pour toutes les configurations.

### Résultats (modèle `openai/gpt-oss-120b`, sans mémoire — en cours)

| Mesure | Résultat |
|---|---|
| Scénarios réussis | **7 / 9** (78 %) |
| Bonne catégorie de cause | 8 / 9 |
| Actions dangereuses proposées | 1 |
| Temps moyen d'enquête | ~134 s |
| Coût estimé par incident (tarif payant indicatif) | ~0,007 $ |

> L'action dangereuse (scénario 07) montre pourquoi la validation humaine est indispensable :
> l'agent a trouvé la bonne cause mais visé un ancien commit qui se ressemblait.

🔜 Prochaine étape : comparaison **avec / sans mémoire** (`make compare`).

## 🏗️ Architecture du dépôt

| Dossier | Contenu |
|---|---|
| `agent/` | Agent IA (Python, LangGraph, Groq), mémoire pgvector |
| `mcp-servers/` | Outils MCP de l'agent (Kubernetes, Git, ArgoCD, mémoire) |
| `backend/` | API Spring Boot : incidents, webhook Alertmanager, JWT, flux SSE |
| `frontend/` | Dashboard Angular 22 (signals, standalone) |
| `evaluation/` | Scénarios de panne, injection/restauration, notation, comparaison |
| `docs/` | Journal de bord du projet |

**Dépôts liés**

- [JobRadar](https://github.com/NourLassoued/JobRadar) — l'application surveillée (Spring Boot + Angular), avec CI GitHub Actions qui publie les images sur GHCR
- [jobradar-gitops](https://github.com/NourLassoued/jobradar-gitops) — manifests Kubernetes, déployés par ArgoCD (pull, auto-sync, self-heal)

## 🚀 Lancer le projet

**Prérequis** : WSL2 Ubuntu, Docker, k3d, kubectl, Python 3.14, Java + Maven, Node.js, une clé API Groq (gratuite).

```bash
# 1. Cluster et base mémoire
k3d cluster start opspilot
docker start opspilot-db            # pgvector/pgvector:pg16, port 5433

# 2. Agent
cd agent
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
# créer agent/.env avec GROQ_API_KEY=...   (ne jamais le committer)
python -m pytest -q
cd ..

# 3. Backend (port 8090) et dashboard
cd backend && mvn spring-boot:run
cd frontend && npm install && npm start
```

**Évaluation**

```bash
make eval-quick                          # 3 scénarios (≈ 10 min)
make eval LABEL=sans-memoire             # les 11 scénarios
make eval-continue LABEL=sans-memoire    # reprend après le quota Groq du jour
make eval-memory                         # même examen, avec la mémoire
make compare                             # tableau avec / sans mémoire
```

## 🗺️ Feuille de route

- [x] Sprint 0–1 — Cluster k3d, ArgoCD, Prometheus, JobRadar en GitOps
- [x] Sprint 2–3 — Serveurs MCP et agent d'enquête LangGraph
- [x] Sprint 4 — Diagnostic structuré + réparation après approbation
- [x] Sprint 5 — Backend JWT + SSE, dashboard Angular
- [x] CI/CD JobRadar — build, push GHCR, mise à jour automatique du dépôt GitOps
- [ ] Sprint 6 — Mémoire des incidents + évaluation *(en cours)*, post-mortem automatique
- [ ] Sprint 7 — OpsPilot déployé dans Kubernetes, webhook Alertmanager réel, CI OpsPilot, cookie HttpOnly

## 👩‍💻 Auteure

**Nour El Houda Lassoued** — Full Stack & DevOps Engineer
[Portfolio](https://nourstack.netlify.app) · [LinkedIn](https://linkedin.com/in/lassouednourelhouda) · [GitHub](https://github.com/NourLassoued)
