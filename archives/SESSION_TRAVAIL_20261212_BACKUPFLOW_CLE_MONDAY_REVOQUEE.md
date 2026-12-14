# Session de travail — 12 décembre 2026
## [BACKUPFLOW] Clé API Monday révoquée : diagnostic et remise en service

*Tranquility Suite · BackUpFlow · Mac Maison · session courte de nuit (00 h 14 → 00 h 25)*

---

## Contexte

Mail de l'équipe sécurité de Monday : une clé API appartenant à Martin (ID utilisateur 67082975) a été testée en masse par des serveurs inconnus, signe d'une clé exposée en public. Monday l'a révoquée. Les systèmes de Monday ne sont pas en cause.

Postes actifs : SÉCURITÉ · INFRASTRUCTURE · NAVIGATION · MÉMOIRE.

---

## Ce qui a été fait

### 1. Origine de la fuite trouvée
- 19 dépôts publics sous RealCoolclint.
- Recherche du début commun des clés Monday (`eyJhbGciOiJIUzI1NiJ9`) dans tous les dépôts clonés, historique compris, sans afficher la clé :
  - **BackUpFlow** (et son clone `backupflow-studio`) : clé ajoutée dans `renderer.js` par `a7d891b` (« V1 validée en production », 23/02/2026), **jamais retirée** ; présente sur toutes les branches qui en descendent, V2 comprise.
  - **COVENANT** : clé ajoutée en C3 (`36e2033`), retirée en C5 (`0412fa5`), toujours lisible dans l'historique. Clé morte : rien à faire.

### 2. Lecture du code de BackUpFlow (`main`, dernier commit `531dca5`)
- `renderer.js` ligne 88 : `const DEFAULT_MONDAY_API_TOKEN = '…'`, clé de secours utilisée quand `state.settings.mondayApiToken` est vide (lignes 480, 1503, 2502, 3107, 4759).
- Les Paramètres sont enregistrés en local dans `~/.backupflow/settings.json` (`main.js` lignes 362 et 374), jamais sur GitHub. Une clé saisie dans les Paramètres passe avant la constante.
- Impact : liste des projets Monday et mise à jour du statut « 3 - BACKUPÉ » en panne pour qui n'a pas sa clé dans les Paramètres. **Les sauvegardes ne sont pas touchées** : l'app affiche `MONDAY_AUTH_FAILED` et propose « Continuer sans Monday ».

### 3. Arbitrage PRÉSIDENCE
- Option **A** retenue sur deux : nouvelle clé personnelle de Martin, saisie dans les Paramètres du MacBook du Studio A (contre B, le jeton partagé de l'entreprise). → **D416**.

### 4. Pense-bête envoyé
- Mail de Gmail vers la boîte pro de Martin : procédure de lundi et prompt de continuation.

---

## Décisions actées

- **D416** — BackUpFlow : clé Monday révoquée, remise en service par les Paramètres (option A), jamais dans le code ; le retrait de la constante reste à placer (voir points ouverts).

---

## Livrables

| Élément | Dépôt | État |
|---|---|---|
| Ce récap | tranquility-plan-directeur, `actuel/` | 🟡 à pousser |
| `TRANQUILITY_PLAN_DIRECTEUR_V6_11.md` | tranquility-plan-directeur, `actuel/` | 🟡 à pousser |
| `TRANQUILITY_REGISTRE_DECISIONS.md` (+ D416) | tranquility-plan-directeur, `actuel/` | 🟡 à pousser |
| `CARNET_PIEGES_V126.md` (+ 4 pièges) | tranquility-carnet-pieges, `actuel/` | 🟡 à pousser |
| Mail pense-bête | boîte pro de Martin | ✅ envoyé |

---

## Pièges découverts (Carnet V126)

- A7 : clé API en dur, même en secours, dans un dépôt public → trouvée par des robots ; une clé retirée du code reste dans l'historique Git.
- A7 : retrouver une clé dans tous les dépôts, historique compris, sans l'afficher (`git log --all -S`, sortie masquée).
- B3 : les Paramètres locaux passent avant la constante du code → remise en service sans toucher au code ni au gel V1.
- A1 : le prompt de continuation du mail prévoyait de retirer la constante sans nommer la branche, alors que la V1 est gelée (D343).

---

## Dettes et points ouverts

- **À trancher par PRÉSIDENCE** : retirer la constante `DEFAULT_MONDAY_API_TOKEN` sur `main` (exception de sécurité au gel D343) ou seulement dans la V2 (`evolution-v2` et `backupflow-studio` `v2-dev`). La clé y est morte : seule une nouvelle clé recollée là serait dangereuse.
- **V2** : clé Monday dans le trousseau macOS (D3), plus aucune valeur de secours dans le code.
- **Audit** : chercher d'autres secrets en clair dans les 19 dépôts publics (Cursor en mode agent, un dépôt à la fois).
- **Signal SÉCURITÉ** (option A) : toutes les écritures Monday de l'équipe se font au nom de Martin, avec tous ses droits.
- Le mail pense-bête date la révocation du 11/12 ; date exacte non vérifiée.

---

## Prochaines étapes

1. **Lundi 14/12, avant le premier backup** : générer la nouvelle clé (Monday › avatar › Développeurs › Mon jeton d'accès), la ranger dans Bitwarden, la saisir dans BackUpFlow › Paramètres › Monday.com sur le MacBook du Studio A, « Tester la connexion », enregistrer ; remplacer l'ancienne clé partout où elle servait.
2. Session de nettoyage (prompt ci-dessous).

---

## Prompt de continuation

```
[BACKUPFLOW] Nettoyage de la clé Monday

Contexte : récap actuel/SESSION_TRAVAIL_20261212_BACKUPFLOW_CLE_MONDAY_REVOQUEE.md (tranquility-plan-directeur), Plan V6.11, Registre D416, Carnet V126.
Monday a révoqué ma clé API personnelle, écrite en dur dans BackUpFlow (renderer.js, ligne 88, const DEFAULT_MONDAY_API_TOKEN, clé de secours quand state.settings.mondayApiToken est vide ; présente depuis a7d891b, sur main et dans la V2). Copie morte dans l'historique de COVENANT : rien à faire. Les Paramètres sont locaux (~/.backupflow/settings.json), jamais sur GitHub.

À confirmer en début de session : nouvelle clé saisie dans les Paramètres du MacBook du Studio A, « Tester la connexion » OK, ancienne clé remplacée ailleurs.

Ordre :
1. PRÉSIDENCE tranche : retrait de la constante sur main (exception de sécurité à D343) ou seulement dans la V2 (evolution-v2, backupflow-studio v2-dev). Nommer la branche avant tout prompt Cursor (git branch --show-current).
2. Prompt Cursor : supprimer DEFAULT_MONDAY_API_TOKEN et ses usages de secours sur la branche retenue ; sans clé, message existant « Clé API Monday manquante », code conforme au catalogue BKF.
3. Audit Cursor en mode agent, un dépôt public à la fois : secrets en clair (clés, jetons, mots de passe), historique compris.
4. V2 : clé Monday dans le trousseau macOS (D3), à inscrire dans la fiche produit V2.
```

---

*Session 12/12/2026 · Tranquility Suite · BackUpFlow · Mac Maison*
