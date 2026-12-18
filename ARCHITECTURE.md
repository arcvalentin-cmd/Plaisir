# Pronos IA : architecture (fiche d'audit)

Cette fiche s'adresse à quiconque audite le projet (en particulier ChatGPT, auditeur en **lecture seule**). Elle dit où se trouve chaque partie du code et quelles règles le code doit respecter. Les décisions et leurs dates sont dans `DECISIONS.md`.

## Les trois dépôts

| Dépôt | Rôle | Mise en ligne |
|---|---|---|
| **Plaisir** (celui-ci) | Site Pronos IA : `index.html` (interface seulement, aucun calcul de pronostic) | GitHub Pages, automatique à chaque envoi sur `main` |
| **foot-relais** | Cloudflare Worker : collecte des cotes, pronostics, historique, résultats, statistiques, **et** moteur Value de Foot Analyst | Cloudflare Workers Builds, automatique à chaque envoi sur `main` |
| **foot** | Foot Analyst (autre appli, moteur Value strict) | GitHub Pages |

GitHub est donc le code réellement en ligne. Les clés API sont des secrets Cloudflare : elles ne sont jamais dans les dépôts.

## Site (Plaisir) : fichiers

- `index.html` : toute l'interface (styles, affichage, appels en lecture au relais). Les fonctions de calcul et d'accès (`bilan`, `wilson`, `pr`, `f`, `fraich`, `cj`, `api`, `charger`, `apiPost`, `lancerCollecte`…) ne doivent pas changer lors d'un travail d'affichage : leur texte exact et son empreinte sont contrôlés par le socle de tests.
- `fonts/` : polices Sora (600, 700) et Inter (400, 500, 600), réduites aux caractères latins, avec leurs licences OFL (`fonts/LISEZMOI.md` décrit leur provenance et leur préparation).
- `icon-180.png`, `icon-192.png`, `icon-512.png`, `manifest.webmanifest` : icônes et réglages de l'écran d'accueil.

## Relais (foot-relais) : quel fichier fait quoi

- `worker.js` : routes HTTP, cron toutes les 15 min (2 relevés de cotes par jour, vers 7 h et 19 h, heure de Paris), **moteur Value** (`analyse`, `decide`, `analyseLeague`…). Ce moteur est **figé** : son empreinte est contrôlée par les tests.
- `lib.js` : retrait de marge (proportionnelle, Shin, puissance) et fraîcheur des cotes, pour le moteur Value. Figé.
- `pronos.js` : **calcul d'un pronostic Pronos IA** (fonctions pures). C'est ici qu'il faut auditer :
  - pronostic = issue la plus probable selon Pinnacle, marge retirée (à défaut, moyenne des bookmakers français) ;
  - fiabilité faible / modérée / élevée : seuils dans `FIAB` (60 % et 45 %, puis pénalités) ;
  - `bilan` : taux de réussite, intervalle de Wilson, Brier.
- `pronos-store.js` : stockage **immuable**. Clés `pr:<marché>:<id>:v<n>`, une correction crée une nouvelle version et rien n'est jamais écrasé ni supprimé. S'y trouvent aussi la résolution des résultats (football-data pour les championnats, API Ninjas pour les coupes, score à 90 min), la collecte manuelle et ses garde-fous, et l'audit.
- `contexte.js` : forme V/N/D et classement, affichés seulement. Le pronostic n'en dépend pas.
- `stats.js` : protocole statistique, **gelé le 12/12/2026** (bootstrap par journées, calibration, Holm…).
- `tests/` : tests de régression hors ligne. Voir `tests/LISEZMOI.md`.

## Règles que le code doit respecter (à vérifier en audit)

1. Pronos IA est **indépendant** du moteur Value : `pronos-store.js` n'importe que `pronos.js` et `contexte.js`.
2. Toutes les cotes viennent de The Odds API (Pinnacle et 5 bookmakers français). **Aucune cote n'est inventée.**
3. Les probabilités utilisées sont toujours **sans marge** (marge retirée proportionnellement).
4. Les cotes affichées sont celles de **Betclic et Winamax**, les seules applis de l'utilisateur (champ `jouable`). Le choix du pronostic, la fiabilité et les statistiques utilisent les 5 bookmakers français.
4 bis. Le champ `vu` (heure d'observation par The Odds API, heure du marché seule) est **purement informatif** : aucun calcul ne le lit (vérifié par les tests).
5. **Historique** : un pronostic n'est jamais modifié ni supprimé. La version retenue est la dernière créée **avant le coup d'envoi** (le ticket affiché). Une correction faite après le match n'est jamais prise en compte.
6. Un seul taux de réussite, championnats et coupes ensemble. Pour les coupes, c'est le résultat à 90 min qui compte.
7. Aucune mise n'est affichée ni suggérée. « Aucun pronostic » est une réponse normale.
8. Mode **observation** du 1N2 en cours : pas de nouveau marché avant le bilan (environ 100 matchs terminés).

## Vérifier soi-même

```
git clone https://github.com/arcvalentin-cmd/foot-relais
git clone https://github.com/arcvalentin-cmd/Plaisir plaisir
cd foot-relais && node tests/lancer.mjs
```
