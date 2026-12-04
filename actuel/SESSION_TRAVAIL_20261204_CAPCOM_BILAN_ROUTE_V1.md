# Session de travail — 4 décembre 2026
## [CAPCOM] Bilan du premier direct, route vers la V1, étapes 0 à 2c

*Tranquility Suite · Mac Maison (martinpavloff) · session cloud reliée au Mac Maison · 9 h 05 → 18 h 10 (pause de 11 h 20 à 17 h 40)*
*Plan Directeur V5.169 → V5.170 · Carnet de pièges V108 → V109 → V110 · Décisions D379 → D384 · CAPCOM `378ea27` → `6913dc9`*

---

## Postes actifs

NAVIGATION · MISSION CONTROL · TERRAIN · CONCEPTUALISATION · CODE · QUALITÉ · MÉMOIRE. SETI : aucun signal.

---

## 1. Démarrage

- Mac Maison. `git pull` du Plan (V5.169, récap HANDSHAKE) et du Carnet (V108) par Martin ; accès aux dépôts accordé à JARVIS en lecture (aucune commande Git depuis le shell de JARVIS).
- **Carnet V109 écrit en premier** (V108 intégrale, contrôlée ligne à ligne, + 3 pièges du 03/12 : Hazel et les `.html`, naming vérifié sur des sources anciennes, renommage de repo et GitHub Pages). Écrit directement dans `actuel/` par JARVIS, rotation et push par Martin (`099f594`).
- Conversation Futurness du 03/12 : Martin seul au dispositif, pas de CAPCOM, aucun retour terrain supplémentaire. (JARVIS a d'abord « corrigé » le nom à tort d'après une dictée : piège au Carnet V110.)

## 2. Bilan du direct du 02/12 — arbitrages de PRÉSIDENCE

| Sujet | Décision | D |
|---|---|---|
| Écoute RÉALISATION (canaux 1 et 2 + canal individuel) | **À greffer**, forme B : un canal à écoute élargie, réglé par la régie, qui reçoit aussi ce qui part vers les canaux 1 et 2 ; une fiche reste dans une seule colonne | D379 |
| Réponse à la voix depuis le plateau | **Tiroir** (carnet D240) ; si le besoin revient, vrai lot (micro des téléphones), jamais un septième message qui promet une conversation | D379 |
| Cible multi-régie (D275) | **Tiroir** : une régie à deux voix sur un Mac devient le fonctionnement normal | D379 |
| Liste de polish | **Trois paniers** : 1 = route vers la V1 ; 2 = à juger au studio (liste du Plan) ; 3 = finitions et cas limites | D380 |
| Route | Étapes 0 à 6 : filet, fondations, sécurité du direct, téléphone, écoute RÉALISATION, identité, recette | D380 |
| Nom | **Doctrine D364 appliquée** : tout ce qui précède était du V0 ; builds de route `V0.JJ.MM.AA` ; la sortie de recette devient **CAPCOM V1** | D381 |
| Distribution de la V1 | **À la main** sur le Mac Studio et le Mac d'Antoine Paley, fiche d'installation à jour ; intégration à RENDEZVOUS = premier chantier après la V1 | D382 |

**Panier 1 (route vers la V1), dans l'ordre :** 0. filet (étiquette) · 1. source unique de version, `.impeccable` ignoré · 2. charte embarquée, personne visée en tête de colonne, bouton de mode CPC-201, messages gardés au rechargement de la régie · 3. CHOISIR LE CANAL sans défilement à 6 canaux · 4. écoute RÉALISATION · 5. splash et animation d'ouverture (à partir du patch fixe) · 6. recette : deux DMG, vrai test d'installation, test Android (Félix), passage au studio avec le panier 2 et le test ATEM.

## 3. Construction

