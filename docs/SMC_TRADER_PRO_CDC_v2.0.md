# SMC TRADER PRO — CAHIER DES CHARGES TECHNIQUE ET FONCTIONNEL

## Version 2.0 — Architecture multi-intelligence

**Date : 26 décembre 2026** · Document de référence technique

> Intégré au dépôt Engineering (référence D-008). L'architecture v2.0 ajoute deux moteurs
> indépendants (FIE, MSIE) autour du moteur SMC existant, confrontés par un Multi-Intelligence
> Confluence Engine puis un Final Decision Engine, sous la priorité absolue du Risk Management
> Engine et de la validation humaine.
>
> **Phase 1 (audit architectural, lecture seule) livrée** : voir
> `smc-trader/docs/AUDIT-ARCHI-v2.0-PHASE1.md`. Aucune modification de code avant validation
> de la Phase 2 (conception).

---

# PARTIE I — VISION GÉNÉRALE DU PROJET

## 1. Présentation

SMC TRADER PRO est une plateforme intelligente d'analyse des marchés financiers, de génération
de signaux, d'évaluation des opportunités et d'aide à la décision en trading.

Le projet évolue vers une architecture multi-intelligence dans laquelle plusieurs moteurs
spécialisés analysent indépendamment les marchés, puis confrontent leurs résultats pour produire
une décision cohérente.

L'objectif est de dépasser un système qui se limite à reconnaître des configurations graphiques.
SMC TRADER PRO devra également comprendre :

- Les conditions économiques qui influencent les actifs.
- Les décisions et anticipations des banques centrales.
- Le comportement et le positionnement des participants.
- Le sentiment et la confiance du marché.
- Les structures de prix et les mouvements de liquidité.
- Les risques liés aux événements économiques.
- La qualité et la fiabilité des opportunités détectées.

Le système devra distinguer les faits observés, les interprétations, les hypothèses et les décisions.

## 2. Objectifs généraux

1. Développer une intelligence fondamentale indépendante.
2. Développer une intelligence du sentiment de marché indépendante.
3. Renforcer le moteur d'analyse SMC existant sans altérer ses règles validées.
4. Créer un système de confrontation des analyses.
5. Améliorer la qualité des signaux.
6. Réduire les décisions prises dans des contextes défavorables.
7. Améliorer la gestion des événements économiques et des risques.
8. Conserver la traçabilité de toutes les décisions.
9. Permettre une évolution progressive des moteurs.
10. Maintenir la compatibilité avec l'application et les services existants.

# PARTIE II — ARCHITECTURE GÉNÉRALE

## 3. Les moteurs intelligents

### MOTEUR 1 : FUNDAMENTAL INTELLIGENCE ENGINE (FIE)
Mission : comprendre les forces économiques, monétaires, financières et géopolitiques qui
influencent les marchés.

### MOTEUR 2 : MARKET SENTIMENT INTELLIGENCE ENGINE (MSIE)
Mission : mesurer le sentiment des participants, leur positionnement, leur appétit pour le
risque et les conditions de confiance ou de défiance.

### MOTEUR 3 : SMC ANALYSIS ENGINE
Mission : analyser les structures du marché, les changements de structure, les liquidités, les
zones d'intérêt et les configurations techniques.

Ces moteurs doivent rester indépendants. Ils ne doivent pas partager artificiellement leurs
scores ni masquer leurs désaccords.

## 4. FINAL DECISION ENGINE

Centre de confrontation des résultats. Il reçoit les analyses des trois moteurs, les
informations du moteur de corrélation et du système de gestion des risques. Il doit pouvoir :

- Accepter une opportunité pour évaluation.
- Demander une confirmation supplémentaire.
- Attendre une meilleure configuration.
- Signaler une divergence entre les moteurs.
- Réduire le niveau de risque selon les règles autorisées.
- Bloquer temporairement une nouvelle entrée.
- Refuser une opportunité qui ne respecte pas les critères de risque.

Les décisions doivent être explicables et auditables. Aucun moteur analytique ne doit pouvoir
contourner le Risk Management Engine.

# PARTIE III — FUNDAMENTAL INTELLIGENCE ENGINE

## 5. Mission

Collecter, vérifier, interpréter et contextualiser les données fondamentales. Ce n'est pas un
simple calendrier économique : transformer les données économiques en informations structurées
utilisables par le système décisionnel.

## 6. Les sept piliers fondamentaux

### 6.1 Politique monétaire
Taux directeurs (FED, BCE, BOE, BOJ et autres banques centrales pertinentes), discours des
gouverneurs, anticipations de taux, QE/QT, orientation restrictive ou accommodante.

