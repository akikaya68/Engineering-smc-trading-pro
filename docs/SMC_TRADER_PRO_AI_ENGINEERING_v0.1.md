# SMC TRADER PRO — Phase 6 : AI Code Engineering (v0.1)

**Date :** 21 décembre 2026 · **Statut :** livrable Phase 6 · **Portée :** analyse uniquement, aucun code modifié.

**Méthode :** chaque affirmation est sourcée `fichier:ligne` sur le dépôt `akikaya68/smc-trader` (main @ d2a6128). Les mentions **[CONFIRMÉ]** sont vérifiables dans le code, **[IMPLICITE]** déduites du comportement, **[À VÉRIFIER]** signalées comme telles. Ce document suit les phases 4 (Domain Model v0.1) et 5 (Data & API Model v0.1) et réutilise leurs conclusions.

---

## 1. Vue d'ensemble : DEUX couches d'IA, par conception

SMC Trader Pro contient **deux systèmes d'IA distincts et complémentaires** [CONFIRMÉ] :

| | **Couche 1 — Agnes AI (distante)** | **Couche 2 — IA locale** |
|---|---|---|
| Modules | 11 modules `agnes-*.js` + `smc-agnes-scorecard.js` | `local-learner.js`, `local-instincts.js` |
| Réseau | HTTPS vers un fournisseur LLM (11 providers possibles) | **Aucun** — 100 % hors ligne |
| Déclencheur | Opt-in : clé API + interrupteur (§ 4) | Automatique (journal de trades) |
| Rôle | **Second avis** sur un signal avant envoi Telegram | Apprentissage statistique (z-test) et « instincts » (confiance Laplace) |
| Décision | Peut **bloquer** l'envoi (enums strictes, § 3) | **Jamais bloquante** — produit des scores et leçons |
| Persistance | `agnes_analyses` (200 dernières), `agnes_cfg/agnes_key/agnes_usage` | `smc_lessons`, `smc_evidence`, `smc_milestones`, `smc_instincts` |

**Principe architectural [CONFIRMÉ]** : l'IA distante est un **auditeur facultatif**, jamais un exécutant ; l'IA locale est un **observateur statistique**, jamais un décideur. Aucune des deux ne passe d'ordre et aucune ne modifie une règle métier (§ 6).

```mermaid
flowchart LR
    subgraph Signal
        S[Signal validé<br/>règles SMC]
    end
    S --> G{Cascade send<br/>smc-cascade.js}
    G -- "gateOn ?" --> A[AGNES_ENGINE.auditSignal]
    A -- "CRITICAL /<br/>INSUFFICIENT_DATA" --> B[Blocage + ghost-trade<br/>scorecard]
    A -- "SUPPORTIVE / MIXED" --> T[Envoi Telegram]
    A -- "timeout / échec /<br/>pas de clé / CAP" --> T
    G2[Analyse manuelle tg-an] --> T2[Envoi Telegram]
    T -.-> L[Journal + trades réels]
    L --> LL[IA locale<br/>learner + instincts]
    B -.-> SC[Scorecard : replay des<br/>blocages en ghost-trades]
```

---

## 2. Inventaire confirmé des modules IA

### 2.1 Couche Agnes AI (distante)

