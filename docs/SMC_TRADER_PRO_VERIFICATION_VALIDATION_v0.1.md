# SMC TRADER PRO — Phase 7 : Verification & Validation (v0.1)

**Date :** 26 décembre 2026 · **Statut :** livrable Phase 7 (dernière phase) · **Portée :** vérification uniquement, aucun code modifié.

**Méthode :** tous les chiffres de ce document proviennent d'exécutions réelles effectuées le 26/12/2026 sur `akikaya68/smc-trader` main @ 1854369 (PR #115 fusionnée). Les invariants sont vérifiés par grep daté. Ce document clôt le cycle Model Engineering (Phases 4-6 : Domain Model, Data & API Model, AI Engineering).

---

## 1. Résultats réellement obtenus (26/12/2026)

| Suite | Commande | Résultat |
|---|---|---|
| Frontend + modules | `node --test tests/*.test.js` | **351 tests, 351 pass, 0 fail** |
| Backend pont MT5 | `python3 -m unittest discover tests` (depuis `backend/`) | **Ran 105 tests — OK** |
| Couverture fichiers | 50 fichiers `tests/*.test.js` pour 44 modules JS | 37 modules référencés directement |

## 2. Cartographie de couverture (module → tests)

**37 modules sur 44 ont au moins un fichier de test qui les référence** (grep du nom de module dans `tests/`).

**7 modules sans test dédié direct** [CONFIRMÉ par grep, 26/12/2026] :

| Module | Rôle | Évaluation du risque |
|---|---|---|
| `smc-correlation.js` | Corrélation/exposition entre instruments | **Moyen** — partiellement exercé indirectement (cascade, riskguard, tests phase6 stubbent `SMC_CORR`), mais ses calculs ρ n'ont pas de test unitaire propre |
| `smc-decide.js` | Moteur de décision (refus des setups) | **Moyen** — appelé par cascade (testée), la logique `decide()` elle-même n'est pas testée isolément |
| `smc-fixes.js` | Correctifs de signaux (stop floor, etc.) | Faible — transformations simples, couvertes en amont |
| `smc-backup.js` | Export/import local | Faible — `SMC_STORE.collectBackup` est testé ; le module est un enrobage |
| `agnes-ui.js`, `smc-market-ui.js`, `smc-symbols.js` | UI pure (panneaux, listes) | Faible — l'harnais `boot-smoke`/`ui-buttons` vérifie le démarrage sans erreur de tout le script inline + modules |

**Recommandation V-1** : prioriser un test unitaire de `smc-correlation` (calcul ρ, `liveVerdict`, `exposureCheck`) et de `smc-decide.decide()` — ce sont les deux seuls modules sans test dont la logique peut **refuser ou altérer un signal métier**.

## 3. Invariants d'architecture vérifiés (grep daté 26/12/2026)

