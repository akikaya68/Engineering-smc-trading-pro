# Registre des décisions — SMC Trader Pro

Chaque décision issue du Model Engineering est numérotée, datée, justifiée par un constat technique, et tracée vers son implémentation (PR du dépôt source).

---

## D-001 — P&L du journal en devise du compte

- **Date** : 2026-12-26
- **Constat** (Domain Model v0.1 §5.1) : `pnlOf()` calculait le P&L dans la devise **cotée** de l'instrument (différence de prix × taille × contractSize) mais le champ s'appelait `dollars` et l'affichage forçait « € ». Pour un XAU/USD (coté USD) sur un compte en EUR, ni le nom ni l'affichage n'étaient exacts.
- **Décision** : convertir le P&L **dans la devise du compte** (taux BCE via `SMC_FX`, cache 24 h, fallback taux 1 + avertissement explicite) ; conserver le champ de stockage `dollars` pour compatibilité avec le journal existant et les lignes Supabase ; tracer la devise réelle dans `pnl.currency` ; `fmtMoney()` affiche la devise du compte.
- **Implémentation** : smc-trader PR #114 (fusionnée) · tests `tests/phase4-decisions.test.js`
- **Limite assumée** : les P&L historiques clôturés avant cette correction restent dans l'ancienne base (non re-convertis).

## D-002 — Tailles de contrat éditables par instrument

- **Date** : 2026-12-26
- **Constat** (Domain Model v0.1 §5.5) : `contractSize()` retournait 1 par défaut pour indices/synthétiques (« à vérifier chez ton broker ») — P&L potentiellement faux sur ces instruments.
- **Décision** : table locale éditable `smc_contract_sizes` (JSON `SYMBOLE=valeur`), **prioritaire** sur les défauts ; interface « 📐 Tailles de contrat (avancé) » dans le formulaire ; toute ligne invalide annule la sauvegarde entière (pas de sauvegarde partielle silencieuse).
- **Implémentation** : smc-trader PR #114 (fusionnée) · tests `tests/phase4-decisions.test.js`
- **Action utilisateur restante** : renseigner les tailles réelles des instruments synthétiques Welltrade depuis MT5 (specification du broker).

## D-003 — L'analyse manuelle est aussi auditée par Agnes (A-1)

- **Date** : 2026-12-26
- **Constat** (AI Engineering v0.1 §4, finding A-1) : `AGNES_ENGINE` n'était branché que sur le flux cascade (`smc-cascade.js:172-186`) et le journal (`wrapSigToJournal`). L'envoi Telegram d'une analyse manuelle (bouton `tg-an`, index.html:3161) partait **sans second avis**.
- **Décision** : nouveau gate partagé `AGNES_ENGINE.gateSend(s, ctx, source)` ; le bouton `tg-an` l'appelle **avant** `tgSendSignal`. Sémantique inchangée : fail-open §6 (sans clé, au-delà du plafond, timeout 45 s, erreur → non bloquant), blocage → toast + notification + scorecard + journal.
- **Implémentation** : smc-trader PR #115 (fusionnée) · tests `tests/phase6-decisions.test.js`

## D-004 — Un seul chemin d'écriture cloud pour les trades (I-1)

- **Date** : 2026-12-26
- **Constat** (Data & API Model v0.1, I-1) : deux constructeurs de lignes Supabase `trades` au contrat identique — inline dans `cloudTradesPush` (index.html:2123) et `SMC_STORE.tradesRows` (smc-store.js:36).
- **Décision** : `cloudTradesPush` réutilise `SMC_STORE.tradesRows` (fallback inline conservé si le module est absent). Un seul contrat d'upsert `{user_id, id, data, updated_at}`.
- **Implémentation** : smc-trader PR #115 (fusionnée) · tests `tests/phase6-decisions.test.js`

## D-005 — Un seul moteur de sizing : SMC_SIZING local (I-2)

- **Date** : 2026-12-26
- **Constat** (Data & API Model v0.1, I-2) : le calcul de lot automatique en arrière-plan (`bgCalcForSignal`) passait par tradecalc.site (réseau, contrat de résultat différent) alors que le formulaire du journal utilise `SMC_SIZING` local — deux lots possibles pour le même trade.
- **Décision** : **SMC_SIZING devient la seule source** pour le calcul automatique (même capital/risque/devise que le formulaire, résultat normalisé `{lot, realRisk, lossCurrency, realRiskPct, symbol, engine:'local'}`) — cohérence formulaire/arrière-plan garantie et calcul hors ligne. tradecalc.site reste disponible pour le calculateur avancé ponctuel.
- **Implémentation** : smc-trader PR #115 (fusionnée) · tests `tests/phase6-decisions.test.js` · 2 tests existants adaptés au nouveau contrat
- **Limite assumée** : pour les synthétiques Deriv, la taille de contrat locale reste la table éditable D-002 (défaut 1) au lieu des specs broker de tradecalc.

## D-006 — Devises tradecalc.site : périmètre confirmé (I-3)

