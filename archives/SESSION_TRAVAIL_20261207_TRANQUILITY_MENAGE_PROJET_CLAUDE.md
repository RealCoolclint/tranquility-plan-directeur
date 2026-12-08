# Session de travail — 7 décembre 2026 (soir, troisième partie)
## Tranquility Suite · Ménage des ressources du projet Claude (D398)

*Mac Maison · CAPCOM laissé de côté ce soir (6c demande Félix, 6d demande le studio)*

---

## Démarrage

Pull de `tranquility-plan-directeur` et `tranquility-carnet-pieges` : déjà à jour. Accès en lecture accordé aux deux dossiers. Plan V6.1 et récap `SESSION_TRAVAIL_20261207_TRANQUILITY_D362_CARNET_REPORT_BACKUPFLOW.md` lus. Postes actifs : NAVIGATION · MISSION CONTROL · PRÉSIDENCE, puis MÉMOIRE.

PRÉSIDENCE a demandé de travailler hors CAPCOM, sur ce qui se fait depuis la maison. JARVIS a proposé sept chantiers ; PRÉSIDENCE a choisi le n° 4, le ménage des ressources du projet Claude.

## Chantier — Ménage du projet Claude (terminé)

| Étape | Résultat |
|---|---|
| 1. Constat (`project_info`) | Deux uploads périmés du 19/10 : `CARNET_PIEGES_V59.md` et `TRANQUILITY_PLAN_DIRECTEUR_V5_90.md`. Le dépôt du Plan n'était relié par **aucune** source synchronisée. Le labo était relié deux fois, et la source propre n'apportait pas `SOMMAIRE.md`. La source du Carnet gardait un filtre `/CARNET_PIEGES_V60.md` devenu sans objet. |
| 2. Uploads périmés | Retirés par JARVIS avec l'accord de PRÉSIDENCE (Carnet V59, Plan V5.90). |
| 3. Plan relié | Option A retenue : tout le dossier `actuel/` de `tranquility-plan-directeur` (Plan, Registre, dernier récap), qui suit seul la rotation de clôture. Vérifié par recherche dans le projet. |
| 4. Carnet | « Sync now » : la V116 a remplacé la V115 dans le projet. |
| 5. Labo | Une seule source, limitée à `fiches/`, `README.md` et `SOMMAIRE.md` ; doublon « tout le dépôt » supprimé. Sommaire vérifié (05/12, 105 fiches, aucune EN TEST). |
| 6. Filtre `/CARNET_PIEGES_V60.md` | Invisible dans la fenêtre des fichiers synchronisés (le fichier n'existe plus), donc impossible à décocher ; sans effet, laissé tel quel. |

Place du projet : **1,25 Mo → 1,12 Mo** sur 2 Mo, Plan, Registre et récap compris.

## Décision

- **D398** — Les ressources du projet Claude sont alimentées par les sources synchronisées (`actuel/` du Plan et du Carnet, labo limité à `fiches/`, `README.md`, `SOMMAIRE.md`, TRUE_ME) ; plus jamais de dépôt manuel d'un document pilote ; « Sync now » après chaque push de clôture.

## Livrables

| Fichier | Destination |
|---|---|
| `TRANQUILITY_PLAN_DIRECTEUR_V6_2.md` | `tranquility-plan-directeur/actuel/` ; V6.1 vers `archives/` |
| `TRANQUILITY_REGISTRE_DECISIONS.md` (D1 → D398) | `tranquility-plan-directeur/actuel/`, remplacé sur place |
| Ce récap | `tranquility-plan-directeur/actuel/` ; récap précédent vers `archives/` |
| `CARNET_PIEGES_V117.md` | `tranquility-carnet-pieges/actuel/` ; V116 vers `archives/` |

## Pièges découverts (versés au Carnet V117)

1 en A1 Méthode (Plan jamais relié au projet), 2 en A2 JARVIS (fichiers synchronisés introuvables par leur nom, filtre fantôme), 1 en A9 Labo R&D (labo relié deux fois, sommaire absent de la source propre). Total 711.

## Points ouverts

- **Environ 270 documents déposés à la main le 19/10** dans le projet (doublons « (2) », fiches et specs périmées) : tri en séance dédiée, inscrit en dette au Plan V6.2.
- **Après le push de ce soir** : « Sync now » sur les sources Plan et Carnet, pour que V6.2 et V117 entrent dans le projet.
- Reste de la liste « depuis la maison » : arbitrage T7 de BackUpFlow, fiche produit V2, fiche produit CAPCOM, dettes documentaires, COVENANT temps 1, prototypes G1 et G2.

## Prochaines étapes

1. **CAPCOM** en tête : 6c avec Félix, 6d au studio, tri, CAPCOM V1 (Plan V6.2, section 4.1).
2. Sinon, depuis la maison : **BackUpFlow**, arbitrage « T7 sur l'ATEM ou en direct pour la copie », puis fiche produit V2 ; ou **fiche produit CAPCOM** (sert la V1 et l'intégration à RENDEZVOUS).
3. Rendez-vous fixe : audit Surveyor complet n° 4 vers le 20/12.

## Prompt de continuation

```
[CAPCOM] Route vers la V1 — recette 6c (Android avec Félix) puis 6d (studio)

Démarrage : sur quel Mac ? Puis git pull de capcom, tranquility-plan-directeur et tranquility-carnet-pieges ; demander l'accès en lecture aux dossiers (listes non récursives). Lire le Plan V6.2 (actuel/TRANQUILITY_PLAN_DIRECTEUR_V6_2.md, section 4.1) et le récap actuel/SESSION_TRAVAIL_20261207_TRANQUILITY_MENAGE_PROJET_CLAUDE.md. Le Carnet V117 est rangé par thème et par app : lire le chapitre B2 CAPCOM et les chapitres transverses utiles, pas le fichier entier. Depuis D398, le Plan, le Carnet et le labo arrivent aussi dans le projet Claude par synchronisation : vérifier par project_search que les versions du projet sont celles de GitHub (sinon demander « Sync now »).

État : CAPCOM V0.07.12.26 (capcom sur d68b88c) : étapes 0 à 5, 6a et 6b faites. Restent 6c (test Android avec Félix, feuille « Recette CAPCOM V1 », onglet 6c) et 6d (studio : session administrateur du Mac Studio, CAPCOM et Companion, macOS 13.5 minimum, câble réseau de l'ATEM, D394), puis tri des KO critiques, CAPCOM V1 (D381) et distribution (D382, fiche D393).

Si Félix ou le studio ne sont pas disponibles : BackUpFlow, arbitrage PRÉSIDENCE « T7 sur l'ATEM ou en direct pour la copie » (D395 → D397, Plan section 4.3), ou fiche produit CAPCOM.

Méthode : une étape à la fois, pas de git depuis le shell de JARVIS, fichiers livrés ensemble juste avant les commandes de push.
Clôture : récap, Plan (une ligne au journal des versions), Registre (nouvelles décisions), Carnet, phrase du journal de bord (D368), puis « Sync now » des sources du projet (D398).
```

---

*Session 07/12/2026 (soir, troisième partie) · Tranquility Suite · Ménage du projet Claude · Mac Maison*
