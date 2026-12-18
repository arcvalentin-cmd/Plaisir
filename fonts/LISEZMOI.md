# Polices de Pronos IA

| Fichier | Police | Graisse |
|---|---|---|
| `inter-400.woff` | Inter | 400 |
| `inter-500.woff` | Inter | 500 |
| `inter-600.woff` | Inter | 600 (sert aussi pour 700 et plus) |
| `sora-600.woff` | Sora | 600 |
| `sora-700.woff` | Sora | 700 (sert aussi pour 800 et plus) |

**Provenance :** dépôt officiel de Google Fonts, `github.com/google/fonts`, commit `ff5f6bca9517e1875f133deba6cc680c1212a936`, fichiers `ofl/inter/Inter[opsz,wght].ttf` et `ofl/sora/Sora[wght].ttf`.

**Licence :** SIL Open Font License 1.1, texte complet dans `OFL-Inter.txt` et `OFL-Sora.txt`. Aucun nom de police réservé n'est déclaré.

**Préparation** (fontTools 4.67) :
1. Une graisse fixe par fichier, tirée de la police variable (Inter à la taille optique 14).
2. Réduction aux caractères latins (U+0000–024F), à la ponctuation générale (U+2000–206F), à l'euro, aux flèches et à quelques signes mathématiques.
3. Inter seulement : les chiffres 0 à 9 utilisent par défaut leur forme à chasse fixe, pour que les nombres restent alignés sans activer cette option sur tout le texte (elle élargissait les traits d'union des noms d'équipes).
4. Format WOFF.
