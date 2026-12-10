# BackUpFlow V2 — Fiche Produit
## Tranquility Suite · Cellule Vidéo L'Étudiant

*Fiche de conception. Elle décrit la V2 décidée, pas encore codée. Chaque fois qu'une ligne parle de ce qui tourne aujourd'hui, elle le dit : « en service » renvoie au build lancé au Mac du Studio A (`backupflow-studio`, branche `v2-dev`, commit `2dd2e78`, lu le 10/12/2026).*

---

## IDENTITÉ

| | |
|---|---|
| **Nom** | BackUpFlow |
| **Devise** | *NULLA DATA PEREUNT · Aucune donnée ne se perd* |
| **Famille** | Desktop macOS — Electron |
| **Statut** | V1 en service, gelée (D343) · V2 en conception |
| **Phase** | Gemini |
| **Version** | En service : build de mars issu de `backupflow-studio` (D396) · V2 : format `V2.JJ.MM.AA`, même règle que CAPCOM (D404) |
| **Repo GitHub** | `RealCoolclint/BackUpFlow` · branche `evolution-v2` |
| **Codes d'erreur** | Préfixe `BKF` · catalogue `docs/BACKUPFLOW_CODES.md` (à créer) |
| **Utilisateurs** | Toute l'équipe de tournage — cadreurs-monteurs, JRI, réalisation |
| **Postes** | Studio A : le MacBook du studio · Studio B : les Macs perso des cadreurs-monteurs (D400) |
| **Pionnière** | Première app de la Suite · en service depuis le 15 février 2026 |

---

## LA PROMESSE

**Le tournage est fini. Les rushes sont en sécurité, et tu peux le prouver.**

---

## L'AVANT

Fin de tournage au Studio A. Vingt gigas de rushes sur le T7, branché à l'ATEM. Le cadreur lance BackUpFlow et attend.

La barre de copie file, puis se fige à la fin. La barre GoFile reste à zéro pendant de longues minutes. Le Mac a l'air planté. Il clique dans la fenêtre, et tout repart. Était-ce une panne ? Une pause ? Personne ne sait. Au bout du compte, l'écran affiche un succès, avec des GIF de célébration.

Ce succès, il faut le croire sur parole. La barre de copie était estimée au chronomètre, pas mesurée. Si la compression a sauté, le NAS n'a rien reçu, sans un mot. Le lien GoFile ne part que si le SSD perso était là. Et rien n'empêche le Mac de s'endormir au milieu du travail.

L'équipe s'en sort, parce qu'elle connaît le terrain par cœur et reste vigilante. Mais une sauvegarde qu'on doit surveiller n'est pas une sauvegarde : c'est une inquiétude de plus.

**BackUpFlow V2 a été conçu pour qu'on puisse quitter le poste l'esprit tranquille, et revenir à une preuve.**

---

## CE QU'ELLE FAIT

*Tout ce bloc décrit la V2. Rien n'en est encore codé.*

**Savoir qui tu es et d'où tu reviens** — à l'ouverture, BackUpFlow reconnaît le contexte : STUDIO A, STUDIO B, T7 VISITEUR, EXTÉRIEUR (cartes Sony), MULTICAM, ou HORS PISTE. Il propose, tu confirmes en un clic. Les scénarios sont des données partagées de la Suite, jamais écrits en dur dans le code. Le hors-piste reste permis, mais il est visible et tracé jusqu'au bilan (acte JE TE CONNAIS, D338).

**Reconnaître chaque support par sa signature** — chaque disque a sa carte d'identité : un identifiant stable même s'il est renommé, son rôle, son studio, et sa vraie photo à l'écran pour comparer d'un coup d'œil avec ce qui est branché. Une carte Sony est reconnue et comptée avant de commencer. Un support inconnu ne passe jamais en silence.

**Vérifier tout ce qui peut l'être avant de démarrer** — disques présents et à leur place, espace libre, liaison avec l'ATEM, NAS monté (BackUpFlow le monte lui-même), moteur de compression en état de marche. Quand tout va bien, les points de contrôle se valident tout seuls ; il ne reste à confirmer que ce que seul un humain peut voir (acte PRÉPARATION).

