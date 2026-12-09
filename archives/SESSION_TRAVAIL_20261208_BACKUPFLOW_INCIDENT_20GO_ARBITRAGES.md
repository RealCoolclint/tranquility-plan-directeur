# Session de travail — 8 décembre 2026
## Tranquility Suite · BackUpFlow (incident du backup de 20 Go, arbitrages V2) · CAPCOM (fiche produit) · SETI (services d'envoi)

*Session mixte · Mac Studio le matin (constat), Mac Maison l'après-midi · Plan V6.2 → V6.3 · Carnet V117 → V118*

---

## Chantiers traités

### 1. BackUpFlow — diagnostic du backup de 20 Go au Studio A
Martin a transmis la console du renderer (environ 490 couples « workflow-progress via IPC: Object », puis « Workflow terminé avec succès ») et décrit un backup chaotique : app qui paraît figée, clics dans les fenêtres qui « débloquent », GoFile « lancé très tard ».

Lecture du code du build en service (`backupflow-studio`, branche `v2-dev`, commit `2dd2e78`, D396) :
- **Aucune protection contre la veille** : ni `powerSaveBlocker` ni réglage de `backgroundThrottling`. Hypothèse la plus solide : macOS a ralenti l'app (App Nap, veille) et le clic l'a réveillée.
- **Barre de copie simulée** (`modules/storage.js`) : `fs.copy` sans progression, avancement estimé au chronomètre à 100 Mo/s ; la barre arrive au bout puis reste figée jusqu'à la vraie fin.
- **Barre GoFile muette** (`main.js`, `performGofileUpload`) : progression comptée par fichier ; avec un seul gros fichier, 0 % pendant tout l'envoi. GoFile part bien après les copies, en parallèle de la compression.
- La console ne sert à rien pour un diagnostic : objets non dépliés, aucune heure.

Le moteur de travail tourne dans le processus principal ; seul l'affichage dépend de la fenêtre.

**Secours sans code** (à tester au prochain gros backup) : `caffeinate -dimsu` dans le Terminal pendant le backup, Ctrl+C à la fin ; dans les outils de développement, « Show timestamps » et déplier un « Object » pour lire l'étape.

### 2. Tour du périmètre depuis le Mac Maison
CAPCOM V1 attend le terrain (6c avec Félix, 6d au studio) ; RENDEZVOUS palier 1 suit ; BackUpFlow V2 en tâche de fond. Choix de PRÉSIDENCE : fiche produit CAPCOM d'abord, puis arbitrage T7. Message à Félix inutile : Martin le voit le 09/12.

### 3. CAPCOM — fiche produit
`FICHE_PRODUIT_CAPCOM_V1.md` rédigée au format standard A2 (8 blocs) + bloc Identité visuelle (D64), sur l'état réel V0.07.12.26 ; genèse avec la clé d'homonymie DOWNLINK. Poussée à la racine de `tranquility-plan-directeur` (commit `66020cc`). Noms de canaux cités en exemple (TECHNIQUE, PLATEAU, RÉALISATION), non figés dans l'app.

### 4. BackUpFlow V2 — arbitrages
- **T7** : option C, sur l'ATEM par défaut, direct proposé au-delà de 100 Go, backup terminé seulement T7 remis en place (D399).
- **Schémas** : branchements autour du Mac Studio et chaîne logique V2 en sept étapes, présentés à Martin pour vérification.
- **Machines** : Mac Studio = MacBook du Studio A, poste fixe et secours permanent ; Studio B = Macs perso des cadreurs-monteurs, T7 lu par l'ancien adaptateur Ethernet du Studio A, SSD2 à acheter (D400).
- **Compte NAS** : `mpavloff` sur toutes les machines, Martin garant ; signal SÉCURITÉ documenté (trousseau des Macs perso) (D401).
- **GoFile** : part de la copie studio, plus du SSD profil (D402).

