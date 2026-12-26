# SMC TRADER PRO — DOSSIER DE CONCEPTION v2.0 (PHASE 2)

**Date** : 26/12/2026 · **Statut** : proposition — **attend la validation Phase 3 de l'utilisateur avant tout développement**.
**Base** : CDC v2.0 (D-008) + audit architectural Phase 1 (`smc-trader/docs/AUDIT-ARCHI-v2.0-PHASE1.md`).
**Cadre** : lecture seule jusqu'à validation — ce document ne modifie aucun code.

---

## 1. Architecture cible

### 1.1 Vue d'ensemble

```mermaid
flowchart TB
    subgraph BACKEND["Backend pont VPS (server.py — relais unique, clés côté serveur)"]
        ING["Data Ingestion Engine<br/>news.py (existant) + fundamental.py + sentiment.py"]
        DQ["Data Quality Engine<br/>staleness + INSUFFICIENT_DATA"]
        FRED["FRED / BLS / ECB / CFTC"]
        ING --> FRED
        ING --> DQ
    end
    subgraph FRONTEND["Frontend PWA (index.html + modules IIFE smc-*.js)"]
        FIE["FIE · smc-fundamental.js<br/>Fundamental Bias Engine"]
        MSIE["MSIE · smc-sentiment.js<br/>5 scores + Market Confidence"]
        SMC["SMC Analysis Engine<br/>existant — INCHANGÉ"]
        CONFL["smc-confluence.js<br/>matrice + divergences"]
        FDEV["Final Decision Engine v2<br/>wrapper statuts autour de SMC_DECIDE"]
        RG["RiskGuard · existant — PRIORITAIRE"]
        HUM["Validation humaine → MT5 manuel"]
        FIE --> CONFL
        MSIE --> CONFL
        SMC --> CONFL
        CONFL --> FDEV
        FDEV --> RG
        RG --> HUM
        ING -.->|/api/fundamental| FIE
        ING -.->|/api/sentiment| MSIE
    end
```

### 1.2 Flux de décision (séquence)

```mermaid
sequenceDiagram
    participant A as Analyse (3 onglets)
    participant D as SMC_DECIDE (existant)
    participant C as smc-confluence.js
    participant F as FIE (bias)
    participant S as MSIE (sentiment)
    participant R as RiskGuard (existant)
    participant U as Utilisateur
    A->>D: decide() règles existantes
    D-->>C: {ok, reason, levels, rr}
    C->>F: bias(instrument)
    C->>S: sentiment(instrument)
    C-->>C: matrice + détection dépendances
    C-->>D: statut v2 (wrapper, règles intactes)
    D->>R: riskPreCheck (AVANT tout appel IA/notification)
    R-->>U: signal validé → décision humaine
```

**Règle d'or** : le moteur SMC et le RiskGuard restent exactement ce qu'ils sont. La confluence et les statuts s'ajoutent **par wrapper externe** (`smc-decide-v2.js` lit la sortie de `SMC_DECIDE`, ne la modifie jamais) — directive 3 du CDC.

## 2. Modèles de données (objets échangés, validés par tests)

### 2.1 FundamentalBias (sortie FIE)
```json
{ "instrument": "XAUUSD", "bias": "BULLISH|BEARISH|NEUTRAL|CONFLICTING|INSUFFICIENT_DATA",
  "score": 62, "confidence": 55, "horizon": "short|mid|long",
  "bull": [{"factor":"taux réels en baisse","source":"FRED:DFII10","weight":2,"ts":"..."}],
  "bear": [], "neutral": [], "watch": ["NFP vendredi 14:30"],
  "validUntil": "2026-12-27T00:00:00Z", "sources": ["FRED","ECB"] }
```
Champs obligatoires par donnée (§17 CDC) : source, indicateur, valeur, unité, date de référence, date de publication, date de collecte, statut de validation.

### 2.2 SentimentReport (sortie MSIE) — 5 scores distincts, jamais fusionnés
```json
{ "instrument": "EURUSD", "sentimentScore": -12, "riskAppetite": "RISK_OFF",
  "positioningScore": { "direction": "short", "intensity": 0.4, "source": "CFTC", "asOf": "..." },
  "extremesScore": 0.2, "reliability": { "score": 0.5, "reasons": ["COT décalé 3 jours","AAII absent"] },
  "classification": "BEARISH|MIXED|...|INSUFFICIENT_DATA",
  "confidence": { "market": 0.4, "data": 0.5, "interpretation": 0.45 },
  "explanation": "..." }
```
⚠️ Les trois confiances (marché / données / interprétation) sont séparées — directive 8 du CDC.

### 2.3 ConfluenceResult
```json
{ "instrument": "EURUSD", "matrix": {"fundamental":"BULLISH","sentiment":"BEARISH","smc":"BULLISH"},
  "label": "Divergence sentimentale", "divergences": [{"engines":["MSIE"],"horizon":"short"}],
  "correlatedSources": [["FRED:DGS10","ECB:FM"]], "recommendation": "WAIT_CONFIRMATION" }
```

