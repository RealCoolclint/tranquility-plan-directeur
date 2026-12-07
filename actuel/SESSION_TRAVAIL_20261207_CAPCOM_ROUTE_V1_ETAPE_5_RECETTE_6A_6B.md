# Session de travail — 7 décembre 2026 (après-midi)
## [CAPCOM] Route vers la V1, étape 5 (splash et animation d'ouverture) et recette 6a-6b

*Tranquility Suite · Mac Maison (martinpavloff) · session cloud reliée au Mac Maison · 12 h 16 → 16 h 40*
*Plan Directeur V5.172 → V5.173 · Carnet de pièges V111 → V112 · Décisions D389 → D391 · CAPCOM `dcf769a` → `d2e75d7` → `d68b88c` · version V0.07.12.26*

---

## Postes actifs

STUDIO CREA · UX ET UI · CODE · QUALITÉ · MÉMOIRE, avec NAVIGATION et MISSION CONTROL de garde. SETI : aucun signal.

---

## 1. Démarrage

- Mac Maison. `git pull` de `capcom` (`dcf769a`), du Plan (`159a0db`, V5.172) et du Carnet (`f30f925`, V111) par Martin, tous à jour. Dossier `Claude outputs/` non suivi dans le dépôt du Plan (à ranger ou ignorer).
- Accès en lecture au dossier `~/Documents/GitHub` accordé à JARVIS ; lecture du récap du 06/12, du Plan V5.172 (D233, D279, D284, D363, D380), de `main.js`, et de l'ouverture des autres apps (Transporter, `tranquility-core`, `tranquility-web-template`). Aucune commande Git depuis le shell de JARVIS.
- Constat : D233 prévoit le Mercury Opening commun avec le patch en MP4 animé ; ce patch animé n'existe pas (tour de table « Flow, oui ou non ? » jamais tenu).

## 2. Étape 5 — splash et animation d'ouverture (D389)