### 5. SETI — services d'envoi en ligne
Prompt de benchmark fourni à Martin pour ChatGPT. Réponse reçue : incomplète (pas de tableau, pas de conservation, SwissTransfer oublié). Vérification par SETI : aucun service gratuit avec API ne garde nettement plus de 10 jours ; storage.to (25 Go, 1 à 7 jours, envoi en morceaux) pour la vitesse ; SwissTransfer (50 Go, jusqu'à 30 jours) sans API connue ; SharePoint comme piste de durée. Fiche `RD_SERVICE_ENVOI_BACKUPFLOW_V1` créée au statut **À TESTER**, sommaire régénéré (106 fiches, 0 alerte), commit `6b4ee24` sur `tranquility-rd`. Signal : le déclencheur de la fiche FileCodeBox (« un problème avec GoFile ») est atteint ; elle reste en réserve faute de serveur.

---

## Décisions actées

| N° | Objet |
|---|---|
| **D399** | BackUpFlow V2 : T7 sur l'ATEM par défaut, direct en exception guidée au-delà de 100 Go, fin de backup conditionnée au retour du T7 |
| **D400** | BackUpFlow V2 : une machine par studio (MacBook du Studio A ; Macs perso au Studio B, ancien adaptateur Ethernet, SSD2 à acheter) |
| **D401** | BackUpFlow V2 : NAS monté sous le compte de Martin sur toutes les machines, signal SÉCURITÉ documenté |
| **D402** | BackUpFlow V2 : l'envoi en ligne part de la copie studio ; choix du service ouvert au labo |
| **D403** | Constat : backup de 20 Go chaotique, trois dettes V2 (veille, progression réelle, messages d'attente) |

---

## Livrables produits

| Élément | Nature | État |
|---|---|---|
| `FICHE_PRODUIT_CAPCOM_V1.md` | Fiche produit, `tranquility-plan-directeur` | ✅ poussée (`66020cc`) |
| `fiches/RD_SERVICE_ENVOI_BACKUPFLOW_V1.md` + `SOMMAIRE.md` | Fiche labo À TESTER, `tranquility-rd` | ✅ poussée (`6b4ee24`) |
| Plan Directeur V6.3 | Réécriture complète depuis V6.2 | 🟡 à pousser |
| Registre D1 → D403 | +5 lignes | 🟡 à pousser |
| Carnet V118 | +6 pièges (A6, A9, B3 ×4) | 🟡 à pousser |
| Ce récap | | 🟡 à pousser |

---

## Pièges découverts (reportés au Carnet V118)

- Electron : traitement long sans `powerSaveBlocker` → app ralentie par macOS, « débloquée » par un clic.
- BackUpFlow : barre de copie simulée au chronomètre ; barre GoFile comptée par fichier ; console sans contenu ni heure ; GoFile dépendant du SSD profil.
- Labo : benchmark délégué à ChatGPT qui ignore une contrainte obligatoire et ne chiffre rien → toujours vérifier avant fiche.

---

## Dettes et points ouverts

- Secours `caffeinate -dimsu` à tester au prochain gros backup au Studio A (et noter s'il faut encore cliquer).
- Achat du SSD2 (copie studio du Studio B).
- Test labo : envoi d'un même rush de 5 Go sans visage sur GoFile et storage.to depuis le Mac Studio ; question SharePoint à l'informatique.
- Fiche produit BackUpFlow V2 (intégrer FFmpeg, D399 → D403, parcours en quatre actes).
- Noms de canaux par défaut de CAPCOM à vérifier dans l'app, puis ajuster la fiche produit si besoin.
- Dettes antérieures inchangées (Plan V6.3, section 6).

---

## Prochaines étapes

1. **09/12, au bureau : CAPCOM 6c avec Félix** (Android, feuille « Recette CAPCOM V1 », onglet 6c), puis 6d au studio si possible.
2. Au studio : secours `caffeinate` sur un vrai backup ; test d'envoi GoFile contre storage.to.
3. Depuis la maison : fiche produit BackUpFlow V2.
4. Rendez-vous fixe : audit Surveyor complet n° 4 vers le 20/12.

---

## Prompt de continuation

```
[CAPCOM] Route vers la V1 — recette 6c (Android avec Félix) puis 6d (studio)

Démarrage : sur quel Mac ? Puis git pull de capcom, tranquility-plan-directeur, tranquility-carnet-pieges et tranquility-rd. Lire le Plan V6.3 (actuel/TRANQUILITY_PLAN_DIRECTEUR_V6_3.md, section 4.1) et le récap actuel/SESSION_TRAVAIL_20261208_BACKUPFLOW_INCIDENT_20GO_ARBITRAGES.md. Carnet V118 : lire le chapitre B2 CAPCOM et les transverses utiles. Vérifier par project_search que le projet Claude a bien V6.3 et V118 (sinon demander « Sync now »).

État CAPCOM : V0.07.12.26 (capcom sur d68b88c), étapes 0 à 5, 6a et 6b faites ; fiche produit écrite (FICHE_PRODUIT_CAPCOM_V1.md, 08/12). Restent 6c (test Android avec Félix, feuille « Recette CAPCOM V1 », onglet 6c) et 6d (studio : session administrateur du Mac Studio, CAPCOM et Companion, macOS 13.5 minimum, câble réseau de l'ATEM, D394), puis tri des KO critiques, CAPCOM V1 (D381) et distribution (D382, fiche D393). Vérifier au passage les noms de canaux par défaut cités dans la fiche produit.

Si on est au studio : BackUpFlow, tester le secours caffeinate -dimsu sur un vrai backup (D403), et le test d'envoi GoFile contre storage.to (fiche labo RD_SERVICE_ENVOI_BACKUPFLOW_V1, À TESTER).
Depuis la maison : fiche produit BackUpFlow V2 (FFmpeg D397, D399 → D403, parcours en quatre actes D338).

Méthode : une étape à la fois, pas de git depuis le shell de JARVIS, fichiers livrés ensemble juste avant les commandes de push.
Clôture : récap, Plan (une ligne au journal des versions), Registre, Carnet, phrase du journal de bord (D368), puis « Sync now » (D398).
```

---

*Session 08/12/2026 · Tranquility Suite · BackUpFlow, CAPCOM, SETI · Mac Studio puis Mac Maison*
