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

---

*Prochaine étape : Phase 5 — Data & API Modeling (débloquée par ces deux décisions).*
