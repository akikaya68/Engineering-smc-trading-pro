# SMC TRADER PRO — DATA & API MODEL v0.1

> Mission Model Engineering · Phase 5 — Data & API Modeling
> Date : 2026-12-26 · Périmètre : code source `main` à d2a6128 (PR #114 fusionnée)
> **Statut : contrats extraits du code réel, sourcés (fichier:ligne). Rien d'inventé ; les incertitudes sont marquées [À VÉRIFIER].**
> Prérequis : Domain Model v0.1 + `docs/DECISIONS.md` (D-001, D-002).

---

## 1. Carte des API externes

| # | Service | Transport / endpoint | Auth | Données entrantes | Données sortantes | Comportement en échec |
|---|---------|----------------------|------|-------------------|-------------------|----------------------|
| E1 | **Deriv** | WebSocket `wss://ws.derivws.com/websockets/v3?app_id=…` (index.html:880) | app_id public, sans compte | `{ticks_history|ticks, subscribe}` (index.html:814, 747) | bougies `{epoch,open,high,low,close}`, ticks | reconnexion, garde-fou anti rate-limit (index.html:756), fallback autres sources |
| E2 | **Pont Welltrade (VPS)** | HTTP `https://start-govpsfx…/api/health`, `/api/candles?symbol&tf&count`, `/api/news?limit&currencies&impact` (backend/server.py:46-80) | aucune (CORS allow-list origines) | paramètres d'URL | `{ok}`, bougies MT5, événements éco (cache 30 min côté pont) | erreurs explicites « URL du pont manquante » (index.html:939) ; news : pont → cache → direct → erreur honnête |
| E3 | **Twelve Data** | HTTPS `/time_series`, `/price`, `/api_usage?apikey=` (index.html:907, 912, 900) | clé utilisateur (`smc_td_key`) | symbole + TF + count | séries OHLC, prix | retour `null` silencieux |
| E4 | **tradecalc.site** | HTTPS POST `/api/calculate.php`, bootstrap instruments (index.html:2818, 2903) | aucune | `{account_currency, capital, risk_value, side, entry, stop_loss, take_profit?, instrument_id, lang}` | `{calculation:{status, result:{lot, real_risk, loss_currency, real_risk_pct, rr, lot_constraint, target_respected, fees_known…}}}` | exception → échec silencieux du calcul arrière-plan (`bgCalcForSignal` try/catch, index.html:2767) |
| E5 | **Telegram Bot** | HTTPS POST `api.telegram.org/bot<token>/<method>` (index.html:647) | token bot + chat_id (`smc_telegram`) | sendMessage, callbacks `smc_yes|no|pct|confirm…` | signaux, notifications de clôture/déplacement de stop, rapports 19h01/6h01 | toast d'erreur, aucune exécution sans validation |
| E6 | **Supabase** | HTTPS PostgREST via `supabase-js` | JWT utilisateur (`smc_cloud`) | voir §4 | tables `trades`, `signals`, `analysis_history`, `learner_findings`, `device_settings` | `console.warn` + toast ; localStorage reste la copie de travail |
| E7 | **Frankfurter (BCE)** | HTTPS `/latest?from=EUR` (smc-fx.js) | aucune | — | `{date, rates{…}}` cache 24 h | fallback **taux 1 explicite + avertissement** (D-001) |
| E8 | **faireconomy (calendrier éco)** | HTTPS `nfs.faireconomy.media/ff_calendar_thisweek.json` (smc-news.js:78) | aucune | — | événements économiques | **pas de CORS** → accessible seulement via le pont E2 (relais obligatoire) |
| E9 | **OneSignal** | SDK CDN v16 (index.html:10) | app_id public | — | push notifications | silencieux |

**[CONFIRMÉ]** : aucune clé secrète en dur dans le code — token Supabase (le `sbp_...` à révoquer, rappel récurrent), clé Twelve Data, token Telegram et URL du pont sont des réglages utilisateur stockés localement, exportés uniquement via `CONFIG_KEYS` côté fichier local.

---

## 2. Contrats d'objets échangés (interfaces réelles)

### 2.1 `Signal` (objet le plus échangé)

```
{ sym, signal:'ACHAT'|'VENTE', en, sl, tp, conf, rr:'1:x.xx', rrNum:number, source }
```
- émis par : analyse (index.html:1167), scan/cascade (`SMC_CASCADE.run`)
- enrichi par : `SMC_CORRELATION` → `+correlation {status, pass, label, refs[], expo[]}` (smc-correlation.js:467-477)
- consommé par : Telegram (`tgSendSignal`), journal (`sigToJournal` → `recordFromSignal`), cloud (`cloudSignal`), RiskGuard (bloque en amont)
- **dédoublement de chemins confirmé** : smc-correlation.js **enveloppe** `window.sigToJournal` (décorateur, smc-correlation.js:443) — l'appelant ne sait pas que le filtre de corrélation s'exécute. *[IMPLICITE, accepté]*

### 2.2 `Trade` → vers Supabase

```
ligne = { user_id, id:String(t.id), data:<Trade complet>, updated_at:ISO }
upsert onConflict:'user_id,id' — table trades
```
Deux chemins d'écriture **[CONFIRMÉ, duplication]** :
1. `cloudTradesPush` — push automatique debouncé 4 s à chaque changement (index.html:2123-2130) + `cloudTradesPull` (« le cloud fait foi », index.html:2132-2144) ;
2. `SMC_STORE` (smc-store.js:73) — pont manuel « Phase 3/4 » même table, même forme de ligne.
→ Même contrat, deux implémentations. *Risque : divergence de comportement (ex. merge) — à unifier en Phase 6/7.* [À DÉCIDER]

### 2.3 `SizingResult` (`SMC_SIZING.size`)

```
{ ok, lots, riskAmount, riskPerLot, rr, lossAtSl, valueAtEntry, reasons[], warns[], fx?{from,to,rate,available,reason} }
```
Consommateurs : formulaire (`updateSize`/`saveForm`), tradecalc parallèle (`bgCalcForSignal`) — **deux moteurs de sizing coexistent** [CONFIRMÉ] : local (SMC_SIZING, décisions D-001/D-002) et distant (tradecalc.site E4). Le calculateur onglet (retiré de la nav) et le sizing du formulaire ne partagent **aucun contrat** — structures de résultat différentes (`r.lot`/`real_risk` vs `lots`/`lossAtSl`). [À DÉCIDER : unifier ou assumer]

### 2.4 `RiskGuardVerdict` (`SMC_RISKGUARD.audit`)

`{ok, blocks:[{code:'drawdown_halt'|'drawdown_total'|'daily_loss'|'max_trades'|'correlated', why}]}` — bloquant pour l'**envoi** de signaux, jamais pour des positions ouvertes.

### 2.5 Objets IA locale (Learning)

- `Evidence` : `{v:1, n, hyp:{id:{n,tp,sl,be,other}}, seen[], out}` (local-learner.js)
- `Instinct` : `{id:'inst:kind:key', kind, key, n, wins, losses, be, sumR, trigger, action, confidence}` (local-instincts.js)
- **Duplication confirmée** : le bucketing confiance (`<60/60-69/70-79/80+`) et R/R (`<1.5/1.5-3/≥3`) est réécrit à l'identique dans `local-learner.js` et `local-instincts.js`. [À DÉCIDER : factoriser]

### 2.6 `Candle` — 3 sources, 1 contrat

`{time|epoch, open, high, low, close}` normalisé à l'entrée (index.html:817, smc-track.js:169). Sélection de source : `settingsSource()` (index.html:949) — `mix` (Deriv+pont), `deriv`, `welltrade`, `twelvedata`. **[CONFIRMÉ]** : les backtests marquent leurs trades `backtest:true` pour ne jamais polluer l'évidence réelle (local-learner.js, smc-track.js).

---

## 3. API internes (modules `window.SMC_*` / `AGNES_*` / `LOCAL_*`)

Inventaire complet confirmé (26 modules à garde anti double-chargement) :

| Rôle | Module → contrat principal |
|---|---|
| Données | `SMC_STORE {save,restore,snapshot,…}`, `SMC_BACKUP`, `SMC_DATASET {freeze,load,exportJSON,…}`, `SMC_FX {rate,convert,refresh}` |
| Marché | `SMC_LEVELS {buildLevels}`, `SMC_PIVOTS {compute,nearest}`, `SMC_STRENGTH {rsi,stoch,adx,scan}`, `SMC_NEWS {loadEvents,upcoming}`, `SMC_MTF_BG {confluenceFor}` |
| Décision | `SMC_DECIDE {decide}`, `SMC_CASCADE {run,dedupeSignals}`, `SMC_WF {run,buildFolds}`, `SMC_TM {run,verdictLabel}`, `SMC_WF_REPORT {summarize}` |
| Risque/journal | `SMC_SIZING {size}`, `SMC_RISKGUARD {audit}`, `SMC_CHECKLIST {gate}`, `SMC_COSTS {applyToTrade}`, `SMC_JOURNAL_REPORT {buildReport}`, `LOCAL_LEARNER {analyze,learnFromTrade,council}`, `LOCAL_INSTINCTS {learnFromTrades,apply}` |
| IA | `AGNES_CONFIG`, `AGNES_CLIENT {callChat}`, `AGNES_ENGINE {auditSignal,verdictAllows}`, `AGNES_SCHEMAS {validateAnalysis}`, `AGNES_COACH`, `AGNES_PERF`, `AGNES_WORKBENCH`, `AGNES_UI`, `AGNES_VISION` |
| Système | `SMC_CONFIG {collect,apply}`, `SMC_AUTODL`, `SMC_PHOTO`, `SMC_TRACK {trackAll,recordFromSignal}` |

**[CONFIRMÉ]** : contrats informels (JavaScript), mais stables — chaque module documente son API en en-tête et la test harness verrouille les points d'entrée critiques (342 tests).

---

## 4. Flux confirmés (séquences)

### 4.1 Signal validé → journal → cloud

```mermaid
sequenceDiagram
    participant M as Moteur (analyse/scan)
    participant RG as SMC_RISKGUARD
    participant C as SMC_CORRELATION (décorateur)
    participant T as Telegram
    participant U as Utilisateur (téléphone)
    participant J as Journal (smc_trades)
    participant S as SMC_SIZING + SMC_FX
    participant SB as Supabase

    M->>RG: audit(signal)
    RG-->>M: verdict (bloque ou passe)
    M->>C: sigToJournal(signal, source)
    C->>C: liveVerdict corrélation + exposition
    C->>T: tgSendSignal (stage=pending, exp 20 min)
    T->>U: message + boutons OUI/NON
    U->>T: OUI + saisie du risque
    T->>J: recordFromSignal → status='pending'
    J->>S: size() — conversion devise du compte (D-001)
    J->>SB: cloudTradesPush (debounce 4 s, upsert)
    Note over U,J: Aucun ordre MT5 automatique — saisie manuelle sur MT5 (mtOrder=true exclus du suivi)
```

### 4.2 Bougies multi-sources

```mermaid
sequenceDiagram
    participant App as App (analyse/suivi)
    participant Sel as settingsSource()
    participant D as Deriv WS
    participant P as Pont /api/candles
    participant TD as Twelve Data

    App->>Sel: source active (mix/deriv/welltrade/twelvedata)
    alt deriv|mix
        App->>D: ticks_history (garde-fou rate-limit)
    else welltrade|mix
        App->>P: GET /api/candles?symbol&tf&count
    else twelvedata
        App->>TD: /time_series?symbol&interval&apikey
    end
    Note over App: normalisation unique {time,open,high,low,close} — même contrat pour toute la suite
```

### 4.3 Apprentissage (trade clôturé)

```mermaid
sequenceDiagram
    participant CT as closeTrade/syncPrices
    participant J as smc_trades
    participant LL as LOCAL_LEARNER
    participant LI as LOCAL_INSTINCTS
    participant SB as Supabase

    CT->>J: status='closed', result, pnl (devise du compte, D-001)
    CT->>LL: learnFromTrade(t) — backtests exclus, seen[] anti-doublon
    CT->>LI: learnFromTrades(all) — confiance Laplace recalculée
    LL->>LL: milestone tous les 100 trades réels (z-test)
    J-->>SB: upsert (cloud fait foi au pull)
```

---

## 5. Incohérences et données manquantes (constats)

| # | Constat | Gravité | Statut |
|---|---------|---------|--------|
| I-1 | Deux chemins d'écriture Supabase `trades` (auto `cloudTradesPush` vs manuel `SMC_STORE`) — même contrat, deux codes | Moyenne | [À DÉCIDER : fusionner] |
| I-2 | Deux moteurs de sizing (SMC_SIZING local vs tradecalc.site distant) avec des contrats de résultat incompatibles | Moyenne | [À DÉCIDER] |
| I-3 | Le calculateur n'offre que USD/EUR/GBP (`cal-cur`, index.html:524) alors que `SMC_FX.accountCurrency()` couvre 24 devises depuis D-001 — `bgCalcForSignal` peut envoyer une devise hors du périmètre confirmé de tradecalc | Moyenne | **[À VÉRIFIER]** : devises réellement acceptées par tradecalc.site |
| I-4 | Bucketing confiance/R-R dupliqué dans local-learner et local-instincts | Faible | [À DÉCIDER : factoriser] |
| I-5 | `smc_trades` n'a pas de champ de version de schéma (contrairement à `smc_local_instincts {v:1}` et à la sauvegarde `SMC_STORE {version:1}`) | Faible | [À DÉCIDER] |
| I-6 | `cloudTradesPull` : « le cloud fait foi » — un pull écrase le local sans fusion champ à champ (merge par id uniquement) ; risque de perte si push debouncé non parti | Faible (debounce 4 s) | [À VÉRIFIER] en usage réel |
| I-7 | Corrélation : décorateur transparent sur `sigToJournal` — traçabilité du filtre invisible pour l'appelant | Faible (journalisé via SMC_JOURNAL.add) | accepté, documenté |
| I-8 | Pas de contrat formel (schema validation) sur les objets échangés entre modules — tout repose sur les tests | Faible | recommandation §6 |

---

## 6. Recommandations (compatibles avec l'existant, aucune appliquée)

1. **R-1** : documenter un `docs/DATA_CONTRACTS.md` unique (ce document en est l'ébauche) et y référer depuis les en-têtes de modules — coût faible, gain de traçabilité fort.
2. **R-2** : fusionner I-1 en gardant `cloudTradesPush` comme seul chemin (SMC_STORE réutilise la même fonction) — modification progressive, tests existants comme filet.
3. **R-3** : trancher I-2 : soit le sizing local devient la seule source (tradecalc conservé pour le calculateur avancé), soit un adaptateur normalise les deux résultats.
4. **R-4** : vérifier I-3 (devises tradecalc) avant tout élargissement du sélecteur ; sinon restreindre `bgCalcForSignal` aux devises confirmées.
5. **R-5** : factoriser les buckets (I-4) dans un micro-module partagé — opportuniste, pas urgent.
6. **R-6** : ajouter `schema:1` aux trades (I-5) lors d'une prochaine évolution majeure du journal, pas avant.

---

## 7. Critères de fin de phase

- [x] Carte des 9 API externes avec auth, flux et comportement d'échec
- [x] Contrats des 6 objets échangés principaux, sourcés
- [x] Inventaire des 26 modules internes et de leurs contrats
- [x] 3 diagrammes de séquence confirmés (signal→journal→cloud, bougies, apprentissage)
- [x] 8 incohérences/données manquantes qualifiées (I-1…I-8)
- [x] 6 recommandations progressives
- [ ] **Décisions utilisateur attendues : I-1 (fusion chemins cloud) et I-2 (unifier les sizings)** — I-3 reste [À VÉRIFIER] côté tradecalc.site

---

*Document généré sans modification du code source. Source : dépôt `akikaya68/smc-trader` @ d2a6128.*
