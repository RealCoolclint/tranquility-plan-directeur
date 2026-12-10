# Session de travail — 10/12/2026 (soir)
## [CAPCOM] V1 — distribution : fiche d'installation, briefing de l'équipe

*Mac Maison · 19 h 26 → 19 h 35 (ouverte à 11 h 44 sur le Mac Bureau, reprise le soir) · Plan V6.5 → V6.6 · Registre D406, D407 · Carnet V120 → V121*

---

## Résumé

Session courte de distribution. La fiche d'installation V1 est passée à la version sortie (`V1.09.12.26 (1.0.0)`). Le petit événement auprès de l'équipe (D381) était déjà fait à l'oral par PRÉSIDENCE : il ne reste qu'un rappel de 30 secondes au premier direct en V1. Prochain geste : installation chez Antoine Paley le 17/12, depuis le Mac Bureau où sont les DMG.

---

## Déroulé

### 1. Démarrage
- Session ouverte le matin sur le Mac Bureau, reprise le soir sur le **Mac Maison** (`martinpavloff`).
- `git pull` des cinq dépôts, tous propres :
  - `capcom` : `4dbdd35`, étiquette `v1.09.12.26` (le Mac Maison rattrapait `d68b88c`)
  - `tranquility-plan-directeur` : `fde565c` (Plan V6.5)
  - `tranquility-carnet-pieges` : `fdfc0db` (Carnet V120)
  - `tranquility-rd` : `8e4d03e` (déjà à jour)
  - `tranquility-core` : `78da3d8` (déjà à jour)
- Projet Claude : Plan V6.5, récap du 09/12 et Carnet V120 présents (trouvés par recherche sur leur contenu, pas de « Sync now »).
- Postes actifs : ADOPTION, FORMATION, INFRASTRUCTURE, QUALITÉ, MÉMOIRE ; NAVIGATION et MISSION CONTROL de garde. Cap respecté. SETI : aucun signal.
- Conséquence du Mac Maison : les DMG de la V1 ne sont que sur le Mac Bureau (`capcom/dist/`, non suivi) ; aucune préparation d'envoi possible ce soir.

### 2. Fiche d'installation V1 (D406)
- Relecture complète de « CAPCOM V1 — Fiche d'installation sur Mac » contre la V1.
- Trois corrections, validées par PRÉSIDENCE puis faites directement dans la fiche :
  - date : 07/12 → **10/12/2026** ;
  - étape 1 : noms exacts **`CAPCOM-V1.09.12.26-arm64.dmg`** (puce Apple) et **`-x64.dmg`** (Intel), au lieu de l'exemple `V0.07.12.26` ;
  - étape 4 : « À propos » affiche **`V1.09.12.26 (1.0.0)`**.
- Vérifié et laissé tel quel : tailles (environ 126 et 133 Mo = 121 et 127 Mio), trois canaux de départ, cas Remplacer, réserve « macOS peut redemander une fois » (à vérifier au studio).

### 3. Petit événement V1 (D407)
- Arbitrages : annonce après l'équipement du Mac Studio (A sur deux) ; de vive voix en réunion (C sur trois) ; quatre points rédigés.
- PRÉSIDENCE avait déjà briefé l'équipe sur à peu près tout. Les quatre points font doublon : on n'en garde qu'un **rappel de 30 secondes au premier direct en V1** (chacun son téléphone et ses écouteurs, QR code scanné en arrivant, WhatsApp en secours), plus une démo d'une minute si l'occasion se présente.

### 4. Clôture
- BackUpFlow V2 (fiche produit) reporté à une session dédiée, titrée [BACKUPFLOW] (option B sur deux).

---

## Décisions actées

- **D406** — Fiche d'installation V1 passée à la version sortie : noms `CAPCOM-V1.09.12.26-arm64.dmg` / `-x64.dmg`, « À propos » `V1.09.12.26 (1.0.0)`, date 10/12.
- **D407** — D381 : briefing oral de l'équipe fait par PRÉSIDENCE ; il ne reste qu'un rappel de 30 secondes au premier direct en V1, et une démo si l'occasion se présente.

