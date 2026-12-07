# Session de travail — 7 décembre 2026 (soir)
## [CAPCOM] Route vers la V1 — outil témoin ATEM tranché, feuille de recette complétée

*Tranquility Suite · Mac Maison (martinpavloff) · session cloud reliée au Mac Maison · 17 h 29 → 17 h 40 environ*
*Plan Directeur V5.174 → V5.175 · Carnet de pièges V113 → V114 · Décision D394 · CAPCOM inchangé sur `d68b88c` · version V0.07.12.26*

---

## Postes actifs

NAVIGATION · MISSION CONTROL · TERRAIN · MÉMOIRE. SETI : aucun signal.

---

## 1. Démarrage

- Mac Maison. `git pull` des trois dépôts par Martin, tous « Déjà à jour » : `capcom` `d68b88c`, `tranquility-plan-directeur` (V5.174), `tranquility-carnet-pieges` (V113).
- Accès en lecture accordé à JARVIS sur les trois dossiers dès le démarrage (piège V113 appliqué). Lus : Plan V5.174 (section CAPCOM, route vers la V1, D390 → D393, chantiers ouverts), récap `SESSION_TRAVAIL_20261207_CAPCOM_RECETTE_FEUILLE_FICHE_INSTALLATION.md`, Carnet V113. Aucune commande Git depuis le shell de JARVIS.

## 2. Question de PRÉSIDENCE : un autre chantier plus prioritaire ?

Réponse de NAVIGATION, vérifiée dans le Plan : **non**. CAPCOM V1 en tête (reste la recette sur place), RENDEZVOUS juste après (D382) ; READBACK en pause jusqu'à fin février (D358) ; PAYLOAD attend le futur CDD (D359) ; BackUpFlow V2 et HANDSHAKE en tâche de fond ; prochain rendez-vous fixe : audit Surveyor complet vers le 20/12 (D315). Seule tâche CAPCOM faisable à la maison : trancher l'outil témoin ATEM (test D15).

## 3. Outil témoin ATEM (D394)

- Trois options : A Companion sur le Mac portable de Martin (recommandée par JARVIS), B Companion sur le Mac Studio, C aucun témoin. **Option B retenue par PRÉSIDENCE.**
- Conséquences : installation pendant la session administrateur ouverte pour CAPCOM (D1) ; câble réseau entre l'arrière de l'ATEM et le même réseau que le Mac Studio ; Companion reste installé pour le bloc 1 (D240).

## 4. Feuille de recette complétée

- Choix de PRÉSIDENCE : écrire les gestes d'installation dans la feuille plutôt que d'improviser au studio.
- **D15 — Installer Companion sur le Mac Studio** : version de macOS (13.5 au minimum pour Companion 5), téléchargement gratuit sur bitfocus.io/companion, glisser dans Applications, accès au réseau local, Launch GUI. Attendu : page d'administration (localhost:8000), version notée.
- **D16 — Lecture de l'ATEM en écoute seule** (ancien D15 précisé) : adresse relevée dans ATEM Software Control ou ATEM Setup, connexion ATEM ajoutée dans Companion, onglet Variables (caméra à l'antenne, enregistrement, horloge), aucun bouton qui pilote l'ATEM. Attendu : coche verte et informations qui suivent l'ATEM.
- 31 tests au lieu de 30 ; cases déjà cochées gardées (clé de stockage inchangée). **Vérifiée sur iPhone par Martin.**

## 5. Décision

| N° | Décision |
|---|---|
| **D394** | CAPCOM : outil témoin ATEM = Companion sur le Mac Studio, laissé en place ; installation pendant la session administrateur de D1 ; tests D15 (installation) et D16 (lecture en écoute seule) dans la feuille de recette |

## 6. Livrables

| Élément | Où | État |
|---|---|---|
| Recette CAPCOM V1 (D15, D16) | artifact privé | ✅ mise à jour, vérifiée sur iPhone |
| `actuel/SESSION_TRAVAIL_20261207_CAPCOM_COMPANION_TEMOIN_ATEM.md` (ce récap) | tranquility-plan-directeur | 🟡 à pousser |
| `actuel/TRANQUILITY_PLAN_DIRECTEUR_V5_175.md` | tranquility-plan-directeur | 🟡 à pousser |
| `actuel/CARNET_PIEGES_V114.md` | tranquility-carnet-pieges | 🟡 à pousser |
| Journal de bord, entrée du 07/12 | Google Drive perso | voir § 9 |

