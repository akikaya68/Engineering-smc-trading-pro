# Engineering — SMC Trading Pro

Atelier **Model Engineering** pour [SMC Trader Pro](https://github.com/akikaya68/smc-trader) : passer d'un ensemble de fonctionnalités à un système **documenté, structuré, vérifiable et évolutif**.

> ⚠️ Ce dépôt contient **uniquement de la documentation**. Aucun code applicatif : le code vit dans le dépôt source. Rien ici ne modifie l'application en production.

## L'application analysée

- **SMC Trader Pro** : PWA de trading (analyse Smart Money Concepts, signaux, journal de trades, gestion du risque, IA Agnes + IA locale)
- Dépôt source : https://github.com/akikaya68/smc-trader
- App déployée : https://akikaya68.github.io/smc-trader/ (SW v23)
- Pont MT5 : VPS Windows Welltrade, accès téléphone via Tailscale

## Démarche en 7 phases — cycle complet (26/12/2026)

| # | Phase | Statut | Livrable |
|---|-------|--------|----------|
| 1 | Reverse Engineering | 🟢 base acquise | `docs/AUDIT-COMPLET-2026-12-21.md` (dépôt source) |
| 2 | Architecture Modeling | 🟡 partiel (couvert par les phases 4-6) | à consolider |
| 3 | Data Flow Modeling | 🟡 partiel (couvert par la phase 5) | à consolider |
| 4 | Domain Modeling | ✅ v0.1 livrée | [`docs/SMC_TRADER_PRO_DOMAIN_MODEL_v0.1.md`](docs/SMC_TRADER_PRO_DOMAIN_MODEL_v0.1.md) |
| 5 | Data & API Modeling | ✅ v0.1 livrée | [`docs/SMC_TRADER_PRO_DATA_API_MODEL_v0.1.md`](docs/SMC_TRADER_PRO_DATA_API_MODEL_v0.1.md) |
| 6 | AI Code Engineering | ✅ v0.1 livrée | [`docs/SMC_TRADER_PRO_AI_ENGINEERING_v0.1.md`](docs/SMC_TRADER_PRO_AI_ENGINEERING_v0.1.md) |
| 7 | Verification & Validation | ✅ v0.1 livrée | [`docs/SMC_TRADER_PRO_VERIFICATION_VALIDATION_v0.1.md`](docs/SMC_TRADER_PRO_VERIFICATION_VALIDATION_v0.1.md) |

## Décisions tranchées et implémentées

Registre complet : [`docs/DECISIONS.md`](docs/DECISIONS.md).

| Décision | Objet | Implémentation |
|---|---|---|
| D-001 | P&L du journal en devise du compte (taux BCE via SMC_FX) | smc-trader PR #114 |
| D-002 | Tailles de contrat éditables par instrument | smc-trader PR #114 |
| D-003 (A-1) | Analyse manuelle aussi auditée par Agnes (gate partagé `gateSend`) | smc-trader PR #115 |
| D-004 (I-1) | Un seul chemin d'écriture Supabase `trades` (`SMC_STORE.tradesRows`) | smc-trader PR #115 |
| D-005 (I-2) | Un seul moteur de sizing : SMC_SIZING local (tradecalc réservé au calcul avancé) | smc-trader PR #115 |
| D-006 (I-3) | Devises tradecalc.site confirmées par API : USD EUR GBP JPY CHF AUD CAD XOF | test de périmètre |

## État de la vérification (26/12/2026)

- **368/368 tests JS verts** (`node --test tests/*.test.js`) + **105 tests backend Python OK**
- Couverture : **39/44 modules** testés directement (les 5 restants : UI pure, couverte par les tests de boot)
- Invariants vérifiés : l'IA n'écrit aucune règle métier, aucun ordre exécuté par l'IA, gate Agnes fail-open, chaîne de garde-fous complète sur chaque envoi Telegram

## Ce qu'il reste à l'utilisateur (hors code)

1. **Révoquer le token `sbp_...` Supabase** : https://supabase.com/dashboard/account/tokens
2. **Renseigner les tailles de contrat réelles** des synthétiques Welltrade dans l'app (interface « 📐 Tailles de contrat », d'après la fenêtre Specification de MT5) — sinon P&L approximatif sur ces instruments

## Règles de travail (non négociables)

1. Rien n'est inventé : chaque affirmation est sourcée (fichier:ligne) ou marquée **[À VÉRIFIER]**
2. Distinction permanente : **[CONFIRMÉ]** par le code / **[IMPLICITE]** / **[ABSENT]**
3. Aucune modification du code source sans autorisation explicite
4. Modifications progressives et réversibles
5. Priorité à la compréhension du système, pas à la production de code

## Organisation

- `docs/` — livrables de chaque phase (rapports, modèles, diagrammes Mermaid)
- Chaque livrable est versionné (v0.1, v0.2…) et passe par une pull request
- Les décisions attendues de l'utilisateur sont listées en fin de chaque document et consignées dans `docs/DECISIONS.md`