**Arbitrage de PRÉSIDENCE** : option A sur trois — Mercury Opening complet avec le patch **fixe** maintenant, vidéo plus tard (contre B, patch animé d'abord, et C, écart conscient sans ouverture).

**Mini-plan validé** : le splash est un rideau posé sur la régie, déclenché par `regie.html#ouverture` au lancement de l'app seulement ; jamais au rechargement, en version web ni sur les téléphones ; clavier bloqué pendant le rideau.

| Sous-étape | Fichier | Contenu |
|---|---|---|
| 5a | `public/assets/patch-capcom-ouverture.png` (JARVIS) | 512 px, rond, transparent, dérivé du maître (MD5 `b4809725…` vérifié), 452 Ko ; aperçu validé par Martin avant dépôt |
| 5b | `public/regie.html` (Cursor) | Bloc `#splash` (styles du core, aucun redéfini) + script en IIFE : `#ouverture` lu puis effacé (`replaceState`), clavier bloqué en capture, chorégraphie identique au standard, sortie par le flash qui s'efface sur la console |
| 5c | `main.js` (Cursor) | `URL_REGIE_OUVERTURE = URL_REGIE + "#ouverture"` au premier chargement ; sonde, garde de navigation, pages CPC-305/306 et second lancement intacts |

Tests : navigateur (avec et sans `#ouverture`, touche 1 pendant le rideau, rechargement) ✅ ; app (`npm run app`, mêmes points + deuxième lancement) ✅. Rapport de 5b recollé à la place de celui de 5c, détecté par la lecture de `main.js` (Carnet). Commit **`d2e75d7`**.

## 3. Recette 6a — `npm audit` (D390)

- App distribuée : une alerte, `ws` (haute, saturation mémoire par des « ping » d'un appareil du Wi-Fi). Outils de fabrication : `tar` (haute), `glob`, `minimatch` (modérées).
- **Arbitrage de PRÉSIDENCE** : option A, `npm audit fix` sans `--force`. Résultat : `ws` 8.23.1 (vérifié dans `node_modules`) ; `tar` 7.5.24 non corrigé (verrouillé par electron-builder) ; `glob` et `minimatch` en dette (seul `--force` les corrige, en faisant redescendre electron-builder en 25). 13 → 12 alertes, aucune dans l'app livrée.
- Test : app + iPhone (Zoe, canal 3, antenne ouverte puis fermée) ✅. Commit **`d68b88c`** (`package-lock.json`).

## 4. Recette 6b — deux DMG et vrai test d'installation (D391)

- `tranquility-core` à jour (`78da3d8`), `npm run dist` : `CAPCOM-V0.07.12.26-arm64.dmg` (126 Mo) et `-x64.dmg` (133 Mo). Contenu inspecté par JARVIS : patch d'ouverture, étapes 5b et 5c, `ws` 8.23.1, version Finder `V0.07.12.26`.
- **arm64** : glisser dans Applications (Remplacer), ouverture depuis Applications sans barrage macOS, splash, version, « À propos » `V0.07.12.26 (0.1.0)`, iPhone ✅.
- **x64** : lancé depuis le DMG sous Rosetta, colonne Type « Intel », tout OK, ouverture lente (Rosetta). Notification macOS « Fin de la prise en charge des apps basées sur Intel » → **arm64 toujours sur un Mac Apple Silicon**, à écrire dans la fiche d'installation.

## 5. Décisions

| N° | Décision |
|---|---|
| **D389** | CAPCOM : Mercury Opening standard au lancement de l'app seulement (`#ouverture` effacé aussitôt), patch fixe, clavier bloqué, flash qui dévoile la console ; patch animé en dette |
| **D390** | CAPCOM : `npm audit fix` sans `--force` ; `ws` 8.23.1 ; `tar`, `glob`, `minimatch` en dette (outils de fabrication) |
| **D391** | CAPCOM : deux DMG V0.07.12.26 validés ; arm64 toujours sur Apple Silicon, x64 pour les vrais Mac Intel |

## 6. Livrables

| Élément | Dépôt | État |
|---|---|---|
| Étape 5 (5a, 5b, 5c) | capcom | ✅ `d2e75d7` |
| Étape 6a (`package-lock.json`) | capcom | ✅ `d68b88c` |
| DMG arm64 et x64 V0.07.12.26 | `capcom/dist` (local) | ✅ fabriqués et testés |
| `actuel/SESSION_TRAVAIL_20261207_CAPCOM_ROUTE_V1_ETAPE_5_RECETTE_6A_6B.md` (ce récap) | tranquility-plan-directeur | 🟡 à pousser |
| `actuel/TRANQUILITY_PLAN_DIRECTEUR_V5_173.md` | tranquility-plan-directeur | 🟡 à pousser |
| `actuel/CARNET_PIEGES_V112.md` | tranquility-carnet-pieges | 🟡 à pousser |
| Journal de bord, entrée du 07/12 complétée | Google Drive perso | voir § 9 |

## 7. Pièges (Carnet V112)

1. Rapport de Cursor recollé, troisième fois (5b à la place de 5c) : détecté par la marque absente de `main.js`.
2. `npm audit fix` renvoie un échec tant qu'il reste des alertes : les `&&` qui suivent ne s'exécutent pas.
3. `kill PID && …` s'arrête si le processus est déjà parti.
4. `npm audit` annonce un correctif pour `tar` que `npm audit fix` n'applique pas (verrou d'electron-builder).
5. Empreinte notée sans algorithme (MD5 et non SHA-256).
6. Electron : splash une seule fois par une marque dans l'adresse effacée par `replaceState` ; flash coupé si l'on cache le rideau d'un coup.
7. macOS : avertissement de fin des apps Intel → arm64 sur Apple Silicon.

## 8. Dettes et points ouverts

- **Étape 6c** : test Android avec Félix. **Étape 6d** : passage au studio (panier 2 et test ATEM). À préparer d'abord : **feuille de recette à cocher** (QR codes, liens, cases).
- **Fiche d'installation** à mettre à jour avant la distribution V1 : arm64 sur Apple Silicon, x64 seulement sur un vrai Mac Intel ; aucun barrage macOS constaté sur le Mac Maison (déjà vu l'app).
- **Patch animé** (MP4) : dette consciente, outil à choisir (tour de table « Flow, oui ou non ? »).
- **Dette outils de fabrication** : `tar`, `glob`, `minimatch` (D390).
- **Panier 3, ajouts** : version absente sous le patch si `/version.js` répond après 1,6 s ; console lisible par un lecteur d'écran pendant le rideau ; léger décalage possible entre le début de l'animation et l'apparition de la fenêtre ; `@import` Google Fonts de la charte embarquée (avertissement console, à retirer de la copie par `sync-core.js`) ; « Commit de la charte : inconnu » dans `sync-core.js` ; `(0.1.0)` dans « À propos ».
- Dossier `Claude outputs/` non suivi dans `tranquility-plan-directeur`.
- Catalogue `docs/CAPCOM_CODES.md` : en-tête « CAPCOM V2 » toujours à renommer (D381) ; aucun nouveau code cette session.
- Design Reference : exceptions de la page d'écoute à reporter (D246, D387) ; Mercury Opening de CAPCOM avec sortie par fondu du flash (D389), à proposer comme correctif commun à la flotte (Loi 2).