**Lire les rushes une seule fois, les écrire deux fois** — la source est lue une seule fois, par morceaux écrits en même temps sur la copie studio et sur le SSD profil. Une empreinte de chaque fichier est calculée pendant la lecture, puis comparée aux deux copies. Rien n'est écrit sous son vrai nom avant d'être complet. Si la copie coupe, elle reprend au fichier interrompu (D341).

**Garder le T7 à sa place** — au quotidien, le T7 reste branché à son ATEM et se lit à travers lui. Au-delà de 100 Go, BackUpFlow propose de le brancher en direct, neuf fois plus vite. Il ne déclare alors le backup terminé qu'une fois le T7 revenu sur son ATEM (D399).

**Compresser chaque fois, sans tasser l'image** — FFmpeg, en pleine résolution, rotation respectée, environ deux fois et demie plus léger que l'original au banc d'essai. Les vidéos verticales restent verticales (D397). La compression est obligatoire : le NAS ne reçoit que des fichiers compressés (D340).

**Ranger le NAS pour qu'on s'y retrouve** — les fichiers compressés arrivent à plat, dans le dossier du projet, et non plus dans un ZIP. Un rush se retrouve et s'ouvre directement depuis le NAS. Chaque fichier est vérifié à l'arrivée, et un envoi coupé reprend où il s'était arrêté (D408).

**Donner un lien de partage à chaque backup** — l'envoi en ligne part de la copie studio, présente à chaque backup, et non plus du SSD profil (D402). Dès que l'option est cochée, le lien doit arriver. Il est inscrit dans Monday, puis relu pour vérifier qu'il y est bien. Un échec du NAS ne prive jamais Monday de son lien (D341).

**Dire ce qui se passe, pourquoi c'est long, et quand ça finira** — une piste de stations (copie, vérification, compression, NAS, envoi en ligne, Monday) qui ne se cochent que sur constat. La station active s'explique en clair. Les barres comptent les octets réellement copiés et envoyés. L'heure de fin estimée s'appuie sur les durées réelles des backups précédents. Un signe de vie reste visible en permanence : une pause ne ressemble plus jamais à une panne (acte EN ROUTE, D342, D403).

**Empêcher le Mac de s'endormir** — tant qu'un backup tourne, le Mac reste éveillé. Plus besoin de cliquer pour « débloquer » l'app (D403).

**Dire quand on peut partir** — un point de sécurité annonce le moment où les rushes existent en deux exemplaires vérifiés. Une notification prévient quand tout est fini.

**Rendre un verdict honnête** — trois états : TOUT EST ARRIVÉ, ARRIVÉ AVEC RÉSERVES, INCOMPLET. Une carte par destination, avec sa preuve. On relance seulement l'étape qui manque. Un certificat de sauvegarde est déposé dans le projet. La célébration est réservée au succès complet (acte BILAN, D342, règle de preuve D335).

**Parler en clair quand ça coince** — chaque situation prévue a son message en français simple, ce qu'il faut faire, et un code `BKF` catalogué.

---

## SA PLACE DANS LA CHAÎNE

BackUpFlow est le premier maillon numérique, entre la fin du tournage et le montage.

```
   RUSHES — T7 lu à travers l'ATEM (direct au-delà de 100 Go)
            ou cartes Sony (extérieur)
                         │  lecture unique, empreintes
          ┌──────────────┴──────────────┐
          ▼                             ▼
   1. COPIE STUDIO                2. SSD PROFIL
   SSD1 (Studio A) / SSD2 (B)     copie personnelle
   taille originale, vérifiée     taille originale, vérifiée
          │
          ├────────────────────────────┐
          ▼                            ▼
   3. COMPRESSION FFmpeg        5. ENVOI EN LIGNE (originaux)
          │                       en parallèle de la compression
          ├──► 4. NAS ........ compressés à plat, vérifiés
          └──► 5. ENVOI EN LIGNE (compressés)
                         │
                         ▼
                 6. MONDAY — lien inscrit, puis relu
                         │
                         ▼
                 BILAN + certificat de sauvegarde
```

