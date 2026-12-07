# Session de travail — 7 décembre 2026 (soir, suite)
## Tranquility Suite · D362, volet Carnet · report des récaps BackUpFlow du 02/12

*Mac Maison · suite directe du volet Plan (récap `archives/SESSION_TRAVAIL_20261207_TRANQUILITY_D362_DECOUPAGE_PLAN.md`)*

---

## Démarrage

Pull de `tranquility-plan-directeur` et `tranquility-carnet-pieges` : déjà à jour. Accès en lecture accordé aux deux dossiers. Plan V6.0, récap du volet Plan et Carnet V115 lus (listes non récursives). Postes actifs : MÉMOIRE · QUALITÉ · NAVIGATION · MISSION CONTROL.

## Chantier 1 — D362, volet Carnet (terminé)

| Étape | Résultat |
|---|---|
| 1. Inventaire | 692 pièges, une ligne chacun, tous étiquetés `[ÉTIQUETTE / …]` ; 62 étiquettes, doublons d'orthographe compris (METHODE / MÉTHODE, SYSTEME / SYSTÈME, VOXLOOP / CAPCOM). **Seuls 590 contiennent « découvert le »** : le contrôle prévu (compter les « découvert le ») aurait laissé passer la perte de 102 pièges ; il compare donc les lignes elles-mêmes |
| 2. Sommaire | Validé par la PRÉSIDENCE : 22 chapitres en trois parties (A. Transverse, A1 → A9 ; B. Par app, B1 → B11 ; C. Hors Suite, C1 → C2). Trois règles : chapitre = première étiquette, texte inchangé, ordre d'arrivée conservé |
| 3. Fabrication | Par script : `CARNET_PIEGES_V116.md` (mode d'emploi, table des étiquettes, sommaire chiffré, 22 chapitres, journal des versions d'une ligne par version) et `CARNET_PIEGES_JOURNAL_FIGE_20261207.md` (le V115 sans ses lignes de pièges : notes de méthode, 49 « Mise à jour », en-têtes de session, signatures) |
| 4. Contrôle zéro perte | Second script indépendant : 692 / 692 lignes identiques au caractère près, 0 perdue, 0 ajoutée ; 590 / 590 « découvert le » ; les 679 autres lignes du V115 retrouvées dans le journal figé, même ordre ; ordre d'arrivée conservé dans chaque chapitre ; sommaire = somme des chapitres |

## Chantier 2 — Report des récaps BackUpFlow du 02/12 (terminé)