### 6.2 Indicateurs macroéconomiques
CPI, Core CPI, PCE, Core PCE, PIB, NFP, chômage, PMI, ventes au détail, salaires, balance
commerciale, indicateurs de confiance. Pour chaque publication : valeur précédente, valeur
révisée, prévision consensuelle (si disponible), résultat publié, surprise économique, date et
heure, importance, interprétation contextuelle. **Ne jamais confondre une valeur publiée avec
une prévision.**

### 6.3 Force des devises
USD, EUR, GBP, JPY, CHF, CAD, AUD, NZD — différentiels de taux, dynamique économique, force et
faiblesse relatives, anticipations monétaires, flux de capitaux.

### 6.4 Matières premières et valeurs refuges
XAUUSD, XAGUSD, WTI, Brent — offre/demande, stocks, production, demande industrielle, demande
de valeurs refuges.

### 6.5 Géopolitique
Conflits, sanctions, tensions diplomatiques, instabilité politique, accords commerciaux, risques
énergétiques. Distinguer les événements confirmés des informations non vérifiées.

### 6.6 Marché obligataire et liquidité
Rendements US 2 ans et 10 ans, courbe des taux, flux de capitaux, conditions de liquidité,
relations obligations/dollar/or.

### 6.7 Contexte économique mondial
Croissance mondiale, cycles, dette publique, politiques budgétaires, commerce international.

## 7. Fundamental Bias Engine

Par instrument : BULLISH · BEARISH · NEUTRAL · CONFLICTING · INSUFFICIENT_DATA, avec score
fondamental, niveau de confiance, facteurs haussiers/baissiers/neutres, événements à surveiller,
horizon temporel, sources, horodatage, durée de validité estimée. Distinguer les impacts court /
moyen / long terme — un facteur haussier à long terme n'est pas un signal d'achat immédiat.

# PARTIE IV — MARKET SENTIMENT INTELLIGENCE ENGINE

## 8. Mission

Psychologie collective, positionnement, confiance : optimiste, pessimiste, prudent, confiant,
craintif, excessivement spéculatif, indécis. Régime : Risk-on, Risk-off ou Mixed.

## 9. Les six piliers du sentiment

1. **Volatilité et peur** : VIX, volatilité implicite/réalisée, demande de protection. Le VIX
   est centré sur les options du S&P 500, pas une mesure universelle.
2. **Positionnement** : CFTC COT (longues, courtes, nettes, évolution, catégories,
   concentration) — tenir compte de la fréquence de publication et du décalage.
3. **Appétit pour le risque** : Risk-on/Risk-off, refuges, relations actifs risqués/défensifs.
4. **Activité et participation** : volume, open interest, confirmation ou non des mouvements.
   Ne pas confondre volume réel, tick et estimé.
5. **Sentiment des investisseurs** : AAII et enquêtes équivalentes.
6. **Sentiment médiatique** : tonalité des actualités, discours de banques centrales, NLP si les
   moyens le permettent. Distinguer faits, opinions, spéculations.

## 10. Market Sentiment Analysis Engine

Cinq mesures distinctes, non fusionnées en un indicateur opaque :
**A.** Market Sentiment Score · **B.** Risk Appetite Score · **C.** Positioning Score ·
**D.** Market Extremes Score · **E.** Sentiment Reliability Score.

## 11. Classification du sentiment

BULLISH · BEARISH · NEUTRAL · MIXED · EXTREME_BULLISH · EXTREME_BEARISH · INSUFFICIENT_DATA,
plus le régime : RISK_ON · RISK_OFF · MIXED · UNCERTAIN. Chaque classification est accompagnée
d'une explication.

## 12. Market Confidence Engine

Sous-module évaluant : convergence des indicateurs, cohérence des positions, stabilité du
sentiment, confirmation par les volumes, contradictions entre sources, changements brusques,
qualité des données. **Ne jamais confondre** : (1) la confiance des participants, (2) la
fiabilité des données, (3) la confiance du système dans son interprétation. Un sentiment très
haussier ne rend pas un achat fiable.

# PARTIE V — SMC ANALYSIS ENGINE

## 13. Mission

Conserver et exploiter le moteur SMC existant : Market Structure, MSS, BOS, Order Blocks, FVG,
liquidité, Equal Highs/Lows, Premium/Discount, Multi-Timeframe, zones d'intervention,
invalidation. Les règles existantes sont auditées avant toute évolution ; aucune stratégie,
aucun filtre, aucune règle de calcul ne sont supprimés, remplacés ou modifiés sans validation
explicite. Le moteur SMC continue à produire son propre résultat indépendant.

# PARTIE VI — INTELLIGENCE DE CONFLUENCE

## 14. Multi-Intelligence Confluence Engine

