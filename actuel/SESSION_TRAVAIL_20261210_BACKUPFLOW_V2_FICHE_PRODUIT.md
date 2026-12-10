# Session de travail — 10/12/2026 (soir)
## [BACKUPFLOW] V2 — fiche produit écrite sur le code réel

*Mac Maison · 19 h 36 → 19 h 55 · Plan V6.6 → V6.7 · Registre D408 · Carnet V121 → V122*

---

## Résumé

La fiche produit BackUpFlow V2 est écrite. Elle part des décisions déjà actées (D338, D340, D397, D399 → D403) et du code réel du build en service (`backupflow-studio`, `v2-dev`, `2dd2e78`), cloné pour l'occasion sur le Mac Maison. Une seule décision nouvelle : le NAS recevra les fichiers compressés à plat, et non plus un ZIP (D408).

---

## Déroulé

### 1. Démarrage
- `git pull` des cinq dépôts, tous à jour : `BackUpFlow` (`evolution-v2`, `531dca5`), `tranquility-plan-directeur` (`888f4fc`, Plan V6.6), `tranquility-carnet-pieges` (`84d18f8`, V121), `tranquility-rd` (`8e4d03e`), `tranquility-core` (`78da3d8`).
- Projet Claude : Plan V6.6 et Carnet V121 trouvés par une phrase de leur journal des versions, pas de « Sync now ».
- Postes actifs : CONCEPTUALISATION, UX ET UI, TERRAIN, QUALITÉ, MÉMOIRE ; NAVIGATION et MISSION CONTROL de garde. Cap respecté. SETI : aucun signal nouveau (la piste du service d'envoi est déjà dans le périmètre).
- `backupflow-studio` n'était pas cloné sur le Mac Maison : clone en lecture seule, branche `v2-dev`, `2dd2e78`. Accès en lecture de JARVIS au dossier `~/Documents/GitHub`.

### 2. Lecture du code du build en service
- Copie : source lue deux fois en parallèle (SSD perso et SSD studio), progression simulée à 100 Mo/s.
- GoFile : depuis le SSD perso, progression par fichier.
- Compression : HandBrake Fast 1080p30 ; le NAS reçoit **un seul ZIP** des compressés ; rien au NAS si la compression est décochée (le secours D334 n'existe que sur `main` de `BackUpFlow`).
- Aucune protection contre la veille. Profils locaux (`profiles.json`). Monday : statut « 3 - BACKUPÉ », lien, responsable du backup. Mails Resend, nomenclature, multicam sur une chaîne à part.
- Identité visuelle : logo seul dans le build en service ; patch `PATCH_BackUpFlow.png` et Mercury Opening présents sur `main` de `BackUpFlow`. Préfixe `BKF` validé, catalogue absent.

### 3. Arbitrage (D408)
- Forme de ce que reçoit le NAS : **A, fichiers compressés à plat** dans le dossier du projet (contre B, garder le ZIP).

### 4. Fiche produit
- `FICHE_PRODUIT_BACKUPFLOW_V2.md`, à la racine de `tranquility-plan-directeur` (comme CAPCOM). Huit blocs + identité visuelle + service d'envoi (question ouverte au labo) + premier jet des codes `BKF-101` → `BKF-901`.
- Chaque bloc sépare « en service (constaté dans `2dd2e78`) » et « V2 (décidé, non codé) ».
- Nouvelle promesse : « Le tournage est fini. Les rushes sont en sécurité, et tu peux le prouver. » Devise inchangée : NULLA DATA PEREUNT.
- Validée par PRÉSIDENCE.

---

## Décisions actées

- **D408** — BackUpFlow V2 : le NAS reçoit les compressés à plat, plus de ZIP (précise D340).

---

## Livrables

| Élément | Où | État |
|---|---|---|
| `FICHE_PRODUIT_BACKUPFLOW_V2.md` | `tranquility-plan-directeur/` (racine) | 🟡 à pousser |
| Plan Directeur V6.7 | `tranquility-plan-directeur/actuel/` | 🟡 à pousser |
| Registre D408 | `tranquility-plan-directeur/actuel/` | 🟡 à pousser |
| Ce récap | `tranquility-plan-directeur/actuel/` | 🟡 à pousser |
| Carnet V122 (+2 pièges) | `tranquility-carnet-pieges/actuel/` | 🟡 à pousser |
| Clone `backupflow-studio` (lecture seule) | Mac Maison, `~/Documents/GitHub/` | ✅ fait |
| Phrase du journal de bord (D368) | Google Drive de Martin | voir clôture |

---

## Pièges découverts (reportés au Carnet V122)

- **B3** : le build en service vient d'un autre dépôt (`backupflow-studio`) que celui de la V2, et il n'était cloné sur aucun Mac de travail → vérifier quel dépôt a produit le build avant d'écrire sur « ce qui tourne ».
- **B3** : D340 ne disait rien de la forme de ce qui arrive au NAS ; seul le code montrait le ZIP → une décision sur une destination précise aussi la forme.

---

## Dettes et points ouverts

- Au studio : secours `caffeinate -dimsu` sur un vrai gros backup (D403) ; test d'envoi GoFile contre storage.to (fiche labo À TESTER).
- Protocole de labo (D344) ; achat du SSD2 ; maquette des quatre actes ; relevé d'une carte Sony.
- Questions de la fiche : renommage des vidéos, T7 du Studio A hors de son ATEM, registre du matériel, sort du multicam, GIF de célébration (droits, charte), ménage des builds au Mac Studio.
- Catalogue `docs/BACKUPFLOW_CODES.md` à créer au moment du code.
- Polish : dossier non suivi `Claude outputs/` dans `tranquility-plan-directeur` (contient un récap CAPCOM du 01/12 et un Plan V5.166, périmés) → à supprimer à la main après vérification.
- Inchangé : CAPCOM V1 chez Antoine Paley le 17/12 (Mac Bureau), Mac Studio au prochain passage avec D15 et D16, rappel de 30 s au premier direct (D407) ; puis RENDEZVOUS palier 1.

---

## Prompt de continuation

```
[CAPCOM] V1 — installation chez Antoine Paley (17/12)

Démarrage : sur quel Mac ? (les DMG ne sont que sur le Mac Bureau, capcom/dist/). Puis git pull de capcom, tranquility-plan-directeur, tranquility-carnet-pieges, tranquility-rd et tranquility-core (chaque commande commence par cd ~/Documents/GitHub/<dépôt> &&). Lire le Plan V6.7 (section 4.1) et le récap actuel/SESSION_TRAVAIL_20261210_BACKUPFLOW_V2_FICHE_PRODUIT.md. Carnet V122 : chapitre B2 CAPCOM et transverses utiles. Vérifier par project_search sur une phrase du journal des versions (jamais sur le nom du fichier) que le projet a V6.7 et V122, sinon « Sync now ».

État CAPCOM : V1 sortie le 09/12 (V1.09.12.26, 1.0.0, 4dbdd35, étiquette v1.09.12.26). Fiche d'installation à jour (D406). Équipe briefée, rappel de 30 s au premier direct (D407). Mac Studio au prochain passage : CAPCOM V1, puis D15 et D16 (Companion, ATEM) dans la même session administrateur.

État BackUpFlow : fiche produit V2 écrite (FICHE_PRODUIT_BACKUPFLOW_V2.md, racine de tranquility-plan-directeur), NAS en compressés à plat (D408). Au studio seulement : caffeinate -dimsu sur un vrai backup (D403), test GoFile contre storage.to.

Ensuite : RENDEZVOUS palier 1 (intégration de CAPCOM en tête).

Méthode : une étape à la fois, une question à la fois, pas de git depuis le shell de JARVIS, motifs zsh entre guillemets, la commande s'appelle toujours cursor ; avant de préparer une action humaine inscrite au Plan, demander où elle en est. Fichiers livrés ensemble juste avant les commandes de push.
Clôture : récap, Plan (une ligne au journal des versions), Registre, Carnet, phrase du journal de bord (D368), puis « Sync now » (D398).
```

---

*Session 10/12/2026 (soir) · Tranquility Suite · BackUpFlow V2 · Mac Maison*