**Reçoit de :** l'ATEM du studio (T7) · les cartes Sony · Monday (le projet du jour)

**Passe le relais à :** le montage (NAS, copies) · Monday (statut, lien, responsable du backup) · l'équipe (mail de fin, Resend)

**Liens avec la Suite :**
- **Profils Tranquility** (passeport, D2, D3) : un même profil sur plusieurs Macs, chemins par machine dans la couche `_machines`. En service, les profils sont rangés sur la machine elle-même (`profiles.json`) : à rattacher.
- **Moteur partagé** (I1, D346) : copier, compresser, envoyer avec mesure et preuve, réutilisable tel quel par ARK et Transporter.
- **Guidance** (D196) : la vérification d'intégrité des copies, brique commune à toutes les apps qui copient.
- **RENDEZVOUS** : distribution de la V2.

---

## ARCHITECTURE

| Composant | En service (`2dd2e78`) | V2 |
|---|---|---|
| **Runtime** | Electron 28 · Node.js | Electron · Node.js · moteur séparé de l'écran (D346) |
| **Copie** | `fs.copy` vers les deux SSD en même temps, source lue deux fois, progression simulée à 100 Mo/s | Lecture unique, écriture double, empreintes, nom provisoire, reprise (D341) |
| **Compression** | HandBrakeCLI, préréglage Fast 1080p30 ; moteur en panne pris pour un moteur absent | FFmpeg x264 `fast`, CRF 22, Main, AAC 160, pleine résolution (D397) ; « absent » et « en panne » distingués |
| **NAS** | SMB, compte `mpavloff` ; un ZIP des compressés ; rien si la compression est décochée | SMB, compte `mpavloff` sur toutes les machines (D401) ; compressés à plat, vérifiés, reprise (D408) |
| **Envoi en ligne** | GoFile, depuis le SSD perso, progression par fichier | Depuis la copie studio (D402), progression en octets ; service ouvert au labo |
| **Monday** | API GraphQL : statut « 3 - BACKUPÉ », lien, responsable du backup | Idem, puis relecture de ce qui a été écrit |
| **Mail de fin** | Resend | Resend, ne dit que ce qui est constaté |
| **Veille** | Aucune protection | Mac maintenu éveillé pendant tout le backup (D403) |
| **Profils** | Locaux, par machine | Profils Tranquility portables + `_machines` |
| **Interface** | HTML / CSS / Vanilla JS | Idem · `tranquility-core.css` en premier · conformité Design Reference |
| **Distribution** | Builds posés à la main (quatre coexistent au Mac Studio, D396) | Un seul build de référence par machine, via RENDEZVOUS |

**Trois décisions qui comptent :**

**L'app vérifie, l'utilisateur confirme.** Ce que la machine peut constater, elle le constate seule : disques, espace, liaison, NAS, moteur. On ne demande à l'humain que ce qu'il est seul à savoir. Les points de contrôle deviennent un geste rapide, pas une corvée, parce que l'outil sert plusieurs fois par semaine.

**Une barre qui avance doit mesurer quelque chose.** Plus de progression estimée au chronomètre ni comptée par fichier : des octets copiés, compressés, envoyés. C'est la condition pour qu'une attente s'explique et qu'une pause ne passe plus jamais pour une panne.

**Le scénario appartient à la Suite, pas au code.** STUDIO A, STUDIO B, EXTÉRIEUR, MULTICAM sont décrits comme des données. Ajouter un studio, changer un disque ou adapter l'app à une autre structure audiovisuelle ne demande pas de toucher au moteur.

---

## LE SERVICE D'ENVOI EN LIGNE — QUESTION OUVERTE AU LABO