| Module | Responsabilité confirmée |
|---|---|
| `agnes-config.js` | Configuration opt-in : clés `agnes_cfg`/`agnes_key`/`agnes_usage` ; 11 providers (agnes, gemini, groq, mistral, openrouter, deepseek, huggingface, cerebras, together, xai, custom) ; chaînes de modèles avec replis (404/429/timeout/5xx/réponse vide) ; garde-fous : `canCall()` (plafond quotidien `dailyCap`, borné 1–500, défaut 40), `minIntervalMs` 20 s, `cacheTtlMs` 15 min, timeout 30 s [CONFIRMÉ — `agnes-config.js:161-166` et DEFAULTS] |
| `agnes-client.js` | HTTPS compatible OpenAI ; cache mémoire clé `kind\|model\|fnv1a(system+NUL+user)` ; `testConnection()` [CONFIRMÉ] |
| `agnes-engine.js` | `auditSignal` / `auditCorrelation` / `auditWalkForward` ; `buildSignalPayload` (sanitisation : `sanitizeSym`, nombres) ; historique 200 analyses `agnes_analyses` (signal_id, modèle, version de prompt, latence, statut, erreurs, usage) ; `verdictAllows` (§ 3) ; `blockSignal` → toast + notify + `SMC_SCORECARD.recordBlocked` + `SMC_JOURNAL.record` [CONFIRMÉ — `agnes-engine.js:175`, `:195`] |
| `agnes-schemas.js` | **Contrat de sortie strict** : `ASSESSMENTS = ['SUPPORTIVE','MIXED','CRITICAL','INSUFFICIENT_DATA']`, `RECOMMENDATIONS = ['CONSISTENT','REVIEW_REQUIRED','INSUFFICIENT_DATA']`, champs requis (analysis_id, signal_id, assessment, strengths, weaknesses, contradictions, risk_observations, missing_information, recommendation, limitations), `parseJsonLoose`, `validateAnalysis` [CONFIRMÉ — `agnes-schemas.js:17-19`] |
| `agnes-prompts.js` | Prompts système versionnés [CONFIRMÉ — champ `prompt_version` dans l'historique ; détail des versions **[À VÉRIFIER]**] |
| `agnes-vision.js` | Lecture de photos (captures MT5) via modèles vision ; prompt système honnête : « si illisible, le dire au lieu d'inventer », sortie JSON uniquement [CONFIRMÉ] |
| `agnes-coach.js` | Construit un payload d'apprentissage à partir des leçons du journal (`buildLearningPayload`) [CONFIRMÉ] |
| `agnes-performance.js` | Statistiques du journal pour contexte Agnes [CONFIRMÉ] |
| `agnes-workbench.js` | Payloads stratégie/code pour l'atelier [CONFIRMÉ] |
| `agnes-ui.js` | Onglet UI de configuration Agnes [CONFIRMÉ] |
| `smc-agnes-scorecard.js` | **Boucle de responsabilité** (§ 5) : rejoue les signaux bloqués en ghost-trades, règle SL-avant-TP identique au backtest ; `MIN_EVALUATED = 20` ; CAP 500/200 ; évaluation toutes les 5 min [CONFIRMÉ] |

### 2.2 Couche IA locale (sans réseau)

Détaillée en Phase 4 (`SMC_TRADER_PRO_DOMAIN_MODEL_v0.1.md` § Instinct/Lesson). Rappel confirmé : `local-learner.js` ne retient que les **trades réels** (100 minimum, backtests exclus) pour un z-test ; `local-instincts.js` calcule une confiance de Laplace au format ECC (MIT). **Rôle strictement consultatif** [CONFIRMÉ].

---

## 3. Le point de contrôle : `verdictAllows` et le fail-open

Le cœur de l'autonomie d'Agnes tient en une fonction pure (testée) [CONFIRMÉ — `agnes-engine.js:195`] :

```mermaid
flowchart TD
    V[analyse Agnes] -- CRITICAL --> X[blocage]
    V -- INSUFFICIENT_DATA --> X
    V -- SUPPORTIVE --> P[passage]
    V -- MIXED + REVIEW_REQUIRED --> P
    V -- null / timeout /<br/>échec réseau / CAP atteint /<br/>pas de clé --> P[passage]
```

**Décision de conception A-2 [CONFIRMÉE] : fail-open.** Toute absence d'avis (timeout, erreur, plafond, pas de clé, interrupteur coupé) laisse passer le signal. Conséquences :

- ✅ Agnes ne peut **jamais** devenir un point de défaillance qui paralyse le flux de travail de l'utilisateur (VPS hors ligne, quota gratuit épuisé → l'app reste utilisable).
- ⚠️ Le blocage n'est donc **pas une garantie** : c'est un filtre « meilleur effort » dont la couverture dépend de la disponibilité du provider.

