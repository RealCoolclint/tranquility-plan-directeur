# Tranquility Suite — Plan Directeur
## Version 6.16 — 23 décembre 2026

*Le Plan dit **où on en est et où on va**. Il ne raconte pas le passé et ne recopie pas les décisions.*

- **Les décisions** (D1 → D435, une ligne chacune, ajout seulement) : `TRANQUILITY_REGISTRE_DECISIONS.md`
- **Le passé** (Plan V5.175 complet, sans les tableaux de décisions, 103 mises à jour comprises) : `archives/TRANQUILITY_PLAN_HISTORIQUE_FIGE_20261207.md`
- **Le détail d'une session** : son récap `SESSION_TRAVAIL_AAAAMMJJ_….md` (`actuel/`, puis `archives/`)
- **Les pièges** : le Carnet, `tranquility-carnet-pieges/actuel/`, rangé par thème et par app (seule source, la section « Pièges » de l'ancien Plan n'existe plus)

> **Homonymie CAPCOM (D224).** Avant le 06/11/2026, « CAPCOM » désignait le module Premiere des statuts Monday, aujourd'hui **DOWNLINK** ; « VOXLOOP » désignait le réseau d'ordres, aujourd'hui **CAPCOM**. Dans toute archive antérieure, lire CAPCOM = DOWNLINK et VOXLOOP = CAPCOM. Clé de lecture : `archives/LISEZ-MOI_HOMONYMIE_CAPCOM.md`.

---

## 1. Le cap

**La Suite.** Un écosystème d'outils internes pour la Cellule Vidéo de L'Étudiant : chaque outil répond à un besoin précis de production, de post-production ou d'organisation, et l'ensemble forme un système cohérent. La Tranquility Suite est une marque en soi (D374).

**Philosophie : le Workflow Captif.** Les bonnes pratiques sont encodées dans les outils, pas confiées à la mémoire de chacun ; la conformité est une conséquence de l'usage. Trois lois : le standard précède l'utilisateur, la Suite est le seul contrat, sortir du workflow captif est un acte conscient. Corollaire de la Loi 3 : la règle de preuve (D335). *Références : `TRANQUILITY_WORKFLOW_CAPTIF_MANIFESTE.md`, `TRANQUILITY_WORKFLOW_CAPTIF_GRILLE.md`.*

**Mode de travail : l'Agence Tranquility.** 23 postes en 6 familles, un seul titulaire (Martin Pavloff, la PRÉSIDENCE) ; JARVIS est l'interface de chaque poste. *Références : `AGENCE_TRANQUILITY_MANIFESTE.md`, `AGENCE_TRANQUILITY_AGENTS.md`, `AGENCE_TRANQUILITY_COUNCIL_SKILL.md`.*

**Utilisateur de référence (D356).** N'importe quel membre de l'équipe sauf Martin, futur CDD compris. La Suite a réussi quand l'écosystème (prod, rédaction vidéo, OPS, rédacteurs web) l'utilise comme sa boîte mail ou son navigateur, « avec cette nonchalance nécessaire à l'habileté professionnelle ». Indicateur : appels à l'aide adressés à Martin par semaine, objectif zéro.

**Vocabulaire de rôle (D12).** Aucun nom personnel dans le code ni dans les textes visibles : le rôle (ADMIN, équipe) prime sur la personne.

**Doctrine des versions (D364).** V0 tant qu'un produit est en test, terrain compris ; V1 = version aboutie sur laquelle on roule au moins six mois ; le passage d'une version majeure à la suivante est un événement.

**Trois principes transverses (D204).** Non-destruction (test documenté sur copies avant toute distribution), évolution continue (revue régulière par app), test d'existence (app, brique, module ou amélioration ?).

**Messages lisibles et codes d'erreur (D221).** Tout état prévu s'affiche en clair pour un profane, avec un code catalogué (3 lettres + 3 chiffres). Registre : `TRANQUILITY_CODES_ERREUR.md` ; catalogue de chaque app : `docs/[APP]_CODES.md` dans son dépôt.

### Règles de fonctionnement

| Règle | En une ligne | Réf. |
|---|---|---|
| GitHub, cloud de la Suite | Source unique de vérité ; clone dans `~/Documents/GitHub/` sur chaque Mac, pull au début, push à la fin ; aucun disque physique dans le workflow | `PROTOCOLE_GIT_MAC_SWITCHING.md`, `TRANQUILITY_MACHINES.md` |
| Rotation des documents | `actuel/` = dernière version seule, `archives/` = les précédentes ; la commande de push de clôture fait la rotation | D179 |
| Documents pilotes | Plan court + Registre des décisions + Historique figé ; Carnet par thème et par app, un nouveau piège va dans le chapitre de sa première étiquette | D362 |
| `.DS_Store` | Jamais suivi ; liste noire globale sur chaque Mac (posée Mac Maison et Mac Bureau, reste le Mac Studio) | D253, D324 |
| Compte de travail | JARVIS sur le compte Claude Team de L'Étudiant ; pas de git depuis le shell de JARVIS ; Martin pousse | D176 → D178 |
| Clôture de session | Récap, Plan, Carnet, prompt de continuation, phrase du journal de bord | D368, `PROTOCOLE_FIN_DE_SESSION.md` |
| Journal de bord | Une phrase par clôture, lisible par un extérieur, Google Drive perso `LOG TRANQUILITY/<année>/` ; source du point hebdo | D368 |
| Audit Surveyor | Complet une fois par mois de préférence, tous les trois mois au minimum ; rapports dans `surveyor/` | D189 |
| Point d'étape | Sur demande de PRÉSIDENCE, protocole dédié, restitution dans `points/` | D345 |
| SETI, labo R&D | Pistes dans le dépôt privé `tranquility-rd`, cinq statuts, deux pistes EN TEST au maximum, rendez-vous le premier lundi du mois | D208 |
| Sources du projet Claude | Le projet lit les dossiers `actuel/` du Plan et du Carnet, et le labo (`fiches/`, `README.md`, `SOMMAIRE.md`) par synchronisation GitHub ; jamais de dépôt manuel d'un document pilote ; « Sync now » après chaque push de clôture | D398 |

