# Session de travail — 20 décembre 2026
## GUIDO — Fiche produit et identité visuelle complète · Mac Maison

*Postes actifs : MISSION CONTROL · NAVIGATION · CONCEPTUALISATION · STUDIO CREA · QUALITÉ · MÉMOIRE*

---

## En bref

GUIDO a sa fiche produit et toute son identité visuelle : un patch brodé (la *cuff checklist* d'Apollo), sa version animée par Pika, l'icône d'en-tête et d'onglet, et l'ouverture Mercury commune de la Suite. La checklist D64 est soldée. Version en ligne : **V0.20.12.26**. Reste l'entrée dans RENDEZVOUS.

---

## Déroulé

### 1. Démarrage
- `git pull` sur `guido`, `tranquility-plan-directeur`, `tranquility-carnet-pieges`, `RENDEZVOUS`, `tranquility-core` : tout à jour. RENDEZVOUS a reçu `0df6563`, une retouche de `docs/RENDEZVOUS_CODES.md` (3 lignes ajoutées, 2 supprimées, poussée depuis un autre Mac, probablement la ligne RDV-417 du 16/12) : **à vérifier** à la prochaine session RENDEZVOUS.
- Cap du jour choisi par PRÉSIDENCE : le prompt de continuation, en commençant par la fiche produit.

### 2. Fiche produit (D431)
- `FICHE_PRODUIT_GUIDO_V1.md` écrite sur le code réel (`8e487f4`, lu depuis GitHub), sur le gabarit de CAPCOM. Validée par PRÉSIDENCE sans retouche, rangée à la racine de `tranquility-plan-directeur` (`f4d4598`).
- Section « Exceptions à la charte » actée : fiche blanche (objet papier), styles communs neutralisés dans la fiche, trois règles Impeccable levées.
- Aucun nom d'invité ni de fichier de référence (dépôt public).
- Écart trouvé en lisant le code : le README de `guido` est en retard sur D424.

### 3. Patch brodé (D432)
- Trois pistes proposées par JARVIS (trajectoire en pointillés, écran de guidage, carte en main). PRÉSIDENCE choisit une autre idée : **le carnet du plan de mission porté au poignet des astronautes d'Apollo** (*cuff checklist*), qui boucle avec CUFF, un des noms envisagés au départ.
- Plan moyen (choix de PRÉSIDENCE). Quatre générations :
  1. Bonne base ; corrections demandées : visière baissée, aucun drapeau, horizon plus courbe, carnet mis en valeur, **une seule spirale au milieu** (le carnet généré avait des anneaux en haut et en bas, impossible à feuilleter).
  2. Tout corrigé sauf l'orientation du carnet, tourné vers le spectateur.
  3. Retouche ciblée : toujours tourné vers nous.
  4. Prompt complet réécrit en décrivant le geste (regarder sa montre), la position exacte (à plat sur l'avant-bras, pages vers la visière) et ce que voit le spectateur (lignes à l'envers) : **validé**.
- Patch maître `guido/assets/PATCH_Guido.png`, 1024 × 1024, empreinte `9c9eac8f…d4e7` (`1bf7c91`).
- Icône `assets/patch-guido-entete.png`, 128 px, détourée en rond par masque géométrique, contrôlée à 30, 64 et 128 px (`27dff17`, empreinte dans le dépôt `d93c0b1b…30e4`).

### 4. Patch dans l'app (V0.20.12.26)
- Prompt Cursor : patch dans l'en-tête (`.header-logo`, centré en hauteur), icône d'onglet, version V0.20.12.26, CHANGELOG. Rapport conforme ; diff relu ; test local et en ligne validés (`7472da2`).

### 5. Patch animé (D433)
- PRÉSIDENCE rappelle le prompt Pika qui a marché pour CAPCOM et fixe **Pika comme plateforme d'animation des patches** (méthode « tableau vivant »). Prompt GUIDO écrit sur ce patron.
- Clip validé par PRÉSIDENCE. Analyse image par image : liseré, lettres et fond fixes ; boucle non fermée (écart 8,6 au raccord contre 1). Fondu image par image de la dernière demi-seconde : écart 0,9, durée 4,5 s.
- Première version rangée dans `assets/ambiances/` sur fond noir (`c3ab839`). Empreinte différente au téléchargement : les trois copies étaient identiques entre elles, le transfert ré-emballe le fichier (comme D282).
- **Correction de JARVIS** : D126, relue en vérifiant les ambiances de RENDEZVOUS, impose pour l'app un fond hors patch en `#0a0f1e` et le fichier `assets/ambiance-[app].mp4`. V2 refaite et contrôlée sur la couleur de la page, rangée au bon endroit, l'ancienne retirée (`3fd190b`, empreinte `bd86d9ef…f586`, vérifiée sur GitHub).
- Pour RENDEZVOUS, la mise au format de la flotte (D411) part du clip Pika en boucle **sur fond noir** : PRÉSIDENCE garde `animate-this-image-61de88ef.mp4` (brut) et `ambiance-guido.mp4` / `-1` (boucle, fond noir) dans `~/Downloads/Vidéos/`.

### 6. Ouverture Mercury (D434)
- Pour une app web, l'ouverture Mercury tient lieu de splash (règle CODEX). Copie conforme du modèle `tranquility-web-template` dans sa version CODEX (couleurs par variables), masquée à l'impression. Prompt Cursor, rapport conforme, test local (`python3 -m http.server`) et en ligne validés (`61e53df`).
- Six défauts du **modèle commun** relevés par Cursor, laissés tels quels (Loi 2) et ouverts en dette pour toute la flotte.

---

## Décisions actées

| N° | Décision |
|---|---|
| D431 | GUIDO : fiche produit V1.0, exceptions à la charte actées |
| D432 | GUIDO : patch brodé, la *cuff checklist* d'Apollo (plan moyen, visière baissée, aucun drapeau, spirale médiane) |
| D433 | GUIDO : patch animé par Pika, méthode du « tableau vivant » ; Pika plateforme d'animation des patches ; fond `#0a0f1e` et `assets/` (D126) ; consignes V1.1 |
| D434 | GUIDO V0.20.12.26 : identité visuelle complète, checklist D64 soldée ; défauts du modèle Mercury commun en dette |

---

## Livrables

| Fichier | Où | État |
|---|---|---|
| `FICHE_PRODUIT_GUIDO_V1.md` | `tranquility-plan-directeur/` | ✅ poussé, `f4d4598` |
| `assets/PATCH_Guido.png`, `assets/patch-guido-entete.png`, `assets/ambiance-guido.mp4` | dépôt `guido` | ✅ poussés, `1bf7c91`, `27dff17`, `3fd190b` |
| `index.html`, `CHANGELOG.md` (V0.20.12.26) | dépôt `guido` | ✅ poussés, `7472da2`, `61e53df`, en ligne |
| `TRANQUILITY_PLAN_DIRECTEUR_V6_15.md` | `tranquility-plan-directeur/actuel/` | 🟡 à pousser (V6.14 aux archives) |
| `TRANQUILITY_REGISTRE_DECISIONS.md` (D431 → D434) | `tranquility-plan-directeur/actuel/` | 🟡 à pousser |
| Ce récap | `tranquility-plan-directeur/actuel/` | 🟡 à pousser (récap du 19/12 aux archives) |
| `TRANQUILITY_CONSIGNES_PATCH_ANIME.md` V1.1 | `tranquility-plan-directeur/` | 🟡 à pousser |
| `surveyor/REGISTRE_FLOTTE.md`, `TRANQUILITY_WORKFLOW_ASSIST.md` | `tranquility-plan-directeur/` | 🟡 à pousser |
| `CARNET_PIEGES_V130.md` (+13 pièges) | `tranquility-carnet-pieges/actuel/` | 🟡 à pousser (V129 aux archives) |
| Phrase du journal de bord | Google Doc « 2026-12 · Décembre » | ✅ écrite par JARVIS |

---

## Pièges découverts (versés au Carnet V130)

- `[MÉTHODE]` Relire le Registre et un exemple en service avant de trancher le format d'un asset (JARVIS a contredit D126).
- `[DOCUMENTS]` Les consignes du patch animé contredisaient D126 (sous-dossier `ambiances/`, Google Flow) : corrigées en V1.1.
- `[MÉTHODE]` L'empreinte d'un fichier envoyé par JARVIS change au téléchargement : la référence est celle du dépôt.
- `[MÉTHODE]` Rapport de Cursor d'un autre projet recollé : la vérification a joué (récidive).
- `[JARVIS]` Le shell de JARVIS n'ouvre pas `github.io` : contrôle en ligne par PRÉSIDENCE, contenu par `git clone`.
- `[TERMINAL]` Motif zsh sans correspondance, récidive : toujours `find … -newermt`.
- `[TERMINAL]` Un chemin collé seul dans le Terminal tente de s'exécuter.
- `[IMAGE]` Orientation d'un objet généré : décrire le geste, la position et ce que voit le spectateur.
- `[IMAGE]` Objet impossible (spirale en haut et en bas) : nommer la reliure, relire chaque objet comme fonctionnel.
- `[IMAGE]` Le générateur sort du 16:9 malgré la demande : redemander le carré, vérifier 1024 × 1024.
- `[VIDÉO]` Boucle Pika non fermée, récidive : contrôle systématique, fondu image par image.
- `[GUIDO]` Défauts du modèle Mercury commun : jamais corrigés dans GUIDO seul.
- `[GUIDO]` README et catalogue des codes en retard sur le code.

---

## Dettes et points ouverts

- **Entrée de GUIDO dans RENDEZVOUS** : carte, mise au format D411 du patch animé (à partir du clip Pika sur fond noir), affectations à trancher par PRÉSIDENCE.
- **RENDEZVOUS** : vérifier le commit `0df6563` du catalogue des codes ; test de RDV-417 en production ; lien vers RENDEZVOUS dans l'e-mail d'identifiants.
- **Modèle Mercury commun** : six défauts à corriger dans `tranquility-web-template`, puis report dans CODEX et GUIDO (D434).
- **Consignes du patch animé** : le script de mise au format D411 reste à verser (il est dans le récap du 10/12).
- **Polish GUIDO** : README et en-tête de `docs/GUIDO_CODES.md` (version, « un thème = une nouvelle fiche ») ; `###` dans la zone 2 ; toasts qui se recouvrent ; GDO-403 non rejoué après « 1 fiche par A4 » ; exception Impeccable plus étroite si l'outil le permet un jour.
- **Premier vrai usage au plateau** avec Félix ; **modèle de conducteur officiel** (Loi 2).
- **Suite (D426)** : réglage Impeccable commun dans chaque dépôt ; QUALITÉ sur le contraste des boutons d'accent et Open Sans contre Lato.
- **Audit Surveyor n°4**, prévu vers le 20/12, pas encore tenu.

---

## Phrase du journal de bord

« GUIDO, l'outil qui prépare les fiches de l'animateur, a maintenant sa fiche produit et son identité complète : un écusson brodé d'astronaute, sa version animée et son écran d'ouverture ; prochaine étape, son arrivée dans le portail de l'équipe. »

---

## Prompt de continuation

```
[RENDEZVOUS] Entrée de GUIDO dans le portail

Contexte : récap actuel/SESSION_TRAVAIL_20261220_GUIDO_FICHE_IDENTITE.md (tranquility-plan-directeur), Plan V6.15, Registre D431 → D434, Carnet V130.
GUIDO V0.20.12.26 est en ligne avec son identité complète (D432 → D434) : patch maître guido/assets/PATCH_Guido.png (1024 px), icône patch-guido-entete.png, patch animé assets/ambiance-guido.mp4 (fond #0a0f1e, version de l'app), ouverture Mercury. Fiche produit FICHE_PRODUIT_GUIDO_V1.md (D431).
Pour RENDEZVOUS, la mise au format de la flotte (D411 : patch-guido.mp4 900 × 900, décalage rouge et bleu, flou vers le bord, fond noir pur ; patch-guido.png 512 px ; ambiance-guido.mp4) part du clip Pika en boucle sur fond noir, que Martin garde dans ~/Downloads/Vidéos/ (ambiance-guido.mp4 ou -1, et le brut animate-this-image-61de88ef.mp4). Le script de mise au format est dans le récap du 10/12.

Ordre proposé :
1. git pull sur RENDEZVOUS, guido et tranquility-plan-directeur ; vérifier le commit 0df6563 (docs/RENDEZVOUS_CODES.md, poussé depuis un autre Mac).
2. Lire comment CAPCOM est entré dans RENDEZVOUS (D411, D412) : fichiers, carte, carrousel, console.
3. Mise au format des assets GUIDO pour RENDEZVOUS (D411).
4. Carte GUIDO (texte tiré de la fiche produit), puis affectations à trancher par PRÉSIDENCE (quels kits voient GUIDO).
5. Recette en production (Mac et iPhone).
À garder en tête : reste RENDEZVOUS du 16/12 (test RDV-417, lien dans l'e-mail d'identifiants) ; dette du modèle Mercury commun (D434) ; polish GUIDO (README, catalogue des codes) ; premier usage au plateau avec Félix.
```

*Session 20/12/2026 · GUIDO · Mac Maison*