## 7. Pièges (Carnet V114)

1. Feuille de recette : ne jamais changer sa constante de version pendant une recette (la clé des cases en dépend).
2. Outil tiers sur une machine partagée : vérifier d'abord la version de macOS requise.

## 8. Dettes et points ouverts

- **Étape 6c** : test Android avec Félix (onglet 6c). **Étape 6d** : passage au studio (onglet 6d), avec la session administrateur pour D1 et D15.
- Inchangés : fiche d'installation V1 à vérifier au studio (Remplacer, `(0.1.0)`) ; patch animé (MP4) ; dette des outils de fabrication (D390) ; panier 3 ; en-tête « CAPCOM V2 » du catalogue CPC ; Design Reference (D246, D387, D389) ; dossier `Claude outputs/` non suivi.

## 9. Journal de bord

> **07/12 · CAPCOM** : le dernier détail avant le passage au studio est réglé, l'outil qui vérifiera la liaison avec la table de réalisation sera installé sur le Mac du studio.

---

## Prompt de continuation

```
[CAPCOM] Route vers la V1 — recette sur place : 6c (Android avec Félix) et 6d (passage au studio), tri, puis CAPCOM V1

Démarrage : sur quel Mac ? Puis git pull de capcom, du Plan Directeur et du Carnet ; demander l'accès en lecture aux trois dossiers (capcom, tranquility-plan-directeur, tranquility-carnet-pieges) ; lecture du Plan V5.175 (section CAPCOM, « Route vers la V1 », D380 → D394) et du récap SESSION_TRAVAIL_20261207_CAPCOM_COMPANION_TEMOIN_ATEM.md.

État : capcom sur d68b88c, version V0.07.12.26. Étapes 0 à 5 faites ; recette 6a (D390) et 6b (D391) faites ; feuille de recette « Recette CAPCOM V1 » (D392, https://claude.ai/artifact/PrGKaBCkBTKhktp9rtPWTZ, 31 tests, cocher depuis un seul appareil, ne pas changer sa constante de version) ; fiche d'installation V1 (D393, https://claude.ai/artifact/QnVgyaosW5tUzwoBmo86P4) ; outil témoin ATEM tranché : Companion sur le Mac Studio, laissé en place (D394, tests D15 et D16). DMG dans capcom/dist sur le Mac Maison (à refabriquer par npm run dist sur un autre Mac ; tranquility-core cloné à côté de capcom, puis npm install).

Suite : (1) 6c avec Félix, onglet 6c ; (2) 6d au studio, onglet 6d : session administrateur du Mac Studio ouverte une seule fois pour D1 (CAPCOM) et D15 (Companion, macOS 13.5 minimum), câble réseau à l'arrière de l'ATEM pour D16 ; (3) Martin colle le bilan (« Copier le bilan ») ; tri des résultats, correctifs bloquants seulement (tests Critiques en KO) ; (4) CAPCOM V1 (D381) : version V1, fiche d'installation vérifiée sur place (Remplacer, « À propos »), distribution à la main sur le Mac Studio et le Mac d'Antoine Paley (D382) ; puis RENDEZVOUS.

Méthode : une étape à la fois ; chaque prompt Cursor demande un rapport qui commence par « ÉTAPE X — » ; JARVIS cherche dans le fichier une marque du dernier prompt avant d'analyser un rapport (Carnet V111, V112) ; JARVIS relit chaque fichier modifié avant le test ; QR code et liens cliquables pour chaque test ; pas de git depuis le shell de JARVIS ; après npm audit fix ou kill, enchaîner avec « ; » (Carnet V112).
Clôture : récap, Plan, Carnet, phrase du journal de bord (D368).
```

---

*Récap · Tranquility Suite · CAPCOM · 7 décembre 2026 (soir) · Mac Maison*