| Fondamental | Sentiment | SMC | Interprétation |
|---|---|---|---|
| Bullish | Bullish | Bullish | Confluence haussière |
| Bearish | Bearish | Bearish | Confluence baissière |
| Bullish | Bearish | Bullish | Divergence sentimentale |
| Bearish | Bullish | Bearish | Divergence sentimentale |
| Neutral | Mixed | Bullish | Confirmation fondamentale absente |
| Conflicting | Mixed | Bullish | Prudence renforcée |

Matrice extensible. Le système ne compte pas trois résultats identiques comme trois
confirmations indépendantes si leurs sources sont corrélées (détection des dépendances contre
les doubles comptages).

## 15. Gestion des divergences

Identifier les moteurs en désaccord, expliquer les raisons, déterminer l'horizon, vérifier la
fraîcheur des données, évaluer la normalité de la divergence, recommander l'attente ou une
confirmation. Le système ne force pas de décision directionnelle.

# PARTIE VII — DATA INTELLIGENCE ET API

## 16. Sources de données prioritaires

**Fondamentales** : FRED, BLS, ECB Data, EIA, BEA, World Bank, Finnhub.
**Sentiment** : CFTC, CBOE, AAII, GDELT, Finnhub, volume/Open Interest compatibles instruments.

Chaque source est évaluée sur : gratuité réelle, inscription, clé API, quotas, historique,
fréquence, couverture, conditions d'utilisation, réutilisation commerciale. *Une source gratuite
n'est pas nécessairement une API gratuite illimitée.*

## 17. Data Ingestion Engine

Connexion aux API, collecte périodique, normalisation, validation, horodatage UTC, fuseaux
horaires, cache, détection doublons/obsolescence, quotas, journalisation, erreurs, reprise.
Chaque donnée porte : source, instrument/indicateur, valeur, unité, date de référence, date de
publication, date de collecte, statut de validation, fréquence de mise à jour.

## 18. Data Quality Engine

Contrôle : complétude, exactitude structurelle, fraîcheur, cohérence, provenance, disponibilité,
contradictions entre fournisseurs. Données insuffisantes → `INSUFFICIENT_DATA`. **Interdit de
remplacer silencieusement une donnée manquante par une valeur fictive ou une estimation non
identifiée.**

# PARTIE VIII — FINAL DECISION ENGINE

## 19. Structure décisionnelle

**Reçoit** : Fundamental Bias, Market Sentiment, Market Confidence, SMC Analysis, Correlation
Analysis, Risk Analysis, état des événements économiques.
**Produit** : direction envisagée, niveau de confluence, justification, contradictions,
conditions de validation, conditions d'invalidation, niveau de confiance décisionnelle, statut
final.

## 20. Statuts de décision

`APPROVED_FOR_REVIEW` · `WAIT_CONFIRMATION` · `HOLD` · `BLOCKED` · `REJECTED` ·
`INSUFFICIENT_DATA`. APPROVED_FOR_REVIEW n'est **pas** une autorisation d'exécution : la
validation humaine reste conservée.

## 21. Événements économiques et protection

Identifier publications imminentes, haut impact, risques géopolitiques majeurs, changements de
régime, volatilité exceptionnelle. Actions configurables : alerte, attente, réduction du risque,
blocage des nouvelles entrées. **La fermeture automatique d'une position n'est jamais déclenchée
par une simple actualité ou un score de sentiment.**

# PARTIE IX — RISK MANAGEMENT

## 22. Gestion du risque

Le Risk Management Engine reste indépendant et prioritaire : risque par transaction, risque
global, exposition cumulée, corrélations, nombre de positions, perte journalière, perte totale,
distance SL, conditions d'exécution, limites du compte. Aucun score fondamental, sentimental ou
SMC ne contourne les restrictions de risque ; les moteurs analytiques ne calculent ni ne
modifient les paramètres d'exécution.

# PARTIE X — TABLEAU DE BORD

## 23. Nouvelles vues

1. **Fundamental Intelligence** : biais par instrument, force des devises, taux directeurs,
   inflation, emploi, rendements, calendrier, géopolitique, facteurs haussiers/baissiers.
2. **Market Sentiment** : sentiment global, Risk-on/off, VIX, COT, AAII, positionnement,
   volume, OI, sentiment médiatique, extrêmes.
3. **SMC Analysis** : résultats du moteur existant, sans altération.
4. **Intelligence Confluence** : les trois résultats côte à côte, divergences, synthèse.
5. **Decision Center** : décision, justification, confiance, risques, conditions
   de validation/invalidation, historique.

## 24. Journalisation

Chaque analyse est enregistrée : audit des décisions, comparaison des biais successifs,
divergences, qualité des signaux, performances réelles, amélioration des règles. Conserver les
versions des modèles, paramètres et données sources nécessaires à la reproduction des décisions.