---

## 2. La phase

| Phase | État | Repère |
|---|---|---|
| Mercury | Close le 09/04/2026 | Fondations |
| **Gemini** | **Active** | Construire la flotte, livrer RENDEZVOUS |
| Apollo | À venir | Critère de passage : **RENDEZVOUS à 100 %** (D188, D205). Au passage : ouverture de la Suite à un groupe maîtrisé de L'Étudiant et programme d'ambassadeurs, les Tranquility Geniuses (D100) ; reportés à Apollo : AUTOPILOT (D187), notifications ntfy (D161) |
| Constellation, puis Artemis | Noms réservés | D210 |

**RENDEZVOUS « livré » en deux paliers (D205).**
- **Palier 1, V1** (ouverture à la Cellule Vidéo) : voir la section 4.
- **Palier 2, 100 %** (critère d'Apollo) : RENDEZVOUS devient le hub de distribution de la Suite et reprend le rôle de l'ancien Launcher ; registre unique de profils ; documentation et dépannage.

---

## 3. La flotte

*27 outils recensés. Une ligne d'état par outil ; le détail est dans le Registre (décisions citées) et dans les récaps.*

| # | Outil | Type | État | Décisions clés |
|---|---|---|---|---|
| 1 | **BackUpFlow** | Desktop | **En service**, V1 gelée jusqu'à la V2 (défauts connus acceptés). Au Studio tourne en réalité un build de mars (D396) ; backup de 20 Go chaotique le 08/12 : veille du Mac et barres de progression trompeuses (D403). V2 en conception sur la branche `evolution-v2` : parcours en quatre actes, compression obligatoire, moteur FFmpeg x264, une machine par studio, T7 sur l'ATEM par défaut. Le 12/12 : clé API Monday révoquée (clé en dur dans le code, dépôt public) ; backups intacts, Monday remis en service par les Paramètres (D416). Le 14/12 : clé de secours retirée du code, BKF-401 (D417) ; nouvelle clé et tableau Monday de la saison 26-27, au Mac Maison seulement (D418) | D191, D334 → D344, D346, D395 → D403, D416 → D418 |
| 2 | Transporter | Desktop | En pause d'usage : trois défauts de non-destruction à corriger avant distribution ; puis évolutions Monday | D192, D207 |
| 3 | Reviewer | Web | En service (rédacteurs web, Martin, Antoine) ; évolution Reviewer AI en réserve au labo | D385 |
| 4 | Manifest | Web | En service (surtout Martin), à étendre à l'équipe ; mise à niveau à programmer | — |
| 5 | Launcher | — | **Archivé** : version 0 et ancêtre de RENDEZVOUS | D355 |
| 6 | ARK | Desktop | Non utilisé ; à reconcevoir en deux temps, ARK « vite » puis ARK « complet » | D193 |
| 7 | ROVER | Desktop | En service, peu utilisé ; V1.04.06.26 | — |
| 8 | COVENANT | Web | Réservé aux OPS ; ouverture conditionnée à une lecture juridique en deux temps | D360 |
| 9 | READBACK | Desktop | **En pause assumée**, réexamen fin février 2027 ; représenté dans RENDEZVOUS | D138, D358 |
| 10 | CAPITAL | — | Sorti de la Suite (outil de pilotage du pôle) | D199 |
| 11 | PAYLOAD | Desktop + Mobile | En projet, conçu avec le futur responsable technique vidéo (sa première mission) | D359 |
| 12 | Cargo | Desktop | En projet, validé en principe (option B) | D201 |
| 13 | Hatch | Web | En projet : module externe de BackUpFlow (multicam ATEM), fusion prévue | D195 |
| 14 | Guidance | — | Devenu une brique commune (sceau « copie vérifiée ») ; ne pas confondre avec GUIDO (n° 27) | D196, D419 |
| 15 | Beacon | — | Absorbé par le logiciel de livraison | D198 |
| 16 | Debrief | — | Absorbé par le logiciel de livraison | D198 |
| 17 | Telemetry | Extension | Module de la boîte à outils Premiere | D197 |
| 18 | DOWNLINK *(ex-CAPCOM avant le 06/11)* | Extension | Module de la boîte à outils Premiere | D197, D224 |
| 19 | DATAPAD | Extension | Module de la boîte à outils Premiere | D197 |
| 20 | BLACKBOX | Extension | Module de la boîte à outils Premiere | D197 |
| 21 | **CODEX** | Web | **En service** depuis le 24/09/2026 (tous les scripts de Willane) ; fiche produit à écrire | D101 → D127, D321 |
| 22 | SIGNAL | — | Fonction de l'admin de RENDEZVOUS (radar de la flotte) | D200 |
| 23 | **RENDEZVOUS** | Web | **En chantier, palier 1** : R1 → R7 complets, R8 en cours (lots 1 à 5 livrés, reste le lot 6), Authentification ADMIN livrée et polie ; « mot de passe oublié » en service et CAPCOM intégré le 10/12, polish du « mot de passe oublié » soldé et son du portail (lot 5) livré le 11/12 | D205, D211, D212, D310 → D333, D410, D412 → D415 |
| 24 | **CAPCOM** *(ex-VOXLOOP)* | Desktop + Web | **V1 sortie le 09/12** (`V1.09.12.26`, étiquette `v1.09.12.26`) : recette 6c et 6d validées, aucun KO ; installée chez Antoine Paley (version à confirmer), reste le Mac Studio ; patch animé produit, présent dans RENDEZVOUS (ouvert à COLUMBIA et GUMDROP) ; lecture de l'ATEM (bloc 0) en dette | D213 → D412 |
| 25 | MOCKUP | À définir | En projet, app sœur de PAYLOAD, conçue après lui | D255 → D257 |
| 26 | HANDSHAKE | Web | V0 prototype en ligne (liaison vidéo iPhone → iPad) ; en pause derrière CAPCOM | D378 |
| 27 | **GUIDO** | Web | **V0 en ligne** (`https://realcoolclint.github.io/guido/`, dépôt public `guido`, **`V0.20.12.26`** depuis le 20/12) : conducteur d'émission → fiches d'animateur 10 × 15 cm en texte continu, 3 par A4, 5 fiches pour une interview, rien ne se perd (preuve GDO-503), bande scotch, devise *RECTO CURSU*, codes GDO ; **fiche produit écrite** (D431) et **identité visuelle complète** le 20/12 (patch de la *cuff checklist*, patch animé Pika, ouverture Mercury, D432 → D434) ; entrée dans RENDEZVOUS et premier usage au plateau à venir | D419 → D427, D431 → D434 |

**Identité visuelle (checklist D64).** Patch, splash et animation d'ouverture sont exigés pour toute app. Soldée : CAPCOM (patch animé produit le 10/12, D411 ; à brancher dans l'écran d'ouverture à la prochaine version de l'app), CODEX, **GUIDO** (20/12, D432 → D434). À faire : HANDSHAKE, READBACK. Patches animés : **Pika**, méthode du « tableau vivant », boucle fermée par fondu (D433, `TRANQUILITY_CONSIGNES_PATCH_ANIME.md` V1.1).