| Étape | Contenu | Commit | Test |
|---|---|---|---|
| 0 | Étiquette `v0-beta-direct-02-12` sur `378ea27` (version du direct), poussée | — | ✅ |
| 1 | `versionSuite` = `V0.04.12.26` dans `package.json`, servi par `server.js` (`/version.js`, `no-store`) ; régie et écoute lisent `/version.js` (pied de page vide si absent) ; configuration de fabrication déplacée dans `electron-builder.config.js` (nom du DMG `CAPCOM-V0.04.12.26-${arch}.dmg`, `mac.bundleShortVersion`) ; `.impeccable/config.json` sorti du suivi (D383) | `5a2f706` | ✅ curl, deux pages, DMG arm64 fabriqué, Finder « V0.04.12.26 », app emballée lancée |
| 2a | Charte embarquée (D384, applique D235) : `scripts/sync-core.js` copie octet par octet `../tranquility-core/tranquility-core.css` (`78da3d8`) et 7 polices Fontsource (Lato 300/400/700/900, Open Sans 400/500/600, latin) dans `public/vendor/`, écrit `fonts-local.css` ; `npm run core`, lancé aussi par `predist` ; CSP placée juste après `meta charset`, sans Google ; `.woff2` ajouté aux types du serveur ; fichiers générés enregistrés dans le dépôt | `cc2509b` | ✅ empreinte identique (`a5127a3a…c3ff3`), appel Google refusé en 0 ms, Lato local chargé, Wi-Fi coupé : régie et écoute intactes |
| 2b | La personne à qui la régie parle seule passe en tête de sa colonne (`rangAuditeur` → −1), sans aucun redessin ajouté | `dc2f0f9` | ✅ iPhone + 3 onglets : ZOÉ remonte en tête à l'arrivée de CÉLINE, son sans coupure |
| 2c | Sans micro, le bouton de mode reste cliquable, grisé par `aria-disabled`, et répond CPC-201 comme les touches | `6913dc9` | ✅ clic et Option : CPC-201 ; avec micro : bascule normale |

Chaque passage de Cursor relu dans le fichier par JARVIS (comparaison avec le rapport) avant le test.

## 4. Décisions

| N° | Décision |
|---|---|
| **D379** | CAPCOM, tri du débrief : écoute RÉALISATION à greffer (forme B, canal à écoute élargie réglé par la régie) ; réponse à la voix depuis le plateau en tiroir ; cible multi-régie en tiroir (révise D275) |
| **D380** | CAPCOM, polish en trois paniers et route vers la V1 en sept étapes (0 à 6), chacune testée et enregistrée |
| **D381** | CAPCOM, doctrine D364 appliquée (révise D234 et D365) : prototype, console et bêta du direct = V0 ; builds de route `V0.JJ.MM.AA` ; la version qui sort de la recette = CAPCOM V1, avec un petit événement auprès de l'équipe. Correspondance pour les archives : « V1 » de D234 = prototype V0, « V2 » = console V0 ; étiquettes Git `v1-prototype` et `v2-web-avant-electron` conservées |
| **D382** | CAPCOM V1 distribuée à la main (Mac Studio + Mac d'Antoine Paley, AirDrop ou SwissTransfer, fiche d'installation à jour) ; RENDEZVOUS = premier chantier après la V1 |
| **D383** | CAPCOM, source unique de version : champ `versionSuite` de `package.json`, lu par la régie, l'écoute, le nom du DMG et le Finder ; le champ `version` (0.1.0) reste, exigé par electron-builder, et devient le numéro de build interne |
| **D384** | CAPCOM, charte et polices embarquées (applique D235) : copie exacte refaite avant chaque fabrication, polices Fontsource (licence OFL), CSP sans Google ; le Mac qui fabrique doit avoir `tranquility-core` cloné à côté de `capcom` |

## 5. Livrables

| Élément | Dépôt | État |
|---|---|---|
| `actuel/CARNET_PIEGES_V109.md` | tranquility-carnet-pieges | ✅ `099f594` |
| Étiquette `v0-beta-direct-02-12` | capcom | ✅ |
| Étapes 1, 2a, 2b, 2c | capcom | ✅ `5a2f706`, `cc2509b`, `dc2f0f9`, `6913dc9` |
| `QR_CAPCOM_ecoute_Mac_Maison.png` (fichier de test) | — | ✅ livré |
| `actuel/SESSION_TRAVAIL_20261204_CAPCOM_BILAN_ROUTE_V1.md` (ce récap) | tranquility-plan-directeur | 🟡 à pousser |
| `actuel/TRANQUILITY_PLAN_DIRECTEUR_V5_170.md` | tranquility-plan-directeur | 🟡 à pousser |
| `actuel/CARNET_PIEGES_V110.md` | tranquility-carnet-pieges | 🟡 à pousser |
| Journal de bord, entrée du 04/12 | Google Drive perso | 🟡 |

