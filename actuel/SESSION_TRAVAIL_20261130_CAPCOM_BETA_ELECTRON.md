# SESSION DE TRAVAIL — 29-30/11/2026 — [CAPCOM] Bêta Electron pour le premier direct

*Tranquility Suite · Cellule Vidéo L'Étudiant · Mac Maison · 29/11 vers 20 h 15 → 30/11 vers 0 h 05*
*Plan Directeur V5.164 · Carnet de pièges V106 · CAPCOM `58714f0` + correctif d'affichage à pousser*

---

## 1. Objet de la session

Préparer le premier direct de CAPCOM : talk YouTube de la Rédaction, mercredi 02/12/2026 à 11 h 30, Studio A (D357), WhatsApp en plan B. Prompt de continuation du point d'étape n°1 : liste de contrôle du direct, Mac de régie, réseau, rôles, plan B, débrief, sans nouvelle fonction.

La session a changé de cap à la demande de PRÉSIDENCE : au lieu de préparer une version web à lancer au Terminal sur le Mac d'un Antoine, **on construit en deux jours une bêta Electron distribuée en DMG** (D363). La liste de contrôle, les rôles, le plan B et le débrief restent à faire (section 7).

**Postes actifs :** MISSION CONTROL · TERRAIN · INFRASTRUCTURE · QUALITÉ · ADOPTION · MÉMOIRE, puis CODE ; NAVIGATION en veille active (signal documenté sur D363). SETI : aucun signal.

## 2. Démarrage

