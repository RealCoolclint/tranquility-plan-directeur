# Session de travail — 18 et 19 décembre 2026
## Tranquility Suite — GUIDO · audit, « rien ne se perd », mise en page et densité, V0.18.12.26 en ligne

*Mac Maison (martinpavloff) · Martin + JARVIS + Cursor*
*Postes actifs : CONCEPTUALISATION · UX ET UI · CODE · QUALITÉ · MÉMOIRE · TERRAIN (essais sur papier) · SÉCURITÉ (empreinte JSZip)*

---

## Contexte

Reprise sur le Mac Maison. La documentation de naissance de GUIDO (Plan V6.13, D419 → D421) était déjà poussée : le chantier a commencé par l'audit de conformité du code écrit sans Cursor (D419), puis s'est transformé en vraie session produit après l'essai de PRÉSIDENCE sur d'autres documents. Toutes les modifications de code sont passées par Cursor.

---

## Ce qui a été fait

### 1. Audit de conformité (18/12)
- Charte : conforme sur les règles non négociables. Écarts corrigés : couleurs et rayons en dur, messages d'erreur en minuscules. La fiche blanche est une **exception légitime** (objet papier, précédent Manifest), à acter dans la fiche produit.
- Workflow Captif : Loi 2 (découpage dépendant de la mise en forme du Word, piste d'un modèle de conducteur officiel) et Loi 3 (passage silencieux de 3 à 2 fiches par A4, corrigé par **GDO-403**).
- Au passage : insert en gras pris pour une partie (corrigé), GDO-402 répété à chaque frappe (corrigé), **empreinte d'intégrité sur JSZip** (SÉCURITÉ), texte d'aide en 12 px.

### 2. « Rien ne se perd » (18/12, D422)
- Essai de PRÉSIDENCE sur la description YouTube de l'entretien Geffray : « une catastrophe ». Des chapitres en gras consécutifs devenaient des parties vides, **supprimées en silence (10 lignes sur 22)**.
- Désormais : une partie vide devient un intertitre, les lignes du Word qui ressemblent à une convention de la zone 2 sont protégées, et la **preuve « N lignes du script → M sur les fiches »** s'affiche à chaque rendu, avec **GDO-503** si les chiffres diffèrent (contrôle aussi au chargement du Word).

### 3. Bande scotch (18-19/12, D423)
- Bord vierge pour fixer la fiche sur la carte postale : 4 côtés par défaut, haut et bas en option, 5 à 20 mm, repère pointillé. 10 mm puis 6 mm par défaut (le scotch est posé à cheval sur le bord).

### 4. Mise en page (18-19/12, D424)
- Conducteur de référence fourni par PRÉSIDENCE : `conducteur_interview_geffray.docx` (4 thèmes en Titre 1, sous-blocs « ÉLÉMENTS DE CONTEXTE » en gras et « Questions : » en Titre 2, 58 lignes, ~8 200 caractères).
- **Deux niveaux de titres** : le plus haut niveau crée les thèmes, les niveaux inférieurs et le gras deviennent des intertitres (`##` dans la zone 2).
- **Texte en continu** : un thème ne force plus une nouvelle fiche ; trait épais + titre dans le flux, jamais seul en bas d'une fiche.
- **En-tête minimal** (titre du document, « 03 / 09 ») ; rappel du thème proposé par JARVIS et refusé par PRÉSIDENCE ; **pied supprimé**.

### 5. Densité et lisibilité (18-19/12, D425)
- Objectif de PRÉSIDENCE : 5 fiches pour une interview (déjà obtenu en imprimant le Word à 55 %). Parcours mesuré par Cursor sur le conducteur d'essai : **14 → 13 → 9 → 7 → 5 fiches**, preuve 58 → 58 à chaque étape.
- Texte de la fiche en **noir pur à 100 %**, questions **8 pt**, contexte et lancements **7 pt** (87,5 %), interligne 1,15, côtés 6 mm, marge de sécurité d'une demi-ligne.
- **Le vrai levier** : `tranquility-core.css` impose `font-family: 'Open Sans'`, `font-size: 0.9rem` et une couleur gris-bleu à `p`, `span`, `li` (et une taille à `small`). Les questions sortaient en 14,4 px Open Sans gris-bleu **depuis la V0.17**, quel que soit le curseur de taille. Neutralisé dans la fiche (`inherit`).
- **Test sur papier validé par PRÉSIDENCE le 19/12** : aucune ligne coupée, lecture à bout de bras, scotch sur 6 mm.

### 6. Détecteur Impeccable (18/12, D426)
- Le skill Impeccable de Cursor (hook utilisateur, tous les dépôts) bloquait toute écriture : il conteste Lato, le liseré des toasts et le contraste des boutons d'accent (charte de la Suite), et confond écran sombre et papier blanc. Cursor avait deux fois créé une exception de lui-même.
- Route retenue : **la charte prime** ; `.impeccable/config.json` versionné (Lato en valeur seule ; `side-tab` et `low-contrast` limités à `index.html`), chaque exception avec sa raison ; `.gitignore` créé (`.DS_Store`, cache et réglages locaux d'Impeccable).

### 7. Mise en ligne (19/12, D427)
- `guido` : `ef04c97` (sauvegarde d'étape) puis **`8e487f4` V0.18.12.26**, poussé (`5174d62..8e487f4`), version en ligne vérifiée par PRÉSIDENCE. README à jour.

### 8. Clôture de la séance RENDEZVOUS du 16/12 (versée, D428 → D430)
- Jamais inscrite au Plan ni au Registre : ses décisions prennent D428 → D430, son récap rejoint `archives/`, ses deux pièges entrent au Carnet V129, sa phrase entre au journal de bord.

---

## Décisions actées

| N° | Décision |
|---|---|
| D422 | GUIDO : rien ne se perd, preuve « N → M », GDO-503 |
| D423 | GUIDO : bande scotch (4 côtés par défaut ou haut et bas, 6 mm par défaut) |
| D424 | GUIDO : deux niveaux de titres, texte en continu, en-tête minimal, pas de pied (révise D420-3) |
| D425 | GUIDO : densité et lisibilité, 8 / 7 pt, noir pur, demi-ligne de sécurité, 5 fiches validées sur papier (révise D420) |
| D426 | La charte de la Suite prime sur Impeccable ; réglage commun et deux questions de charte à traiter pour toute la Suite |
| D427 | GUIDO V0.18.12.26 en ligne (`8e487f4`), audit de conformité soldé, statut V0 maintenu |
| D428 | RENDEZVOUS : mot de passe temporaire aléatoire (16/12) |
| D429 | RENDEZVOUS : une adresse = un profil, RDV-417 (16/12) |
| D430 | RENDEZVOUS : profil de test officiel, registre nettoyé (16/12) |

---

## Livrables

| Fichier | Où | État |
|---|---|---|
| GUIDO V0.18.12.26 (`index.html`, `CHANGELOG.md`, `README.md`, `docs/GUIDO_CODES.md`, `.impeccable/config.json`, `.gitignore`) | dépôt `guido` | ✅ poussé, `8e487f4`, en ligne |
| `TRANQUILITY_PLAN_DIRECTEUR_V6_14.md` | `tranquility-plan-directeur/actuel/` | 🟡 à pousser (V6.13 aux archives) |
| `TRANQUILITY_REGISTRE_DECISIONS.md` (D422 → D430) | `tranquility-plan-directeur/actuel/` | 🟡 à pousser |
| Ce récap | `tranquility-plan-directeur/actuel/` | 🟡 à pousser (récap du 17/12 aux archives) |
| `SESSION_TRAVAIL_20261216_RENDEZVOUS_SECURITE_MOT_DE_PASSE.md` | `tranquility-plan-directeur/archives/` | 🟡 à pousser |
| `surveyor/REGISTRE_FLOTTE.md`, `TRANQUILITY_WORKFLOW_ASSIST.md`, `TRANQUILITY_CODES_ERREUR.md` | `tranquility-plan-directeur/` | 🟡 à pousser |
| `CARNET_PIEGES_V129.md` (+13 pièges) | `tranquility-carnet-pieges/actuel/` | 🟡 à pousser (V128 aux archives) |
| Phrases du journal de bord (19/12 GUIDO, 16/12 RENDEZVOUS) | Google Doc « 2026-12 · Décembre » | ✅ écrites par JARVIS |

---

## Pièges découverts (versés au Carnet V129)

- `[MÉTHODE]` Rapport de Cursor recollé à l'identique (presse-papiers) : vérifier qu'un rapport répond au dernier prompt.
- `[MÉTHODE]` Une app de transformation de documents se teste sur au moins deux documents de structures différentes.
- `[MÉTHODE]` Une mise en page chiffrée se mesure dans le navigateur avant d'être annoncée ; une estimation reste un ordre de grandeur.
- `[MÉTHODE]` URL GitHub Pages donnée de mémoire : la casse compte (16/12).
- `[CURSOR]` Impeccable bloque les écritures et conteste la charte : exceptions versionnées, étroites, jamais créées par Cursor sans décision.
- `[JARVIS]` Une commande écrite entre deux appels d'outils peut ne pas s'afficher : la mettre dans le message final.
- `[CSS]` `tranquility-core.css` impose taille, police et couleur à `p`, `span`, `li`, `small` : tout composant papier les neutralise.
- `[CHARTE]` Open Sans imposée par la feuille commune contre Lato exigée par la Design Reference.
- `[RENDEZVOUS]` Registre sans unicité + connexion par `find()` = le premier profil gagne en silence (16/12).
- `[GUIDO]` Parties vides supprimées en silence ; un seul niveau de titre ; style « Titre » sans chiffre = niveau 0 ; la densité dépend d'abord des tailles réellement appliquées.
- Mention de correction sur le piège A4 « marge de sécurité d'une ligne et demie » : une demi-ligne suffit (validé sur papier).

---

## Dettes et points ouverts

- **Fiche produit GUIDO** (`FICHE_PRODUIT_GUIDO_V1.md`), avec l'exception « fiche blanche » et les trois cases d'identité visuelle.
- **Identité visuelle** (D64) puis **entrée dans RENDEZVOUS** (carte, patch, affectations).
- **Premier vrai usage au plateau** avec Félix ; **modèle de conducteur officiel** (Loi 2, style « Titre » du document).
- Polish GUIDO : exceptions Impeccable plus étroites si l'outil le permet un jour ; `###` dans la zone 2 ; deux toasts qui se recouvrent ; GDO-403 non rejoué après un passage par « 1 fiche par A4 ».
- **Suite (D426)** : réglage Impeccable commun à poser dans chaque dépôt ; QUALITÉ sur le contraste des boutons d'accent (3,3:1) et sur Open Sans contre Lato dans la feuille commune.
- RENDEZVOUS (reste du 16/12) : test de RDV-417 en production, ligne au catalogue, lien vers RENDEZVOUS dans l'e-mail d'identifiants.

---

## Phrase du journal de bord

« Les fiches de l'animateur tiennent désormais en 5 cartes au lieu de 14 pour une interview, en noir bien lisible, sans jamais perdre une ligne du conducteur ; la nouvelle version est en ligne et validée sur papier. »

---

## Prompt de continuation

```
[GUIDO] Fiche produit, identité visuelle et entrée dans RENDEZVOUS

Contexte : récap actuel/SESSION_TRAVAIL_20261219_GUIDO_V0_18.md (tranquility-plan-directeur), Plan V6.14, Registre D419 → D430, Carnet V129 (chapitre B12 GUIDO).
GUIDO V0.18.12.26 est en ligne (dépôt public RealCoolclint/guido, 8e487f4, https://realcoolclint.github.io/guido/) : conducteur → fiches 10 × 15 en texte continu, 5 fiches pour le conducteur d'interview de référence (conducteur_interview_geffray.docx), rien ne se perd (preuve, GDO-503), bande scotch, questions 8 pt / contexte 7 pt, validé sur papier le 19/12.
Toute modification passe par Cursor ; le détecteur Impeccable est réglé par .impeccable/config.json (D426) : Cursor ne crée jamais d'exception sans décision.

Ordre proposé :
1. git pull sur guido, tranquility-plan-directeur et RENDEZVOUS.
2. Fiche produit FICHE_PRODUIT_GUIDO_V1.md, écrite sur le code réel (exception « fiche blanche » actée, trois cases D64).
3. Identité visuelle (D64) : patch brodé GUIDO · RECTO CURSU, puis patch animé selon TRANQUILITY_CONSIGNES_PATCH_ANIME.md, puis splash et animation d'ouverture.
4. Entrée dans RENDEZVOUS : carte, patch, affectations (à trancher par PRÉSIDENCE).
5. Premier vrai usage au plateau avec Félix, puis modèle de conducteur officiel (Loi 2).
À garder en tête : réglage Impeccable commun et questions de charte pour toute la Suite (D426) ; reste RENDEZVOUS du 16/12 (test RDV-417, catalogue, lien dans l'e-mail).
```

*Session 18-19/12/2026 · GUIDO · Mac Maison*
