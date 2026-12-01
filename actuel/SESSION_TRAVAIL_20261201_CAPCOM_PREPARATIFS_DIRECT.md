# SESSION DE TRAVAIL — 01/12/2026 — [CAPCOM] Préparatifs du direct du 02/12 bouclés

*Tranquility Suite · Cellule Vidéo L'Étudiant · Mac Maison · 30/11 après-midi → 01/12*
*Plan Directeur V5.166 · Carnet de pièges V107 (inchangé) · CAPCOM `378ea27` (inchangé)*

---

## 1. Objet de la session

Suite du récap `SESSION_TRAVAIL_20261130_CAPCOM_DEUX_DMG_DIRECT.md` : recueillir le retour d'Antoine Paley, cocher les cases « Avant mercredi » du doc du direct, trancher l'étiquette de version, et préparer le débrief. Aucune nouvelle fonction, aucun code touché.

**Postes actifs :** TERRAIN · QUALITÉ · MISSION CONTROL · MÉMOIRE ; NAVIGATION en veille active. SETI : aucun signal.

## 2. Démarrage

- Mac Maison. `git pull` : `capcom` déjà à jour sur `378ea27`, `tranquility-plan-directeur` déjà à jour (Plan V5.165 et récap du 30/11 dans `actuel/`). Personne n'a poussé entre-temps.

## 3. Ce qui a été fait

**Étape 1 — retour d'Antoine Paley :**
- Puce **M2** : le DMG arm64 envoyé est le bon, le x64 reste en réserve.
- Installation et essai faits, Antoine Paley est « très content ». PRÉSIDENCE valide sur sa parole, sans protocole détaillé.

**Étape 2 — cases « Avant mercredi » (doc Claude [CAPCOM BÊTA — Direct du 2 décembre](https://claude.ai/artifact/7KL1VKoPrJ5PWRGwmxjFYr)) :** les cinq cases sont cochées.
- Groupe WhatsApp du direct, téléphones chargés et écouteurs, code du Wi-Fi du studio : faits par Martin.
- Android : message de question préparé pour le groupe ; réponse : **le seul Android de l'équipe est celui de Félix, absent mercredi**. Tous les téléphones du direct sont donc des iPhone, terrain déjà testé.
- **Distribution révisée** (D370) : Félix en semaine de cours (alternant). Tableau de l'équipe et feuille de débrief mis à jour, nombres recalés partout (6 téléphones à l'écoute, 6 fiches en régie, 4 techniciens au canal 1, 6 REÇU attendus au contrôle de 11 h 15, 7 personnes dans le groupe WhatsApp).

| Personne | Poste | Canal |
|---|---|---|
| Antoine Paley | Régie technique (Mac d'Antoine Paley) | parle au 1, au 0 si besoin |
| Antoine Vassas | Régie édito (même Mac) | parle au 2, au 0 si besoin |
| Clémentine | Présentatrice | 2 — PRÉSENTATRICE |
| Martin | Réalisateur | 1 — TECHNICIENS |
| Maëlle | Caméra 1 | 1 — TECHNICIENS |
| Charlyne | Caméra 2 | 1 — TECHNICIENS |
| Thomas | Caméra 3 + petit moniteur son | 1 — TECHNICIENS |

**Étape 3 — étiquette de version :** reportée (D371). Même un petit texte obligerait à refabriquer, retester, renvoyer et faire réinstaller le DMG la veille du direct, pour un gain faible (un seul Mac de régie, version connue).

## 4. Décisions

| N° | Décision | Détail |
|---|---|---|
| **D370** | **CAPCOM : distribution révisée du direct du 02/12** | Félix absent. Canal 1 : Martin, Maëlle (caméra 1), Charlyne (caméra 2), Thomas (caméra 3 + petit moniteur son). Canal 2 : Clémentine. Régie inchangée. Six iPhone à l'écoute, aucun Android. Antoine Paley : M2, DMG arm64 installé et essayé, validé sur sa parole |
| **D371** | **CAPCOM : gel jusqu'au direct, bilan avant tout changement** | Aucune modification de la bêta avant le direct. Étiquette de version en tête de la liste de polish. Bilan du test jeudi 03 ou vendredi 04/12 à partir de la feuille de débrief, puis seulement les changements nécessaires |

## 5. Pièges

Aucun piège technique nouveau. Carnet inchangé (V107).

## 6. État à la clôture et prochaines étapes

**État :** `capcom` sur `378ea27`, bêta gelée. Régie installée sur le Mac d'Antoine Paley. Doc du direct à jour, cinq cases « Avant mercredi » cochées.

1. **Mercredi 02/12** : répétition à 9 h 30 (liste de contrôle du doc), contrôle à 11 h 15, direct à 11 h 30 (talk YouTube Rédaction, Studio A), feuille de débrief remplie à chaud.
2. **Jeudi 03 ou vendredi 04/12** : session de bilan — lecture de la feuille de débrief et des incidents, tri garder / jeter, liste de polish ordonnée, décision sur la suite (version stable).

**Liste de polish de la bêta (ordre provisoire) :** (1) **étiquette de version de la régie** (V2.14.11.26 au lieu de V2.30.11.26 BÊTA) ; puis, sans ordre : version du bundle `0.1.0`, test Android (Félix à son retour), demande « réseau local » à observer sur un Mac neuf, `CAPCOM-TEST.dmg` à jeter sur le Bureau du Mac Maison, splash et animation d'ouverture, `tranquility-core.css` embarqué, second lancement, fenêtre de secours à 3 s, `asar: false`, vulnérabilités des outils de fabrication.

**Journal de bord (D368), entrée du jour :** *01/12 · CAPCOM : tout est prêt pour le premier essai en direct demain à 11 h 30 ; la régie est installée sur le Mac d'Antoine et toute l'équipe sera équipée d'iPhone.*

## 7. Prompt de continuation

```
[CAPCOM] Bilan du direct du 02/12 — débrief, tri garder / jeter, polish

Contexte : sessions du 30/11 et du 01/12 (récap SESSION_TRAVAIL_20261201_CAPCOM_PREPARATIFS_DIRECT.md, tranquility-plan-directeur ; Plan V5.166 ; Carnet V107). D369 : dispositif du direct (régie à deux voix sur le Mac d'Antoine Paley, bascule WhatsApp). D370 : distribution révisée sans Félix (canal 1 : Martin, Maëlle, Charlyne, Thomas caméra 3 + petit moniteur son ; canal 2 : Clémentine), six iPhone. D371 : bêta gelée jusqu'au direct, étiquette de version en tête du polish.

État : capcom sur 378ea27 (bêta V2.30.11.26, DMG arm64 chez Antoine Paley, puce M2). Doc Claude « CAPCOM BÊTA — Direct du 2 décembre » : feuille de débrief et tableau des incidents à lire en premier.

Méthode : demander d'abord le Mac ; pull de capcom et du Plan ; lire la feuille de débrief du doc du direct ; une étape à la fois.
Ordre : (1) ce qui s'est passé (bascule WhatsApp ou non, incidents, codes CPC) ; (2) tri garder / jeter, personne par personne ; (3) les trois questions de fin (refaire avec CAPCOM ? ce qui manquait ? ce qui était en trop ?) ; (4) liste de polish ordonnée (étiquette de version en tête) et décision sur la route vers une version stable.
Clôture : ajouter la phrase du jour au journal de bord (D368).
```

---

*Récap rédigé par JARVIS · clôture protocole V2.1 + journal de bord (D368) · 01/12/2026*