- Mac Maison. `git pull` : `capcom` à jour sur `87a0d8d` (V2.14.11.26), `tranquility-plan-directeur` à jour sur `7198ce7` (Plan V5.163, récap du point d'étape).
- Accès accordés à JARVIS en lecture : `capcom`, `tranquility-plan-directeur`, puis `tranquility-carnet-pieges` pour la clôture.
- Lecture du code réel : `server.js` (HTTP simple, port 3000, régie acceptée seulement depuis 127.0.0.1 / ::1, `process.exit(1)` si le port est pris), WebRTC avec `iceServers: []` dans `regie.html` et `ecoute.html` (aucun relais extérieur : le Mac et les téléphones doivent se voir sur le même réseau).

## 3. Constats sur le direct (avant le changement de cap)

- **Réseau = seul vrai suspect.** Le Wi-Fi de L'Étudiant n'isole pas les appareils (D216, vérifié le 05/11), mais un Mac câblé au réseau des bureaux et des téléphones sur un Wi-Fi invités ne se verraient pas. Règle de direct : **le Mac de régie sur le même Wi-Fi que les téléphones, pas sur le câble.** PRÉSIDENCE confirme : le réseau partagé est le connecteur, et il est censé marcher.
- **Mac Studio déconseillé comme régie** : pas de micro intégré, convention de dossiers non appliquée, déjà occupé par l'ATEM et BackUpFlow.
- **Aucun onglet d'écoute sur le Mac de régie** (D238), à écrire dans la liste de contrôle. La bêta l'interdit désormais d'elle-même.

## 4. Décisions

| N° | Décision | Détail |
|---|---|---|
| **D363** | **CAPCOM : bêta Electron (Lot 5 minimal) pour le direct du 02/12, distribuée en DMG** | Décision de PRÉSIDENCE : n'importe quel Mac doit pouvoir servir de régie, simplement (celui d'Antoine Paley ou d'Antoine Vassas) ; on construit en deux jours une app Electron et on fait télécharger le DMG, puis on prend les retours (ce qui marche, ce qui ne marche pas, ce qu'on garde, ce qu'on jette) avant la version suivante, comme pour BackUpFlow. « Si on tourne avec autant de précautions avant de rentrer dans du concret, on va mettre des mois à sortir des applications là où il faudrait des semaines au maximum et des jours au minimum. » Révise l'ordre de D235 et D279 (Lot 5 avant le test au studio) et lève la règle « aucune nouvelle fonction avant le direct » pour ce seul lot. Signal de NAVIGATION documenté : au studio, une panne aura deux suspects (réseau ou coque) ; parade : la version web reste lançable par `npm start` (étiquette `v2-web-avant-electron`) et WhatsApp reste le plan B. Périmètre de la bêta : `server.js`, `regie.html` et `ecoute.html` intouchés ; `main.js` démarre le serveur existant et ouvre la régie dans sa fenêtre. Hors bêta (liste de polish) : splash et animation d'ouverture, `tranquility-core.css` embarqué, Lot 6 |
| **D364** | **Doctrine des versions de la Suite (carnet de marketing)** | Règle de PRÉSIDENCE : tant qu'un produit est en phase de test, terrain compris, c'est une **V0** ; la **V1** est la version aboutie sur laquelle on s'accorde pour rouler au moins six mois ; ensuite on avance par itérations, avec des mises à jour entre les versions, comme sur le marché des applications. **Le passage d'une version majeure à la suivante est un événement** (marketing, com, maîtrise du produit) : il doit répondre de façon explicite, impressionnante, à au moins une attente forte de l'équipe. À inscrire dans `TRANQUILITY_SUITE_COM_MARKETING.md`. Tension à régler à l'interview PRÉSIDENCE : D234 appelle « V2 » le travail en cours de CAPCOM, qui serait encore une V0 selon cette doctrine |
| **D365** | **Nom de la bêta : `V2.30.11.26 BÊTA`** | Format de la Suite, date du build ; fichier `CAPCOM-V2.30.11.26-BETA.dmg`. Validé par PRÉSIDENCE pour ne pas mélanger avec la numérotation de D234 ; la remise à plat des compteurs suit D364 |
| **D366** | **Codes CPC-305 et CPC-306 (démarrage de l'app)** | **CPC-305** LA RÉGIE NE PEUT PAS DÉMARRER — une autre régie CAPCOM tourne déjà sur ce Mac (app ou version web) → fermer l'autre régie, relancer CAPCOM. **CPC-306** LA RÉGIE NE PEUT PAS DÉMARRER — le serveur CAPCOM ne répond pas → quitter, relancer ; si ça revient, prévenir Martin. Page d'erreur dans la fenêtre de l'app, conforme à la charte, bouton FERMER CAPCOM. Catalogue `docs/CAPCOM_CODES.md` V0.8 |

**Proposition de JARVIS à confirmer en ouverture de la prochaine session (pas encore de D-number) :** abandonner le DMG universel pour la bêta et fabriquer **deux DMG**, un Apple Silicon (`arm64`) et un Intel (`x64`), suite au piège de la fenêtre vide (section 5).

## 5. Ce qui a été construit et testé

**Étape 3 — préparation du dépôt :** étiquette `v2-web-avant-electron` posée et poussée ; `electron` 45.5.0 et `electron-builder` 26.18.0 en dépendances de développement ; `dist/` ignoré par Git.

**Étape 4 — `package.json` :** `"main": "main.js"`, scripts `app` (`electron .`) et `dist` (`electron-builder --mac --universal`), `start` inchangé (plan B web) ; bloc `build` : `fr.letudiant.capcom`, `asar: false`, `npmRebuild: false`, icône `build/icon.icns`, signature ad hoc (`identity: "-"`, `hardenedRuntime: false`, condition pour garder le micro), phrases macOS du micro et du réseau local, DMG `CAPCOM-V2.30.11.26-BETA.dmg`.

**Étape 5 — `main.js` :** instance unique ; demande du micro à macOS ; sonde du port 3000 avant de charger `server.js` (CPC-305) ; attente que la régie réponde (CPC-306) ; fenêtre sombre `#0a0f1e` (`--bg-primary`), `backgroundThrottling: false`, `powerSaveBlocker` ; seule `regie.html` est autorisée dans la fenêtre (D238) ; permissions limitées au micro et à `http://localhost:3000` ; fermer la fenêtre arrête l'app et le serveur.

**Étape 6 — tests avec `npm run app` :** A (régie, micro, QR, iPhone, voix entendue) OK ; B (page CPC-305 avec la version web lancée à côté, bouton FERMER CAPCOM) OK ; C (port libéré après l'arrêt) OK.

**Étape 7 — DMG :** icône fabriquée à partir de `public/assets/PATCH_Capcom.png` ; commit `58714f0` poussé ; DMG universel de 230 Mo, `Signature=adhoc`, `x86_64 arm64`.

**Étape 8 — installation comme Antoine (DMG universel) :** étiquette de quarantaine posée à la main ; message macOS « Élément « CAPCOM.app » non ouvert » (Placer dans la corbeille / Terminé) ; le bouton **Ouvrir quand même** n'apparaît dans Réglages Système > Confidentialité et sécurité > Sécurité qu'après un refus récent et une réouverture des Réglages ; le clic sur le bouton fait rebondir l'icône sans fin dans le Dock. Lancement depuis le Terminal : serveur démarré et régie connectée, mais **fenêtre invisible**, puis, après correctif, **fenêtre vide** (fond seul).

**Étape 9 — correctif de `main.js` (à pousser) :** fonction `afficherFenetre(raison)` déclenchée par `ready-to-show`, `did-finish-load`, la fin de `loadURL` et un minuteur de secours de 3 s ; journal « CAPCOM : démarrage », « Micro : accès accordé / refusé », « Fenêtre : chargement de… », « Fenêtre : affichée (…) » ; second lancement qui ramène la fenêtre.

**Étape 10 — diagnostic :** `ready-to-show` jamais émis dans l'app universelle (aucune image composée) ; `--disable-gpu` sans effet ; **une app Apple Silicon seule (`electron-builder --mac --arm64 --dir`) s'affiche et fonctionne** (iPhone connecté, antenne, voix). Cause : la fusion universelle (deux apps assemblées et re-signées ad hoc).

## 6. Pièges découverts (versés au Carnet V106)

1. **DMG universel Electron ad hoc → fenêtre vide** : JavaScript et WebSocket tournent, aucune image composée, `ready-to-show` jamais émis, `--disable-gpu` sans effet ; l'app d'une seule architecture marche → fabriquer un DMG par architecture pour une app non signée par un compte Apple.
2. **Tester l'app empaquetée avant d'annoncer qu'un DMG est prêt** : `npm run app` utilise le binaire Electron d'origine, signé par Electron ; il ne prouve rien sur l'app emballée.
3. **`show: false` + `ready-to-show` seul = fenêtre qui peut ne jamais apparaître** ; toujours un filet (`did-finish-load`, fin de `loadURL`, minuteur).
4. **Quarantaine posée à la main ≠ vrai téléchargement** : le parcours Gatekeeper doit être répété avec un vrai transfert (AirDrop vers un autre Mac) avant d'écrire la fiche d'installation ; « Ouvrir quand même » n'apparaît qu'après un refus récent et une réouverture des Réglages ; repli sûr : `xattr -dr com.apple.quarantine /Applications/CAPCOM.app`.
5. **Version du bundle restée `0.1.0`** alors que le DMG s'appelle V2.30.11.26 (le Finder affiche 0.1.0).
6. **Avertissements `npm` après l'installation d'electron-builder** (dépréciations, 6 vulnérabilités modérées dans les outils de fabrication) : ne pas lancer `npm audit fix` à l'approche d'un direct, rien de tout ça n'est embarqué.
7. **WebRTC sous Electron : « Failed to resolve address for ….local »** : l'iPhone annonce une adresse masquée que l'app ne résout pas ; la liaison passe par l'adresse réelle du Mac ; première piste si un téléphone n'arrive pas à se connecter au studio.

## 7. État à la clôture et prochaines étapes (ordre logique, constructif, sécurisé)

**État :** `capcom` sur `58714f0` + `main.js` corrigé (affichage) à pousser avec le catalogue V0.8 ; DMG universel **inutilisable** ; app Apple Silicon validée en local (`dist/mac-arm64`, non distribuée).

1. **Ouverture lundi 30/11** : confirmer la proposition « deux DMG » ; prompt Cursor sur `package.json` (cibles `arm64` et `x64`, noms `CAPCOM-V2.30.11.26-BETA-arm64.dmg` et `-x64.dmg`) ; refabriquer ; tester le DMG Apple Silicon installé ; tester le DMG Intel sous Rosetta (`arch -x86_64`).
2. **Vrai test d'installation sur un autre Mac** (Mac Bureau, DMG par AirDrop) : parcours Gatekeeper réel, micro, connexions entrantes, réseau local, QR, téléphone.
3. **Distribution à Antoine** : le dépôt est privé, une release GitHub lui serait inaccessible → AirDrop ou lien Gofile ; savoir si son Mac est Intel ou Apple Silicon ( > À propos de ce Mac).
4. **Fiche d'installation d'Antoine** (une page, captures du vrai parcours de l'étape 2).
5. **Liste de contrôle du direct** (avant, pendant, après), **rôles** (qui à la régie, qui à l'écoute, qui surveille le plan B), **bascule WhatsApp** (quand, comment, sans flottement), **feuille de débrief** (ce qui marche, ce qui ne marche pas, ce qu'on garde, ce qu'on jette).
6. **Mercredi 02/12** : répétition à l'atelier Cellule 9 h 30-11 h (Antoine, Charlyne, Félix), direct à 11 h 30 ; puis 03/12 à 15 h (Futurness) et 09/12 (talk YT).

**Liste de polish de la bêta :** splash et animation d'ouverture (checklist identité visuelle) ; `tranquility-core.css` embarqué (hors connexion, la page d'erreur et la régie perdent la charte) ; version du bundle `0.1.0` ; second lancement qui ne ramène pas devant une fenêtre déjà visible ; fenêtre qui peut s'afficher avant sa première image (bref fond vide) ; fenêtre à 3 000 ms de secours ; `asar: false` (choix assumé, comme BackUpFlow) ; vulnérabilités des outils de fabrication ; ligne `trust_store_mac` dans le journal (sans lien avec CAPCOM) ; course de quelques millisecondes entre la sonde du port et le chargement du serveur.

## 8. Prompt de continuation

```
[CAPCOM] Bêta Electron, suite — deux DMG, vrai test d'installation, préparation du direct du 02/12

Contexte : session du 29-30/11 (récap SESSION_TRAVAIL_20261130_CAPCOM_BETA_ELECTRON.md, tranquility-plan-directeur ; Plan V5.164 ; Carnet V106). D363 : bêta Electron de CAPCOM pour le direct du mercredi 02/12 à 11 h 30 (talk YouTube Rédaction, Studio A), distribuée en DMG à Antoine ; WhatsApp et la version web (npm start, étiquette v2-web-avant-electron) restent les plans B. D364 : doctrine des versions (V0 test, V1 aboutie six mois, passage = événement) à inscrire au carnet de marketing. D365 : nom V2.30.11.26 BÊTA. D366 : CPC-305 et CPC-306.

État : dépôt capcom, main.js (serveur intégré, régie en fenêtre, affichage de secours), package.json (build DMG), build/icon.icns. Le DMG universel affiche une fenêtre vide (fusion Intel + Apple Silicon re-signée ad hoc) ; une app Apple Silicon seule (electron-builder --mac --arm64 --dir) marche, testée avec l'iPhone.

Méthode : demander d'abord le Mac ; pull de capcom et du Plan ; une étape à la fois.
Ordre : (1) confirmer la proposition « deux DMG » (arm64 et x64) puis prompt Cursor sur package.json ; (2) refabriquer, tester le DMG Apple Silicon installé, tester le DMG Intel sous Rosetta ; (3) vrai test d'installation par AirDrop sur le Mac Bureau (Gatekeeper réel, micro, réseau local) ; (4) distribution à Antoine (dépôt privé : AirDrop ou Gofile ; Intel ou Apple Silicon ?) et fiche d'installation d'une page ; (5) liste de contrôle du direct, rôles, bascule WhatsApp, feuille de débrief ; (6) mercredi : répétition à 9 h 30, direct à 11 h 30.
Aucune autre fonction avant le direct, sauf correctif bloquant.
```

---

*Récap rédigé par JARVIS · clôture protocole V2.1 · 30/11/2026*