Le principe est acté (D402) : l'envoi part de la copie studio et doit fonctionner dans tous les cas. Le choix du service ne l'est pas. Fiche labo `RD_SERVICE_ENVOI_BACKUPFLOW_V1`, statut À TESTER :

| Piste | Rôle | Ce qu'on sait | Ce qui reste à faire |
|---|---|---|---|
| **GoFile** | Référence | Déjà intégré ; fichiers gardés environ 10 jours | Mesurer sur le test commun |
| **storage.to** | Vitesse | Envoi en morceaux, 25 Go par fichier, 100 Go par jour sans compte, 1 à 7 jours | Test au studio : même rush de 5 Go sans visage, au moins 30 % plus rapide, progression mise à jour toutes les 5 s au plus |
| **SharePoint** | Durée | Déjà payé par L'Étudiant, conservation permanente | Question à l'informatique (accès d'application) |

Quel que soit le service, le moteur d'envoi de la V2 doit envoyer en morceaux (vraie progression, reprise après coupure). Il doit aussi pouvoir changer de service sans réécriture, parce qu'un service gratuit peut changer ses conditions du jour au lendemain.

---

## CODES D'ERREUR — PREMIER JET

*Préfixe `BKF` validé au registre de la Suite. Familles communes : 1xx liaison, 2xx poste et périphériques, 3xx appareil et système, 4xx saisie et réglages, 5xx fichiers et données, 6xx services tiers, 9xx imprévu. Ce premier jet sera transformé en `docs/BACKUPFLOW_CODES.md` au moment du code ; les numéros ne sont pas figés avant.*

| Code | Situation | Ce que voit l'utilisateur, en clair |
|---|---|---|
| `BKF-101` | NAS non monté | BackUpFlow le monte lui-même ; s'il n'y arrive pas, il dit quoi vérifier |
| `BKF-102` | NAS perdu pendant l'envoi | L'envoi reprend dès le retour ; les copies locales sont intactes |
| `BKF-103` | ATEM injoignable : T7 illisible à travers lui | Vérifier le câble et l'adaptateur Ethernet |
| `BKF-104` | Liaison avec l'ATEM sous 1 Gb/s | Adaptateur mal enfoncé ou câble douteux : la copie sera plus lente |
| `BKF-201` | Disque attendu absent (copie studio ou SSD profil) | Lequel manque, avec sa photo |
| `BKF-202` | Support inconnu | Proposition de l'enregistrer (photo, rôle, studio) |
| `BKF-203` | T7 branché en direct, pas encore revenu sur son ATEM | Le backup n'est pas terminé tant que le T7 n'est pas remis en place |
| `BKF-301` | Espace insuffisant sur une destination | Combien il manque, et où |
| `BKF-302` | Moteur de compression absent | Ce qu'il faut installer |
| `BKF-303` | Moteur de compression présent mais en panne | Distinct de l'absence ; aucune compression sautée en silence |
| `BKF-401` | Scénario hors piste | Permis, tracé, rappelé au bilan |
| `BKF-501` | Empreinte différente entre la source et une copie | Le fichier concerné est recopié ; jamais déclaré vérifié |
| `BKF-502` | Copie interrompue | Reprise au fichier interrompu |
| `BKF-601` | Service d'envoi en ligne indisponible ou refusé | Les autres destinations continuent ; relance ciblée au bilan |
| `BKF-602` | Monday injoignable ou écriture non relue | Le lien est gardé et réinscrit à la relance |
| `BKF-603` | Mail de fin non envoyé | Le backup reste valable ; seul le mail manque |
| `BKF-901` | Imprévu | Message générique, journal lisible (étape, octets, heure) |

---

## IDENTITÉ VISUELLE

| Élément | État |
|---|---|
| **Mission Patch** | ✅ `PATCH_BackUpFlow.png` existe sur `main` de `BackUpFlow` · ⚠️ absent du build en service (logo seul) · à reprendre tel quel dans la V2 |
| **Splash screen** | ✅ Mercury Opening sur `main` · ⚠️ le build en service n'a qu'un splash avec le logo · à reprendre dans la V2 |
| **Animation d'ouverture** | ✅ Mercury Opening sur `main` · à vérifier contre `var(--transition)` au moment du code |
| **À trancher** | GIF de célébration tirés de séries télé (droits, Design Reference) ; quatre jingles selon l'heure de la journée |

---

## ÉTAT & ROADMAP

**Phase actuelle :** Gemini · V1 gelée, V2 en conception
**Disponible pour l'équipe :** oui, depuis le 15 février 2026 (build de mars, Studio A)

**En service (constaté dans `2dd2e78`) :**
- Copie simultanée vers SSD perso et SSD studio
- Compression HandBrake Fast 1080p30, ZIP des compressés vers le NAS
- GoFile depuis le SSD perso, lien inscrit dans Monday
- Monday : statut, lien, responsable du backup
- Mail de fin (Resend), historique, nomenclature `AAMMJJ` + lettre + `_FORMAT_SUJET_INITIALES`
- Mode multicam, sur une chaîne à part
- Défauts connus et acceptés jusqu'à la V2 (D343) : progression simulée, barre GoFile muette, aucune protection contre la veille, NAS vide sans compression, succès affiché sans être constaté

**Acté pour la V2 :**
- Parcours en quatre actes (D338) · chaîne de destinations et compression obligatoire (D340)
- Copie à lecture unique avec empreintes (D341) · suivre et prouver (D342)
- Moteur partagé (D346) · FFmpeg (D397)
- T7 sur l'ATEM, direct au-delà de 100 Go (D399) · une machine par studio (D400)
- NAS sous le compte de Martin (D401) · envoi en ligne depuis la copie studio (D402)
- Trois dettes du backup de 20 Go : veille, progression en octets, messages d'attente (D403)
- NAS en fichiers compressés à plat (D408)

**Avant d'écrire la première ligne de code :**
- Au studio : secours `caffeinate -dimsu` sur un vrai gros backup (D403) ; test d'envoi GoFile contre storage.to
- Protocole de labo (D344) : mesure de départ sur la V1 avec un utilisateur naturel, puis soirée multicam pour confirmer FFmpeg
- Achat du SSD2, copie studio du Studio B
- Maquette des quatre actes, validée contre la Design Reference
- Relevé d'une vraie carte Sony (structure des dossiers)

**Questions encore ouvertes :**
- Service d'envoi en ligne (labo)
- Renommage des vidéos : garder `NOMPROJET_n`, le nom d'origine, ou les deux
- T7 du Studio A détecté hors de son ATEM : bloquer, ou autoriser avec trace
- Registre du matériel : propre à BackUpFlow, ou partagé avec PAYLOAD
- Sort du mode multicam : la V2 n'a qu'une seule chaîne
- Ménage des builds au Mac Studio à la sortie de la V2 (D396)

---

## GENÈSE

BackUpFlow n'est pas né dans une suite. Il est né d'une peur simple, celle de perdre un tournage. En février 2026, une app Electron et un script `.command` ont fait du backup un geste plutôt qu'une liste de tâches. C'était Spoutnik : petit, lancé dans l'urgence, et premier dans l'espace.

Il a tout accepté ensuite : les profils, la session, la charte, la portabilité. Il est devenu l'app la plus utilisée de la Suite, et la plus exposée. Un jour de novembre, il a annoncé un succès que le NAS n'avait jamais vu. Ce jour-là, la Suite s'est donné une règle qui vaut pour toutes ses apps : ne jamais prétendre avoir fait ce qu'on n'a pas fait.

La V2 est la réponse de BackUpFlow à sa propre règle. Elle ne promet pas d'aller plus vite. Elle promet de dire la vérité à chaque instant, et de la prouver à la fin. Une petite app maison, faite pour une seule cellule vidéo, mais construite comme un standard qu'une autre équipe pourrait reprendre demain.

---

*Fiche produit · BackUpFlow · V2.0 (conception) · Tranquility Suite · Cellule Vidéo L'Étudiant · 10 décembre 2026*
