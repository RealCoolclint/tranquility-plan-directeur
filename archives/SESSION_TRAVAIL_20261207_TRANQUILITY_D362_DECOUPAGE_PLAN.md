# Session de travail — 7 décembre 2026 (soir)
## Tranquility Suite · D362, découpage des documents pilotes (volet Plan) · BLUEPRINT

*Mac Maison · ouverte en [CAPCOM], réorientée : 6c et 6d demandent Félix et le studio, impossibles à la maison*

---

## Démarrage

Pull des trois dépôts (capcom, tranquility-plan-directeur, tranquility-carnet-pieges) : déjà à jour. Accès en lecture accordé aux trois dossiers. Plan V5.175 et récap `SESSION_TRAVAIL_20261207_CAPCOM_COMPANION_TEMOIN_ATEM.md` lus. Aucun chantier ne passe devant CAPCOM V1 ; comme 6c et 6d ne se font pas au Mac Maison, la PRÉSIDENCE choisit un autre chantier : **D362**, inscrit au Plan comme « chantier de la semaine du 07/12 ».

Postes actifs : NAVIGATION · MISSION CONTROL · MÉMOIRE · QUALITÉ, puis SETI (BLUEPRINT).

## Chantier D362 — volet Plan (terminé, à pousser)

Le Plan V5.175 (677 Ko, 1 317 lignes) est remplacé par trois fichiers. Fabrication par script, contrôles automatiques à chaque étape.

| Étape | Livrable | Contrôle |
|---|---|---|
| 1 | `TRANQUILITY_REGISTRE_DECISIONS.md` (296 Ko) : D1 → D394, une ligne chacune | 394 lignes, aucun trou, ordre respecté ; 308 lignes reprises mot pour mot, 29 retouchées (date ajoutée à D286 → D313, `\|\|` échappé dans D61), **57 reconstituées** depuis le journal ou la prose, avec mention de leur source |
| 2 | `TRANQUILITY_PLAN_HISTORIQUE_FIGE_20261207.md` (399 Ko) : le V5.175 complet sans les tableaux de décisions | Zéro perte : chaque ligne du V5.175 est dans le Registre ou l'Historique (hors les 29 retouches, vérifiées une à une) |
| 3 | `TRANQUILITY_PLAN_DIRECTEUR_V6_0.md` (22 Ko) : cap, phase, flotte en un seul tableau, chantiers actifs et ordre, références vivantes (RENDEZVOUS, CAPCOM), dettes, documents, journal des versions | 108 décisions citées, toutes présentes au Registre |
| 4 | Vérification croisée des trois fichiers | Les trois contrôles rejoués au vert |

