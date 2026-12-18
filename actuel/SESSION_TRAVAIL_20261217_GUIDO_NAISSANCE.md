# Session de travail — 17 et 18 décembre 2026
## Tranquility Suite — GUIDO · naissance de l'app, mise en ligne, clôture

*Session de conception et de construction express (30 minutes de construction le 17/12, test en ligne et clôture le 18/12) · Mac Bureau (mpavloff)*
*Postes actifs : CONCEPTUALISATION · TERRAIN · CODE · QUALITÉ · MÉMOIRE*

---

## Le besoin

Sur le plateau de la Cellule Vidéo, pour le talk et tous les sujets multicam en interview, l'animateur tient des **fiches** : des cartes postales 10 × 15 cm au dos desquelles on colle le conducteur découpé. Félix avait fait les premiers essais à la main (« un 10 × 15 de ce conducteur, en PDF imprimable, en haut à droite d'une feuille A4 »). Martin a demandé une petite app HTML en glisser-déposer, dans l'esprit de la Suite, avec 30 minutes devant lui. Conducteur de référence : interview de Pierre Kaï (L'Étudiant TV).

---

## Ce qui a été fait

### 1. Construction de l'app (17/12)
- Page HTML unique : dépôt d'un conducteur Word (.docx), .txt ou .md, par glisser-déposer ou clic.
- Lecture du .docx dans le navigateur (JSZip) : l'invité vient du premier paragraphe « Conducteur <nom> » ; une partie = un style Titre ou un paragraphe entièrement en gras ; un insert = une ligne en majuscules ou qui commence par EXTRAIT.
- Le texte reconnu s'affiche dans une zone modifiable ; chaque frappe met les fiches à jour. Convention : `# ` partie, `! ` insert, `TITRE : ` invité, `? ` ou `= ` pour forcer question ou texte.
- Fiche : invité et numéro (« 03 / 09 ») en en-tête, titre de partie, questions numérotées sur tout le conducteur, texte de lancement en italique, inserts encadrés, pied « Ensuite : <partie suivante> ». Typographie française (espace insécable avant ? ! : ;).
- Réglages : portrait ou paysage, taille du texte, marge A4, traits de coupe.
- Messages lisibles avec codes GDO (D221) : GDO-401, 402, 501, 502, 601.
- Résultat sur le conducteur de Pierre Kaï : 9 fiches, 23 questions.

### 2. Format d'impression (17/12)
- Première version : 1 fiche en haut à droite de chaque A4 (demande de Félix).
- Précision de PRÉSIDENCE : les fiches sortent **à la taille réelle des cartes postales**, plusieurs par A4. Passage à 2 par feuille, puis **3 par feuille** (2 debout en haut, 1 couchée en dessous, tournée de 90°) : le conducteur de Pierre Kaï tient sur 3 feuilles au lieu de 9.
- Vérifié dans le PDF : chaque fiche fait 100 × 150 mm. Au-delà de 5 mm de marge, retour automatique à 2 par feuille.

### 3. Nom, devise, mise en ligne (17/12)
- Nom **GUIDO**, devise **RECTO CURSU** (choix de PRÉSIDENCE). Préfixe GDO.
- Dépôt public `RealCoolclint/guido` créé avec `gh` (commit `5174d62` : `index.html`, `README.md`, `CHANGELOG.md`, `docs/GUIDO_CODES.md`). Les conducteurs et PDF générés ne sont pas dans le dépôt.
- GitHub Pages activé par `gh api` : `https://realcoolclint.github.io/guido/`.