## 6. Pièges (Carnet V110)

1. Nom propre « corrigé » à tort d'après une dictée (Futurness).
2. `tranquility-core.css` appelle Google Fonts : embarquer la charte, c'est aussi embarquer les polices et retirer Google de la CSP (refus immédiat au lieu d'une attente), CSP placée avant la charte.
3. Serveur maison : une extension absente de `TYPES_MIME` répond « introuvable » (`.woff2`).
4. `CFBundleShortVersionString` accepte `V0.04.12.26` ; le champ `version` semver reste exigé et devient `CFBundleVersion`.
5. Ancien rapport de Cursor recollé après une pause : vérifier que le rapport correspond au prompt en cours et contrôler le fichier réel.
6. « Pas de version sur l'écoute » : petit texte en bas de page sorti de la fenêtre ; contrôler l'élément dans le navigateur intégré avant de soupçonner le code.
7. `npm audit` passé de 6 alertes modérées à 8 (dont 2 hautes) après l'ajout des paquets de polices (fichiers sans code) : à examiner à la recette, jamais de `npm audit fix` en cours de route.

## 7. Dettes et points ouverts

- **Étape 2d** (prochaine) : messages du plateau perdus si la régie recharge sa page ; une décision de conception à trancher (garde côté serveur) avant de coder.
- Panier 3, ajouts du jour : « VERSION INCONNUE » sans code CPC si `versionSuite` manque ; phrase « Commit de la charte : inconnu » du script ; personne visée masquée si des fiches URGENT remplissent toute la colonne (deux ou trois URGENT simultanés).
- Catalogue `docs/CAPCOM_CODES.md` : en-tête « CAPCOM V2 · catalogue V0.8 » à renommer selon D381 à la prochaine mise à jour du catalogue.
- `npm audit` : 8 alertes dans les outils de fabrication, à regarder à la recette (étape 6).
- Règle permanente Hazel (`.html` → `~/Downloads/HTML/`) : à corriger par PRÉSIDENCE dans les instructions du projet.
- Préférence notée : pour chaque test, JARVIS fournit un QR code et des liens cliquables.

## 8. Journal de bord

> **04/12 · CAPCOM** : bilan du premier direct fait, l'outil prend la route de sa première version officielle et fonctionne désormais même sans accès à Internet au studio.

---

## Prompt de continuation

```
[CAPCOM] Route vers la V1 — étape 2d (messages gardés au rechargement de la régie), puis étape 3

Démarrage : sur quel Mac ? Puis git pull de capcom, du Plan Directeur et du Carnet ; lecture du Plan V5.170 (section CAPCOM, « Route vers la V1 ») et du récap SESSION_TRAVAIL_20261204_CAPCOM_BILAN_ROUTE_V1.md.

État : capcom sur 6913dc9, version V0.04.12.26 (D381, D383). Étiquette v0-beta-direct-02-12 = version du direct. Étapes 0, 1, 2a, 2b, 2c faites et testées (D380). Charte et polices embarquées (D384) : sur un nouveau Mac, tranquility-core doit être cloné à côté de capcom, puis npm install.

Suite : (2d) messages du plateau perdus si la régie recharge sa page : lire server.js et regie.html, proposer le mécanisme (garde côté serveur) en options avec recommandation, mini-plan, puis prompts Cursor ; (3) CHOISIR LE CANAL sans défilement avec 6 canaux ; (4) écoute RÉALISATION, forme B (D379), mini-plan dédié ; (5) splash et animation ; (6) recette.

Méthode : une étape à la fois ; JARVIS relit chaque fichier modifié avant le test ; QR code et liens cliquables fournis pour chaque test ; pas de git depuis le shell de JARVIS.
Clôture : récap, Plan, Carnet, phrase du journal de bord (D368).
```

---

*Récap · Tranquility Suite · CAPCOM · 4 décembre 2026 · Mac Maison*
