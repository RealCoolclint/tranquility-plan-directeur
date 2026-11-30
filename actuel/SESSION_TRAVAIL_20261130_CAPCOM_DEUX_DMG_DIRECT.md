# SESSION DE TRAVAIL — 30/11/2026 (matin) — [CAPCOM] Deux DMG, vrai test d'installation, préparation du direct du 02/12

*Tranquility Suite · Cellule Vidéo L'Étudiant · Mac Maison · 30/11 vers 7 h 50 → 9 h*
*Plan Directeur V5.165 · Carnet de pièges V107 · CAPCOM `378ea27`*

---

## 1. Objet de la session

Suite directe de la session du 29-30/11 (récap `SESSION_TRAVAIL_20261130_CAPCOM_BETA_ELECTRON.md`) : remplacer le DMG universel à fenêtre vide, prouver l'installation comme la vivra Antoine, distribuer la bêta et préparer le direct du mercredi 02/12 à 11 h 30 (talk YouTube Rédaction, Studio A). Aucune nouvelle fonction.

**Postes actifs :** CODE · INFRASTRUCTURE · QUALITÉ · TERRAIN · MÉMOIRE, puis COM (journal de bord) ; NAVIGATION en veille active. SETI : aucun signal.

## 2. Démarrage

- Mac Maison. `git pull` : `capcom` à jour sur `f497527` (correctif d'affichage et catalogue V0.8 bien poussés), `tranquility-plan-directeur` à jour sur `b99b607` (Plan V5.164).
- Idée de PRÉSIDENCE en ouverture : un journal de bord grand public de la Suite (section 4, D368).

## 3. Ce qui a été construit et testé

**Étape 1 — `package.json` (prompt Cursor, diff relu) :** script `dist` = `electron-builder --mac --arm64 --x64` ; cible DMG `"arch": ["arm64", "x64"]` ; `artifactName` = `CAPCOM-V2.30.11.26-BETA-${arch}.dmg` (sans `${arch}`, la seconde fabrication aurait écrasé la première). Trois lignes changées, rien d'autre.

**Étape 2 — fabrication et tests :**
- `rm -rf dist && npm run dist` : aucune erreur ; `CAPCOM-V2.30.11.26-BETA-arm64.dmg` (125 Mo) et `-x64.dmg` (133 Mo), chacun signé ad hoc séparément, sans fusion. Avertissements attendus : `asar` désactivé (choix assumé), notarisation sautée (pas de compte Apple).
- **DMG arm64 installé** dans Applications : fenêtre de régie pleine, iPhone connecté, voix OK.
- **DMG x64 sous Rosetta** : Moniteur d'activité, colonne Type = **Intel** ; fenêtre pleine, voix OK ; premier lancement plus lent (traduction Rosetta), normal.
- Commit `378ea27` poussé (`package.json` seul, `dist/` ignoré) ; version arm64 réinstallée sur le Mac Maison.

**Étape 3 — vrai test d'installation (option B, simulé sur le Mac Maison, Mac Bureau inaccessible avant mercredi) :** copie du DMG arm64 marquée en quarantaine (`xattr -w com.apple.quarantine`), autorisation micro effacée (`tccutil reset Microphone fr.letudiant.capcom`). Parcours macOS 26 observé, dans l'ordre :
1. « Élément « CAPCOM.app » non ouvert » → **Terminé** (pas Corbeille) ;
2. Réglages Système > Confidentialité et sécurité, en bas : « CAPCOM.app a été bloqué… » → **Ouvrir quand même** ;
3. fenêtre « Ouvrir « CAPCOM.app » ? » → **Ouvrir quand même** ;
4. **Touch ID ou mot de passe administrateur** ;
5. « CAPCOM.app souhaite accéder au micro » → **Autoriser** ;
6. dans CAPCOM, « ACTIVER LE MICRO ? » → **ACTIVER**.
Résultat : app ouverte, voix OK. Non vu : la demande d'accès au **réseau local** (déjà accordée sur ce Mac, impossible à effacer par `tccutil`).

**Étape 4 — distribution :**
- Antoine Paley : administrateur de son Mac (il a déjà installé des apps) ; puce supposée Apple par PRÉSIDENCE, non confirmée → la fiche commence par la vérification, le DMG x64 reste en réserve.
- Canal : **SwissTransfer** (outil d'échange de fichiers de l'équipe). DMG arm64 + fiche en PDF envoyés à Antoine Paley.
- Fiche d'installation (doc Claude) : [CAPCOM BÊTA — Fiche d'installation sur Mac](https://claude.ai/artifact/41zrJjAm7zww7X7g1owxdj) — vérifier la puce, télécharger et installer, premier lancement (gestes 1 à 4), micro et réseau local, vérification (régie, LIAISON EN LIGNE, QR code, essai de voix), en cas de problème (photo, code CPC, WhatsApp).

**Étape 5 — dispositif du direct (D369) :** doc Claude [CAPCOM BÊTA — Direct du 2 décembre : contrôle, bascule, débrief](https://claude.ai/artifact/7KL1VKoPrJ5PWRGwmxjFYr) — équipe et canaux, avant mercredi, répétition de 9 h 30, avant l'antenne de 11 h 30, bascule WhatsApp, feuille de débrief.

## 4. Décisions

| N° | Décision | Détail |
|---|---|---|
| **D367** | **CAPCOM : deux DMG par architecture au lieu du DMG universel** | `CAPCOM-V2.30.11.26-BETA-arm64.dmg` (puce Apple) et `-x64.dmg` (Intel), fabriqués par `npm run dist` ; tous deux testés installés (x64 sous Rosetta). Règle : une app de la Suite non signée par un compte Apple ne se distribue jamais en DMG universel. On envoie un seul fichier à chaque personne, choisi d'après sa puce ; l'autre reste en réserve. Canal de distribution : SwissTransfer. Prérequis à vérifier avant tout envoi : la personne est administratrice de son Mac (geste 4 du parcours) |
| **D368** | **Journal de bord de la Tranquility Suite** | Idée de PRÉSIDENCE : à chaque clôture de session Tranquility, **une seule phrase** courte, compréhensible par quelqu'un d'extérieur (ce qui marche, ce qui est en cours, ce qui arrive bientôt, sans détail technique). Rangement : Google Drive perso de Martin, dossier `LOG TRANQUILITY/<année>/`, **un Google Doc par mois** (« 2026-11 · Novembre »), titre de semaine, entrée la plus récente en haut ; on garde un dossier par année même en fin d'année. Pas de sous-dossier par mois (un dossier pour un seul document = inutile ; environ 40 à 60 lignes par mois). Sert de source au point hebdo de Virginie. Devient le 5e livrable de la clôture (après récap, Plan, Carnet, prompt de continuation) ; JARVIS l'écrit lui-même par le connecteur Google Drive |
| **D369** | **CAPCOM : dispositif du direct du 02/12** | **Régie** sur le Mac d'Antoine Paley, un seul CAPCOM, deux voix à tour de rôle : Antoine Paley (régie technique) parle surtout au canal 1, Antoine Vassas (régie édito) surtout au canal 2 ; touche 0 = TOUS. **Canal 1 TECHNICIENS** : Martin (réalisateur), Maëlle (caméra 1), Charlyne (caméra 2), Félix (caméra 3), Thomas (ingé son). **Canal 2 PRÉSENTATRICE** : Clémentine. **Bascule WhatsApp** : décidée par Antoine Paley seul, sans discussion et sans retour sur CAPCOM avant la fin du direct, si la régie perd liaison ou micro 30 s, si CAPCOM se fige ou se ferme, ou si trois personnes ou plus n'entendent plus ; une seule personne décrochée → elle rescanne le QR code. Signal : Antoine Paley lance l'appel audio du groupe WhatsApp du direct, la sonnerie dans l'écouteur vaut bascule ; il note l'heure et la raison. Débrief à chaud, une ligne par personne |

## 5. Pièges découverts (versés au Carnet V107)

1. **DMG par architecture : validé** — l'app d'une seule architecture, empaquetée, installée et lancée depuis Applications, s'affiche et marche (arm64 natif, x64 sous Rosetta) ; confirme le diagnostic de la veille sur la fusion universelle.
2. **`artifactName` fixe + plusieurs architectures = fichiers écrasés** → toujours `${arch}` dans le nom.
3. **Gatekeeper sous macOS 26 : quatre gestes et un mot de passe administrateur** pour une app ad hoc téléchargée ; vérifier les droits administrateur du destinataire avant l'envoi.
4. **Trois numéros de version pour un même produit** : le DMG dit V2.30.11.26 BÊTA, la régie affiche V2.14.11.26, le bundle dit 0.1.0.
5. **Rosetta** : premier lancement lent, normal ; preuve qu'une app tourne en Intel = colonne Type du Moniteur d'activité.
6. **Revoir une autorisation déjà accordée** : `tccutil reset Microphone <bundle id>` ; le réseau local ne se réinitialise pas ainsi, il reste à observer sur un Mac neuf.

## 6. État à la clôture et prochaines étapes

**État :** `capcom` sur `378ea27`. Deux DMG prouvés. Antoine Paley a reçu le DMG arm64 et la fiche. Dispositif du direct écrit. Journal de bord créé avec sa première ligne.

1. **Retour d'Antoine Paley** : puce confirmée, installation faite, essai de voix avec son téléphone ; si Intel → envoyer le DMG x64 par SwissTransfer.
2. **Avant mercredi** (doc du direct) : groupe WhatsApp du direct à 8 personnes ; téléphones chargés et écouteurs ; code Wi-Fi du studio ; **qui a un Android** (CAPCOM testé uniquement sur iPhone).
3. **Mercredi 02/12** : répétition à 9 h 30 (liste de contrôle), contrôle à 11 h 15, direct à 11 h 30, débrief à chaud.
4. **Après le direct** : session de débrief, tri garder / jeter, liste de polish.

**Liste de polish de la bêta (ajouts du jour) :** étiquette de version de la régie (V2.14.11.26 au lieu de V2.30.11.26 BÊTA) ; `CAPCOM-TEST.dmg` à jeter sur le Bureau du Mac Maison ; test Android ; demande « réseau local » à observer sur un Mac neuf. Reprises de la veille : splash et animation d'ouverture, `tranquility-core.css` embarqué, version du bundle `0.1.0`, second lancement, fenêtre de secours à 3 s, `asar: false`, vulnérabilités des outils de fabrication.

**Journal de bord (D368), entrée du jour :** *30/11 · CAPCOM : l'app qui permet à la régie de parler à l'équipe de tournage s'installe maintenant comme un vrai logiciel sur Mac ; premier essai en conditions réelles mercredi 2 décembre, pendant le talk Rédaction.*

## 7. Prompt de continuation

```
[CAPCOM] Direct du 02/12 — retour d'Antoine, derniers préparatifs, puis débrief

Contexte : sessions du 29-30/11 et du 30/11 matin (récap SESSION_TRAVAIL_20261130_CAPCOM_DEUX_DMG_DIRECT.md, tranquility-plan-directeur ; Plan V5.165 ; Carnet V107). D367 : deux DMG par architecture (arm64, x64), testés installés, distribués par SwissTransfer. D368 : journal de bord Tranquility, une phrase par clôture, Drive perso LOG TRANQUILITY/<année>/<doc du mois>. D369 : dispositif du direct (régie à deux voix sur le Mac d'Antoine Paley, canal 1 TECHNICIENS, canal 2 PRÉSENTATRICE, bascule WhatsApp décidée par Antoine Paley seul).

État : capcom sur 378ea27 ; Antoine Paley a reçu le DMG arm64 et la fiche d'installation (doc Claude) ; doc du direct prêt (doc Claude « CAPCOM BÊTA — Direct du 2 décembre »).

Méthode : demander d'abord le Mac ; pull de capcom et du Plan ; une étape à la fois.
Ordre : (1) retour d'Antoine Paley (puce, installation, essai de voix ; DMG x64 si Intel) ; (2) cases « Avant mercredi » du doc du direct, dont la question Android ; (3) si le temps le permet et seulement si sans risque : étiquette de version de la régie ; (4) après le direct : débrief, tri garder / jeter, liste de polish.
Aucune nouvelle fonction avant le direct, sauf correctif bloquant. Clôture : ajouter la phrase du jour au journal de bord (D368).
```

---

*Récap rédigé par JARVIS · clôture protocole V2.1 + journal de bord (D368) · 30/11/2026*