Les deux récaps (réparation HandBrake, banc d'essai) contenaient **trois décisions et quatorze pièges**, pas « une décision et sept pièges » comme l'annonçaient le Plan V6.0 et le Carnet V115 : le chiffre ne venait que d'un des deux récaps.

- **Registre** : D395 (panne de compression réparée sans toucher au code), D396 (build de mars en service au Studio, constat), D397 (moteur V2 FFmpeg x264, précise D336). Numérotation chronologique validée par la PRÉSIDENCE.
- **Carnet V116** : +15 pièges (les 14 des récaps, dont une récidive zsh signalée, + l'erreur de comptage du report) rangés par la table des étiquettes : 6 en B3 BackUpFlow, 8 en A3 Système, 1 en A1 Méthode. Contrôle rejoué : 692 lignes anciennes intactes, 15 ajouts en fin de chapitre, total 707.
- **Plan V6.1** : flotte et tâche de fond BackUpFlow mises à jour (D395 → D397), dette « récaps non reportés » retirée, une ligne au journal des versions.

## Livrables

| Fichier | Destination |
|---|---|
| `CARNET_PIEGES_V116.md` | `tranquility-carnet-pieges/actuel/` ; V115 vers `archives/` |
| `CARNET_PIEGES_JOURNAL_FIGE_20261207.md` | `tranquility-carnet-pieges/archives/` |
| `TRANQUILITY_PLAN_DIRECTEUR_V6_1.md` | `tranquility-plan-directeur/actuel/` ; V6.0 vers `archives/` |
| `TRANQUILITY_REGISTRE_DECISIONS.md` (D1 → D397) | `tranquility-plan-directeur/actuel/`, remplacé sur place |
| Ce récap | `tranquility-plan-directeur/actuel/` ; récap du volet Plan vers `archives/` |

## Pièges découverts (versés au Carnet V116)

Report compté sur un seul récap (A1). Les autres ajouts viennent des récaps du 02/12.

## Points ouverts

- **BackUpFlow** : arbitrage PRÉSIDENCE « T7 branché sur l'ATEM (~110 Mo/s) ou en direct pour la copie (~990 Mo/s) » ; fiche produit V2 (moteur FFmpeg, gestion des interruptions) ; protocole de labo (D344) ; traces du test `261202C_TEST_BUF_1_MP` à supprimer (Monday, NAS, GoFile) ; banc `~/Desktop/BANC_V2/` (~2,2 Go) au Mac Studio à supprimer ; disque du Mac Studio plein à 91 %.
- **Carnet** : le chapitre A1 Méthode (169 pièges) pourra être subdivisé plus tard, si la PRÉSIDENCE le souhaite.
- **Ressources du projet Claude** : après le push et « Sync now », retirer le Plan V5.175 et l'ancien `CARNET_PIEGES_V59.md`, et les remplacer par le Plan V6.1, le Registre et le Carnet V116.

## Prochaines étapes

1. **CAPCOM** en tête : 6c avec Félix, 6d au studio, tri, CAPCOM V1 (Plan V6.1, section 4.1).
2. **BackUpFlow** : arbitrage T7, puis fiche produit V2.
3. Rendez-vous fixe : audit Surveyor complet n°4 vers le 20/12.

## Prompt de continuation

```
[CAPCOM] Route vers la V1 — recette 6c (Android avec Félix) puis 6d (studio)

Démarrage : sur quel Mac ? Puis git pull de capcom, tranquility-plan-directeur et tranquility-carnet-pieges ; demander l'accès en lecture aux dossiers (listes non récursives). Lire le Plan V6.1 (actuel/TRANQUILITY_PLAN_DIRECTEUR_V6_1.md, section 4.1) et le récap actuel/SESSION_TRAVAIL_20261207_TRANQUILITY_D362_CARNET_REPORT_BACKUPFLOW.md. Le Carnet V116 est rangé par thème et par app : lire le chapitre B2 CAPCOM et les chapitres transverses utiles, pas le fichier entier.

État : D362 soldé le 07/12 (Plan court V6.x, Registre des décisions D1 → D397, Carnet V116 par chapitres ; nouveau piège = fin du chapitre de sa première étiquette). CAPCOM V0.07.12.26 (capcom sur d68b88c) : étapes 0 à 5, 6a et 6b faites. Restent 6c (test Android avec Félix, feuille « Recette CAPCOM V1 », onglet 6c) et 6d (studio : session administrateur du Mac Studio, CAPCOM et Companion, macOS 13.5 minimum, câble réseau de l'ATEM, D394), puis tri des KO critiques, CAPCOM V1 (D381) et distribution (D382, fiche D393).

Si Félix ou le studio ne sont pas disponibles : BackUpFlow, arbitrage PRÉSIDENCE « T7 sur l'ATEM ou en direct pour la copie » (D395 → D397, Plan section 4.3).

Méthode : une étape à la fois, pas de git depuis le shell de JARVIS, fichiers livrés ensemble juste avant les commandes de push.
Clôture : récap, Plan (une ligne au journal des versions), Registre (nouvelles décisions), Carnet, phrase du journal de bord (D368).
```

---

*Session 07/12/2026 (soir, suite) · Tranquility Suite · D362 volet Carnet et report BackUpFlow · Mac Maison*
