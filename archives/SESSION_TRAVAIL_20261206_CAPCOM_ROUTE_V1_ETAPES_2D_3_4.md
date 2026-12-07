# Session de travail — 6 et 7 décembre 2026
## [CAPCOM] Route vers la V1, étapes 2d, 3 et 4

*Tranquility Suite · Mac Maison (martinpavloff) · session cloud reliée au Mac Maison · 06/12 : 13 h 18 → 14 h 36 · 07/12 : 8 h 32 → 10 h 35*
*Plan Directeur V5.171 → V5.172 · Carnet de pièges V110 → V111 · Décisions D386 → D388 · CAPCOM `6913dc9` → `fe71833` (+ version V0.07.12.26)*

---

## Postes actifs

NAVIGATION · MISSION CONTROL · CONCEPTUALISATION · TERRAIN · CODE · QUALITÉ · MÉMOIRE. SETI : aucun signal.

---

## 1. Démarrage

- Mac Maison. `git pull` de `capcom` (`6913dc9`), du Plan et du Carnet par Martin, rien de nouveau ; accès en lecture au dossier `~/Documents/GitHub` accordé à JARVIS (aucune commande Git depuis le shell de JARVIS).
- Le Plan était passé en **V5.171** le 05/12 (note Reviewer AI, D385) : rien ne change pour CAPCOM, la route vers la V1 (D380) est intacte, l'étape 2d est bien la prochaine.

## 2. Étape 2d — messages gardés au rechargement de la régie (D386)

**Constat (lecture de `server.js` et `regie.html`)** : le serveur transmettait un message du plateau à la page régie puis l'oubliait ; seule la page le gardait. Un rechargement effaçait tout message non vu, URGENT : COUPER compris. Un message envoyé régie absente était déjà sûr (CPC-106).

**Arbitrage de PRÉSIDENCE** : option A sur trois (le serveur garde le carnet), contre B (carnet dans le navigateur : deux vérités) et C (simple avertissement). Question de PRÉSIDENCE : « que devient le carnet au long terme ? » → **une corbeille d'arrivée, pas une archive** : au plus un message par sorte et par personne, vidé au VU, au départ définitif de la personne, à l'arrêt de CAPCOM ; rien sur le disque. **Exception validée : URGENT : COUPER survit au départ jusqu'au VU.**

| Prompt | Fichier | Contenu |
|---|---|---|
| 1 | `server.js` | Carnet en mémoire (`carnets`, prénom, canal, `parti`) ; dépôt à chaque message accepté ; `message-vu` de la régie ; `oublierCarnetAuDepart` aux deux sorties définitives (URGENT gardé) ; `{ type: "carnet" }` envoyé à la régie juste après `listeners` |
| 2 | `regie.html` | `signalerVu` à chaque VU (avant les tests locaux) ; entrées locales avec canal et `parti` ; `garderUrgentAuDepart` au départ ; `restaurerCarnet` (remplace le carnet local, rouvre les bandeaux URGENT, aucun ré-accusé) ; bandeau URGENT d'une personne partie avec le prénom et le canal du carnet |

Test (sept scénarios, iPhone) : messages retrouvés au rechargement avec leur heure d'arrivée d'origine, VU respecté, URGENT d'une personne partie retrouvé puis effacé au VU. ✅ — commit **`655ce2f`**.

## 3. Étape 3 — CHOISIR LE CANAL sans défilement à 6 canaux (D387)

**Constat** : une colonne de touches de 88 px ; à 6 canaux, le panneau et l'écran d'inscription débordent sur un iPhone SE (~550 px utiles).