**Choix actés par la PRÉSIDENCE pendant la session :**
- Carte de découpage en trois fichiers ; références vivantes (grille des profils, matrice, kits, blocs d'évolution CAPCOM) gardées dans le Plan court, condensées.
- Historique figé = V5.175 complet sans les tableaux de décisions, sans tri à la main (garantie de zéro perte).
- Sommaire du Plan court en neuf sections ; **règle : le journal des versions n'accepte qu'une ligne par version**.
- Volet Carnet de D362 reporté à une session dédiée.

**Corrigé au passage dans le Plan court :** READBACK et PAYLOAD alignés sur D358 et D359 ; Launcher archivé (D355) et retiré de la matrice ; renvoi au Carnet par le dossier `actuel/` au lieu d'un numéro périmé (V103) ; deux tableaux de flotte contradictoires fusionnés.

**Découvert et inscrit aux dettes du Plan :**
- Les deux récaps BackUpFlow du 02/12 (réparation HandBrake, banc d'essai) n'ont jamais été reportés : la décision « moteur FFmpeg x264 » n'a pas de numéro, sept pièges ne sont pas au Carnet.
- Vision Produit, Workflow Captif, Agence et COM_MARKETING ne vivent que dans les ressources du projet Claude, pas dans un dépôt.

## BLUEPRINT — nouvelle idée, rangée en concept

Cahier des charges apporté par la PRÉSIDENCE : application de conception 3D des studios et des baies techniques (SPACE, RACK, DESIGN, ENGINEERING, LIBRARY), inspirée du Rack Builder de Temple & Spark. SETI et NAVIGATION relèvent un fort recouvrement avec MOCKUP (blueprint par couches, couche électrique) et PAYLOAD (bibliothèque d'équipements), et un retour de la 3D écartée par D254. Trois signaux : interface claire contraire à la Design Reference, pile hors Suite (React, Tauri), périmètre de plusieurs mois.

JARVIS a d'abord proposé une fiche au labo, puis s'est corrigé avant toute écriture (le labo ne reçoit que des outils externes, règle du Carnet née avec D254). Choix de la PRÉSIDENCE : **note de concept en réflexion**, candidat à fusion avec MOCKUP, à rouvrir avec lui (après PAYLOAD, D256). Pas de décision numérotée.

## Livrables

| Fichier | Destination |
|---|---|
| `TRANQUILITY_PLAN_DIRECTEUR_V6_0.md` | `tranquility-plan-directeur/actuel/` |
| `TRANQUILITY_REGISTRE_DECISIONS.md` | `tranquility-plan-directeur/actuel/` |
| `TRANQUILITY_PLAN_HISTORIQUE_FIGE_20261207.md` | `tranquility-plan-directeur/archives/` |
| `TRANQUILITY_PLAN_DIRECTEUR_V5_175.md` | déplacé de `actuel/` vers `archives/` |
| `SESSION_TRAVAIL_20261207_CAPCOM_COMPANION_TEMOIN_ATEM.md` | déplacé de `actuel/` vers `archives/` |
| Ce récap | `tranquility-plan-directeur/actuel/` |
| `TRANQUILITY_BLUEPRINT_NOTE_CONCEPT_V1.md` et `TRANQUILITY_BLUEPRINT_CAHIER_DES_CHARGES_ORIGINAL.md` | `tranquility-plan-directeur/concepts/` |
| `CARNET_PIEGES_V115.md` (+7 pièges) | `tranquility-carnet-pieges/actuel/`, V114 vers `archives/` |

## Pièges découverts (versés au Carnet V115)

Décisions hors tableau (57) ; report en attente invisible (récaps du 02/12) ; proposition externe, récidive (BLUEPRINT) ; sources de vérité hors dépôt ; numéro de version cité en dur ; liste récursive d'un dépôt, récidive ; grep (ugrep) sur texte accentué.

## Prochaines étapes

1. **CAPCOM** : 6c avec Félix, 6d au studio, tri, CAPCOM V1 (inchangé, voir le Plan V6.0 section 4.1).
2. **D362, volet Carnet** : réorganiser le Carnet (386 Ko) par thème et par app, avec la même vérification automatique (aucune entrée perdue).
3. **Report BackUpFlow du 02/12** : numéroter la décision du moteur FFmpeg (D395 ou suivant), verser les sept pièges au Carnet, arbitrage « T7 sur l'ATEM ou en direct ».
4. Ressources du projet Claude : remplacer le Plan V5.175 par le Plan V6.0 et le Registre (après le push et « Sync now »).

## Prompt de continuation

```
[TRANQUILITY] D362 volet Carnet — réorganiser le Carnet de pièges par thème et par app

Démarrage : sur quel Mac ? Puis git pull de tranquility-plan-directeur et tranquility-carnet-pieges ; demander l'accès en lecture aux deux dossiers. Lire le Plan V6.0 (actuel/TRANQUILITY_PLAN_DIRECTEUR_V6_0.md, 22 Ko : c'est le nouveau Plan court), le récap actuel/SESSION_TRAVAIL_20261207_TRANQUILITY_D362_DECOUPAGE_PLAN.md et le Carnet V115 (actuel/, 390 Ko environ). Ne pas lister les dépôts en récursif (Carnet V113, V115).

État : D362 volet Plan fait le 07/12 : Plan V6.0 (court), Registre des décisions D1 → D394 (actuel/TRANQUILITY_REGISTRE_DECISIONS.md, ajout seulement), Historique figé du V5.175 (archives/). Règle du Plan V6.0 : une ligne par version dans le journal des versions ; toute nouvelle décision devient une ligne du Registre. BLUEPRINT rangé en note de concept (concepts/), candidat à fusion avec MOCKUP.

Objectif : réorganiser le Carnet par thème et par app (il est aujourd'hui rangé par blocs de session, V1 → V115), avec une vérification automatique qu'aucune entrée n'est perdue (compter les entrées « découvert le » avant et après). Étapes proposées, une à la fois : (1) inventaire des étiquettes [THÈME / sous-thème] et proposition de sommaire ; (2) validation du sommaire par la PRÉSIDENCE ; (3) fabrication par script, journal des versions du Carnet figé aux archives ; (4) contrôle zéro perte ; (5) clôture.

En parallèle ou juste après : report des deux récaps BackUpFlow du 02/12 (décision moteur FFmpeg à numéroter D395, sept pièges au Carnet). CAPCOM reste en tête dès que Félix et le studio sont disponibles (6c, 6d, puis V1).

Méthode : une étape à la fois, pas de git depuis le shell de JARVIS, fichiers livrés ensemble juste avant les commandes de push.
Clôture : récap, Plan (une ligne au journal des versions), Carnet, phrase du journal de bord (D368).
```

---

*Session 07/12/2026 (soir) · Tranquility Suite · D362 volet Plan · Mac Maison*