## 9. Journal de bord

> **07/12 · CAPCOM** : l'outil d'ordres de tournage a maintenant son écran d'ouverture aux couleurs de la Suite, et sa version d'installation est prête et testée sur les deux types de Mac ; restent un essai sur Android et un passage au studio avant sa première version officielle.

---

## Prompt de continuation

```
[CAPCOM] Route vers la V1 — recette, étapes 6c (Android avec Félix) et 6d (passage au studio), puis CAPCOM V1

Démarrage : sur quel Mac ? Puis git pull de capcom, du Plan Directeur et du Carnet ; lecture du Plan V5.173 (section CAPCOM, « Route vers la V1 », D380, D382, D389 → D391, panier 2 « test au studio ») et du récap SESSION_TRAVAIL_20261207_CAPCOM_ROUTE_V1_ETAPE_5_RECETTE_6A_6B.md.

État : capcom sur d68b88c, version V0.07.12.26. Étapes 0 à 5 faites et testées ; recette 6a (ws corrigé, D390) et 6b (deux DMG validés, arm64 installé sur le Mac Maison, D391) faites. DMG dans capcom/dist (à refabriquer par npm run dist sur un autre Mac ; tranquility-core cloné à côté de capcom, puis npm install).

Suite : (1) feuille de recette à cocher pour 6c et 6d (QR codes, liens cliquables, cases ; panier 2 du Plan : plusieurs téléphones, réseaux du studio, vrai casque NIVEAU AUTO puis MANUEL, Bluetooth, fiches compactes, SANS SON, CPC-411, CPC-107, CPC-108, bip, retard audio, test ATEM ; plus overflow-x: clip et écoute élargie sur Android) ; (2) 6c test Android avec Félix ; (3) 6d passage au studio ; (4) tri des résultats, correctifs bloquants seulement ; (5) CAPCOM V1 (D381) : fiche d'installation à jour (arm64 sur Apple Silicon), distribution à la main (D382) ; puis RENDEZVOUS.

Méthode : une étape à la fois ; chaque prompt Cursor demande un rapport qui commence par « ÉTAPE X — » ; JARVIS cherche dans le fichier une marque du dernier prompt avant d'analyser un rapport (Carnet V111, V112) ; JARVIS relit chaque fichier modifié avant le test ; QR code et liens cliquables pour chaque test ; pas de git depuis le shell de JARVIS ; après npm audit fix ou kill, enchaîner avec « ; » (Carnet V112).
Clôture : récap, Plan, Carnet, phrase du journal de bord (D368).
```

---

*Récap · Tranquility Suite · CAPCOM · 7 décembre 2026 (après-midi) · Mac Maison*
