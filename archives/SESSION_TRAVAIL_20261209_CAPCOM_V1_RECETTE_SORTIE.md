# Session de travail — 09/12/2026 (après-midi)
## [CAPCOM] Route vers la V1 — recette 6c et 6d, sortie de CAPCOM V1

*Mac Bureau · 16 h 34 → 18 h · Plan V6.4 → V6.5 · Registre D404, D405 · Carnet V119 → V120*

---

## Résumé

Recette Android (6c) passée avec Félix : 15 tests sur 15. Recette studio (6d) validée par PRÉSIDENCE. Aucun KO, donc aucun correctif. **CAPCOM V1 est sortie** : `V1.09.12.26`, commit `4dbdd35`, étiquette `v1.09.12.26`, deux DMG fabriqués, l'arm64 installé et vérifié sur le Mac Bureau. Reste la distribution à la main (Antoine Paley le 17/12, Mac Studio au prochain passage) et la lecture de l'ATEM, passée en dette.

---

## Déroulé

### 1. Démarrage
- Mac Bureau. Projet Claude en retard (V6.3, V118) : « Sync now » demandé puis vérifié par recherche (V6.4, V119, récap du 09/12 présents).
- `git pull` des quatre dépôts (le Mac Bureau rattrapait quinze jours) :
  - `capcom` : `d68b88c`
  - `tranquility-plan-directeur` : `ea112cf` (Plan V6.4)
  - `tranquility-carnet-pieges` : `5bf5fe9` (Carnet V119)
  - `tranquility-rd` : `6b4ee24`
- Postes actifs : QUALITÉ, TERRAIN, MÉMOIRE ; NAVIGATION et MISSION CONTROL de garde. Cap respecté. SETI : aucun signal.