---

## 4. Chantiers actifs et ordre

*Ordre arbitré au point d'étape du 28/11 (D345 → D362), mis à jour au 20/12/2026.*

### 4.1 En tête — CAPCOM V1 : distribution

**CAPCOM V1 est sortie le 09/12** (D404) : recette 6c (Android) 15 sur 15, recette 6d (studio) validée par PRÉSIDENCE, aucun KO. Version `V1.09.12.26` (numéro interne 1.0.0), `capcom` sur `4dbdd35`, étiquette `v1.09.12.26`. Deux DMG fabriqués sur le Mac Bureau (`capcom/dist/`, non suivi par Git : à garder jusqu'à la distribution), arm64 installé et vérifié sur le Mac Bureau.

**Fait le 10/12 :** fiche d'installation V1 à jour (noms `CAPCOM-V1.09.12.26-arm64.dmg` et `-x64.dmg`, « À propos » `V1.09.12.26 (1.0.0)`, D406) ; briefing oral de l'équipe fait par PRÉSIDENCE (D407) ; **V1 installée par Antoine Paley lui-même**, en avance sur le 17/12 (D409) ; patch animé produit et CAPCOM présent dans RENDEZVOUS (D411, D412).

**Reste :**
1. **Mac d'Antoine Paley, vérification** (D409) : à son retour de vacances, version dans « À propos » (`V1.09.12.26 (1.0.0)`) et écran macOS « Ouvrir quand même » après un Remplacer (réserve de D393). Message prêt.
2. **Mac Studio** (D382) au prochain passage, session administrateur ouverte une seule fois ; **au même passage** : D15 et D16, Companion et lecture de l'ATEM en écoute seule (D394, D405).
3. **Rappel au premier direct en V1** (D407) : chacun son téléphone et ses écouteurs, QR code scanné en arrivant, WhatsApp en secours ; démo d'une minute si l'occasion se présente. Pas de nouvelle annonce : l'équipe est déjà briefée.
4. **Prochaine version de CAPCOM** : patch animé dans l'écran d'ouverture (D411), nouveaux DMG au Mac Bureau.

Outils : feuille « Recette CAPCOM V1 » (D392, bilan dans l'onglet OUTILS) ; fiche d'installation V1 (D393, mise à jour D406) ; fiche produit `FICHE_PRODUIT_CAPCOM_V1.md` (V1.1).

**Prochain geste :** Mac Studio au prochain passage au studio.

### 4.2 En cours — RENDEZVOUS, palier 1 (V1)

**Fait le 10/12 :** « mot de passe oublié » en service (D410) ; CAPCOM dans le carrousel et la console, avec son patch animé, ouvert à COLUMBIA et GUMDROP (D411, D412).

**Fait le 11/12 :** polish du « mot de passe oublié » soldé (D413) : retour arrière du navigateur, focus clavier, refus côté serveur tant que le nouveau mot de passe n'est pas choisi (code RDV-416, risque n°4 de D410 fermé), majuscules du code source de la zone de connexion ; 4 tests sur 4 en production.

**Fait le 11/12 (après-midi et soir) : R8 lot 5, le son (D414, D415).** Bouton SON en haut à droite (coupé par défaut, choix mémorisé sur l'appareil, D144 appliquée) ; musique d'ambiance RDV_MUSIC_V1 composée par PRÉSIDENCE, en boucle sans couture, montée en 3 s jusqu'au niveau validé à l'oreille, coupure en fondu, pause quand l'onglet est caché ; trois sons d'interface fabriqués par le navigateur : tic au changement de tuile, souffle à l'ouverture et à la fermeture de DÉTAILS et du carrousel, accord égrené au lancement d'une app web. Volume par le mélangeur Web Audio, jamais `audio.volume` (ignoré par Safari sur iPhone). Commits `c341904` et `48574d7` ; recette en production 5 sur 5, Mac et iPhone.

**Fait le 16/12 (séance SÉCURITÉ, premier morceau) :** mot de passe temporaire des nouveaux profils tiré au hasard, `XXXX-XXXX-XXXX` (D428) ; une adresse = un profil, refus en doublon avec RDV-417 (D429) ; registre nettoyé, il ne contenait que des profils de test : aucun collègue n'est encore inscrit, le réenregistrement des profils COLUMBIA et GUMDROP (D412) n'a plus d'objet (D430).

**Reste de la séance du 16/12 :** test de RDV-417 en production (réinscription avec le profil de test) ; ligne RDV-417 au catalogue `docs/RENDEZVOUS_CODES.md` ; lien vers RENDEZVOUS dans l'e-mail d'identifiants (`admin-update-profile.js`).

Reste du palier 1 (D205) :
- hébergement du DMG de CAPCOM, avec le hub niveau zéro, depuis le Mac Bureau (D382, D412) ;
- R8 : lot 6 (séquence de lancement et ordre de mission) ;
- assets : 7 patches d'affectation (D146), carte et patch READBACK (D138) ; carte CAPITAL retirée de la vitrine (D199) ; **carte GUIDO** : patch et patch animé prêts dans le dépôt `guido` (D432, D433), mise au format de la flotte (D411) à faire à partir du clip Pika en boucle sur fond noir, affectations à décider par PRÉSIDENCE (D421) ;
- hub niveau zéro (apps web ouvertes depuis RENDEZVOUS, apps de bureau téléchargeables) ;
- **finitions web (D435)**, premier chantier de la prochaine session RENDEZVOUS : pages hors des moteurs de recherche (balise « noindex » dans chaque page, `robots.txt` seulement s'il peut vivre à la racine du domaine), page 404 aux couleurs de la Suite avec code catalogué et retour à la console, image d'aperçu (Open Graph) avec le patch Tranquility pour les liens collés dans Teams ; d'abord dans `tranquility-web-template`, puis report app par app (RENDEZVOUS, CODEX, GUIDO, COVENANT…) ;
- petit polish (D413) : un refus RDV-416 consomme un des trois essais du quart d'heure de la demande d'affectation ; libellés hors zone de connexion encore en minuscules dans le code source (« Demander l'accès », « Découvrir la flotte », affichés en majuscules par le style) ; à la recette, vérifier le refus serveur lors de la prochaine vraie réinitialisation ; son (D414) : petit saut possible si l'on coupe pendant la montée de 3 s ; sur iPhone, premier toucher à durcir (écouter aussi le tap complet, désarmer seulement une fois la musique partie) si un cas réel le montre ;
- un mode d'emploi court par app (vers le manuel de vol, J1, D350) ;
- greffes : lanceur des comptes vidéo (I3, D348), premier embarquement (J2, D351) ;
- recette multi-appareils, puis communication et lancement auprès de la Cellule Vidéo.

**Sécurité à solder (D211, D286, D333) :** suite de la séance SÉCURITÉ sur l'ancien registre des profils, au Mac Bureau : renouvellement des clés du coffre, retrait des coordonnées et fermeture de l'ancien registre (dans le chantier profils, D190), question au délégué à la protection des données (le mot de passe temporaire devinable est soldé, D428).

### 4.3 Tâche de fond

| Chantier | Où on en est | Prochaine marche |
|---|---|---|
| **BackUpFlow V2** | Parcours en quatre actes (D338), chaîne de destinations et compression obligatoire (D340), copie à lecture unique avec empreintes (D341), suivre et prouver (D342), moteur partagé (I1, D346). Réparation HandBrake de la V1 (D395) ; moteur **FFmpeg x264**, à confirmer en labo (D397). Le 08/12 : T7 sur l'ATEM, direct au-delà de 100 Go (D399) ; Studio A sur son MacBook, Studio B sur les Macs perso avec un SSD2 à acheter (D400) ; NAS sous le compte de Martin (D401) ; envoi en ligne depuis la copie studio (D402) ; trois dettes nées de l'incident du 08/12 (D403). Le 10/12 : **fiche produit V2 écrite** (`FICHE_PRODUIT_BACKUPFLOW_V2.md`, sur le code réel `2dd2e78`), NAS en compressés à plat (D408). Le 12/12 : clé Monday révoquée, remise en service par les Paramètres (D416). Le 14/12 : clé de secours retirée du code et catalogue BKF ouvert (D417), audit des dépôts publics propre, tableau 26-27 (D418) | **Au prochain passage au Mac Studio : nouvelle clé (Bitwarden) et Board ID `5105735084` dans les Paramètres, TESTER LA CONNEXION, enregistrer ; même chose sur tout autre Mac BackUpFlow (D418)** ; en attendant, l'équipe passe en MANUEL et met Monday à jour à la main ; ARK : vérifier le tableau Monday visé ; autres usages de l'ancienne clé (Perimeter, n8n) à vérifier ; polish V1 : clé refusée par Monday sans code ni remède (BKF-6xx), message vague à l'enregistrement des Paramètres ; en V2, clé Monday dans le trousseau (D3 de la Vision Produit) et tableau de la saison fourni par la Suite ; secours V1 : `caffeinate -dimsu` au prochain gros backup ; test d'envoi GoFile contre storage.to (fiche labo `RD_SERVICE_ENVOI_BACKUPFLOW_V1`) ; protocole de labo (D344) ; achat du SSD2 ; maquette des quatre actes |
| **GUIDO** | `V0.20.12.26` en ligne le 20/12 : fiche produit V1.0 et exceptions à la charte actées (D431) ; identité visuelle complète, checklist D64 soldée (D432 → D434) ; avant, `V0.18.12.26` (D422 → D427) | **Entrée dans RENDEZVOUS** (carte, mise au format du patch animé D411, affectations à trancher par PRÉSIDENCE) ; premier vrai usage au plateau avec Félix ; modèle de conducteur officiel (Loi 2, style « Titre » du document) ; polish : README et `docs/GUIDO_CODES.md` en retard (version, « un thème = une nouvelle fiche »), exception Impeccable plus étroite si l'outil le permet un jour, `###` dans la zone 2, toasts qui se recouvrent, GDO-403 non rejoué après « 1 fiche par A4 » |
| HANDSHAKE | V0 prototype (D378) | Reprise quand la PRÉSIDENCE le décide, par la question du Wi-Fi sur le plateau |
| Transporter | Trois défauts de non-destruction (D207) | Correction et recette avant toute distribution |
| COVENANT | Lecture juridique en deux temps (D360) | Temps 1 : conformité des formulaires, sans parler de l'app |

### 4.4 Prototypes express (point d'étape du 28/11)

| Code | Idée | Forme | Réf. |
|---|---|---|---|
| I2 | Modules et VAB (atomes réutilisables, molécules = apps) | Séance VAB, couplée à un audit Surveyor | D347 |
| I4 | Régie lumière unifiée (Godox, Nanlite, prises, scènes) | Inventaire + test « une scène, deux marques » | D349 |
| G1 | **Vitrine de la Suite** pour les non-initiés (ex-galaxie) | Note de concept et croquis 4 dans `concepts/` | D353, D372 → D376 |
| G2 | Newsletter hebdo de la Suite | Rituel COM à la clôture, lisible en deux minutes | D354 |

### 4.5 En pause, au tiroir, en attente

- **En pause :** READBACK (réexamen fin février 2027, D358) ; PAYLOAD et MOCKUP (avec le futur CDD, D359, D256).
- **Au tiroir :** GO / NO-GO du studio (J3, réexamen fin janvier 2027, D352) ; CAPCOM multi-régie et réponse à la voix depuis le plateau (D379).
- **Concept en réflexion :** BLUEPRINT, conception 3D des studios et des baies techniques, candidat à fusion avec MOCKUP, à rouvrir avec lui (`concepts/TRANQUILITY_BLUEPRINT_NOTE_CONCEPT_V1.md`).
- **Projets validés en principe, non planifiés :** ARK « vite » (D193), Hatch (D195), Cargo (D201), boîte à outils Premiere (D197), logiciel de livraison (D198, nom à trouver, jamais PAYLOAD), chantier profils et Launcher (D190, palier 2).
- **Idées dormantes du 07/07/2026** (Workflow Passeport, Ingest, ARCHIVES, recherche dans les rushes, sous-titrage local…) : liste complète dans l'Historique figé.

### 4.6 Rendez-vous fixes

| Quand | Quoi |
|---|---|
| À programmer (prévu vers le 20/12/2026, pas encore tenu) | Audit Surveyor complet n°4, nouvel essai TANDEM (D315) |
| Premier lundi du mois | Rendez-vous SETI |
| Chaque clôture | Phrase du journal de bord (D368) |
| Fin janvier 2027 | Réexamen GO / NO-GO du studio (D352) |
| Fin février 2027 | Réexamen de READBACK (D358) |

---

## 5. Références vivantes

### 5.1 RENDEZVOUS

**Identité.** Portail web public (GitHub Pages), porte d'entrée de la Suite pour tout collaborateur de L'Étudiant ayant un rapport à la vidéo. Devise *HIC OMNIA INCIPIUNT · Ici tout commence*. Principe : simple, efficace, sécurisé, dans cet ordre. Deux états : non connecté (vitrine, inscription) et connecté (profil, apps, nouveautés). Inscription publique avec validation ADMIN obligatoire, adresses `@letudiant.fr` seulement (B15). Ne modifie pas les réglages des apps et ne devient pas un intranet.

**Grille de profils (14/06/2026).** Le niveau est un outil de gouvernance interne, jamais affiché ; l'utilisateur voit son **affectation** (D19, D33).

| Niveau | Nom | Qui | Accès |
|---|---|---|---|
| ADMIN | — | Le titulaire de la Suite | Total |
| N1 | OPÉRATEURS | Cellule Vidéo, environ 10 personnes | Apps assignées |
| N2 | PÉRIPHÉRIQUES | Touchent à la vidéo par ricochet, environ 20 personnes | Apps web, sur demande |
| N3 | OBSERVATEURS | Direction, IT, développeurs | Lecture, pas d'apps de production |
| N4 | INSTITUTIONNELS | Juridique, RH, finances, direction générale | Vitrine seulement |

Règles : toute app est visible, verrouillée tant qu'elle n'est pas débloquée (D17) ; déblocage par niveau, jamais app par app (D18) ; les affectations priment sur la matrice générique (D22) ; montée de niveau sur demande, validée au cas par cas.

**Matrice par défaut (pour un niveau sans affectation dédiée).**

| App | N1 | N2 | N3 | N4 |
|---|:---:|:---:|:---:|:---:|
| BackUpFlow, Transporter, ARK, ROVER | oui | verrouillé | verrouillé | verrouillé |
| Reviewer, Manifest | oui | oui | verrouillé | verrouillé |
| COVENANT | oui | oui | oui | verrouillé |

*La ligne Launcher de l'ancienne matrice n'a plus d'objet (D355).*

**Les 7 affectations (kits Apollo CSM).**

| Kit | Apollo | Niveau | Métier | Réf. |
|---|---|---|---|---|
| GUMDROP | 9 | N2 | Rédaction vidéo | D21 |
| CHARLIE BROWN | 10 | N2 | Réseaux sociaux | D23 |
| COLUMBIA | 11 | N1 | Cadreur / Monteur | D20 |
| YANKEE CLIPPER | 12 | N2 | DA / Studio | D24 |
| ODYSSEY | 13 | N2 | Opérations spéciales (OPS) | D25 |
| KITTY HAWK | 14 | N2 | Marchés hors captifs | D31 |
| CASPER | 16 | N2 | Édition web et print | D27 |

ENDEAVOUR (Apollo 15) reste libre. Métiers examinés sans affectation : D26, D28, D29, D30.

**Architecture en bref.** Pages publiques sur GitHub Pages → proxy Netlify, seul point d'écriture (D1) → dépôt privé des profils via l'API GitHub → e-mails par Resend depuis `notifications@mail.tranquilitysuite.com`. Connexion par e-mail et mot de passe, session de 9 h (D39 → D44) ; lien magique reconverti en « mot de passe oublié » (D40), en service depuis le 10/12 : lien de 15 minutes à usage unique, qui impose un nouveau mot de passe, obligation respectée aussi par le serveur (D410, D413). Admin protégé par un secret et Touch ID (Authentification ADMIN, D212 → D313). Codes `RDV-xxx`, catalogue `docs/RENDEZVOUS_CODES.md`. Spécification : `SPEC_TECHNIQUE_RENDEZVOUS_V1_3.md` (en retard, voir section 6).

### 5.2 CAPCOM

**Identité.** Réseau d'ordres de tournage : la régie parle dans l'oreillette des techniciens et de la présentatrice, sur des canaux séparés. Devise *ALTA ET CLARA*. Codes `CPC-xxx`, catalogue `capcom/docs/CAPCOM_CODES.md`. Dépôt privé `capcom`. Son à sens unique (D214) ; le plateau envoie six messages préenregistrés (D229). Une régie à deux voix sur un seul Mac est le fonctionnement normal (D379).

**Évolutions après la V1 (carnet D240, par blocs).**
- **Bloc 0** — lecture de l'ATEM Mini Extreme ISO G2 en écoute seule (caméra à l'antenne, enregistrement, horloge) : sortie de la recette V1, à faire au prochain passage au studio (Companion sur le Mac Studio, D394, D405 ; fiche R&D `RD_ATEM_ECOUTE_V1.md`).
- **Bloc 1** (priorité PRÉSIDENCE) — liaison ATEM : voyant caméra rouge et vert, voyant MOTEUR, journal de tournage horodaté, repères de montage pour Premiere.
- **Bloc 2** — confort du plateau : test son de mise en place, bip de liaison perdue, volume par personne réglé depuis la régie, compte à rebours, QR code partagé de téléphone à téléphone, badge double (NFC + Wi-Fi du studio).
- **Bloc 3** — surfaces et machines : Companion avec le Loupedeck CT, régie sur iPad, boîtier serveur autonome, baladeurs Android comme récepteurs.
- **Au tiroir** — multi-régie, réponse à la voix depuis le plateau (D379).
- **En attente d'une autre app** — retour prompteur avec READBACK. *(L'intégration à RENDEZVOUS est faite, D412, hors hébergement du DMG.)*
- **Écartés** — cartes texte, cartouches sonores, lien avec CODEX, pédale de parole.
- **À trancher le moment venu** — rouge caméra contre rouge « à l'antenne » sur l'écoute ; Wi-Fi par NFC sur iPhone ; Wi-Fi de tournage séparé du réseau principal (séance SÉCURITÉ).

---

## 6. Dettes documentaires

| Dette | Pourquoi c'est un problème |
|---|---|
| `TRANQUILITY_SUITE_VISION_PRODUIT.md` | Potentiellement obsolète depuis avril 2026 (utilisateur de référence D356, Launcher archivé D355) |
| `PROTOCOLE_FIN_DE_SESSION.md` | N'intègre pas encore D177, D179, D362 |
| `FICHE_PRODUIT_RENDEZVOUS_V1.md` | Restée en V1.6 (25/06/2026) |
| `SPEC_TECHNIQUE_RENDEZVOUS_V1_3.md` | Antérieure à R5-bis, R6, R7 et à l'Authentification ADMIN |
| `TRANQUILITY_PROFIL_PASSEPORT_SPEC.md` | V1.2 à produire (impactée par RENDEZVOUS) |
| Fiche produit CODEX | À écrire (CAPCOM soldée le 08/12) |
| Fiche d'installation CAPCOM V1 (D393) | Soldée le 10/12 (D406) ; seule reste la réserve « macOS peut redemander une fois », à vérifier (D409) |
| Recette des patches animés | Consignes passées en V1.1 le 20/12 (Pika, fondu de boucle, D126 pour l'app, D411 pour RENDEZVOUS) ; le **script** de mise au format de la flotte (D411) n'est toujours que dans le récap du 10/12 : à y verser |
| Modèle Mercury commun (`tranquility-web-template`) | Six défauts relevés le 20/12 dans GUIDO, présents dans toute la flotte (D434) : flash sous l'écran d'ouverture, vidéo qui tourne cachée après l'ouverture, variables sans secours, version en 7,5 px, ni saut ni respect de « réduire les animations », grille figée au redimensionnement ; durées en dur au lieu de `var(--transition)` → révision du modèle, puis report dans CODEX et GUIDO ; à mener dans la même passe que les finitions web (D435), qui partent du même modèle |
| Cursor devenu Grok Build (09/12) | Instructions permanentes, skills et Carnet parlent de « Cursor » ; la commande `cursor` marche toujours : renommage à décider à froid, sans urgence |
| Documents Google Flow (charte DA, brief, instructions d'agents) | À ranger aux archives (D361) |
| Table de routage Hazel (instructions permanentes) | Il manque la règle des `.zip`, rangés dans `~/Downloads/Images disques & ZIP/` (constaté le 17/12) |
| `surveyor/REGISTRE_FLOTTE.md` | GUIDO y entre (18/12), mais l'état de CAPCOM, HANDSHAKE et RENDEZVOUS y date de novembre : à rafraîchir à l'audit Surveyor n°4 |
| `TRANQUILITY_WORKFLOW_ASSIST.md` | Bloc GUIDO à jour (19/12) ; les blocs CAPCOM, RENDEZVOUS, CODEX et HANDSHAKE n'existent pas encore |
| Réglage Impeccable commun (D426) | Seul GUIDO a son `.impeccable/config.json` : les autres dépôts de la Suite seront bloqués à la première écriture de Cursor ; poser le même réglage (Lato, liseré des toasts) dans chaque dépôt |
| Charte : contraste des boutons d'accent et Open Sans (D426) | Boutons d'accent à 3,3:1 (seuil recommandé 4,5:1) ; `tranquility-core.css` impose Open Sans à `body`, `p`, `span`, `li`, `small` alors que la Design Reference exige Lato : à examiner avec QUALITÉ, pour toute la Suite |
| Instruction permanente « Google Flow, agence créa » dans le projet Claude | Périmée, à retirer par PRÉSIDENCE |
| Environ 270 documents déposés à la main dans le projet Claude le 19/10 (D398) | Doublons « (2) », fiches et spécifications périmées (Launcher, Vision Produit en double, Plan Directeur Push…) : une session peut tomber sur une ancienne version ; tri à faire en séance dédiée |
| `TRANQUILITY_SUITE_COM_MARKETING.md` | Doctrine des versions D364 à y inscrire |
| Règle commune du son dans une app web (D139, D414) | Volume par mélangeur Web Audio, coupé par défaut, bouton SON visible, choix mémorisé sur l'appareil : appliquée dans RENDEZVOUS, à écrire dans `TRANQUILITY_SUITE_DESIGN_REFERENCE.md` |
| Fondateurs hors dépôt (Vision Produit, Workflow Captif, Agence, COM_MARKETING) | Ils ne vivent que dans les ressources du projet Claude : GitHub n'est pas leur source de vérité |

---

## 7. Documents de référence

*Sauf mention, dans ce dépôt. Vision Produit, Workflow Captif (manifeste et grille), documents de l'Agence et `TRANQUILITY_SUITE_COM_MARKETING.md` vivent dans les ressources du projet Claude, pas dans ce dépôt (à rapatrier, voir section 6). Les catalogues de codes et les documents `docs/` vivent dans le dépôt de chaque app.*

**Fondateurs (à lire au démarrage d'une session Suite).** `TRANQUILITY_SUITE_VISION_PRODUIT.md` · `TRANQUILITY_SUITE_DESIGN_REFERENCE.md` · `TRANQUILITY_PROFIL_PASSEPORT_SPEC.md` · `TRANQUILITY_SESSION_PROFILS_SPEC.md` · `TRANQUILITY_WORKFLOW_CAPTIF_MANIFESTE.md` et `_GRILLE.md`.

**Méthode.** `TRANQUILITY_WORKFLOW_ASSIST.md` · `AGENCE_TRANQUILITY_MANIFESTE.md`, `_AGENTS.md`, `_COUNCIL_SKILL.md` · dépôt `tranquility-jarvis-instructions` (`JARVIS_INSTRUCTIONS_PERMANENTES.md`) · `TRANQUILITY_PROTOCOLE_POINT_ETAPE.md` · `PROTOCOLE_FIN_DE_SESSION.md` · `PROTOCOLE_GIT_MAC_SWITCHING.md` · `TRANQUILITY_MACHINES.md`.

**Transverses.** `TRANQUILITY_CODES_ERREUR.md` · `TRANQUILITY_SERVICES_TIERS.md` · `TRANQUILITY_IA_STRATEGIE.md` · `TRANQUILITY_VEILLE_IA.md` · `REGISTRE_TRAITEMENTS_RGPD_V1_1.md` · `TRANQUILITY_CONSIGNES_PATCH_ANIME.md` · `TRANQUILITY_COMITE_EXTERNE_DESIGN.md`.

**Produits.** `FICHE_PRODUIT_GUIDO_V1.md` (V1.0) ; dans le dépôt `guido` : `README.md`, `CHANGELOG.md`, `docs/GUIDO_CODES.md`, `.impeccable/config.json`, `assets/` (patch maître, icône, patch animé) · `FICHE_PRODUIT_RENDEZVOUS_V1.md` · `FICHE_PRODUIT_CAPCOM_V1.md` · `FICHE_PRODUIT_BACKUPFLOW_V2.md` (conception) · `SPEC_TECHNIQUE_RENDEZVOUS_V1_3.md` · catalogues de codes dans chaque dépôt · BackUpFlow V2 : `docs/BACKUPFLOW_V2_PARCOURS.md` et `docs/BACKUPFLOW_V2_ETAT_DES_LIEUX.md` (branche `evolution-v2`).

**Concepts (`concepts/`).** AUTOPILOT · MOCKUP · HANDSHAKE · Reviewer AI · Vitrine (note et croquis 4) · BLUEPRINT (note et cahier des charges d'origine, candidat à fusion avec MOCKUP).

**Pilotage.** `surveyor/` (dernier rapport : `SURVEYOR_20261120.md`, registre `REGISTRE_FLOTTE.md`, `radar.sh`) · `points/POINT_ETAPE_20261128.md` · labo `tranquility-rd` (`SOMMAIRE.md`, `README.md`) · Carnet `tranquility-carnet-pieges/actuel/` · `TRUE_ME.md`.

---

## 8. Journal des versions

*Une ligne par version, jamais plus. Le détail est dans le récap de la session.*

| Version | Date | Ce qui change |
|---|---|---|
| V6.0 | 07/12/2026 | Découpage des documents pilotes (D362) : Plan court réécrit, Registre des décisions D1 → D394 ouvert, Historique figé du V5.175 aux archives ; note de concept BLUEPRINT |
| V6.1 | 07/12/2026 | D362 soldé (Carnet V116 par thème et par app) ; report des récaps BackUpFlow du 02/12 : D395 → D397 au Registre, 14 pièges au Carnet |
| V6.2 | 07/12/2026 | Ménage du projet Claude (D398) : Plan relié par synchronisation, labo dédoublonné, uploads périmés retirés ; dette des documents déposés à la main ouverte |
| V6.3 | 08/12/2026 | Fiche produit CAPCOM écrite ; BackUpFlow : diagnostic du backup de 20 Go et arbitrages V2 (D399 → D403) ; fiche labo des services d'envoi en ligne |
| V6.4 | 09/12/2026 | Fiche produit CAPCOM V1.1 : noms des canaux de départ alignés sur le code (TECHNICIENS, PRÉSENTATRICE, RÉALISATION) |
| V6.5 | 09/12/2026 | **CAPCOM V1 sortie** (`V1.09.12.26`, D404) : recette 6c et 6d validées, aucun KO ; bloc 0 ATEM sorti de la recette (D405) ; section 4.1 passée à la distribution |
| V6.6 | 10/12/2026 | CAPCOM V1, distribution : fiche d'installation passée en `V1.09.12.26 (1.0.0)` (D406) ; briefing de l'équipe fait, rappel au premier direct en V1 (D407) |
| V6.7 | 10/12/2026 | BackUpFlow : fiche produit V2 écrite sur le code réel du build en service ; NAS en fichiers compressés à plat (D408) |
| V6.8 | 10/12/2026 | RENDEZVOUS palier 1 : « mot de passe oublié » en service (D410), CAPCOM intégré avec son patch animé et ouvert à COLUMBIA et GUMDROP (D411, D412) ; CAPCOM V1 installée chez Antoine Paley (D409) |
| V6.9 | 11/12/2026 | RENDEZVOUS palier 1 : polish du « mot de passe oublié » soldé, refus serveur RDV-416 (D413) |
| V6.10 | 11/12/2026 | RENDEZVOUS R8 lot 5 : son livré (D414), musique RDV_MUSIC_V1 qui révise D141 (D415) ; Registre restauré (D395 → D412 effacées par la clôture V6.9) et D413 inscrite |
| V6.11 | 12/12/2026 | BackUpFlow : clé API Monday révoquée (en dur dans le code d'un dépôt public), remise en service par les Paramètres, option A (D416) |
| V6.12 | 14/12/2026 | BackUpFlow : clé de secours retirée du code, BKF-401 et catalogue des codes (D417) ; audit des 19 dépôts publics sans autre secret ; nouvelle clé et tableau Monday 26-27 (D418) |
| V6.13 | 18/12/2026 | **GUIDO entre dans la flotte** (27e outil, V0 en ligne, D419) : règles du découpage et de l'impression, 3 fiches 10 × 15 par A4 (D420) ; identité visuelle et entrée dans RENDEZVOUS au programme proche, documentation d'abord (D421) |
| V6.14 | 19/12/2026 | **GUIDO V0.18.12.26 en ligne** (D427) : rien ne se perd et preuve GDO-503 (D422), bande scotch (D423), deux niveaux de titres et texte en continu (D424), 13 → 5 fiches validées sur papier (D425), la charte prime sur Impeccable (D426) ; clôture RENDEZVOUS du 16/12 versée (D428 → D430) |
| V6.15 | 20/12/2026 | **GUIDO V0.20.12.26** : fiche produit V1.0 (D431), patch de la *cuff checklist* (D432), patch animé par Pika et consignes V1.1 (D433), ouverture Mercury, checklist D64 soldée (D434) ; dette du modèle Mercury commun ouverte |
| V6.16 | 23/12/2026 | Benchmark « 20 choses qui manquent à un site » : lot **finitions web** (noindex, page 404, image d'aperçu) placé avant la V1 de RENDEZVOUS, à ouvrir en tête de la prochaine session RENDEZVOUS (D435) |

---

*Plan Directeur V6.16 · Tranquility Suite · 23 décembre 2026*