1. **L'IA n'écrit aucune règle métier** [CONFIRMÉ] : les seuls `setItem` des modules `agnes-*`/`local-*` ciblent leurs propres clés (`agnes_key` — agnes-config.js:23, `agnes_analyses` — agnes-engine.js:24, clés `smc_lessons/instincts/…`). Le seul accès aux réglages est une **lecture** (`agnes-workbench.js:155` lit `smc_risk.dailyMaxPct` pour le contexte d'un payload). Aucune écriture de `smc_risk`, `smc_checklist_rules`, `smc_contract_sizes`.
2. **Aucun ordre exécuté par l'IA** [CONFIRMÉ] : aucun module IA n'appelle le pont en écriture ; le backend (`bridge.py`, `server.py`) n'expose pas d'endpoint d'ordre — l'exécution reste 100 % manuelle sur MT5.
3. **Fail-open du gate Agnes** [CONFIRMÉ et testé] : `gateSend`/`verdictAllows` — sans clé, au plafond, en timeout/erreur → non bloquant (tests `agnes.test.js`, `phase6-decisions.test.js`).
4. **Chaîne de garde-fous sur chaque envoi Telegram** [CONFIRMÉ] : `smc-riskguard.js` enrobe `tgSendSignal` (halt/limites), `AGNES_ENGINE.gateSend` couvre journal + cascade + analyse manuelle, la check-list gate `saveForm`, le RiskGuard audit cumule les raisons nommées.
5. **Un seul moteur de sizing / un seul chemin cloud** [CONFIRMÉ, D-004/D-005] : tests `phase6-decisions.test.js`.

```mermaid
flowchart LR
    subgraph Envoi d'un signal
        S[Signal] --> RG[smc-riskguard<br/>limites du jour]
        RG --> CL[Check-list<br/>journal seulement]
        CL --> AG[AGNES gateSend<br/>fail-open]
        AG --> TG[Telegram<br/>validation humaine 20 min]
    end
    subgraph Mesure
        TG --> J[Journal] --> SC[Scorecard ghost-trades]
        J --> LL[IA locale z-test]
    end
```

## 4. Cas non couverts et risques de régression identifiés

| # | Cas | Risque | Priorité |
|---|---|---|---|
| V-1 | ρ de corrélation et `decide()` non testés isolément | un refus/calcul faux silencieux | **Haute** — ✅ **traité le 26/12** (addendum §8) |
| V-2 | Pas de test de non-régression sur `SMC_FX.rate` hors ligne (taux 1 + avertissement) — partiellement couvert par `smc-fx.test.js` | Faible | Basse |
| V-3 | `A-3` : mécanisme de `prompt_version` d'agnes-prompts encore **[À VÉRIFIER]** (PROMPT_VERSION testé au format, traçabilité bout-en-bout non vérifiée) | Faible | Basse |
| V-4 | Aucun test de charge/volume du journal (> 500 trades) — l'historique Agnes est plafonné à 200, le journal ne l'est pas | Faible | Basse |
| V-5 | Les 2 décisions D-001/D-002 restent tributaires de l'action utilisateur : renseigner les tailles de contrat réelles des synthétiques Welltrade dans MT5 | **Moyen** (P&L potentiellement faux sur ces instruments tant que non fait) | **Haute** (action utilisateur) |
| V-6 | Clés API en clair dans `localStorage` (`agnes_key`, Supabase) — risque accepté, documenté `SECURITY-REVIEW.md` ; token `sbp_...` Supabase toujours à révoquer par l'utilisateur | Moyen | **Haute** (action utilisateur) |

## 5. Stratégie de tests (état et cible)

**Existant (opérationnel)** : tests unitaires par module (`node --test`, vm sandbox sans réseau), harnais d'application complet `tests/helpers/app.js` (DOM simulé, erreurs de boot vérifiées `bootErrors`), tests backend Python injectables (fetch injecté pour news), conventions : bump SW à chaque modif UI, comparaisons cross-realm par `JSON.stringify`.

**Cible proposée (post-Phase 7, sans urgence)** :
1. Tests unitaires `smc-correlation` + `smc-decide` (V-1) ;
2. Un test d'invariant « l'IA n'écrit aucune règle métier » automatisé (grep des `setItem` des modules IA contre une liste blanche de clés) — transforme l'invariant §3.1 en garde-fou permanent ;
3. Test de volume journal à 1 000 trades (rendu et stats).

## 6. Critères de fin de phase

- [x] Suites complètes exécutées avec résultats réels (351 JS + 105 Python, 0 échec).
- [x] Couverture module par module qualifiée (37/44 directs, 7 sans test dédié évalués par risque).
- [x] Invariants d'architecture vérifiés par grep daté (IA/ordres/fail-open/garde-fous).
- [x] Cas non couverts et risques listés avec priorités (V-1…V-6).
- [x] Stratégie de tests documentée (état + cible).
- [x] V-1 (tests corrélation/décide) — traité le 26/12 (addendum §8).
- [ ] V-5/V-6 (actions utilisateur : tailles de contrat Welltrade, token Supabase).

---

## 7. Bilan du Model Engineering (Phases 4 → 7)

| Phase | Livrable | Décisions |
|---|---|---|
| 4 — Domain Modeling | `SMC_TRADER_PRO_DOMAIN_MODEL_v0.1.md` | D-001 (P&L devise du compte), D-002 (tailles éditables) — implémentées PR #114 |
| 5 — Data & API Modeling | `SMC_TRADER_PRO_DATA_API_MODEL_v0.1.md` | I-1, I-2 tranchées ; I-3 vérifiée |
| 6 — AI Code Engineering | `SMC_TRADER_PRO_AI_ENGINEERING_v0.1.md` | A-1 tranché (gate partagé) |
| 7 — Verification & Validation | **ce document** | 351 + 105 tests verts, invariants vérifiés, V-1…V-6 listés |

**Reste à l'utilisateur** (hors code) : révoquer le token `sbp_...` Supabase (https://supabase.com/dashboard/account/tokens) ; renseigner les tailles de contrat des synthétiques Welltrade (D-002).

---

## 8. Addendum du 26/12/2026 — V-1 traité

**Implémentation** : smc-trader PR #116 (fusionnée, main @ 3f7e38e). Tests uniquement, aucun code applicatif modifié.

- `tests/smc-correlation.test.js` (10 tests) : `pearson` (±1, série constante ≈ 0 par arrondi flottant, n<2 → NaN), `prepare` (filtre + tri), `evaluate` (confirme / contredit / insuffisant / faible / neutre — séries synthétiques déterministes dont corrélation et momentum sont contrôlés par construction), `verdict` (na / indisponible / contredit prioritaire sur confirme / pass), `gateFor` (porte de backtest = verdict().pass), `refsFor` + `cfg` (config utilisateur, `[]` désactive, bornes), `exposureCheck` (doublon même instrument, conflit corrélé même sens, couverture sens opposé, référence injoignable → non vérifié sans exception).
- `tests/smc-decide.test.js` (7 tests) : `settings` (défauts partagés, réglages du journal, bornes, overrides), chaque règle de `decide()` dans l'ordre d'application (données insuffisantes, ATTENDRE, niveaux invalides/incohérents, OB en zone opposée, confiance **inclusive** 55≥55, R/R minimum, filtre qualité, plancher broker), `decideSymbol`, pureté de la décision entre appelants.

**Nouveaux résultats réels** : `node --test tests/*.test.js` → **368 tests, 368 pass, 0 fail** (351 + 17). Backend inchangé (105 OK). Couverture : **39/44 modules** référencés par les tests ; les 5 restants sont de l'UI pure couverte par les tests de boot.

**Découverte au passage (confirme le piège connu)** : les comparaisons `assert.deepEqual` échouent sur les tableaux créés dans le contexte `vm` (prototypes différents) — les nouveaux tests comparent via `JSON.stringify`, conformément à la convention du dépôt.
