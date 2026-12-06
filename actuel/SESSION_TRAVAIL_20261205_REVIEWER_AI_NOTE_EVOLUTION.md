# Session de travail — 5 décembre 2026
## [REVIEWER] Note d'évolution Reviewer AI, rangée pour plus tard

*Tranquility Suite · session cloud · vers 8 h 15 → 8 h 30*
*Plan Directeur V5.170 → V5.171 · Décision D385 · tranquility-rd `b9e1a6c` → `4d849dd` · Carnet de pièges inchangé (V110)*

---

## Postes actifs

R&D (SETI) · NAVIGATION · MÉMOIRE.

---

## 1. Ce qui s'est passé

- PRÉSIDENCE partage une note de cadrage « Reviewer AI » : faire de Reviewer un assistant local de contrôle qualité audiovisuel, avec un moteur à règles (technique, charte, audio) et un moteur IA local (transcription, vision, LLM). Pour un chantier R&D futur, pas maintenant.
- Lecture croisée avec `FICHE_PRODUIT_REVIEWER_V1.md`, la stratégie IA du 14/06/2026 et le sommaire du labo. Trois points d'attention relevés :
  1. Reviewer est une page web sans installation, adoptée pour ça par les journalistes ; le moteur Python local ne tournerait que sur les Mac de la Cellule (approche B « interne uniquement »).
  2. Le classement de juin (« Reviewer V1 sans valeur IA identifiée ») est contredit par la note, et par le souhait déjà noté le 20/10 (commentaires automatiques, contrôle du niveau sonore).
  3. Briques communes avec les pistes ffmpeg-skill et AutoClip du labo.

## 2. Décision

| Sujet | Décision | D |
|---|---|---|
| Reviewer AI | Évolution notée, **EN RÉSERVE** au labo ; aucun chantier ouvert ; classement IA de juin révisé | D385 |

Déclencheur : ouverture du chantier Reviewer V2, ou passage EN TEST de ffmpeg-skill ou d'AutoClip. Première étape le jour venu : audit de Reviewer sans coder (phase 0 de la note).

## 3. Livrables

| Élément | Dépôt | État |
|---|---|---|
| `fiches/RD_REVIEWER_AI_V1.md` + `SOMMAIRE.md` régénéré (105 fiches, aucune alerte) | tranquility-rd | ✅ `4d849dd` |
| `concepts/TRANQUILITY_REVIEWER_AI_NOTE_CONCEPT_V1.md` (note complète, règle des notes de concept du 20/10) | tranquility-plan-directeur | 🟡 à pousser |
| `actuel/TRANQUILITY_PLAN_DIRECTEUR_V5_171.md` | tranquility-plan-directeur | 🟡 à pousser |
| `actuel/SESSION_TRAVAIL_20261205_REVIEWER_AI_NOTE_EVOLUTION.md` (ce récap) | tranquility-plan-directeur | 🟡 à pousser |
| Journal de bord, entrée du 05/12 | Google Drive perso | 🟡 |

## 4. Pièges

Aucun.

## 5. Dettes et points ouverts

- « Sync now » des sources du projet, pour que SETI voie la nouvelle fiche.
- La fiche du labo a été rangée avant la note de concept : son champ `source` désigne encore « note interne de Martin » ; à faire pointer vers `concepts/TRANQUILITY_REVIEWER_AI_NOTE_CONCEPT_V1.md` à la prochaine retouche de la fiche.

## 6. Journal de bord

> **05/12 · Reviewer** : une idée d'évolution est mise de côté pour plus tard : faire relire automatiquement les vidéos avant validation, pour repérer les erreurs simples (logo, son, images noires).

---

*Pas de prompt de continuation : rien à reprendre. Prochaine session : [CAPCOM] étape 2d, comme prévu.*

*Récap · Tranquility Suite · Reviewer · 5 décembre 2026*