Le texte de blocage lui-même est consultatif : il précise qu'il « ne constitue pas une autorisation d'exécution » — la décision finale reste humaine [CONFIRMÉ — `agnes-engine.js:175`].

---

## 4. Couverture de l'audit : ce qui est contrôlé, ce qui ne l'est pas

**[CONFIRMÉ — grep du dépôt]** `AGNES_ENGINE` n'est référencé que dans `smc-cascade.js:172-186`. Le cheminement :

1. Le gate n'arme l'audit **que si** `gateTelegram !== false` **ET** clé présente **ET** `canCall().ok` ;
2. L'appel court en course avec `AUDIT_TIMEOUT_MS` ; tout échec → `null` → passage (fail-open, § 3) ;
3. En cas de blocage : toast + notification + enregistrement journal + `SMC_SCORECARD.recordBlocked`.

**Finding A-1 [CONFIRMÉ]** : l'envoi Telegram d'une **analyse manuelle** (bouton `tg-an` de l'onglet analyse) **n'est pas audité** — aucun appel Agnes sur ce chemin. La couverture du « second avis » est donc **asymétrique** : les signaux du flux cascade sont audités, l'analyse manuelle ne l'est pas. *Recommandation (décision utilisateur requise, § 8)* : soit documenter l'écart comme voulu (l'analyse manuelle est par définition supervisée par l'utilisateur), soit brancher le même gate sur ce chemin.

**Finding A-3 [CONFIRMÉ]** : chaque analyse historisée porte une `prompt_version` — les changements de prompt sont traçables dans l'historique [détail du versionnage dans `agnes-prompts.js` **À VÉRIFIER**].

**Finding A-4 [CONFIRMÉ]** : les chaînes de modèles gratuits ont été vérifiées en décembre 2026 et sont documentées comme évolutives — risque de maintenance assumé (replis intégrés : 404/429/timeout/5xx/réponse vide).

**Finding A-5 [CONFIRMÉ]** : la scorecard n'émet **aucun verdict** sous 20 blocages évalués (`MIN_EVALUATED = 20`) — honnêteté statistique : elle mesure une **tendance**, pas une vérité.

**Finding A-6 [CONFIRMÉ]** : la clé du provider est stockée en clair dans `localStorage` (`agnes_key`) — documenté dans `SECURITY-REVIEW.md`. Risque accepté pour une app statique sans backend ; à rappeler à chaque revue.

**Finding A-7 [IMPLICITE]** : deux vocabulaires coexistent — `ASSESSMENTS` (Agnes) et « confiance » (instincts locaux). Ils mesurent des choses différentes (avis ponctuel vs fréquence historique) et ne sont pas fusionnés : c'est sain, mais la doc utilisateur doit le dire clairement.

---

## 5. La boucle de responsabilité (scorecard)

C'est l'apport d'ingénierie le plus original de la couche IA [CONFIRMÉ — `smc-agnes-scorecard.js`] :

```mermaid
sequenceDiagram
    participant E as AGNES_ENGINE
    participant SC as SCORECARD
    participant J as Journal
    E->>SC: recordBlocked(signal)
    Note over SC: le signal bloqué est<br/>rejoué en ghost-trade<br/>(SL-avant-TP, règle backtest)
    SC->>SC: évaluation périodique (5 min)
    SC-->>E: Agnes a-t-elle eu raison de bloquer ?
    Note over SC: < 20 évalués → aucun verdict<br/>(MIN_EVALUATED, honnêteté)
```

Ce dispositif rend la performance de l'IA **mesurable avec les données de l'utilisateur lui-même** : un blocage d'Agnes n'est pas une fin, c'est une hypothèse que le système teste gratuitement en replay. C'est la boucle de retour qui justifie le fail-open (§ 3) : si Agnes bloque à tort, la scorecard le montrera.

---

## 6. Limites d'autonomie — ce que l'IA NE fait PAS

**[CONFIRMÉ]** par conception des deux couches :

1. **Aucun ordre** : aucune couche n'appelle le pont MT5 en écriture ; l'exécution reste 100 % manuelle (téléphone via Tailscale).
2. **Aucune modification de règle métier** : les sorties d'Agnes sont des enums validés (`agnes-schemas.js`) et du texte consultatif ; rien n'écrit `smc_risk`, la check-list, ni les réglages. L'IA locale n'écrit que ses propres clés (`smc_lessons`, `smc_instincts`, …).
3. **Opt-in partout** : la couche distante exige une clé + interrupteur (`gateTelegram`), avec plafond quotidien et débit limité ; la couche locale ne fait que lire le journal.
4. **Privacy par sanitisation** : les payloads sont nettoyés (`sanitizeSym`, nombres) avant envoi ; aucune donnée de compte n'est transmise hors du contenu de l'analyse [CONFIRMÉ — `buildSignalPayload`].
5. **Sortie structurée obligatoire** : une réponse LLM qui ne valide pas `validateAnalysis` est rejetée — le modèle ne peut pas imposer un format arbitraire.

---

## 7. Architecture d'évolution

Le système est déjà structuré pour évoluer sans rupture :

- **Contrats stables** : tout passe par les interfaces `AGNES_*` (config/client/schemas/engine) — remplacer un provider ou un modèle ne touche que `agnes-config.js` ;
- **Fonctions pures testées** : `verdictAllows`, les schémas, la règle ghost-trade — testables sans réseau ;
- **Ajout possible sans couplage** : un futur audit du chemin manuel (A-1) réutiliserait le même gate sans toucher au moteur ;
- **La scorecard comme juge de paix** : toute évolution du prompt ou du modèle peut être évaluée a posteriori par la scorecard existante — pas besoin d'infrastructure d'évaluation externe.

**Recommandations (sans modification de code) :**

| # | Recommandation | Priorité |
|---|---|---|
| R-6.1 | Trancher A-1 : documenter l'exclusion de l'analyse manuelle OU brancher le gate dessus | Décision utilisateur |
| R-6.2 | Documenter pour l'utilisateur la différence A-7 (avis Agnes ponctuel vs confiance instinct historique) | Faible |
| R-6.3 | Vérifier le mécanisme de `prompt_version` dans `agnes-prompts.js` (A-3) | Faible |
| R-6.4 | Conserver la règle « aucune écriture de règle métier par l'IA » comme invariant testé (Phase 7) | Haute |

---

## 8. Points nécessitant la décision de l'utilisateur

1. **A-1** : faut-il auditer aussi l'envoi Telegram de l'analyse manuelle (`tg-an`) ? Oui / Non / Documenter l'écart.
2. **Rappel des décisions en attente des phases précédentes** : **I-1** (fusionner les deux chemins d'écriture Supabase des trades) et **I-2** (unifier les deux moteurs de sizing) — Phase 5 ; **I-3** (devises acceptées par tradecalc.site) — à vérifier.
3. **Rappel sécurité récurrent** : révoquer le token `sbp_...` Supabase (https://supabase.com/dashboard/account/tokens).

---

## 9. Critères de fin de phase

- [x] Les deux couches IA inventoriées et sourcées.
- [x] Contrat de sortie et point de contrôle documentés (`verdictAllows`, fail-open).
- [x] Couverture de l'audit vérifiée par grep (A-1).
- [x] Boucle de responsabilité (scorecard) modélisée.
- [x] Limites d'autonomie confirmées dans le code.
- [x] Décisions en attente listées (A-1, I-1, I-2, I-3).
- [ ] Décisions A-1 / I-1 / I-2 tranchées par l'utilisateur → registre `DECISIONS.md`.

**Prochaine phase : Phase 7 — Verification & Validation** (après arbitrage des points ci-dessus).
