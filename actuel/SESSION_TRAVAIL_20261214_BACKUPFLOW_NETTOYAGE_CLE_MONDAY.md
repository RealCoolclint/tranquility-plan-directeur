# Session de travail — 14 décembre 2026
## [BACKUPFLOW] Nettoyage de la clé Monday

*Tranquility Suite · BackUpFlow · Mac Maison · 09 h 33 → 11 h*

Postes actifs : SÉCURITÉ · CODE · QUALITÉ · MÉMOIRE (NAVIGATION et MISSION CONTROL en veille active).

---

## Contexte

Suite du 12/12 (D416) : la clé API Monday personnelle de Martin, écrite comme valeur de secours dans le code de BackUpFlow, a été révoquée par Monday. Objectifs : retirer la clé du code, vérifier les autres dépôts publics, inscrire la dette du trousseau, compléter le Carnet.

---

## Ce qui a été fait

### 1. Retrait de la clé de secours (D417)
- Lecture du code réel (`main` `bca26b2`, `evolution-v2` `531dca5`) : la constante et ses cinq usages sont présents sur les deux branches.
- Deux trouvailles avant le prompt :
  - le champ Clé API des Paramètres était **pré-rempli** avec la clé de secours, donc recopié dans les réglages locaux des Macs au premier enregistrement ;
  - sans clé, la mise à jour Monday de fin de backup **abandonnait en silence** à deux endroits : la clé de secours masquait le trou.
