# Engineering — SMC Trading Pro

Atelier **Model Engineering** pour [SMC Trader Pro](https://github.com/akikaya68/smc-trader) : passer d'un ensemble de fonctionnalités à un système **documenté, structuré, vérifiable et évolutif**.

> ⚠️ Ce dépôt contient **uniquement de la documentation**. Aucun code applicatif : le code vit dans le dépôt source. Rien ici ne modifie l'application en production.

## L'application analysée

- **SMC Trader Pro** : PWA de trading (analyse Smart Money Concepts, signaux, journal de trades, gestion du risque, IA locale)
- Dépôt source : https://github.com/akikaya68/smc-trader
- App déployée : https://akikaya68.github.io/smc-trader/
- Pont MT5 : VPS Windows Welltrade, accès téléphone via Tailscale

## Démarche en 7 phases

| # | Phase | Statut | Livrable |
|---|-------|--------|----------|
| 1 | Reverse Engineering | 🟢 base acquise (audits existants) | `docs/AUDIT-COMPLET-2026-12-21.md` (dépôt source) |
| 2 | Architecture Modeling | 🟡 partiel | à consolider |
| 3 | Data Flow Modeling | 🟡 partiel | à consolider |
| 4 | **Domain Modeling** | ✅ **v0.1 livrée** | [`docs/SMC_TRADER_PRO_DOMAIN_MODEL_v0.1.md`](docs/SMC_TRADER_PRO_DOMAIN_MODEL_v0.1.md) |
| 5 | Data & API Modeling | ⏸ en attente des décisions de la phase 4 | — |
| 6 | AI Code Engineering | ⏸ | — |
| 7 | Verification & Validation | ⏸ | — |

## Règles de travail (non négociables)

1. Rien n'est inventé : chaque affirmation est sourcée (fichier:ligne) ou marquée **[À VÉRIFIER]**
2. Distinction permanente : **[CONFIRMÉ]** par le code / **[IMPLICITE]** / **[ABSENT]**
3. Aucune modification du code source sans autorisation explicite
4. Modifications progressives et réversibles
5. Priorité à la compréhension du système, pas à la production de code

## Organisation

- `docs/` — livrables de chaque phase (rapports, modèles, diagrammes Mermaid)
- Chaque livrable est versionné (v0.1, v0.2…) et passe par une pull request
- Les décisions attendues de l'utilisateur sont listées en fin de chaque document
