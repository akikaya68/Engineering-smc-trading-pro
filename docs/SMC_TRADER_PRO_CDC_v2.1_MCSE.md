# SMC TRADER PRO — CAHIER DES CHARGES v2.1 (avenant)

## MCSE : Market Confidence & Scoring Engine + Écosystème de données

**Date** : 26/12/2026 · **Statut** : adopté en complément du CDC v2.0 (D-008), sans remplacer aucun moteur existant. Références : CDC v2.0 (Parties III-V, VIII), D-009 (sources), D-011 (re-audit).

---

## PARTIE A — ÉCOSYSTÈME DE DONNÉES : état réel et vagues d'intégration

### A.1 Tableau de correspondance avec D-009 (sources déjà tranchées)

| Source | Usage proposé | Statut dans SMC TRADER PRO |
|---|---|---|
| **FRED** | Macro, taux, obligations, VIX (VIXCLS) | ✅ **Intégré** (`backend/fundamental.py` + `backend/sentiment.py`, clé à poser sur le VPS — F2/D-011) |
| **ECB** | Taux BCE, change EUR | ✅ **Intégré** (7 devises, sans clé) |
| **CFTC COT** | Positionnement | ✅ **Intégré** (`backend/sentiment.py`, 9 instruments, percentile ~60 rapports) |
| **Calendrier éco** | Événements, High < 2 h | ✅ **Intégré** (relais pont, cache 30 min — PR #106) |
| **BLS** | CPI, emploi, NFP | 🔜 **Vague 1** (clé gratuite, 500 req/jour v2 — quota vérifié D-009) |
| **EIA** | Stocks pétroliers, énergie | 🔜 **Vague 2** (clé gratuite) — utile pour WTI/Brent et biais or-énergie |
| **World Bank** | PIB mondial, dette | 🔜 **Vague 2** (sans clé) |
| **GDELT** | Géopolitique, ton médiatique | 🔜 **Vague 2** (sans clé, limites techniques — reporté D-009) |
| **Finnhub** | Actualités financières | 🔜 **Vague 2** (freemium) |
| **CBOE** | VIX | ⚠️ Couvert via FRED `VIXCLS` (choix D-009) — pas d'intégration directe |
| **AAII** | Sentiment investisseurs | ❌ Pas d'API officielle → pilier `INSUFFICIENT_DATA` (décision D-009, inchangée) |
| **Alpha Vantage** | Forex, indicateurs | ❌ **Non retenu** : quotas très restrictifs, redondant avec MT5/Deriv/Twelve Data |
| **Twelve Data** | Prix, historiques | ✅ Déjà utilisé par l'app (candles) |
| **MT5 / Deriv** | Prix réellement négociables | ✅ Référence prix (pont Welltrade + Deriv) — inchangé |

### A.2 Sources NON retenues en l'état (à auditer avant toute intégration)

| Source | Raison |
|---|---|
| **Xoomar** | Provenance des données non vérifiée (agrégateur non officiel) ; conformité directive 4 (« ne pas inventer des données ») : **audit de provenance requis avant intégration** |
| **FXMacroData** | Offre gratuite limitée à l'USD (~100 req/jour), autres devises payantes ; fiabilité et provenance à auditer — calendrier éco déjà couvert par le pont |
| **TradingView** | Widgets ≠ API de données backend ; pas d'intégration backend prévue |

### A.3 Limites rappelées (déjà documentées, à conserver)

1. Le COT couvre les marchés à terme CFTC, pas le spot Forex direct.
2. Le VIX (FRED VIXCLS) mesure les options S&P 500 — interprétation prudente (CDC v2.0 §9.1).
3. Les indices synthétiques Deriv ne s'analysent pas comme des indices boursiers classiques.

---

## PARTIE B — MCSE : MARKET CONFIDENCE & SCORING ENGINE

### B.1 Principe

Module autonome qui calcule **cinq échelles 0-100 distinctes**, sans jamais les fusionner en un indicateur opaque (CDC v2.0 §10), et qui **n'autorise ni ne déclenche rien** : il alimente le Confluence et le Decision Center en affichage.

### B.2 Les cinq échelles — correspondance avec l'existant

| Échelle | Définition | État actuel | Travail v2.1 |
|---|---|---|---|
| **MCS** — Market Confidence Scale | Conviction collective observable + direction (Bullish/Bearish/Neutral/Conflicting) | Partiel : régime VIX + percentile COT (smc-sentiment.js) — pas de score 0-100 | **Nouveau** : score calculé (VIX pondéré, percentile COT, extrêmes), direction et intensité |
| **MSS** — Market Sentiment Scale | Optimisme/pessimisme | ✅ Existe (classify → BULLISH/BEARISH/MIXED/...) | Afficher le score sous-jacent |
| **DCS** — Data Coherence Scale | Cohérence FIE × MSIE × SMC | Partiel : confluence/divergence (smc-confluence.js) — pas de score 0-100 | **Nouveau** : 100 = confluence totale, pénalités par divergence et source partagée |
| **DQS** — Data Quality Scale | Qualité/fraîcheur des données | Partiel : statuts `INSUFFICIENT_DATA` + cache stale-aware (backend) — pas de score | **Nouveau** : score agrégé (fraîcheur, complétude, provenance) retourné par le backend |
| **SCS** — Signal Confidence Score | Solidité du signal final | ✅ Existe en partie : `decisionConfidence` 0-100 (smc-decide-v2.js confidenceOf) | **Nouveau** : table de seuils explicite (B.3) en affichage — la logique de statuts reste celle du CDC §20 |

### B.3 Table de seuils SCS (affichage indicatif)

| SCS | Niveau | Lecture indicative |
|---|---|---|
| 0–19 | Très faible | REJECTED |
| 20–39 | Faible | HOLD |
| 40–59 | Modéré | WAIT_CONFIRMATION |
| 60–100 | Élevé | APPROVED_FOR_REVIEW (possible) |

**Règle de priorité inchangée** : RiskGuard (BLOCKED) > INSUFFICIENT_DATA > HOLD > statut dérivé du score. La table B.3 ne remplace jamais `statusOf` (CDC §20) ; elle ajoute une lecture pédagogique du score dans le Decision Center. Un SCS de 85 peut être bloqué (risque ou données) — cas explicite.

### B.4 Règles non négociables (héritées + nouvelles)

1. Aucun score n'est une **probabilité de réussite** tant qu'il n'a pas été calibré et validé statistiquement sur l'historique des décisions (`smc_decisions_v2`) — directive « ne pas inventer des performances ».
2. MCS ≠ direction du prix ; MCS ≠ fiabilité du signal (CDC §12 — trois notions distinctes).
3. MCSE n'contourne jamais le RiskGuard, ne modifie jamais une stratégie validée, ne déclenche jamais d'ordre.
4. Chaque score est accompagné de ses facteurs contributifs et de son horodatage (auditabilité).
5. INSUFFICIENT_DATA reste un statut honnête : jamais de valeur fictive pour « remplir » une échelle.

### B.5 Phasage v2.1 (lots additifs, après observation Phase 7 ou en parallèle sans toucher aux règles)

- **Lot 1 — DQS + MCS** : extension `backend/fundamental.py`/`sentiment.py` (champ `quality` : fraîcheur/staleness → 0-100) + `smc-sentiment.js` (score MCS + direction affiché dans la carte MSIE). Tests unitaires dédiés.
- **Lot 2 — DCS 0-100 + table SCS** : extension `smc-confluence.js` (score DCS) et `smc-decide-v2.js` (affichage de la table B.3 sous le score existant). Aucune modification de `statusOf`.
- **Lot 3 (optionnel, vague 2 sources)** : BLS puis EIA/World Bank/GDELT selon D-009.

### B.6 Livrables

1. Ce présent avenant (validation architecturale).
2. Par lot : code + tests + rapport de non-régression (suite 392 JS / 129 Python doit rester verte).
3. Calibration des seuils : rapport statistique sur le journal `smc_decisions_v2` après ≥ 2 semaines d'observation — **préalable** à toute interprétation probabiliste des scores.

---

*Fin de l'avenant v2.1. Tout ce qui est marqué ✅ existe et n'est pas modifié ; tout ce qui est 🔜 est planifié, rien n'est inventé.*
