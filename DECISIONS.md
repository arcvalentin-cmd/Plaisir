# Journal des décisions techniques (Pronos IA)

Le plus récent en haut. Chaque décision est datée. Une règle n'est jamais changée après coup sans une nouvelle entrée ici.

## 18/12/2026

- **Direction graphique C** (« hybride premium et technologique »), validée sur maquette : bleu nuit, or pour l'essentiel, blanc cassé pour le texte, vert / orange / rouge pour les niveaux de fiabilité. Intégration en 4 étapes sur la branche `ui-direction-c`, chacune auditée avant la suivante ; rien n'arrive sur `main` sans accord explicite.
- **Étape 4, Historique et Aide** : mêmes styles que l'écran Pronostics (filtres en bloc segmenté, lignes de l'historique en cartes où les noms d'équipes ne sont plus coupés, boutons secondaires or), toutes les zones tactiles des trois onglets à 44 px au moins. Styles seulement : le script n'est pas modifié.
- **Étape 3, écran Pronostics** : en-tête avec le compteur des 100 matchs (lu dans le même bilan que l'Historique, calculé une fois par chargement par `bilanHisto()` ; `bilan()` inchangée), onglets en bas d'écran, cartes compactes de la maquette (libellé de l'issue, barre 1/N/2 avec les mêmes valeurs que la carte détaillée), toutes les zones tactiles de l'écran Pronostics à 44 px au moins. Toutes les fonctions existantes de l'écran sont conservées (match le plus probable en tête, résumé du jour, carte détaillée, avis initial, écart à la cote juste, matchs sans pronostic, avis non actualisés, confirmation avant collecte).
- **Étape 2, fondations visuelles** : polices Sora et Inter copiées dans le dépôt (`fonts/`, licence OFL), variables de couleur, logo C, bibliothèque d'icônes, icônes de l'écran d'accueil, pastilles de fiabilité à barres, pastille commune pour les blasons, Historique et Aide aux nouvelles couleurs. Aucune fonction de calcul ou d'accès ne change ; le socle de tests de l'étape 1 compare chaque valeur affichée avec la version `5e10e84`.

## 15/12/2026

- **Cartes compactes v3** : sur une ligne, l'heure, la compétition et la fiabilité ; en dessous, les équipes l'une sous l'autre (l'équipe pronostiquée en gras avec un liseré or), et à droite l'issue, la probabilité et la cote avec son bookmaker. Ajustements pour les petits écrans. Les tests vérifient qu'aucun élément ne déborde à 320, 375 et 390 px (page chargée dans un cadre de largeur exacte, car Chrome sans écran refuse les fenêtres étroites). Seul `index.html` change, et aucun chiffre.
- **Présentation v2 des Pronostics** (maquette proposée par ChatGPT, adaptée) : sélecteur de jours, résumé du jour, bloc Pronostic / Fiabilité / Probabilité, barre 1/N/2 segmentée, cartes compactes plus lisibles. Ce changement ne touche que l'affichage : les tests vérifient que chaque chiffre affiché est celui du relais. Éléments de la maquette **écartés** :
  - l'onglet « Mes paris » : suivi des paris abandonné le 13/12 ;
  - la « valeur estimée » positive : un pronostic n'est pas une value bet, et l'écart réel à la cote juste est généralement négatif ;
  - « Probabilités du modèle » : ce sont les probabilités du **marché** (Pinnacle, marge retirée) ;
  - les deux cotes Betclic **et** Winamax côte à côte : le relais ne fournit que la meilleure des deux par issue, et modifier le relais était exclu ;
  - les logos des bookmakers : leurs noms sont affichés en texte.
- **Compteur de crédits** : mis à jour après chaque relevé de coupe. La lecture est validée, jamais plus ancienne que le compteur enregistré, et une hausse dans l'heure est refusée. Le défaut faussait les garde-fous de 100 / 50 crédits.
- **Heure d'observation des cotes** (proposée par Claude, précisée par ChatGPT, validée par Val) : la documentation de The Odds API définit l'heure du marché (`last_update` du marché) comme la dernière fois où elle a vu la cote. L'heure au niveau du bookmaker est déclarée obsolète. **L'heure de modification chez le bookmaker n'existe pas dans la source.** Un champ distinct `vu` (heure du marché seule, `null` si absente ou invalide, jamais l'heure du bookmaker) est ajouté aux nouveaux pronostics. Il est affiché sur les cartes (« Vue par The Odds API il y a … », avec la précision « pas l'heure de modification »), mais n'est utilisé par aucun calcul, sélection ou filtre. `maj`, le moteur Value et ses données sont inchangés. Le moteur Value (`lib.js`) garde son repli sur l'heure du bookmaker : c'est connu, et on n'y touche pas pendant l'observation.
- **État de production** (Aide) : site et relais comparés à GitHub, version Cloudflare, dernier passage, collecte, audit et crédits. Chaque ligne cite sa source, et une valeur inconnue est affichée « indisponible ».
- **Tests renforcés** : 9 combinaisons Betclic / Winamax, empreinte de `stats.js`, ancien pronostic jamais réécrit, affichage réel du site dans un navigateur.

- **Organisation** : Claude développe (code, GitHub, tests, déploiements), ChatGPT audite en lecture seule, Val décide. Chaque évolution importante fait l'objet d'un compte rendu en 7 points qui distingue développé / testé / en production.
- **Tests de régression** ajoutés (`foot-relais/tests`). Ils couvrent l'empreinte du moteur Value, les calculs, un scénario complet hors ligne, les règles absolues et les calculs du site. Une modification qui change un résultat est signalée avant toute mise en ligne.
- **Déploiement** : relais et site sont déployés automatiquement depuis GitHub (`main`). La base KV est inscrite par son identifiant dans `wrangler.jsonc`, et `keep_vars` protège les variables Cloudflare. Sans cet identifiant, un déploiement aurait pu créer une base vide.
- **Bookmakers** : la collecte garde Pinnacle et 5 bookmakers français. En réduire le nombre n'économise aucun crédit (1 crédit par relevé), et ils servent au contrôle de désaccord entre bookmakers. Les cotes **affichées** sont celles de Betclic et Winamax, où l'utilisateur joue. Ce changement ne touche que l'affichage : pronostic, fiabilité, coût et statistiques sont inchangés, et les tests le prouvent.
- **Taux de réussite** : compte le ticket affiché avant le coup d'envoi (gagnant ou perdant). Le texte de l'Historique a été aligné sur cette règle, qui était déjà celle du calcul.
- **Correction d'affichage** : « Pas encore enregistré » apparaissait sur des pronostics déjà enregistrés (erreur introduite avec les coupes). C'est corrigé.
- **Calendrier** : on attend la fin de l'observation 1N2 (environ 100 matchs terminés, 3 à 4 semaines avec les trêves) avant d'ajouter la double chance, les combinés, le « pari plaisir » et l'apprentissage contrôlé.
- **Coupes** (Copa del Rey, EFL Cup, Coppa Italia, Coupe de France, DFB-Pokal) intégrées à l'historique avec le résultat à 90 min. Si le score de la source est incohérent, rien n'est écrit. Un seul onglet Historique, avec un seul taux de réussite.
- **Collecte manuelle** (bouton) : au moins 50 crédits restants, 30 min entre deux lancements, 3 lancements par jour.

## 14/12/2026

- Ordre des marchés : 1N2 (observation), puis double chance (vérifier d'abord que de vraies cotes double chance existent et ce qu'elles coûtent), puis plus/moins 2,5 buts. Chaque marché a son propre historique et ses propres statistiques.
- Bilan 1N2 prévu : réussite attendue par le marché comparée à la réussite observée, stratégies naïves, Brier, comparaison des niveaux, sur les mêmes matchs. Les repères (33 %, 100 matchs, 30 par niveau) servent à réexaminer, jamais à valider automatiquement.
- Nouvelle interface et bloc Contexte (information seulement).

## 13/12/2026

- Pronos IA en ligne, en **mode observation** : aucun suivi des paris de l'utilisateur, tous les pronostics sont suivis jusqu'au résultat, statistiques séparées selon l'âge des cotes. Code d'accès distinct (`PRONOS_TOKEN`), en lecture seule.
- Deux relevés de cotes par jour (7 h et 19 h, heure de Paris).

## 12/12/2026

- Protocole statistique **gelé** avant tout résultat réel (`stats.js`, `PROTOCOLE`).
- Pronos IA séparé de Foot Analyst : indépendance totale du moteur Value, historique immuable (une correction crée une nouvelle version), aucun crédit supplémentaire.

## 27/12/2026

- Objectif de l’observation porté de 100 à **200** matchs terminés (compteur d’en-tête et jauge de l’Historique), conformément à la décision de poursuivre l’observation 1N2 jusqu’à 200 avant tout examen. Aucun seuil ni calcul modifié.

## 30/12/2026

- En-tête allégé (affichage seul) : bouton « Collecter les cotes… » déplacé dans l’onglet Aide ; ligne d’état sur une ligne (« À jour · cotes de HH:MM », détails au toucher, bouton ↻) ; filtres et compteurs fusionnés en une rangée (Tous / Élevée / Modérée / Faible, filtre exact) ; badge « fiabilité provisoire » remplacé par une mention sous le compteur jusqu’à 200 matchs. Aucun calcul, seuil ni pronostic modifié.
- Carte du match allégée (affichage seul) : « Cote à jouer » en grand (autres cotes en petit), rappel « vérifie la cote » seulement si elle a plus de 3 h ou n’st plus actuelle ; tuiles des 3 cotes, note The Odds API, écart à la cote juste et âge des cotes rangés dans « Détails ».
- Historique allégé (affichage seul) : en haut, taux de réussite et objectif 200 ; nouvelle carte « Réussite par fiabilité » (élevée / modérée / faible : justes sur terminés) ; intervalle de confiance et score de Brier dans « Comment lire ces chiffres » ; calibration et état des cotes dans « Analyse détaillée ».