**Arbitrages de PRÉSIDENCE** : option C (une colonne jusqu'à 3 canaux, deux colonnes de 64 px dès 4, numéro au-dessus du nom), écran d'inscription inclus ; puis, l'inscription débordant encore (champs prénom et poste), option B : **ÉCOUTER collé en bas de l'écran**.

| Prompt | Fichier | Contenu |
|---|---|---|
| 1 | `ecoute.html` | Classe `choix-dense` dès 4 canaux ; « CANAL N » au-dessus du nom ; `aria-label` « CANAL N — NOM » |
| 2 | `ecoute.html` | `.barre-valider` collante autour de ÉCOUTER (inscription seule) ; « — ACTUEL » lu en mode dense ; dernière touche impaire sur toute la largeur. Cursor a dû rendre le défilement à la page (`.app-main` en `overflow: visible`, `overflow-x: clip`) : **exception consciente à `tranquility-core`**, commentée |

Mesures Cursor (375 × 550) : panneau de 407 px à 6 canaux ; ÉCOUTER visible à 2, 5 et 6 canaux. Test iPhone (2 à 6 canaux, retour à 3) ✅ — commit **`ab1083e`**.

## 4. Étape 4 — écoute RÉALISATION (D388, précise D379)

**Cahier validé par PRÉSIDENCE** : un canal élargi entend tout ce qui part vers les **autres canaux** (et TOUS), jamais une parole individuelle ; bascule ÉCOUTE ÉLARGIE dans MODIFIER LES CANAUX ; **canal 3 RÉALISATION élargi par défaut** ; mention sur la touche ; liseré des fiches qui entendent ; téléphone : cadre rouge, ligne « d'où vient la voix », rappel « · ÉCOUTE ÉLARGIE ».

Mini-plan en trois sous-étapes (4a serveur, 4b régie, 4c téléphone), une seule règle écrite à l'identique dans la régie et le téléphone.

| Sous-étape | Fichier | Contenu |
|---|---|---|
| 4a | `server.js` | Canal `{ id, label, elargie }` ; trois canaux de départ, le 3 élargi ; message `canal-elargir` ; un canal créé naît normal |
| 4b | `regie.html` | `canalEntend` (son et liseré) ; mention ÉCOUTE ÉLARGIE ; bascule en mode édition, ligne sur deux rangées en 72 px ; correctif : mention noire sur la touche rouge |
| 4c | `ecoute.html` | `monCanalElargi`, `regieParleIci` élargi (cadre, voyant et mesure du son suivent) ; ligne « d'où vient la voix » ; rappel |

Test (iPhone en RÉALISATION, onglet muet en canal 1, sept scénarios, dont la parole individuelle restée privée) ✅ — commit **`fe71833`**.

## 5. Décisions

| N° | Décision |
|---|---|
| **D386** | CAPCOM : le serveur garde les messages du plateau non vus (corbeille, pas archive ; URGENT gardé après un départ jusqu'au VU) |
| **D387** | CAPCOM : CHOISIR LE CANAL et inscription sans défilement à 6 canaux ; ÉCOUTER collé en bas de l'inscription ; exception `tranquility-core` sur la page d'écoute |
| **D388** | CAPCOM : écoute élargie (autres canaux, jamais la parole individuelle) ; canal 3 RÉALISATION élargi par défaut ; une seule règle pour la régie et le téléphone |

## 6. Livrables

| Élément | Dépôt | État |
|---|---|---|
| Étapes 2d, 3, 4 | capcom | ✅ `655ce2f`, `ab1083e`, `fe71833` |
| Version V0.07.12.26 (`versionSuite`) | capcom | 🟡 à pousser |
| `actuel/SESSION_TRAVAIL_20261206_CAPCOM_ROUTE_V1_ETAPES_2D_3_4.md` (ce récap) | tranquility-plan-directeur | 🟡 à pousser |
| `actuel/TRANQUILITY_PLAN_DIRECTEUR_V5_172.md` | tranquility-plan-directeur | 🟡 à pousser |
| `actuel/CARNET_PIEGES_V111.md` | tranquility-carnet-pieges | 🟡 à pousser |
| Journal de bord, entrée du 07/12 (« Semaine du 7 décembre ») | Google Drive perso | ✅ écrit par JARVIS |

## 7. Pièges (Carnet V111)

1. Ancien rapport de Cursor recollé, **récidive** (deux fois) : détecté par la lecture du fichier, jamais par le rapport ; chercher d'abord une marque du dernier prompt dans le fichier.
2. État gardé par la page seule : perdu au rechargement ; le serveur doit le tenir, et le nettoyage local suivre ses règles.
3. Bouton collant inerte dans une page Tranquility (défilement interne de `.app-main`, `overflow-x: hidden`).
4. Texte ajouté dans un composant à état actif : écrire aussi la règle de l'état actif.

## 8. Dettes et points ouverts

- **Étape 5** (prochaine) : splash et animation d'ouverture, à partir du patch fixe (D233, D284) ; atelier de design, Mercury Opening commun des apps Electron de la Suite.
- **Étape 6** : recette (deux DMG, vrai test d'installation, test Android avec Félix, passage au studio avec le panier 2 et le test ATEM, `npm audit`).
- Panier 3, ajouts : accusé perdu dans la fraction de seconde avant l'accusé (CPC-106 du côté sûr) ; prénom et canal d'un URGENT de personne partie figés ; URGENT de personne partie sans ÉQUIPE À VOIR ; VU glissé entre `listeners` et `carnet` ; bande vide sous ÉCOUTER sur grand écran ; `overflow-x: clip` avant iOS 16 ; écran de veille du téléphone sans la mention d'écoute élargie.
- Catalogue `docs/CAPCOM_CODES.md` : en-tête « CAPCOM V2 » toujours à renommer selon D381 (aucun nouveau code cette session).
- Design Reference : deux exceptions de page d'écoute à reporter (toasts en haut, D246 ; défilement de page, D387).

## 9. Journal de bord

> **07/12 · CAPCOM** : l'outil d'ordres de tournage ne perd plus aucun message en cas de fausse manip, s'adapte aux gros dispositifs et donne au réalisateur une écoute de tous les ordres ; reste l'habillage avant sa première version officielle.

---

## Prompt de continuation

```
[CAPCOM] Route vers la V1 — étape 5 (splash et animation d'ouverture), puis étape 6 (recette)

Démarrage : sur quel Mac ? Puis git pull de capcom, du Plan Directeur et du Carnet ; lecture du Plan V5.172 (section CAPCOM, « Route vers la V1 », D233, D279, D284, D386 → D388) et du récap SESSION_TRAVAIL_20261206_CAPCOM_ROUTE_V1_ETAPES_2D_3_4.md.

État : capcom sur fe71833 + commit de version V0.07.12.26 (D381, D383). Étapes 0 à 4 faites et testées (D380, D386 → D388) : messages gardés par le serveur, CHOISIR LE CANAL à 6 canaux, canal 3 RÉALISATION en écoute élargie. Sur un nouveau Mac : tranquility-core cloné à côté de capcom, puis npm install.

Suite : (5) splash et animation d'ouverture, à partir du patch maître (public/assets/PATCH_Capcom.png) : lire main.js, regarder comment les autres apps Electron de la Suite ouvrent (Mercury Opening commun, D233), proposer en options avec recommandation, mini-plan, puis prompts Cursor ; checklist identité visuelle (patch, splash, animation) ; (6) recette : deux DMG, vrai test d'installation, test Android avec Félix, passage au studio (panier 2, test ATEM), npm audit. Puis CAPCOM V1 et distribution (D382), puis RENDEZVOUS.

Méthode : une étape à la fois ; JARVIS cherche dans le fichier une marque du dernier prompt avant d'analyser un rapport de Cursor (Carnet V111) ; JARVIS relit chaque fichier modifié avant le test ; QR code et liens cliquables pour chaque test ; pas de git depuis le shell de JARVIS.
Clôture : récap, Plan, Carnet, phrase du journal de bord (D368).
```

---

*Récap · Tranquility Suite · CAPCOM · 6 et 7 décembre 2026 · Mac Maison*
