# SESSION DE TRAVAIL — 01/12/2026 (soir) — Vitrine de la Tranquility Suite : conception

*Tranquility Suite · session cloud (aucun Mac touché) · vers 19 h 40 → 23 h 40*
*Plan Directeur V5.166 → V5.167 · Carnet V107 (V108 reportée, voir § 6) · Décisions D372 → D376*

---

## 1. Objet de la session

Le direct CAPCOM a lieu demain et la bêta est gelée (D371). PRÉSIDENCE veut changer d'air et avancer sur un chantier différent, significatif ou symbolique, qui entretienne l'élan. Après un tri des chantiers possibles ce soir, choix de **G1, la « galaxie visuelle »** (D353, prototype express).

**Postes actifs :** STUDIO CREA · UX ET UI · COM · NAVIGATION · MÉMOIRE. SETI : aucun signal.

## 2. Démarrage

- Clone de `tranquility-plan-directeur` (Plan V5.166, récap du jour) ; lecture du point d'étape n°1, du registre de flotte (`surveyor/REGISTRE_FLOTTE.md`), des fiches produit et de la fiche RENDEZVOUS (combinaisons métier).
- Premier prompt de la session ([CAPCOM] bilan du direct) lancé la veille du direct : constaté et reporté à jeudi ou vendredi.

## 3. Déroulé : quatre croquis, un cap

| Croquis | Idée | Retour de PRÉSIDENCE |
|---|---|---|
| 1 | Carte stellaire vectorielle façon écran des années 70 : distance au centre = usage, éclat = activité | Image figée, trop complexe : il faut une application vivante, utile, alimentée, qui dure |
| — | Concept « tableau de bord vivant + Plan court » | Trop compliqué : ça demande d'être dans le moteur ; la cible, ce sont Virginie, Audrey, Grégoire, le marketing, la com |
| — | Métaphore de l'écran de vol en avion (le passager comprend le voyage sans piloter) | JARVIS la prend au pied de la lettre (destination, altitude…) : refusé, il faut interpréter, pas gamifier |
| 2 | Vitrine en quatre zones : cap, trajectoire, outils au fil du travail, nouvelles | « Pas mal » ; encore des interprétations littérales (« vent de face ») |
| 3 | Marque autonome, définition sur bouton, jauges dépliables, filtres, trajectoire parcourable | Bonne construction ; envie de voir plusieurs trajectoires et plus d'identité par outil |
| 4 | Trajectoires en arbre de famille, filiations, fiches d'état civil | « Ça commence à être intéressant » ; le défilement est trop brutal ; trop de filtres ; il faut un parcours et des familles |

## 4. Décisions

| N° | Décision | Détail |
|---|---|---|
| **D372** | **G1 réorientée : la vitrine de la Suite** | Pour les lecteurs hors du moteur (direction, services voisins, marketing, com). Pas un tableau de pilotage. Martin y lit l'essentiel en passant |
| **D373** | **Sept principes d'écriture et de design** | Le voyage, pas le moteur ; d'où on vient, où on est, où on va ; peu d'indicateurs, toujours les mêmes ; honnêteté sur le contexte ; une promesse par outil ; l'univers spatial par le design, jamais par le vocabulaire ; noms maison traduits en clair |
| **D374** | **La Tranquility Suite est une marque en soi** | Pas de « Cellule Vidéo · L'Étudiant » en tête ni de baseline répétée ; définition derrière un bouton ; seule la date du relevé en tête |
| **D375** | **Un parcours, pas une page à défiler** | Un seul canal, sans combinaisons de filtres ; accueil = tableau de bord sur un écran sans défilement, chaque élément est une porte ; espaces dédiés atteints par transition, retour toujours visible |
| **D376** | **Trajectoires en arbre de famille, chaque outil singulier** | Une ligne par outil de sa naissance à son avenir, filiations, convergence vers RENDEZVOUS ; fiche d'état civil par outil ; piste : familles d'outils façon classification des espèces, une seule classification à choisir |

## 5. Livrables

| Élément | Dépôt | État |
|---|---|---|
| `concepts/TRANQUILITY_VITRINE_NOTE_CONCEPT_V1.md` | tranquility-plan-directeur | 🟡 à pousser |
| `concepts/TRANQUILITY_VITRINE_CROQUIS_4.html` | tranquility-plan-directeur | 🟡 à pousser |
| `actuel/TRANQUILITY_PLAN_DIRECTEUR_V5_167.md` | tranquility-plan-directeur | 🟡 à pousser (V5.166 vers `archives/`) |
| `actuel/SESSION_TRAVAIL_20261201_VITRINE_CONCEPTION.md` (ce récap) | tranquility-plan-directeur | 🟡 à pousser (récap CAPCOM du jour vers `archives/`) |
| Journal de bord, entrée du 01/12 (« Vitrine de la Suite ») | Google Drive perso, `2026-12 · Décembre` | ✅ écrite |

