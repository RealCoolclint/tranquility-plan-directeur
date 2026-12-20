# REGISTRE DE FLOTTE — Tranquility Suite

*Faits techniques de la flotte, lus par Surveyor et par son radar. Le Plan Directeur raconte les décisions ; ce registre décrit l'état. Leur divergence est une alerte.*
*Créé le 25/09/2026 (Surveyor, rapport n°1). Toute nouvelle app y entre dès sa naissance (Loi 1).*

**Homonymie (D224, 06/11/2026) :** avant le 06/11/2026, CAPCOM désignait le module Premiere de statuts Monday, aujourd'hui DOWNLINK ; depuis, CAPCOM est le réseau d'ordres (ex-VOXLOOP, dépôt `capcom`).

**Règles de lecture pour le radar :** 2e colonne = dépôt (« — » si aucun), 3e colonne = catégorie. Une catégorie contenant « Hors Tranquility » exclut le dépôt des sections 3, 4, 7 et 8 du radar. Les dépôts archivés sur GitHub sont exclus automatiquement.

Légende assets : ✓ présent · ⚠ écart · ✗ manquant

---

## Apps de la flotte

| App | Dépôt | Catégorie | Type | Phase | Statut | Assets attendus | Emplacements des assets | Maturité déclarée | Notes |
|---|---|---|---|---|---|---|---|---|---|
| CODEX | CODEX | App | Web | Gemini | En ligne V1 (24/09/2026) | Patch ✓ · Ambiance ✓ · Ouverture Mercury ✓ · Devise EX UNO DUO ✓ | `CODEX/assets/PATCH_Codex.png`, `ambiance-codex.mp4` · copies `RENDEZVOUS/assets/patch-codex.png`, `ambiance-codex.mp4` | — | Affectations COLUMBIA + GUMDROP (D128). Sa sortie prompteur devra être lue par READBACK |
| RENDEZVOUS | RENDEZVOUS | App | Web (portail) | Gemini | R8 en cours · Authentification ADMIN livrée dans ses cinq étapes (20/11/2026, D310) · polish en cours (D311 → D313) | Patch ✓ · Ambiance ✓ · Devise HIC OMNIA INCIPIUNT ✓ | `RENDEZVOUS/assets/patch_RENDEZVOUS.jpg`, `ambiance_RENDEZVOUS.mp4` · patch et ambiance TRANQUILITY | — | Nom public : Tranquility Suite (D15). Détient une copie des assets de chaque app. Codes RDV (`docs/RENDEZVOUS_CODES.md`, D290). Serveur : dépôt `rendezvous-proxy` (Netlify). SIGNAL n'est plus une app : fonction de l'admin (D200) |
| BackUpFlow | BackUpFlow | App | Desktop | Mercury | En orbite (V1.12.06.26) | Patch ✓ · Ambiance ✓ · Devise NULLA DATA PEREUNT ✓ | `BackUpFlow/assets/PATCH_BackUpFlow.png`, `ambiance-backupflow.mp4` · copies RENDEZVOUS, Launcher | — | App pionnière (15/02/2026) |
| Transporter | Transporter | App | Desktop | Mercury | En orbite | Patch ✓ · Ambiance ✓ · Devise RECTE ET CELERITER ✓ | `Transporter/src/renderer/assets/PATCH_Transporter.jpg`, `ambiances/ambiance-transporter.mp4` · copies RENDEZVOUS (JPG), Launcher (PNG transparent) | — | Au-delà des deux seuils de fraîcheur ; verdict de l'interview du 20/10 : trois défauts de non-destruction à corriger avant la fin de la vague 2 (D207), usage en pause |
| Reviewer | Reviewer | App | Web | Mercury | En orbite, référence design | Patch ✓ · Ambiance ✓ · Devise NIHIL NISI PROBATUM ✓ | `Reviewer/assets/PATCH_Reviewer.png`, `ambiance-reviewer.mp4` · copies RENDEZVOUS, Launcher | — | |
| Manifest | Manifest | App | Web | Mercury | En orbite | Patch ✓ · Ambiance ✓ · Devise ANTE OMNIA PARARE ✓ | `Manifest/assets/PATCH_Manifest.png`, `ambiance-manifest.mp4` · copies RENDEZVOUS, Launcher | — | Badge ADMIN codé en dur (D57, dette) |
| ARK | ARK | App | Desktop | Mercury | En orbite | Patch ✓ · Ambiance ⚠ absente du dépôt ARK · Devise MEMORIA MANET ✓ | `ARK/assets/patch.png` · ambiance source `Launcher/.../ambiance-ark.mp4` · copies `RENDEZVOUS/assets/patch-ark.png`, `ambiance-ark.mp4` | — | Au-delà des deux seuils de fraîcheur ; verdict de l'interview du 20/10 : à reconcevoir (« ARK vite », puis « ARK complet ») |
| ROVER | ROVER | App | Desktop | Mercury | En orbite (V1.04.06.26) | Patch ✓ · Ambiance ⚠ fond clair (D129) · Devise EXPLORA ET REFER ✓ | `ROVER/src/renderer/assets/patch-rover.png`, `ambiance-rover.mp4` · copies RENDEZVOUS, Launcher | — | Dépôt privé, Git LFS. Au-delà du seuil fixe ; verdict de l'interview du 20/10 : stable mais sous-exposé |
| COVENANT | COVENANT | App | Web (PWA) | Mercury | En orbite | Patch ✓ · Ambiance ⚠ fond clair (D129) · Devise ✗ non documentée | `COVENANT/assets/patch_COVENANT.png`, `ambiance_COVENANT.mp4` · copies RENDEZVOUS | — | Cache hors-ligne `CACHE_NAME` à incrémenter à chaque mise en ligne (v2 au 25/09/2026). Fonction d'envoi sur Netlify `musical-tanuki-a691a5` |
| Launcher | Launcher | App | Desktop (daemon) | Mercury | Développement en pause (D77) | Patch ✓ · Ambiance ✓ · Devise INITIUM EST DIMIDIUM FACTI ✓ | `Launcher/src/renderer/assets/` | Pause actée (D77) | Source cachée d'assets d'autres apps (ambiance ARK, patch Transporter PNG) |
| READBACK | READBACK | App | Desktop + iPad / iPhone | Gemini | En pause (D78) | Patch ✗ · Ambiance ✗ · Devise ✗ | — | Pause actée (D78) | Dépôt privé. À la reprise : identité visuelle + lecture native de la sortie CODEX. Dépôt nettoyé le 20/11/2026 (instrumentation de diagnostic oubliée retirée, `a35f1d8`, D317) |
| CAPCOM *(ex-VOXLOOP)* | capcom | App | Desktop (régie Electron, V2) + Web (pages d'écoute) | Gemini | En chantier — V2 en construction : Lot 1 terminé (07/11/2026), Lot 2 terminé (13/11/2026), Lot 3 terminé (14/11/2026 : messages du plateau vers la régie, BIP vers un téléphone, SANS SON), Lot 4 terminé (14/11/2026 : QR code de connexion, outil `qrcode-generator` 2.0.4 copié dans `public/`), **lot options son terminé (14/11/2026 : réglage NIVEAU AUTO / MANUEL, raccourcis actifs partout, avertissement Bluetooth, catalogue CPC V0.7), version V2.14.11.26** (`659d001`, catalogue `a066562`) ; identité visuelle (15/11/2026 : patch ALTA ET CLARA produit, patch dans les en-têtes, icônes d'onglet et d'écran d'accueil iPhone, `9660847`) ; prochaines étapes : tour de table Flow, patch animé et splash, test au studio ; cible multi-régie après le Lot 5 (D275) ; prototype V1 étiqueté `v1-prototype` | Patch ✓ (D282, ALTA ET CLARA, empreinte `b4809725…`) · Icônes d'en-tête, d'onglet et d'écran d'accueil ✓ (D284) · Patch animé ✗ · Ambiance ✗ · Splash ✗ (prévu au Lot 5) · Animation d'ouverture ✗ · Devise ALTA ET CLARA ✓ | `public/assets/` : `PATCH_Capcom.png` (maître 1024 px), `patch-capcom-entete.png` (128 px), `apple-touch-icon.png` (180 px) ; copie du maître dans le dossier local des patches | — | Dépôt privé, branche `main` (ex-`voxloop`). Codes CPC (`docs/CAPCOM_CODES.md`, V0.7). Dépendance copiée : `qrcode-generator` 2.0.4 (MIT, fiche R&D ADOPTÉ, D272). Absent de RENDEZVOUS, assumé en construction (D213 → D284) |
| GUIDO | guido | App | Web | Gemini | En ligne V0 (`V0.20.12.26`, 20/12/2026, D434 ; née le 17/12, D419) : conducteur d'émission → fiches d'animateur 10 × 15 cm en texte continu, 3 par A4, 5 fiches pour une interview (D420 → D425) ; fiche produit V1.0 (D431) | Patch ✓ · Patch animé ✓ · Splash ✓ (ouverture Mercury) · Animation d'ouverture ✓ · Devise RECTO CURSU ✓ | `guido/assets/PATCH_Guido.png` (1024 px), `patch-guido-entete.png` (128 px), `ambiance-guido.mp4` (fond `#0a0f1e`, D126) | — | Dépôt public, GitHub Pages. Codes GDO (`docs/GUIDO_CODES.md`). Réglages Impeccable versionnés (`.impeccable/config.json`, D426). Absent de RENDEZVOUS, entrée prévue (D421) : mise au format D411 à partir du clip Pika sur fond noir |

