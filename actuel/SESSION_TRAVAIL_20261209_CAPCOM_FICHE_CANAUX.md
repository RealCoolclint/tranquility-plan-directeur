# Session de travail — 08-09/12/2026
## [CAPCOM] Route vers la V1 — démarrage de recette et correction de la fiche produit

*Mac Maison · session courte (08/12 au soir, clôture le 09/12 au matin)*

---

## Résumé

Démarrage de session conforme : quatre dépôts à jour, projet Claude à jour (Plan V6.3, Carnet V118). Les étapes de recette 6c (Android avec Félix) et 6d (studio) ne pouvaient pas se faire depuis la maison. Seule la vérification prévue au prompt a été faite : les noms de canaux par défaut cités dans la fiche produit. **Écart trouvé et corrigé** : fiche produit CAPCOM passée en V1.1.

---

## Déroulé

### 1. Démarrage
- Mac Maison. `git pull` des quatre dépôts : tous déjà à jour.
  - `capcom` : `d68b88c` (route V1, étape 6a)
  - `tranquility-plan-directeur` : `40e692f` (Plan V6.3)
  - `tranquility-carnet-pieges` : `fd8e0f6` (Carnet V118)
  - `tranquility-rd` : `6b4ee24`
- Projet Claude vérifié par recherche : Plan V6.3, Carnet V118, Registre D1 → D403 et récap du 08/12 présents. Pas de « Sync now » nécessaire.

### 2. Noms de canaux par défaut
- Recherche dans le code de `capcom` (`server.js`, lignes 26 à 28) : CAPCOM démarre avec **1 TECHNICIENS, 2 PRÉSENTATRICE, 3 RÉALISATION (écoute élargie)**, conforme à D388.
- La fiche produit citait **TECHNIQUE, PLATEAU, RÉALISATION**, présentés comme des exemples « non figés dans l'app » : deux noms faux et une mention trompeuse.
- Correction de `FICHE_PRODUIT_CAPCOM_V1.md` à partir du texte de GitHub :
  - section « Ce qu'elle fait » : trois canaux prêts à l'emploi au démarrage, renommables et complétables par la régie jusqu'à six ;
  - schéma de la chaîne : TECHNICIENS et PRÉSENTATRICE, alignement des flèches vérifié ;
  - pied de page : V1.0 → **V1.1**.
- Aucun autre écart relevé à la relecture complète de la fiche.

---

## Décisions actées

Aucune. La correction d'une fiche n'est pas une décision ; le Registre reste à D1 → D403.

---

## Livrables

| Élément | Dépôt | État |
|---|---|---|
| `FICHE_PRODUIT_CAPCOM_V1.md` (V1.1) | `tranquility-plan-directeur` (racine) | 🟡 à pousser |
| Plan Directeur V6.4 | `tranquility-plan-directeur/actuel/` | 🟡 à pousser |
| Carnet V119 (+2 pièges) | `tranquility-carnet-pieges/actuel/` | 🟡 à pousser |
| Ce récap | `tranquility-plan-directeur/actuel/` | 🟡 à pousser |

---

## Pièges découverts (reportés au Carnet V119)

- **A3 Terminal** : zsh refuse `--include=*.js` sans guillemets (« no matches found »), même collé à une option de `grep` → guillemets sur chaque motif d'option.
- **B2 CAPCOM** : une fiche produit qui cite des noms ou valeurs par défaut doit être vérifiée contre le code ; chercher la racine commune des mots (« TECHNI ») plutôt qu'un mot entier.

---

## Dettes et points ouverts

- Recette 6c (Android avec Félix) et 6d (studio), inchangées.
- BackUpFlow : secours `caffeinate -dimsu` au prochain gros backup ; test GoFile contre storage.to ; fiche produit V2 ; achat du SSD2.
- Dettes antérieures inchangées (Plan V6.4, section 6).

---

## Prochaines étapes

1. **09/12, au bureau : CAPCOM 6c avec Félix** (Android, feuille « Recette CAPCOM V1 », onglet 6c).
2. 6d au studio dès que possible, avec au passage les tests BackUpFlow (`caffeinate`, GoFile contre storage.to).
3. Depuis la maison : fiche produit BackUpFlow V2.
4. Rendez-vous fixe : audit Surveyor complet n° 4 vers le 20/12.

---

## Prompt de continuation

```
[CAPCOM] Route vers la V1 — recette 6c (Android avec Félix) puis 6d (studio)

Démarrage : sur quel Mac ? Puis git pull de capcom, tranquility-plan-directeur, tranquility-carnet-pieges et tranquility-rd. Lire le Plan V6.4 (actuel/TRANQUILITY_PLAN_DIRECTEUR_V6_4.md, section 4.1) et le récap actuel/SESSION_TRAVAIL_20261209_CAPCOM_FICHE_CANAUX.md. Carnet V119 : lire le chapitre B2 CAPCOM et les transverses utiles. Vérifier par project_search que le projet Claude a bien V6.4 et V119 (sinon demander « Sync now »).

État CAPCOM : V0.07.12.26 (capcom sur d68b88c), étapes 0 à 5, 6a et 6b faites ; fiche produit V1.1 (canaux de départ alignés sur le code : 1 TECHNICIENS, 2 PRÉSENTATRICE, 3 RÉALISATION élargi). Restent 6c (test Android avec Félix, feuille « Recette CAPCOM V1 », onglet 6c) et 6d (studio : session administrateur du Mac Studio, CAPCOM et Companion, macOS 13.5 minimum, câble réseau de l'ATEM, D394), puis tri des KO critiques, CAPCOM V1 (D381) et distribution (D382, fiche D393).

Pour 6c : fournir le QR code et les liens d'écoute au moment du test (l'adresse du Mac change d'un réseau à l'autre, jamais de QR préimprimé).

Si on est au studio : BackUpFlow, tester le secours caffeinate -dimsu sur un vrai backup (D403), et le test d'envoi GoFile contre storage.to (fiche labo RD_SERVICE_ENVOI_BACKUPFLOW_V1, À TESTER).
Depuis la maison : fiche produit BackUpFlow V2 (FFmpeg D397, D399 → D403, parcours en quatre actes D338).

Méthode : une étape à la fois, pas de git depuis le shell de JARVIS, motifs zsh toujours entre guillemets, fichiers livrés ensemble juste avant les commandes de push.
Clôture : récap, Plan (une ligne au journal des versions), Registre, Carnet, phrase du journal de bord (D368), puis « Sync now » (D398).
```

---

*Session 08-09/12/2026 · Tranquility Suite · CAPCOM · Mac Maison*