- **Date** : 2026-12-26
- **Constat** (Data & API Model v0.1, I-3) : le sélecteur de l'app n'offrait que USD/EUR/GBP alors que `SMC_FX` couvre 24 devises — risque d'envoi d'une devise hors périmètre.
- **Vérification directe** (API `bootstrap.php`, 2026-12-26) : tradecalc.site accepte **8 devises de compte** : USD, EUR, GBP, JPY, CHF, AUD, CAD, XOF ; toute conversion à taux périmé est refusée honnêtement (`conversion_stale`), aucun résultat inventé.
- **Décision** : aucune incompatibilité — le sélecteur actuel (USD/EUR/GBP) est dans le périmètre ; l'éventuel élargissement au 8 (au lieu des 24 de SMC_FX) est documenté mais non retenu (panneau calculateur retiré de la navigation). Le gate I-2 rend le point sans objet pour le calcul automatique.
- **Implémentation** : test de périmètre `tests/phase6-decisions.test.js` (I-3)

## D-007 — Audit complet 26/12 : actions retenues (M1, M3, M4, CI)

- **Date** : 2026-12-26
- **Constat** (audit complet 26/12, `smc-trader/docs/AUDIT-COMPLET-2026-12-26.md`) : 2 modules morts (M1, 665 lignes jamais chargées) ; double notification Telegram général/cascade possible (M3) ; RiskGuard exécuté après l'audit Agnes → quota gaspillé sur signaux refusables (M4) ; pas de CI (M5.3).
- **Décision** (arbitrage utilisateur, « vas-y ») :
  - **M1 appliqué** : suppression de `smc-market.js`, `smc-market-ui.js` et `tests/market-cascade.test.js` (code mort + couverture verte d'un code mort). Le scan actif vit dans la cascade + le scan par lots.
  - **M4 appliqué** : `riskPreCheck()` (RiskGuard) exécuté **avant** `blockSignal`/audit Agnes sur les 3 chemins d'envoi (journal, cascade, bouton Telegram), fail-open si module absent — l'IA n'est plus consultée pour un signal que le RiskGuard refuse.
  - **M3 maintenu par décision** : les deux notifications sont de nature différente (signal interactif OUI/NON vs alertes d'information par style) ; la déduplication viderait les alertes cascade, conservées volontairement.
  - **CI ajoutée** : `.github/workflows/ci.yml` (Node 22 : `node --test tests/*.test.js` ; Python 3.12 : `unittest` backend) sur push main + PR — les tests ne tournent plus uniquement en local.
- **Implémentation** : smc-trader PR #118 (fusionnée, main @ b9d11ff) · tests `tests/audit-fixes.test.js` (5 nouveaux) · suite 366/366 JS + 105 backend · première exécution CI **verte** sur le merge. Clôture documentaire : PR #119.
- **Reste ouvert (côté utilisateur)** : révocation du token Supabase `sbp_...` (P0) ; tailles de contrat Welltrade dans l'app (D-002).

## D-008 — Cahier des charges v2.0 : architecture multi-intelligence (FIE / MSIE / SMC)

- **Date** : 2026-12-26
- **Décision** : adoption du **CDC v2.0** (`docs/SMC_TRADER_PRO_CDC_v2.0.md`) comme document de référence — trois moteurs indépendants (FIE fondamental, MSIE sentiment, SMC existant conservé) confrontés par un Multi-Intelligence Confluence Engine puis un Final Decision Engine (statuts APPROVED_FOR_REVIEW / WAIT_CONFIRMATION / HOLD / BLOCKED / REJECTED / INSUFFICIENT_DATA), sous la priorité absolue du RiskGuard et de la validation humaine.
- **Phase 1 (audit architectural, lecture seule) livrée** : `smc-trader/docs/AUDIT-ARCHI-v2.0-PHASE1.md` — moteur SMC et RiskGuard complets et à conserver tels quels ; FIE/MSIE/confluence/statuts absents ; `smc-news.py` comme patron d'ingestion ; **`api_bot.py` inexistant dans le dépôt** [À VÉRIFIER côté VPS] ; réutilisation sans modification des règles validées (wrapper de statuts autour de SMC_DECIDE).
- **Prochaine étape** : Phase 2 (conception : sources, modèles de données, contrats API) **après validation du rapport Phase 1 par l'utilisateur** — aucune modification de code avant.

## D-009 — Conception v2.0 : sources du premier lot et architecture des contrats

- **Date** : 2026-12-26
- **Constat** (dossier de conception Phase 2, `docs/SMC_TRADER_PRO_CONCEPTION_v2.0.md`) : quotas vérifiés par recherche web — FRED ~120 req/min (clé gratuite), BLS v2 500 req/jour (clé gratuite), CFTC COT hebdomadaire sans clé, ECB sans clé ; **AAII sans API officielle** → pilier `INSUFFICIENT_DATA` en v2.0.0 (directive 4).
- **Décision proposée (attend validation Phase 3)** : premier lot = FRED + BLS + ECB + CFTC + calendrier existant (une seule clé utilisateur à obtenir : FRED) ; FRED `VIXCLS` préféré au CSV CBOE ; GDELT/NLP et EIA/BEA/World Bank/Finnhub reportés ; aucun module existant modifié — wrapper de statuts autour de `SMC_DECIDE`, extensions additives de `server.py` ; Phase 7 en **mode observation** ≥ 2 semaines avant toute activation.
- **Implémentation** : aucune — Phase 2 documentaire ; développement en Phases 4-7 après validation utilisateur.

## D-010 — CDC v2.0 : développement complet (Phases 4-6 livrées), Phase 7 en mode observation

- **Date** : 26/12/2026
- **Livrées** (smc-trader PRs #121-#126, CI verte à chaque fusion) : socles backend `fundamental.py` (FRED+ECB) et `sentiment.py` (CFTC+VIX) ; interfaces FIE, MSIE ; Confluence multi-intelligence (matrice CDC §14 + anti double comptage VIX) ; Final Decision Engine v2 (statuts §20 en wrapper, RiskGuard prioritaire, Decision Center vue 5, journal 50 décisions + validation humaine).
- **Vérification** : rapport de tests Phase 6 (`docs/SMC_TRADER_PRO_TESTS_v2.0.md`) — **392 tests JS + 129 backend verts**, aucune modification des règles SMC/RiskGuard/Agnes, 3 erreurs réelles trouvées et corrigées par les tests.
- **Décision** : Phase 7 ouverte en **mode observation** (directive 11) — les nouveaux moteurs affichent, ne décident pas ; aucune exécution automatique ; durée recommandée ≥ 2 semaines avant toute activation opérationnelle (validation utilisateur requise).
- **Reste côté utilisateur** : `FRED_API_KEY` en variable d'environnement du VPS + redémarrage du pont.

---

*Suivi : audit complet 26/12 tranché (D-007) — cycle Model Engineering Phases 4-7 clos, actions d'audit appliquées.*

## D-011 — Re-audit complet post-cycle v2.0 : cycle sain, aucune activation

- **Date** : 26/12/2026
- **Constat** (`smc-trader/docs/AUDIT-COMPLET-2026-12-26-v2.md`, PR smc-trader #127 fusionnée, main @ bc2df82) : 16 contrôles exécutés — 392 tests JS + 129 backend verts, SW v28 cohérent, 5 endpoints alignés, 0 doublon, clé FRED absente du dépôt, câblage CLI confirmé (defaults `make_handler` servent `/api/fundamental` et `/api/sentiment` sans paramètre), site en ligne vérifié (v28 servi, modules v2.0 HTTP 200).
- **Verdict** : **contradictions, conflits et bugs recherchés et NON trouvés** dans le périmètre v2.0. Docs ↔ code alignés (matrice §14, statuts §20, anti double comptage, RiskGuard prioritaire, validation humaine).
- **Findings non-bloquants documentés** : F1 actions personnelles ouvertes (token Supabase P0, tailles Welltrade D-002) ; F2 `FRED_API_KEY` à poser sur le VPS ; F3 biais FIE limité aux métaux (extension instrument-par-instrument = lot futur) ; F4 FIE/MSIE dépendants du pont VPS (erreurs honnêtes prévues) ; F5 Phase 7 en observation ≥ 2 semaines avant activation ; F6 monolithe index.html (basse, inchangé).
- **Décision** : aucune action de code requise. Prochaine étape = observation Phase 7, puis décision d'activation opérationnelle par l'utilisateur.

## D-012 — CDC v2.1 : avenant MCSE (5 échelles 0-100) + écosystème de données

- **Date** : 26/12/2026
- **Constat** : proposition externe (ChatGPT) de Market Confidence & Scoring Engine + écosystème API. Confrontation au code réel : SCS existe déjà en partie (`smc-decide-v2.confidenceOf` 0-100), MSS existe (`smc-sentiment.classify`), DCS partiel (smc-confluence), DQS partiel (statuts INSUFFICIENT_DATA + cache stale-aware backend). Manquent : MCS (score marché + direction), DQS chiffré, DCS 0-100, table de seuils SCS.
- **Décision** : adoption de l'avenant `docs/SMC_TRADER_PRO_CDC_v2.1_MCSE.md` — 5 échelles distinctes non fusionnées, alimentation Confluence/Decision Center en affichage uniquement, RiskGuard intouchable, aucun score interprété comme probabilité avant calibration sur `smc_decisions_v2` (≥ 2 semaines d'observation). Sources : 4 déjà intégrées (FRED, ECB, CFTC, calendrier), BLS vague 1, EIA/World Bank/GDELT/Finnhub vague 2 ; **Xoomar et FXMacroData non retenus en l'état** (provenance à auditer) ; AAII inchangé (pas d'API) ; Alpha Vantage non retenu (quotas, redondance MT5/Deriv).
- **Phasage** : lot 1 DQS+MCS, lot 2 DCS 0-100 + table SCS, lot 3 sources vague 2 — lots additifs, suite de tests existante doit rester verte.