### 4. Test en ligne et clôture (18/12)
- PRÉSIDENCE : « Tout marche bien. » Fondamentaux en place ; détails à retravailler plus tard.
- Journal de bord : phrase du 17/12 écrite par JARVIS dans le Google Doc « 2026-12 · Décembre » (`LOG TRANQUILITY`). Le connecteur Monday est refusé (l'administrateur Monday doit activer monday AI et « Public Hosted MCP »).

---

## Décisions actées

| N° | Décision |
|---|---|
| D419 | GUIDO entre dans la flotte (27e outil), nom et devise, préfixe GDO, dépôt public, V0 ; écart de méthode assumé (code écrit par JARVIS sans Cursor, faute de temps) |
| D420 | Règles du découpage et de l'impression : taille réelle, 3 par A4 par défaut, découpage par partie, marge de sécurité, convention de la zone de texte |
| D421 | Chantier d'intégration : documentation d'abord, puis identité visuelle complète et entrée dans RENDEZVOUS dans un futur proche |

**Attention numérotation :** le prompt de continuation de la séance RENDEZVOUS SÉCURITÉ du 16/12 prévoyait D419 → D421 pour sa propre clôture, jamais faite. Ces numéros sont pris par GUIDO : la clôture du 16/12 prendra **D422 et suivantes**.

---

## Livrables

| Fichier | Où | État |
|---|---|---|
| App GUIDO (`index.html`, README, CHANGELOG, catalogue GDO) | dépôt `guido` | ✅ poussé, `5174d62`, en ligne |
| `TRANQUILITY_PLAN_DIRECTEUR_V6_13.md` | `tranquility-plan-directeur/actuel/` | 🟡 à pousser |
| `TRANQUILITY_REGISTRE_DECISIONS.md` (D419 → D421) | `tranquility-plan-directeur/actuel/` | 🟡 à pousser |
| `TRANQUILITY_CODES_ERREUR.md` (préfixe GDO) | `tranquility-plan-directeur/` | 🟡 à pousser |
| `surveyor/REGISTRE_FLOTTE.md` (ligne GUIDO) | `tranquility-plan-directeur/` | 🟡 à pousser |
| `TRANQUILITY_WORKFLOW_ASSIST.md` (bloc GUIDO) | `tranquility-plan-directeur/` | 🟡 à pousser |
| Ce récap | `tranquility-plan-directeur/actuel/` | 🟡 à pousser |
| `CARNET_PIEGES_V128.md` (+11 pièges, chapitre B12 GUIDO) | `tranquility-carnet-pieges/actuel/` | 🟡 à pousser |
| Phrase du journal de bord | Google Doc « 2026-12 · Décembre » | ✅ écrite |

---

## Pièges découverts (versés au Carnet V128)

- Impression : Chrome espace plus les lignes qu'à l'écran → marge de sécurité et vérification en mode impression.
- La propriété CSS `zoom` sur un aperçu fausse la mesure du découpage.
- `scrollHeight > clientHeight - marge` est toujours vrai → mesurer le bas du dernier élément.
- « Ajuster à la page » réduit les fiches → échelle 100 % rappelée dans l'app.
- Tests automatiques : `pdf()` suit le média émulé ; `| head -1` tue le script avant qu'il écrive ses fichiers.
- Hazel range les `.zip` dans `~/Downloads/Images disques & ZIP/` (absent de la table de routage).
- Une carte de fichier dans la conversation ne télécharge rien sans clic.
- GitHub Pages : une à deux minutes d'erreur après l'activation.
- GUIDO : reconnaissance des parties par le gras ; marge au-delà de 5 mm = 2 fiches par A4.

---

## Dettes et points ouverts

- **Identité visuelle de GUIDO** (D64) : patch brodé, patch animé, splash, animation d'ouverture.
- **Entrée dans RENDEZVOUS** : carte, patch, affectations à décider (COLUMBIA ? GUMDROP ?).
- **Audit de conformité** du code écrit sans Cursor (Design Reference, Workflow Captif), à l'ouverture du prochain chantier GUIDO.
- **Imprimante de la Cellule** : vérifier qu'elle imprime jusqu'à 5 mm du bord sans rogner les traits de coupe.
- **Petits détails** à lister avec Félix après un vrai usage au plateau (ex. une question seule sur une fiche à cause de la marge de sécurité ; messages en minuscules alors que le registre des codes les veut en majuscules).
- Homonymie GUIDO / Guidance (brique commune, D196) à garder en tête.
- Fiche produit GUIDO à écrire.
- Clôture de la séance RENDEZVOUS du 16/12 à faire (D422 et suivantes).
- Table de routage Hazel à compléter (`.zip`).
- Monday : connecteur bloqué côté administrateur.

---

## Prochaines étapes

1. Pousser les documents de clôture (commande fournie en fin de session).
2. Clôture de la séance RENDEZVOUS du 16/12 (D422 et suivantes), si ce n'est pas déjà prévu dans sa propre session.
3. GUIDO, chantier identité visuelle : patch brodé et patch animé, puis splash et ouverture, puis entrée dans RENDEZVOUS.

---

## Prompt de continuation

```
[GUIDO] Identité visuelle et entrée dans RENDEZVOUS

Contexte : récap actuel/SESSION_TRAVAIL_20261217_GUIDO_NAISSANCE.md (tranquility-plan-directeur), Plan V6.13, Registre D419 → D421, Carnet V128 (chapitre B12 GUIDO).
GUIDO est né le 17/12 : app web (dépôt public RealCoolclint/guido, 5174d62), en ligne sur https://realcoolclint.github.io/guido/, V0.17.12.26, devise RECTO CURSU, codes GDO. Conducteur d'émission → fiches d'animateur 10 × 15 cm, 3 par A4. Test en ligne validé par PRÉSIDENCE le 18/12.
Le code a été écrit par JARVIS sans Cursor (D419) : la prochaine séance s'ouvre par un audit Design Reference et Workflow Captif, puis tout passe par Cursor.

Ordre proposé :
1. git pull sur guido, tranquility-plan-directeur et RENDEZVOUS.
2. Audit de conformité de guido/index.html (lu en entier avant tout prompt).
3. Identité visuelle (D64) : patch brodé GUIDO · RECTO CURSU, puis patch animé selon TRANQUILITY_CONSIGNES_PATCH_ANIME.md, puis splash et animation d'ouverture (Mercury Opening standard).
4. Entrée dans RENDEZVOUS : carte, patch, affectations (à trancher par PRÉSIDENCE).
5. Fiche produit GUIDO.
Points à garder en tête : imprimante de la Cellule et marge de 5 mm ; petits détails à collecter avec Félix ; homonymie avec Guidance (D196) ; la clôture RENDEZVOUS du 16/12 prend D422 et suivantes.
```

*Session 17-18/12/2026 · GUIDO · Mac Bureau*