---

## Livrables

| Élément | Où | État |
|---|---|---|
| Fiche d'installation V1 (3 corrections) | Doc Claude « CAPCOM V1 — Fiche d'installation sur Mac » | ✅ fait |
| Plan Directeur V6.6 | `tranquility-plan-directeur/actuel/` | 🟡 à pousser |
| Registre D406, D407 | `tranquility-plan-directeur/actuel/` | 🟡 à pousser |
| Ce récap | `tranquility-plan-directeur/actuel/` | 🟡 à pousser |
| Carnet V121 (+2 pièges) | `tranquility-carnet-pieges/actuel/` | 🟡 à pousser |
| Phrase du journal de bord (D368) | Google Drive de Martin | voir clôture |

---

## Pièges découverts (reportés au Carnet V121)

- **A1** : action humaine déjà faite (briefing de l'équipe préparé alors qu'il avait eu lieu) → demander d'abord où elle en est.
- **A2** : récidive des sources synchronisées (recherche sur le nom du fichier au lieu d'une phrase du contenu).

---

## Dettes et points ouverts

- Installation chez Antoine Paley le 17/12 (Mac Bureau, DMG arm64, cas Remplacer de la bêta).
- Mac Studio au prochain passage : CAPCOM V1, puis D15 et D16 (Companion, lecture de l'ATEM) dans la même session administrateur ; vérifier si macOS redemande « Ouvrir quand même » après un Remplacer.
- Rappel au premier direct en V1 (D407).
- Puis RENDEZVOUS palier 1 (intégration de CAPCOM en tête).

---

## Prompt de continuation

> [CAPCOM] V1 — installation chez Antoine Paley (17/12)
>
> Démarrage : sur quel Mac ? (les DMG ne sont que sur le Mac Bureau, `capcom/dist/`). Puis `git pull` de capcom, tranquility-plan-directeur, tranquility-carnet-pieges, tranquility-rd et tranquility-core. Lire le Plan V6.6 (section 4.1) et le récap `actuel/SESSION_TRAVAIL_20261210_CAPCOM_V1_DISTRIBUTION.md`. Carnet V121 : chapitre B2 CAPCOM et transverses utiles. Vérifier par `project_search` sur une phrase du journal des versions (pas sur le nom du fichier) que le projet a V6.6 et V121, sinon « Sync now ».
>
> État : CAPCOM V1 sortie le 09/12 (`V1.09.12.26`, 1.0.0, `4dbdd35`, étiquette `v1.09.12.26`). Fiche d'installation à jour (D406). Équipe déjà briefée (D407). Restent : 1) installation chez Antoine Paley (Apple M2, DMG arm64, bêta à Remplacer, vérifier « À propos » = `V1.09.12.26 (1.0.0)`) ; 2) Mac Studio au prochain passage, session administrateur ouverte une seule fois, avec D15 et D16 (Companion, ATEM) ; 3) rappel de 30 s au premier direct en V1. Puis RENDEZVOUS palier 1.
>
> BackUpFlow V2 : session dédiée [BACKUPFLOW]. Au studio : secours `caffeinate -dimsu` sur un vrai backup (D403) et test GoFile contre storage.to. Depuis la maison : fiche produit V2 (FFmpeg D397, D399 → D403, parcours en quatre actes D338).
>
> Méthode : une étape à la fois, pas de git depuis le shell de JARVIS, toute commande commence par `cd ~/Documents/GitHub/<dépôt> &&`, motifs zsh entre guillemets, la commande s'appelle toujours `cursor`, fichiers livrés ensemble juste avant les commandes de push. Clôture : récap, Plan (une ligne au journal), Registre, Carnet, phrase du journal de bord (D368), puis « Sync now » (D398).

---

*Session du 10 décembre 2026 · Tranquility Suite · CAPCOM V1 distribution · Mac Maison*