- Prompt Cursor (un fichier de code + le catalogue) : constante supprimée, champ jamais pré-rempli, message « Clé API Monday manquante » et **BKF-401** partout (liste des projets, file d'attente, backup unique, bouton TESTER LA CONNEXION sans appel à Monday), création de `docs/BACKUPFLOW_CODES.md`.
- Exception de sécurité au gel D343, retenue par PRÉSIDENCE : correction sur `main`, puis report sur `evolution-v2`.
- Test au Mac Maison (`npm install` puis `npm start`) : BKF-401 affiché sans clé, aux deux endroits visibles.
- Commits : `16b6205` (`main`), `00f9786` (`evolution-v2`, recopie sans conflit). Vérifié sur GitHub : plus aucune trace de la clé dans le code.
- Pas de build : le Studio tourne sur un build de mars (D396) ; historique Git non réécrit (la clé y est morte).

### 2. Nouvelle clé (D418)
- Rien n'avait été fait le 12/12. La clé encore affichée dans Monday était la clé révoquée, vérifiée par un test avant de régénérer.
- Clé régénérée le 14/12, rangée dans Bitwarden (dossier « Tranquility Suite »), saisie et testée au Mac Maison : connexion réussie.

### 3. Tableau Monday périmé (D418)
- En test, Martin repère des statuts faux dans la liste des projets (MOSIMANN « en tournage », livré en réalité).
- Cause : depuis la bascule annuelle du 8 octobre, BackUpFlow lit et écrit dans le tableau **Suivi de production vidéo 25-26** (`5033664702`). Conséquence : « 3 - BACKUPÉ » et lien GoFile inscrits là où personne ne regarde.
- Correction par les Paramètres, sans code : Board ID **`5105735084`** (Suivi de production 26-27). Fait au Mac Maison.

### 4. Audit des dépôts publics
- 19 dépôts publics (liste `gh repo list`), clonés par JARVIS et fouillés en lecture seule : code, branches et historique, motifs de clés connus et affectations suspectes.
- Résultat : **aucun autre secret**. Seule la clé révoquée, dans l'historique de BackUpFlow et de COVENANT (même empreinte). Deux fausses alertes vérifiées. Aucune correction Cursor nécessaire.
- Limites : recherche de motifs (le téléchargement d'un outil dédié a été bloqué par le mode automatique), dépôts privés non fouillés.

---

## Décisions actées

- **D417** — Clé de secours retirée du code (exception de sécurité au gel D343), BKF-401 partout, catalogue des codes ouvert ; audit des dépôts publics propre.
- **D418** — Nouvelle clé régénérée et rangée dans Bitwarden (l'exclusion de Monday du 13/06 tombe avec Launcher) ; tableau de la saison 26-27 dans les Paramètres ; réglages locaux à reporter sur chaque Mac.

---

## Livrables

| Élément | Dépôt | État |
|---|---|---|
| `renderer.js`, `docs/BACKUPFLOW_CODES.md` | BackUpFlow, `main` `16b6205` et `evolution-v2` `00f9786` | ✅ poussés |
| Ce récap | tranquility-plan-directeur, `actuel/` | 🟡 à pousser |
| `TRANQUILITY_PLAN_DIRECTEUR_V6_12.md` | tranquility-plan-directeur, `actuel/` | 🟡 à pousser |
| `TRANQUILITY_REGISTRE_DECISIONS.md` (+ D417, D418) | tranquility-plan-directeur, `actuel/` | 🟡 à pousser |
| `TRANQUILITY_WORKFLOW_ASSIST.md` (contexte BackUpFlow) | tranquility-plan-directeur | 🟡 à pousser |
| `CARNET_PIEGES_V127.md` (+ 10 pièges, sommaire recompté) | tranquility-carnet-pieges, `actuel/` | 🟡 à pousser |

L'objectif 4 de la session (piège « jamais de clé en dur ») était déjà inscrit en V126 : la V127 ajoute ce que la session a appris en plus.

---

## Pièges découverts (Carnet V127)

- A1 : démarrage sans lire `actuel/` du dépôt du Plan (le récap du 12/12 n'a été lu qu'à la clôture).
- A1 : un fait marqué « à confirmer » repris comme acquis (la nouvelle clé).
- A1 : Régénérer une clé tue celle en place → Copier et tester avant.
- A2 : audit de secrets par recherche de motifs, outil dédié bloqué ; dépôts privés lisibles seulement par le dossier du Mac.
- A3 : `npm start` sans `npm install` sur un Mac neuf pour l'app.
- A7 : champ de secret pré-rempli qui recopie la clé dans les réglages locaux.
- A7 : une valeur de secours peut masquer un abandon silencieux.
- B3 : tableau Monday de la saison, réglage local, périmé après le 8 octobre.
- B3 : clé refusée affichée sans code ni remède.
- B3 : bandeaux trompeurs (« via Launcher », erreur de profil à l'enregistrement).

---

## Dettes et points ouverts

- **Au prochain passage au Mac Studio** : nouvelle clé (Bitwarden) et Board ID `5105735084` dans les Paramètres, TESTER LA CONNEXION (le message doit nommer « Suivi de production 26-27 »), enregistrer. Même chose sur tout autre Mac où BackUpFlow tourne.
- En attendant : au Studio, l'équipe choisit **MANUEL** comme source du projet et met Monday à jour à la main (« 3 - BACKUPÉ » et lien GoFile).
- **ARK** écrit dans Monday (colonne « État Rushs ») : vérifier quel tableau il vise.
- **Perimeter et n8n** : vérifier s'ils utilisaient l'ancienne clé (session Perimeter).
- `backupflow-studio` (dépôt devenu privé, branche `v2-dev`) contient encore la constante, avec la clé morte : à nettoyer si cette branche sert un jour.
- Polish V1 (hors gel, à décider) : code BKF-6xx « clé refusée par Monday » ; accents et vouvoiement du message de fin Monday ; message vague « erreur lors de la mise à jour du profil ».
- Dettes V2 : clé Monday dans le trousseau macOS (D3 de la Vision Produit) ; tableau de la saison fourni par la Suite, alerte si périmé ; libellé « via Launcher » ; bouton MODE CLAIR (Design Reference) ; erreurs de la file d'attente jamais affichées.
- Signal SÉCURITÉ de D416 inchangé : les écritures Monday de l'équipe se font au nom de Martin.

---

## Prochaines étapes

1. Mac Studio : clé et Board ID (ci-dessus), puis un vrai backup avec un projet Monday, et vérifier dans le tableau 26-27 que « 3 - BACKUPÉ » et le lien GoFile arrivent.
2. ARK : vérifier le tableau Monday visé.
3. Reprise de la V2 de BackUpFlow selon le Plan (labo FFmpeg, envoi en ligne, quatre actes).

---

## Prompt de continuation

```
[BACKUPFLOW] Mise à jour du Mac Studio après le nettoyage de la clé Monday

Contexte : récap actuel/SESSION_TRAVAIL_20261214_BACKUPFLOW_NETTOYAGE_CLE_MONDAY.md (tranquility-plan-directeur), Plan V6.12, Registre D416 → D418, Carnet V127.
Le 14/12 : clé de secours retirée du code de BackUpFlow (main 16b6205, evolution-v2 00f9786), BKF-401 si aucune clé, catalogue docs/BACKUPFLOW_CODES.md. Nouvelle clé Monday dans Bitwarden. Depuis le 8 octobre, BackUpFlow visait le tableau 25-26 (5033664702) ; bon tableau : Suivi de production 26-27, 5105735084. Fait au Mac Maison seulement.

Au Mac Studio :
1. BackUpFlow › Paramètres › Monday : coller la clé (Bitwarden), Board ID 5105735084, TESTER LA CONNEXION (doit nommer « Suivi de production 26-27 »), enregistrer.
2. Vrai backup avec un projet Monday, puis vérifier dans le tableau 26-27 : « 3 - BACKUPÉ » et lien GoFile.
3. Lister les autres Macs où BackUpFlow tourne et les mettre à jour.
Ensuite : ARK (tableau Monday visé), puis polish BKF-6xx « clé refusée » à décider (V1 gelée, D343).
```

---

*Session 14/12/2026 · Tranquility Suite · BackUpFlow · Mac Maison*
