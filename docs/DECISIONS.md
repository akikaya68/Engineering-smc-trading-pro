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

---

*Prochaine étape : Phase 7 — Verification & Validation (toutes les décisions en attente sont tranchées).*