## Apps en projet (sans dépôt)

| App | Dépôt | Catégorie | Type | Phase | Statut | Assets attendus | Emplacements des assets | Maturité déclarée | Notes |
|---|---|---|---|---|---|---|---|---|---|
| PAYLOAD | — | App en projet | Desktop + Mobile | À planifier | Documentation projet détaillée | Patch ✓ (ressource projet) · Devise NIHIL IGNOTUM | — | — | Parc matériel de tournage |
| Cargo | — | App en projet | Desktop | À planifier | Rôle documenté | Patch ✓ (ressource projet) · Devise OMNIA TUTA SERVANTUR | — | — | Registre des SSD |
| Hatch | — | App en projet | Web | À planifier | Rôle documenté | Patch ✓ (ressource projet) · Devise HIC INCIPIT MISSIO | — | — | Ingestion multicam |
| Guidance | — | App en projet | Web | À planifier | Rôle documenté | Patch ✓ (ressource projet) · Devise NIHIL SINE ORDINE | — | — | Vérification d'intégrité après backup |
| Beacon | — | App en projet | Desktop | À planifier | Rôle documenté | Patch ✓ (ressource projet) · Devise LUX IN TENEBRIS | — | — | Pages de livraison |
| Debrief | — | App en projet | Web | À planifier | Rôle documenté | Patch ✓ (ressource projet) · Devise MISSUM EST | — | — | Historique des livraisons |
| Telemetry | — | App en projet | Web / Extension Premiere | À planifier | Rôle documenté | Patch ✓ (ressource projet) · Devise SEMPER AUDIRE | — | — | Suivi des versions de montage |
| DOWNLINK *(ex-CAPCOM jusqu'au 06/11/2026)* | — | App en projet | Extension Premiere | À planifier | Rôle documenté | Patch ✓ (ressource projet) · Devise FIDE ET NUNTIA | — | — | Statuts Monday depuis Premiere |
| DATAPAD | — | App en projet | Extension Premiere | À planifier | Rôle documenté | Patch ✓ (ressource projet) · Devise LEGE ET INTELLEGE | — | — | Brief projet dans Premiere |
| BLACKBOX | — | App en projet | Extension Premiere | À planifier | Rôle documenté | Patch ✓ (ressource projet) · Devise OMNIA RECORDANTUR | — | — | Journal des exports |
| MOCKUP | — | App en projet | À définir | À planifier | Note de concept en réflexion (D257) ; conçue après PAYLOAD (D256) | Patch ✗ · Splash ✗ · Animation d'ouverture ✗ · Devise EX IMAGINE VERITAS ✓ · Préfixe de codes ✗ | — | — | App sœur de PAYLOAD, amarrée par un sas qui lit ses données sans les recopier (D255). Entrée au registre le 13/11/2026, Plan V5.141 (oubliée à sa naissance en V5.140) |

## Briques communes

| Nom | Dépôt | Catégorie | Type | Phase | Statut | Assets attendus | Emplacements des assets | Maturité déclarée | Notes |
|---|---|---|---|---|---|---|---|---|---|
| Core CSS | tranquility-core | Brique commune | Données partagées | — | Actif | — | — | — | Source unique des tokens design |
| Proxy RENDEZVOUS | rendezvous-proxy | Brique commune | Serveur Netlify | — | Actif | — | — | — | Site `rendezvous-proxy-tranquility`. Table AFFECTATIONS dupliquée dans `RENDEZVOUS/admin.js` |
| Profils RENDEZVOUS | rendezvous-profiles-private | Brique commune | Données privées | — | Actif | — | — | — | Écrit uniquement par le proxy (D1) |
| Gabarit web | tranquility-web-template | Brique commune | Gabarit | — | Figé depuis 14/06/2026 | — | — | — | I6 |
| Avatars | tranquility-avatars | Brique commune | Bibliothèque | — | Figé | — | — | — | 28 avatars |
| Citations | tranquility-quotes | Brique commune | Bibliothèque | — | Figé | — | — | — | |
| Profils Launcher | launcher-profiles | Brique commune | Données | — | Figé depuis 13/04/2026 | — | — | — | Second registre de profils, non réconcilié avec RENDEZVOUS |

## Documentation

| Nom | Dépôt | Catégorie | Type | Phase | Statut | Assets attendus | Emplacements des assets | Maturité déclarée | Notes |
|---|---|---|---|---|---|---|---|---|---|
| Plan Directeur | tranquility-plan-directeur | Documentation | Public | — | Actif | — | — | — | Contient `surveyor/` (radar, registre, rapports) |
| Carnet de Pièges | tranquility-carnet-pieges | Documentation | Privé | — | Actif | — | — | — | |
| Instructions JARVIS | tranquility-jarvis-instructions | Documentation | Privé | — | Actif | — | — | — | |
| Présentations | Presentations-Tranquility-suite | Documentation | Public | — | Figé depuis 27/05/2026 | — | — | — | |

## Archivés (25/09/2026)

| Nom | Dépôt | Catégorie | Type | Phase | Statut | Assets attendus | Emplacements des assets | Maturité déclarée | Notes |
|---|---|---|---|---|---|---|---|---|---|
| Vitrine beta Mercury | tranquility-suite | Archivé | Web | Mercury | Remplacée par RENDEZVOUS | — | — | — | |
| Ancienne copie BackUpFlow | backupflow-studio | Archivé | Desktop | Mercury | Remplacée par BackUpFlow | — | — | — | |
| Proxy COVENANT (ancien) | covenant-proxy | Archivé | Serveur Netlify | — | Jamais déployé | — | — | — | Remplacé par la fonction d'envoi intégrée à COVENANT |

## Hors Tranquility

| Nom | Dépôt | Catégorie | Type | Phase | Statut | Assets attendus | Emplacements des assets | Maturité déclarée | Notes |
|---|---|---|---|---|---|---|---|---|---|
| Perimeter | perimeter | Hors Tranquility | — | — | — | — | — | — | Projet personnel distinct |
| True Me | true-me | Hors Tranquility | — | — | — | — | — | — | |
| Appels d'offres Cellule | cellule-video-ao | Hors Tranquility | — | — | — | — | — | — | Pilotage des AO de la Cellule Vidéo. Dépôt de données commerciales : privé depuis le 20/11/2026 (D314) |
| CAPITAL | — | Hors Tranquility | Desktop | — | Sorti de la Suite (D199) | — | — | — | Outil de pilotage du pôle, un seul utilisateur |
| Site Perimeter | perimeter-site | Hors Tranquility | Web | — | — | — | — | — | Pages publiques de Perimeter |

## Visibilité des dépôts de données (D189, D314)

*Un dépôt qui contient des données (profils, coordonnées, secrets même chiffrés, prix, budgets) est une alerte de niveau 1 s'il est public sans décision tracée, qu'il appartienne à la Suite ou non. Les dépôts de code et de documentation publics ne figurent pas ici.*

| Dépôt | Contenu | Visibilité | Décision | Notes |
|---|---|---|---|---|
| rendezvous-profiles-private | Profils RENDEZVOUS et réglages de l'admin | Privé | D1 | Écrit uniquement par le proxy |
| launcher-profiles | Ancien registre de profils des apps de bureau | **Public** | Aucune : alerte de niveau 1 ouverte | Suivi par D211 et D286 ; fermeture dans B24 ; détail au Carnet |
| tranquility-core | Tokens design, liste de prénoms et noms des responsables (`managers.json`) | Public | Assumé | Aucune coordonnée à y ajouter (Carnet V66) |
| cellule-video-ao | Réponses à des appels d'offres et budgets | Privé depuis le 20/11/2026 | D314 | Public de fin octobre au 20/11 |
| tranquility-carnet-pieges | Pièges, dont détails de sécurité | Privé | — | |
| tranquility-rd | Fiches du labo R&D | Privé | — | |
| perimeter, true-me | Données personnelles | Privé | — | Hors Tranquility |

---

*REGISTRE_FLOTTE · V1 · 25/09/2026 · mis à jour le 06/11/2026 (entrée de VOXLOOP, Plan V5.132 ; renommage CAPCOM et DOWNLINK, Plan V5.133) · mis à jour le 11/11/2026 (état de CAPCOM, Plan V5.136) · mis à jour le 12/11/2026 (état de CAPCOM, Plan V5.137) · mis à jour le 13/11/2026 (état de CAPCOM, Plan V5.138) · mis à jour le 13/11/2026 (Lot 2 de CAPCOM terminé, entrée de MOCKUP, Plan V5.141) · mis à jour le 14/11/2026 (Lot 3 de CAPCOM en cours, Plan V5.142) · mis à jour le 14/11/2026 (Lot 3 de CAPCOM terminé, Plan V5.143) · mis à jour le 14/11/2026 (Lot 4 de CAPCOM terminé, Plan V5.144) · mis à jour le 14/11/2026 (lot options son de CAPCOM terminé, Plan V5.145) · mis à jour le 15/11/2026 (identité visuelle de CAPCOM, Plan V5.146) · mis à jour le 16/11/2026 (Authentification ADMIN de RENDEZVOUS, étape 3, Plan V5.150) · mis à jour le 21/11/2026 (audit Surveyor n°3 : RENDEZVOUS, verdicts du 20/10, READBACK, CAPITAL et SIGNAL, section Visibilité, perimeter-site, Plan V5.157) · mis à jour le 18/12/2026 (entrée de GUIDO, Plan V6.13) · mis à jour le 19/12/2026 (GUIDO V0.18.12.26, Plan V6.14) · mis à jour le 20/12/2026 (identité visuelle de GUIDO, Plan V6.15)*
