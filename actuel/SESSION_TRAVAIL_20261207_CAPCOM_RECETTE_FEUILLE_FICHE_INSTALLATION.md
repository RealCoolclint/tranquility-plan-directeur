# Session de travail — 7 décembre 2026 (fin d'après-midi)
## [CAPCOM] Route vers la V1 — préparation de la recette : feuille à cocher et fiche d'installation V1

*Tranquility Suite · Mac Maison (martinpavloff) · session cloud reliée au Mac Maison · 16 h 48 → 17 h 30 environ*
*Plan Directeur V5.173 → V5.174 · Carnet de pièges V112 → V113 · Décisions D392 → D393 · CAPCOM inchangé sur `d68b88c` · version V0.07.12.26*

---

## Postes actifs

MÉMOIRE · QUALITÉ · TERRAIN, avec NAVIGATION et MISSION CONTROL de garde. SETI : aucun signal.

---

## 1. Démarrage

- Mac Maison. `git pull` des trois dépôts par Martin, tous « Déjà à jour » : `capcom` `d68b88c`, `tranquility-plan-directeur` `8b2630a` (V5.173), `tranquility-carnet-pieges` `6b95d93` (V112). Dossier `Claude outputs/` toujours non suivi dans le dépôt du Plan.
- Accès en lecture accordé à JARVIS sur `tranquility-plan-directeur`, `capcom`, puis `tranquility-carnet-pieges` (pour la clôture). Lus : Plan V5.173 (D240, D380 → D391, panier 2), récap du 07/12 après-midi, `server.js` (port 3000, adresses d'écoute), `ecoute.html` (libellés), `docs/CAPCOM_CODES.md` (catalogue V0.8). Aucune commande Git depuis le shell de JARVIS.

## 2. Arbitrage de départ

PRÉSIDENCE, à la maison, propose de passer à un autre chantier. Arrêt de NAVIGATION : le Plan place RENDEZVOUS **après** CAPCOM V1 ; quatre options présentées (A feuille de recette CAPCOM, B RENDEZVOUS authentification ADMIN, C BackUpFlow V2, D galaxie G1). **Option A retenue** : rester sur la route avec le travail faisable sans studio.

## 3. Feuille de recette à cocher (D392)

- Format : option A sur trois (page web à cocher, contre document à imprimer et tableau).
- Page web privée **« Recette CAPCOM V1 »** (artifact, charte sombre de la Suite, sans emoji, titres en capitales) : onglet **6c Android** (15 tests, C0 à C14 : régie prête, QR scanné, inscription sans défilement, page qui ne glisse pas de côté, raccourci écran d'accueil, son, écoute élargie, Bluetooth, écran allumé, écran verrouillé, CHOISIR LE CANAL, six messages, CPC-411, BIP, coupure Wi-Fi) ; onglet **6d Studio** (15 tests, D1 à D15 : installation sur le Mac Studio, QR sur le réseau du studio, téléphones sur le Wi-Fi du plateau, AUTRE ADRESSE, CPC-107, CPC-108, quatre téléphones ou plus, fiches compactes et mini, vrai casque NIVEAU AUTO, NIVEAU MANUEL, CPC-209, SANS SON, bip par le haut-parleur, retard audio, lecture de l'ATEM) ; onglet **Outils** (générateur de QR code, liens régie et écoute en `localhost`, catalogue CPC, bilan).
- Chaque test : gestes, résultat attendu, étiquette Critique ou Observation, OK / KO / pas testé, remarque. Bouton **Copier le bilan** pour le tri de l'étape 4.
- QR code de la page envoyé à Martin (`QR_Recette_CAPCOM.png`). **Testée sur iPhone** : case gardée au rechargement, QR affiché par le générateur.

## 4. Fiche d'installation V1 (D393)

- Fiche bêta du 30/11 lue (structure bonne, huit points à jour). Recommandation suivie : **nouveau doc Claude « CAPCOM V1 — Fiche d'installation sur Mac »**, la bêta reste intacte.
- Contenu : session administrateur ; choix du fichier par la puce (arm64 / x64) et interdiction du x64 sur puce Apple ; AirDrop ou SwissTransfer ; Remplacer si une ancienne version est installée ; premier lancement et autorisations inchangés ; vérification enrichie (écran d'ouverture, trois canaux, LIAISON EN LIGNE, QR, version dans « À propos ») ; problèmes (CPC-305, autres codes, « endommagé », WhatsApp en secours). Validée par Martin.

## 5. Décisions

| N° | Décision |
|---|---|
| **D392** | CAPCOM : feuille de recette à cocher (page web privée, 6c 15 tests, 6d 15 tests, outils QR et bilan) ; QR d'écoute jamais préimprimé ; cocher depuis un seul appareil ; installation de l'outil témoin ATEM à valider par PRÉSIDENCE |
| **D393** | CAPCOM : nouvelle fiche d'installation V1 (doc Claude), bêta gardée ; prérequis administrateur, arm64 / x64 selon la puce, Remplacer, vérification enrichie, CPC-305 |

## 6. Livrables

| Élément | Où | État |
|---|---|---|
| Recette CAPCOM V1 (page à cocher) | artifact privé | ✅ publiée, testée sur iPhone |
| `QR_Recette_CAPCOM.png` | conversation | ✅ envoyé |
| CAPCOM V1 — Fiche d'installation sur Mac | doc Claude | ✅ rédigée, validée |
| `actuel/SESSION_TRAVAIL_20261207_CAPCOM_RECETTE_FEUILLE_FICHE_INSTALLATION.md` (ce récap) | tranquility-plan-directeur | 🟡 à pousser |
| `actuel/TRANQUILITY_PLAN_DIRECTEUR_V5_174.md` | tranquility-plan-directeur | 🟡 à pousser |
| `actuel/CARNET_PIEGES_V113.md` | tranquility-carnet-pieges | 🟡 à pousser |
| Journal de bord, entrée du 07/12 | Google Drive perso | voir § 9 |

## 7. Pièges (Carnet V113)

1. QR d'écoute jamais préimprimé : son adresse change avec le réseau.
2. Page artifact : cases gardées par appareil, transmettre par « Copier le bilan ».
3. Liste récursive du dépôt `capcom` trop longue (node_modules, dist) : lister sans récursion.
4. Bibliothèque en ligne (cdnjs) non vérifiable depuis le shell de JARVIS : faire tester sur l'appareil réel.
5. Carnet synchronisé illisible par son nom avec l'outil Projects : demander l'accès au dossier dès le démarrage.

## 8. Dettes et points ouverts

- **Étape 6c** : test Android avec Félix (feuille, onglet 6c). **Étape 6d** : passage au studio (onglet 6d).
- **Test D15 (ATEM)** : installer ou non l'outil témoin (Companion), et sur quel Mac, à trancher par PRÉSIDENCE avant la séance.
- **Fiche d'installation V1**, à vérifier au studio : macOS redemande-t-il « Ouvrir quand même » après Remplacer ; `(0.1.0)` dans « À propos » (panier 3).
- Inchangés depuis le récap précédent : patch animé (MP4) ; dette des outils de fabrication (`tar`, `glob`, `minimatch`, D390) ; panier 3 ; en-tête « CAPCOM V2 » du catalogue CPC (D381) ; Design Reference (D246, D387, D389) ; dossier `Claude outputs/` non suivi.

## 9. Journal de bord

> **07/12 · CAPCOM** : la feuille de test et la fiche d'installation de la première version officielle sont prêtes ; il reste un essai sur Android et un passage au studio avant la sortie.

---

## Prompt de continuation

```
[CAPCOM] Route vers la V1 — recette sur place : 6c (Android avec Félix) et 6d (passage au studio), tri, puis CAPCOM V1

Démarrage : sur quel Mac ? Puis git pull de capcom, du Plan Directeur et du Carnet ; demander l'accès en lecture aux trois dossiers (capcom, tranquility-plan-directeur, tranquility-carnet-pieges) ; lecture du Plan V5.174 (section CAPCOM, « Route vers la V1 », D380 → D393) et du récap SESSION_TRAVAIL_20261207_CAPCOM_RECETTE_FEUILLE_FICHE_INSTALLATION.md.

État : capcom sur d68b88c, version V0.07.12.26. Étapes 0 à 5 faites ; recette 6a (D390) et 6b (D391) faites ; feuille de recette à cocher « Recette CAPCOM V1 » publiée (D392, https://claude.ai/artifact/PrGKaBCkBTKhktp9rtPWTZ, cocher depuis un seul appareil) ; fiche d'installation V1 rédigée (D393, https://claude.ai/artifact/QnVgyaosW5tUzwoBmo86P4). DMG dans capcom/dist sur le Mac Maison (à refabriquer par npm run dist sur un autre Mac ; tranquility-core cloné à côté de capcom, puis npm install).

Suite : (1) avant le studio, trancher l'outil témoin ATEM (test D15 : Companion, sur quel Mac) ; (2) 6c avec Félix, onglet 6c de la feuille ; (3) 6d au studio, onglet 6d ; (4) Martin colle le bilan (« Copier le bilan ») ; tri des résultats, correctifs bloquants seulement (tests Critiques en KO) ; (5) CAPCOM V1 (D381) : version V1, fiche d'installation vérifiée sur place (Remplacer, « À propos »), distribution à la main sur le Mac Studio et le Mac d'Antoine Paley (D382) ; puis RENDEZVOUS.

Méthode : une étape à la fois ; chaque prompt Cursor demande un rapport qui commence par « ÉTAPE X — » ; JARVIS cherche dans le fichier une marque du dernier prompt avant d'analyser un rapport (Carnet V111, V112) ; JARVIS relit chaque fichier modifié avant le test ; QR code et liens cliquables pour chaque test ; pas de git depuis le shell de JARVIS ; après npm audit fix ou kill, enchaîner avec « ; » (Carnet V112).
Clôture : récap, Plan, Carnet, phrase du journal de bord (D368).
```

---

*Récap · Tranquility Suite · CAPCOM · 7 décembre 2026 (fin d'après-midi) · Mac Maison*