### 2. Recette 6c — Android
- Régie lancée en version web (`npm install && npm start`) sur le Mac Bureau, adresse `10.92.20.181:3000` ; QR de secours fourni (valable sur ce réseau seulement).
- Félix (Android, Chrome) : **C0 → C14 tous OK**, dont les 10 critiques (QR, inscription sans défilement, pas de glissement de côté, son, écoute élargie, choisir le canal, six messages, BIP, reconnexion après coupure du Wi-Fi). Observations OK aussi (raccourci, Bluetooth, écran allumé, arrière-plan, CPC-411).
- Remarque de C1 (modèle, version d'Android, navigateur) non renseignée.

### 3. Recette 6d — studio
- Le bilan est revenu avec D1 → D14 en OK alors que la session se tenait au bureau avec un seul téléphone. JARVIS a demandé une confirmation ; **PRÉSIDENCE a validé 6d** (« c'est bon pour le studio »). Origine de la validation tracée ici et dans D404.
- D15 (Companion) et D16 (lecture de l'ATEM) : non faits. Décision D405, option A : ils sortent de la recette et passent en dette.

### 4. Tri du bilan
Aucun KO, ni critique ni observation : aucun correctif bloquant.

### 5. CAPCOM V1
- Écriture du numéro (option A) : `versionSuite` `V1.09.12.26`, `version` `1.0.0`.
- Contrôle du terrain par commande ciblée (dépôt propre, `tranquility-core` cloné à côté), mini-plan, prompt Cursor « ÉTAPE 7a » (package.json et package-lock.json, racine seulement). Rapport conforme, diff vérifié dans le panneau des modifications de Grok Build (2 fichiers, 4 lignes, dépendances intactes).
- Vérification en version web : `V1.09.12.26` dans la régie et sur l'écoute ; `capcom@1.0.0` au démarrage.
- Commit `4dbdd35` poussé.
- Fabrication : `tranquility-core` mis à jour (`78da3d8`, deux lignes de retard sur le Mac Bureau), `dist/` vidé, `npm run dist` : `CAPCOM-V1.09.12.26-arm64.dmg` (121 Mio) et `-x64.dmg` (127 Mio), `git status` vide (charte identique à celle testée).
- DMG arm64 installé depuis Applications sur le Mac Bureau (puce Apple) : écran d'ouverture et « À propos » `V1.09.12.26 (1.0.0)` OK.
- Étiquette `v1.09.12.26` posée sur `4dbdd35` et poussée.

### 6. Distribution
Antoine Paley en RTT : installation sur son Mac le jeudi 17/12, sinon à distance. Mac Studio au prochain passage.

---

## Décisions actées

- **D404** — CAPCOM V1 : recette 6c 15/15, 6d validée par PRÉSIDENCE, aucun KO ; écriture `V1.09.12.26`, numéro interne `1.0.0` (option A sur deux) ; commit `4dbdd35`, étiquette `v1.09.12.26`.
- **D405** — Lecture de l'ATEM (D15, D16) sortie de la recette V1, en dette au prochain passage au studio (option A sur deux, révise le placement de D394).

---

## Livrables

| Élément | Dépôt | État |
|---|---|---|
| CAPCOM V1 (`package.json`, `package-lock.json`) | `capcom` | ✅ `4dbdd35`, étiquette `v1.09.12.26` |
| DMG arm64 et x64 `V1.09.12.26` | Mac Bureau, `capcom/dist/` (non suivi) | ✅ fabriqués, arm64 vérifié |
| Plan Directeur V6.5 | `tranquility-plan-directeur/actuel/` | 🟡 à pousser |
| Registre D404, D405 | `tranquility-plan-directeur/actuel/` | 🟡 à pousser |
| Carnet V120 (+7 pièges) | `tranquility-carnet-pieges/actuel/` | 🟡 à pousser |
| Ce récap | `tranquility-plan-directeur/actuel/` | 🟡 à pousser |

---

## Pièges découverts (reportés au Carnet V120)

- **A1** : ancien affichage du Terminal recollé (quatrième fois) ; onglet de recette coché hors séance, confirmation puis décision de PRÉSIDENCE.
- **A2** : Cursor devenu Grok Build (ne pas installer `grok-build` en pleine étape, jamais Create Branch & Commit) ; bouton Copier le bilan rangé dans l'onglet OUTILS.
- **A3** : `npm start` lancé hors du dépôt ; tailles en Mio (ls) contre Mo (Finder).
- **B2** : fabrication sur un autre Mac, `tranquility-core` à mettre à jour avant `npm run dist`.

---

## Polish (panier 3)

- `sync-core.js` affiche « Commit de la charte : inconnu ».
- Avertissement « asar usage is disabled » à la fabrication (connu depuis 6b).
- Feuille de recette : bouton du bilan au bas de chaque onglet de test.

---

## Dettes et points ouverts

- Fiche d'installation V1 (D393) à vérifier et passer en `V1.09.12.26 (1.0.0)` avant la première installation.
- Distribution : Antoine Paley le 17/12, Mac Studio au prochain passage ; DMG à garder sur le Mac Bureau d'ici là.
- D15 et D16 (Companion, lecture de l'ATEM) au prochain passage au studio.
- Remarque C1 de la recette (modèle et version d'Android de Félix) à compléter.
- Petit événement V1 auprès de l'équipe (D381).
- Renommage Cursor → Grok Build dans les instructions et skills : à décider à froid.
- BackUpFlow : secours `caffeinate -dimsu`, test GoFile contre storage.to, fiche produit V2, achat du SSD2.
- Dettes antérieures inchangées (Plan V6.5, section 6).

---

## Prochaines étapes

1. Fiche d'installation CAPCOM V1 mise à jour.
2. 17/12 : installation chez Antoine Paley (en personne, sinon à distance).
3. Prochain passage au studio : CAPCOM V1 sur le Mac Studio, D15 et D16, tests BackUpFlow (`caffeinate`, GoFile contre storage.to).
4. Puis RENDEZVOUS, palier 1 (intégration de CAPCOM en tête).
5. Rendez-vous fixe : audit Surveyor complet n° 4 vers le 20/12.

---

## Prompt de continuation

```
[CAPCOM] V1 — distribution (fiche d'installation, Antoine Paley, Mac Studio)

Démarrage : sur quel Mac ? Puis git pull de capcom, tranquility-plan-directeur, tranquility-carnet-pieges, tranquility-rd et tranquility-core. Lire le Plan V6.5 (actuel/TRANQUILITY_PLAN_DIRECTEUR_V6_5.md, section 4.1) et le récap actuel/SESSION_TRAVAIL_20261209_CAPCOM_V1_RECETTE_SORTIE.md. Carnet V120 : chapitre B2 CAPCOM et transverses utiles. Vérifier par project_search que le projet Claude a bien V6.5 et V120 (sinon demander « Sync now »).

État CAPCOM : V1 sortie le 09/12 (V1.09.12.26, numéro interne 1.0.0, capcom sur 4dbdd35, étiquette v1.09.12.26, D404). DMG arm64 et x64 dans capcom/dist/ sur le Mac Bureau seulement (non suivis par Git). Restent : 1) fiche d'installation V1 (D393) à vérifier et passer en V1.09.12.26 (1.0.0) ; 2) installation chez Antoine Paley le 17/12 (sinon à distance, SwissTransfer et fiche) ; 3) Mac Studio au prochain passage, session administrateur ouverte une seule fois, avec D15 et D16 (Companion, lecture de l'ATEM, D394, D405) ; 4) petit événement V1 auprès de l'équipe (D381). Puis RENDEZVOUS palier 1.

Si on est au studio : BackUpFlow, secours caffeinate -dimsu sur un vrai backup (D403) et test d'envoi GoFile contre storage.to (fiche labo RD_SERVICE_ENVOI_BACKUPFLOW_V1).
Depuis la maison : fiche produit BackUpFlow V2 (FFmpeg D397, D399 → D403, parcours en quatre actes D338).

Méthode : une étape à la fois, pas de git depuis le shell de JARVIS, toute commande commence par cd ~/Documents/GitHub/<dépôt> &&, motifs zsh entre guillemets, la commande s'appelle toujours cursor (Cursor est devenu Grok Build), fichiers livrés ensemble juste avant les commandes de push.
Clôture : récap, Plan (une ligne au journal des versions), Registre, Carnet, phrase du journal de bord (D368), puis « Sync now » (D398).
```

---

*Session 09/12/2026 (après-midi) · Tranquility Suite · CAPCOM · Mac Bureau*