### 2.4 DecisionRecord (statuts §20 CDC)
```json
{ "ts": "...", "instrument": "EURUSD", "status": "APPROVED_FOR_REVIEW|WAIT_CONFIRMATION|HOLD|BLOCKED|REJECTED|INSUFFICIENT_DATA",
  "direction": "ACHAT|VENTE|null", "confluence": "…", "justification": ["…"],
  "contradictions": ["…"], "validationConditions": ["…"], "invalidationConditions": ["…"],
  "decisionConfidence": 60, "risk": {"riskguard": "PASS|REFUSE:<raison>"},
  "human": {"approved": null, "ts": null}, "engineVersions": {"smc":"…","fie":"…","msie":"…"} }
```
Persisté dans le journal existant (localStorage, même convention) — reproductible via `engineVersions` (§24 CDC). APPROVED_FOR_REVIEW ≠ exécution.

## 3. Sources de données — évaluation vérifiée (26/12/2026, recherche web)

| Source | Couverture CDC | Clé | Quota vérifié | Fréquence | Statut |
|---|---|---|---|---|---|
| **FRED** (fred.stlouisfed.org) | Taux directeurs, CPI/PCE, chômage, **rendements 2y/10y + courbe (DGS2, DGS10, T10Y2Y)**, **VIX (VIXCLS)** | gratuite | ~120 req/min (HTTP 429 au-delà) | variable (quotidien/mensuel) | ✅ **Retenue — socle FIE** |
| **BLS API v2** | NFP, chômage, CPI détaillé, salaires | gratuite (email) | 500 requêtes/jour, 25 séries/requête, 20 ans/requête | mensuel | ✅ Retenue (complément FRED) |
| **ECB Data Portal** | BCE, HICP, taux EUR, change de référence | **aucune** | gratuit, limites de débit publiées, pas de contrat | quotidien/jours ouvrés | ✅ Retenue (zone EUR) |
| **CFTC COT** (publicreporting.cftc.gov, Socrata) | Positionnement (piliers 9.2) | **aucune** | public, téléchargeables JSON/CSV | **hebdomadaire** (mardi de référence, publication vendredi) | ✅ Retenue — avec décalage ≥ 3 jours documenté |
| Calendrier existant (factconomy via pont) | Publications imminentes (§21) | — | déjà en place (cache 30 min) | temps réel | ✅ Déjà intégré |
| CBOE VIX officiel | Volatilité | — | CSV public, données différées | quotidien | ⚠️ Fallback : FRED `VIXCLS` préféré (une seule clé) |
| AAII Sentiment | Sentiment enquêtes | **pas d'API officielle gratuite** | — | hebdo | ❌ **Non retenu en v2.0.0** → `INSUFFICIENT_DATA` sur ce pilier (directive 4 : ne pas inventer) |
| GDELT / NLP médiatique | Pilier 9.6 | gratuite | volumineux, à qualifier | 15 min | ⏸️ Reporté post-v2.0.0 (phase ultérieure) |
| EIA / BEA / World Bank / Finnhub | Matières premières, PIB | mixte | quotas à qualifier précisément | variable | ⏸️ Phase 4.2 — retenus en réserve, pas dans le premier lot |

**Principe de sobriété** : le premier lot (FRED + BLS + ECB + CFTC + calendrier existant) couvre les piliers 6.1, 6.2, 6.3 (différentiels de taux), 6.6, 9.1 (VIX via FRED), 9.2 (COT), 9.4 partiel (volumes via candles existantes) — **une seule clé à obtenir par l'utilisateur (FRED ; BLS optionnelle)**, tout le reste sans clé. Clé uniquement en variable d'environnement du pont VPS (directive 6).

## 4. Contrats API (backend — même patron que `/api/news` : GET, CORS allowlist, fetch injectable, cache TTL)

| Endpoint | Sortie | Cache TTL | Degrade |
|---|---|---|---|
| `GET /api/fundamental?symbol=XAUUSD` | `FundamentalBias` | 1 h (séries lentes) | `INSUFFICIENT_DATA` + raison nommée |
| `GET /api/sentiment?symbol=EURUSD` | `SentimentReport` | 6 h (COT hebdo) | `INSUFFICIENT_DATA` + raisons par pilier |
| `GET /api/confluence?symbol=…` | `ConfluenceResult` | à la demande | toujours rendu avec divergences explicites |
| `GET /api/decision?symbol=…` | `DecisionRecord` | — | statut `INSUFFICIENT_DATA` |
| `GET /api/health` (existant) | étendu : fraîcheur par source | — | — |