# PARTIE XI — ARCHITECTURE TECHNIQUE ET SÉCURITÉ

## 25. Architecture logicielle

Respecter les technologies et conventions du dépôt existant. Séparation logique : frontend,
backend, services de collecte, moteurs analytiques, moteur décisionnel, base de données,
notifications, connecteurs de marché. Interfaces documentées et versionnées. Ne pas créer de
nouveaux services si les composants existants suffisent.

## 26. Sécurité

Clés API exclusivement côté serveur, variables d'environnement, authentification des endpoints,
contrôle d'accès, validation des entrées, protection des données, journalisation des accès,
gestion des erreurs, protection contre les appels excessifs. **Aucun secret dans GitHub ni dans
le frontend.**

# PARTIE XII — TESTS ET VALIDATION

## 27. Stratégie de tests

Unitaires, intégration, API, qualité des données, fraîcheur, cohérence des scores, divergence,
résilience, sécurité, non-régression.

**Validation historique** : dès que des données historiques existent, évaluer la qualité des
biais fondamentaux, la pertinence des classifications, la détection Risk-on/Risk-off, la qualité
des confluences, la fréquence des faux signaux, la contribution réelle de chaque moteur.
Respecter la chronologie des publications (anti look-ahead). **Aucun backtest inventé.**

# PARTIE XIII — MÉTHODE D'IMPLÉMENTATION

| Phase | Contenu | Livrable |
|---|---|---|
| 1. Audit architectural | Inventaire du dépôt : technologies, modules, dépendances, flux, APIs, moteurs, risque, MT5, backend, base | Rapport d'audit + cartographie — **livré** (`AUDIT-ARCHI-v2.0-PHASE1.md`) |
| 2. Conception | Architecture cible, diagrammes, modèles de données, contrats API, sources, erreurs, compatibilité | Dossier de conception |
| 3. Validation | Choix techniques et risques présentés | Validation utilisateur |
| 4. Développement | Data Ingestion → Data Quality → FIE → MSIE → Fundamental Bias → Market Confidence | Modules + tests |
| 5. Intégration | Confluence Engine + Final Decision Engine branchés sur l'existant | Intégration testée |
| 6. Tests | Chaque module isolément, puis ensemble | Rapport de tests |
| 7. Déploiement contrôlé | Mode observation/comparaison, sans exécution automatique | Activation validée |

# PARTIE XIV — LIVRABLES OBLIGATOIRES

1. Rapport d'audit architectural. 2. Architecture cible. 3. Diagrammes des flux. 4. Matrice des
API. 5. Cahier des charges des moteurs. 6. Modèles de données. 7. Contrats de communication.
8. Plan de développement. 9. Rapport de tests. 10. Rapport de non-régression. 11-13.
Documentations installation / maintenance / utilisateur.

# PARTIE XV — DIRECTIVES NON NÉGOCIABLES

1. Ne pas réécrire le projet intégralement.
2. Ne pas supprimer les fonctionnalités existantes.
3. Ne pas modifier une stratégie validée sans autorisation.
4. Ne pas inventer des données.
5. Ne pas inventer des performances.
6. Ne pas exposer les clés API.
7. Ne pas confondre sentiment et direction du prix.
8. Ne pas confondre confiance du marché et fiabilité du signal.
9. Ne pas considérer les trois moteurs comme des votes équivalents.
10. Ne pas contourner le Risk Management Engine.
11. Ne pas activer l'exécution automatique par défaut.
12. Documenter chaque modification.
13. Préserver la compatibilité avec les fonctionnalités existantes.
14. Demander validation avant toute modification architecturale majeure.

---

## Ce qui change réellement avec cette version

| Élément | Avant | Version 2.0 |
|---|---|---|
| Analyse fondamentale | Module envisagé | Moteur indépendant |
| Sentiment du marché | Analyse limitée | Moteur indépendant |
| Analyse SMC | Moteur existant | Conservé et renforcé |
| Corrélations | Confirmation | Confirmation intégrée |
| Décision | Principalement technique | Multi-intelligence |
| Risque | Gestion dédiée | Priorité absolue conservée |
| Validation | Processus existant | Validation humaine conservée |

## Prochaine étape

Phase 2 — Conception : architecture cible, modèles de données, contrats API et sélection des
sources, **après validation du rapport d'audit Phase 1 par l'utilisateur**. Points d'intégration
identifiés : `smc-decide.js`, `smc-riskguard.js`, `smc-correlation.js`, `backend/server.py`,
`backend/news.py`, services MT5 du pont VPS (voir audit Phase 1 pour l'état réel de chaque
composant).