Croquis 1 à 3 : restés dans la conversation, non versionnés (l'historique est dans la note de concept).

## 6. Pièges (à écrire au Carnet V108)

Le texte du Carnet V107 n'est pas lisible depuis la session cloud (dépôt privé, fichiers synchronisés non lisibles par leur nom). La réécriture complète en V108 est reportée à la prochaine session qui y aura accès. Deux pièges de méthode à y ajouter :

1. **Métaphore prise au pied de la lettre.** PRÉSIDENCE s'exprime par images (carte du ciel, écran de vol en avion, classification des espèces). Les traduire en principes et en intentions avant de dessiner ; ne jamais en tirer un vocabulaire ou un décor littéral (« vent de face », « altitude », « vols »).
2. **Concevoir pour le créateur au lieu du public.** Avant le premier croquis d'un support de présentation, demander qui le regarde. Le premier croquis visait le créateur (catalogue, dates de commit) alors que la cible était la direction et les services voisins.

## 7. Dettes et points ouverts

- Carnet V108 (§ 6).
- Textes de la vitrine à relire avec PRÉSIDENCE : caractères, dates de naissance approximatives (Transporter, Launcher, Reviewer, Manifest, ARK, CODEX), promesses, indicateurs (6 outils en service, ROVER compris ; 4 services utilisateurs).
- Lieu d'hébergement de la vitrine non tranché (page autonome d'abord ; vitrine publique de RENDEZVOUS possible).
- Le croquis recopie les tokens de `tranquility-core.css` (exception de croquis hors ligne) ; la vraie page importera le fichier (Design Reference).
- Vrais patches à la place des pastilles à trois lettres.

## 8. Prochaines étapes

1. **Jeudi 03 ou vendredi 04/12 : [CAPCOM] bilan du direct** (prompt déjà prêt, inchangé).
2. **Vitrine, séance suivante** : carte du parcours (écrans, contenu de l'accueil, passages), choix de la classification des familles, relecture des textes. Puis construction via Cursor.

---

## Prompt de continuation (vitrine)

```
[VITRINE] Carte du parcours et familles d'outils

Contexte : session du 01/12/2026 (soir), récap SESSION_TRAVAIL_20261201_VITRINE_CONCEPTION.md (tranquility-plan-directeur) ; Plan V5.167 ; décisions D372 → D376. G1 (D353) est devenue la vitrine de la Tranquility Suite : une page vivante pour les lecteurs hors du moteur (direction, services voisins, marketing, com), pas un tableau de pilotage. Note de concept : concepts/TRANQUILITY_VITRINE_NOTE_CONCEPT_V1.md. Croquis de référence : concepts/TRANQUILITY_VITRINE_CROQUIS_4.html (trajectoires en arbre de famille, fiches d'état civil, jauges dépliables, définition derrière un bouton).

Cap validé : un seul canal, pas de combinaisons de filtres ; un accueil sur un écran sans défilement, façon tableau de bord, chaque élément est une porte ; des espaces dédiés (trajectoires, familles, page de chaque outil, nouvelles) atteints par transition douce, retour toujours visible ; l'univers spatial par le design seulement ; la Tranquility Suite est une marque en soi ; chaque outil est singulier et de la même maison.

Méthode : demander d'abord le Mac ; pull du Plan ; lire la note de concept et ouvrir le croquis 4 ; une étape à la fois. Les métaphores de Martin disent l'intention : les traduire en principes, jamais en décor littéral.
Ordre : (1) carte du parcours : liste des écrans, contenu exact de l'accueil, passages entre écrans ; (2) choix d'une seule classification des familles (hypothèse : terrain · fichiers · travail éditorial et organisation · lieu de rassemblement) ; (3) relecture des textes avec Martin (caractères, dates de naissance, promesses, indicateurs) ; (4) croquis 5 de l'accueil et d'un espace ; (5) seulement ensuite, construction via Cursor (import de tranquility-core.css, Design Reference).
Avant tout : écrire le Carnet V108 avec les deux pièges du récap du 01/12 (texte du Carnet à récupérer).
Clôture : ajouter la phrase du jour au journal de bord (D368).
```

---

*Récap · Tranquility Suite · Vitrine · 1er décembre 2026 · session cloud*