Chaque réponse embarque : `source`, `asOf`, `stale: true|false`, `reason` en cas d'insuffisance. **Aucune valeur fictive, aucune estimation non identifiée** (§18 CDC). Le frontend dégrade en `INSUFFICIENT_DATA` quand `stale` — jamais de biais calculé sur donnée périmée silencieusement.

## 5. Matrice de compatibilité (ce qui change / ne change pas)

| Module existant | Impact v2.0 | Justification |
|---|---|---|
| `smc-decide.js` | **Aucune modification** | règles validées (directive 3) — wrapper `smc-decide-v2.js` à côté |
| `smc-riskguard.js`, `smc-sizing.js` | Aucun | priorité absolue, déjà avant l'IA (M4) |
| `smc-correlation.js` | Aucun | branché en entrée du FDEV (déjà le cas) |
| `agnes-engine.js` | Aucun | Agnes reste explication/audit, jamais décisionnaire ; quota déjà protégé |
| `backend/server.py` | **Extension additive** | nouveaux endpoints via le même patron `make_handler(..., fundamental=None, sentiment=None)` injectable/testé |
| `index.html` | Ajouts uniquement | nouvelles cartes/onglets vues 1, 2, 4, 5 + bump SW |
| Tests (366 JS + 105 backend) | Base de non-régression | + tests par nouveau module (convention établie) ; CI verte obligatoire |
| Supabase | Optionnel inchangé | tout fonctionne hors ligne (local d'abord) |

## 6. Gestion des erreurs et résilience

1. **Par source** : timeout, HTTP 429 (FRED) → cache périmé servi avec `stale:true`, jamais d'échec silencieux.
2. **Par pilier** : source absente (ex. AAII) → pilier `INSUFFICIENT_DATA`, les autres piliers continuent — le biais global reste calculable mais sa `confidence` baisse (formule documentée et testée).
3. **Anti double comptage** (§14 CDC) : table de dépendances déclarée (`FRED:DGS10` ↔ `ECB:FM` taux EUR ↔ même facteur macro) — les sources corrélées comptent pour **un** facteur dans le score.
4. **Horloges** : tout horodatage UTC ; publication vs référence distinctes (directive §6.2 : ne jamais confondre prévision et publié — le calendrier existant fournit les deux champs).
5. **Anti look-ahead** (§27) : validation historique par date de **publication**, jamais par date de référence.

## 7. Plan de développement (Phases 4-7 du CDC) — ordre proposé

| Lot | Contenu | Livrable |
|---|---|---|
| 4.1 | `backend/fundamental.py` (FRED+ECB+BLS, cache, fetch injectable) + `/api/fundamental` + tests | FIE socle |
| 4.2 | `backend/sentiment.py` (CFTC + VIX FRED, volumes via candles) + `/api/sentiment` + tests | MSIE socle |
| 4.3 | `smc-fundamental.js` (bias, horizon, facteurs) + vue 1 | FIE UI |
| 4.4 | `smc-sentiment.js` (5 scores + Market Confidence) + vue 2 | MSIE UI |
| 5.1 | `smc-confluence.js` (matrice, divergences, dépendances) + vue 4 | Confluence |
| 5.2 | `smc-decide-v2.js` (statuts §20, wrapper) + vue 5 Decision Center + journalisation DecisionRecord | FDEV v2 |
| 6 | Suite complète + non-régression + tests API/qualité/fraîcheur/divergence | Rapport de tests |
| 7 | **Mode observation** : les moteurs affichent leurs résultats sans modifier les signaux pendant ≥ 2 semaines ; comparaison signal v1 vs verdict v2 ; activation uniquement sur décision de l'utilisateur | Activation contrôlée |

Une PR par lot, merge après CI verte, bump SW à chaque toucher UI — convention établie.

## 8. Critères de validation de la Phase 3 (décision utilisateur)

- [ ] Sources du premier lot approuvées (FRED, BLS, ECB, CFTC ; AAII/GDELT reportés).
- [ ] Obtenir une clé FRED gratuite (https://fred.stlouisfed.org/docs/api/api_key.html) — **action utilisateur, 2 minutes** ; clé en variable d'environnement du pont VPS.
- [ ] Modèles de données (§2) et statuts (§20 CDC) approuvés.
- [ ] Ordre des lots (§7) approuvé, en particulier le **mode observation en Phase 7** (rien ne modifiera les signaux sans validation).
- [ ] Décision sur `api_bot.py` : inexistant dans le dépôt — le retirer du CDC ou le documenter comme composant VPS hors git.

---

*Dossier de conception réalisé le 26/12/2026 en lecture seule. Quotas et conditions vérifiés par recherche web le 26/12/2026 (FRED 120 req/min ; BLS v2 500 req/jour ; CFTC hebdomadaire sans clé ; ECB sans clé). Tout chiffre non vérifié est marqué [À VÉRIFIER] — Aucun code modifié.*
