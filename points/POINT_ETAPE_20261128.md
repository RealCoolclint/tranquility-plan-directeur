# Point d'étape — Tranquility Suite — 28 novembre 2026

*Premier point d'étape selon `TRANQUILITY_PROTOCOLE_POINT_ETAPE.md` V1.0 · Mac Maison · Plan Directeur V5.162 · Carnet V104 · Surveyor n°3 (20/11)*
*Sources : 24 dépôts (pull du 28/11), 32 récaps du 28/10 au 28/11, Plan, Carnet, Surveyor, labo SETI, mémoire et ressources du projet Claude, agendas pro et perso du 29/11 au 31/12, points hebdo à Virginie des 20/11 et 27/11 et note d'organisation du 23/11, réponses de PRÉSIDENCE sur le terrain, entretien PRÉSIDENCE.*
*Angles morts : ARK, PAYLOAD et tranquility-avatars non clonés sur ce Mac ; Mac Bureau et Mac Studio non vus ; code des apps non relu ligne à ligne.*

---

## 1. Synthèse

1. **La Suite avance vite, mais elle ne vit encore que chez son créateur.** 32 sessions en un mois, et l'usage réel tient à Martin et Antoine. Aucune campagne de déploiement n'existe, et Thomas, l'utilisateur pour qui on concevait, part le 4/12.
2. **CAPCOM passe en conditions réelles mercredi 2/12 à 11 h 30** (talk en Studio A), alors qu'il n'a jamais été testé au studio. C'est l'échéance numéro 1.
3. **Le Studio A est en mode dégradé, en attente de sa sécurisation** : devis en cours (piste WeRise), signature visée avant le 11/12 pour ne pas perdre le budget à la clôture comptable ; aucune date de travaux tant que rien n'est signé. Aucun document de la Suite n'en parle, alors que cela touche CAPCOM, BackUpFlow, MOCKUP et l'idée de régie lumière (I4).
4. **Le Plan, le Carnet et les priorités annoncées ont décroché du réel.** CODEX est en service, Launcher est archivé, READBACK était « prioritaire » mais n'a reçu aucun effort. Le Plan pèse 613 Ko et le Carnet 355 Ko : on ne peut plus les lire, donc ils ne pilotent plus.
5. **Le manque principal est la visibilité.** Pour Martin (une galaxie visuelle), pour la direction (le récit hebdomadaire), pour l'équipe (des modes d'emploi). Trois idées de l'entretien convergent vers ce chantier.

## 2. La flotte (état réel au 28/11)

| App | Usage réel | Dernier mouvement | État | Prochaine étape |
|---|---|---|---|---|
| **CAPCOM** | Aucun (prototype) | 20/11 | V2 complète dans le navigateur, lots 1 à 4 et son ; jamais testée au studio | **Test en direct mer. 2/12, 11 h 30** |
| **RENDEZVOUS** | Pas ouvert | 25/11 | Authentification ADMIN livrée, polish quasi fini | Palier 1 = premier embarquement (J2) |
| **BackUpFlow** | Tous les jours, Mac Studio | 28/11 | V1 gelée (D343), V2 en documents ; `bca26b2` sur `main` non testé | Moteur séparé (I1), mesures au studio |
| **CODEX** | **En service** : environ 10 scripts de Willane depuis octobre | 24/09 | Stable | Fiche produit, chantier CODEX (D321) |
| **Reviewer** | Rédacteurs web, Martin, Antoine | 14/07 | Stable | Déploiement |
| **COVENANT** | OPS ; autorisations signées en direct au tournage Schmidt (26-27/11) ; destiné à tout le média | 20/11 | Stable | **Lecture juridique avec Sébastien Petit**, puis registre RGPD |
| **Manifest** | Martin presque seul | 12/10 | Stable | Étendre à Antoine et au remplaçant de Thomas |
| **ROVER** | Peu utilisé, peu testé | 05/06 | — | — |
| **Transporter** | En pause | 29/03 | Défauts de non-destruction (D207) | — |
| **ARK** | Non utilisé | 02/04 | À revoir | — |
| **READBACK** | Non utilisé | 20/07 | **En pause assumée (D358)** | Réexamen fin février 2027 |
| **Launcher** | — | 06/06 | **Archivé : ancêtre de RENDEZVOUS** | Aucune |
| **PAYLOAD** | — | — | « Prioritaire à concevoir » (D202), rien de fait ; le futur Responsable technique vidéo (CDD de 12 mois + 6, offre à publier) en serait le titulaire naturel | Question 3 |
| **MOCKUP** | — | 13/11 | Note de concept | À relier à la sécurisation du Studio A |

## 3. Échéances

| Date | Événement | Incidence |
|---|---|---|
| Lun 30/11 | Point hebdo avec Thomas (15 h 30) ; devis d'Enki attendu | Dernier point hebdo avec Thomas |
| Mar 1/12 | Présentation des devis du Studio A à Audrey et Virginie (piste WeRise) | — |
| **Mer 2/12** | Atelier Cellule au studio 9 h 30 (sans Thomas ni Maëlle, en tournage dans les Hauts-de-France) ; **talk Studio A 11 h 30** | **Répétition générale CAPCOM à l'atelier, puis direct** |
| Jeu 3/12 | Talk Studio A 15 h (Futurness) ; Concept Store Vidéo #004 à 14 h ; **atelier son, le dernier de Thomas** ; pot de Thomas le soir | Deuxième direct CAPCOM ; transmission de l'expertise son |
| **Ven 4/12** | **Départ de Thomas** ; équipe en mode dégradé | Passation déjà organisée (90 % couverts par Martin et Antoine, le son par l'atelier du 3/12) |
| Mer 9/12 | Talk Studio A (Ivan) | Troisième direct CAPCOM |
| **Ven 11/12** | **Studio A : dernière signature possible sur le budget 2026** (clôture comptable) | Travaux à dater plus tard, une fois signé |
| Mer 16/12 | Tournage Studio B | — |
| ~20/12 | Audit Surveyor n°4 (D315) | Peut accueillir la séance VAB (I2) |

## 4. Alertes

**Rouge**
- CAPCOM en direct sans test au studio : réseau du studio inconnu (Mac et téléphones sur le même réseau ?), plusieurs téléphones jamais testés ensemble, Android jamais testé. Parade : répétition générale à l'atelier, WhatsApp en plan B.
- Départ de Thomas le 4/12 : passation organisée (90 % couverts, son transmis le 3/12), mais l'équipe passe en mode dégradé au moment où la charge remonte (Parcoursup, GES/IONIS en janvier, salons). La bande passante de Martin pour la Suite va se réduire : la fenêtre actuelle se referme.
- Studio A : sécurisation suspendue à une signature avant le 11/12 ; la Suite ne l'a jamais intégrée (MOCKUP, BackUpFlow, CAPCOM, I4).

**Orange**
- Séance SÉCURITÉ D211 ouverte depuis le 13/11 (ancien registre public).
- Documents pilotes illisibles (Plan 613 Ko, Carnet 355 Ko devenu chronologique depuis V48) ; règle de réécriture complète intenable à cette taille.
- Priorités annoncées sans effet : READBACK (0 session), PAYLOAD (0).
- Labo SETI : 96 fiches, 0 en test, AutoClip « à tester » depuis le 23/10.
- Ressources du projet Claude périmées (Plan V5.90 de juillet, doublons) ; récap du 26/11 hors dépôt ; fichiers égarés à la racine de `~/Documents/GitHub` ; `covenant-proxy` avec un `.gitignore` jamais commité.

## 5. Écarts entre l'écrit et le réel

| Écrit | Réel |
|---|---|
| CODEX « en rodage » | En service depuis octobre |
| Launcher « daemon en pause » (D5, D77) | Archivé, ancêtre de RENDEZVOUS |
| Thomas, utilisateur de référence (Vision Produit) | Part le 4/12 ; nouvelle référence : n'importe quel membre de l'équipe sauf Martin, CDD compris |
| BackUpFlow « en tâche de fond » (26/11) | 3 sessions sur les 3 derniers jours |
| READBACK « urgent » (20/10, 26/11) | Aucun commit depuis le 20/07 |
| Reviewer « le plus transverse » | Rédacteurs web, Martin, Antoine |
| Ordre CAPCOM D279 (identité avant test studio) | Le calendrier impose le test en direct d'abord |

## 6. Entretien PRÉSIDENCE

**État d'esprit.** La Suite est l'une des meilleures idées professionnelles de Martin depuis quinze ans. Elle fait glisser son poste vers les procédés et les outils, pour rendre de la bande passante créative à l'équipe. Ce qui porte et ce qui pèse est la même chose : du sur-mesure qui vise un usage général, comme inventer le logiciel de montage que tout le monde utilisera dans trois ou quatre ans. Aujourd'hui, la Suite ne vit bien que dans l'esprit de Martin, et une part du détail lui échappe : elle tient sur deux piliers fragiles, lui pour la vision et l'IA pour le détail.

**Vision.** Ça aura marché quand tout l'écosystème (prod, rédaction vidéo, OPS, rédacteurs web) utilisera la Suite comme sa boîte mail ou son navigateur, « avec cette nonchalance nécessaire à l'habileté professionnelle ». Indicateur proposé : le nombre d'appels à l'aide adressés à Martin par semaine, objectif zéro.

**Irritants.** La méthode est propre mais froide, sans relation visuelle ni galaxie des éléments en cours. Le progrès est réel mais invisible et difficile à vendre ; il manque le rendez-vous régulier, le « We choose to go to the Moon ».

**Idées et verdicts (validés par PRÉSIDENCE le 28/11)**

| D | Idée | Verdict | Suite |
|---|---|---|---|
| D346 | **I1 Moteur BackUpFlow** : copier, compresser, dispatcher avec mesure et preuve, comme un propulseur réutilisable | À GREFFER | Principe d'architecture de la V2 : moteur séparé de l'écran, réutilisable par ARK et Transporter |
| D347 | **I2 Modules et VAB** : atomes réutilisables, assemblés en molécules au Vehicle Assembly Building | PROTOTYPE EXPRESS | Une séance VAB : inventaire des atomes existants (style commun, session, codes, splash, moteur) et une molécule candidate |
| D348 | **I3 Coffre-lanceur des comptes vidéo** | À GREFFER | Le lanceur (liens par affectation) va dans RENDEZVOUS ; le coffre reste dans un Bitwarden partagé, avec l'IT ; pas de coffre fait maison (SÉCURITÉ) |
| D349 | **I4 Régie lumière unifiée** (Godox, Nanlite, prises ; Studios A et B ; iPad, Mac, iPhone) | PROTOTYPE EXPRESS | Inventaire des lumières pilotables, test « une scène, deux marques » ; à penser avec la sécurisation du Studio A quand ses travaux seront datés ; piste Home Assistant (SETI, en réserve) |
| D350 | **J1 Manuel de vol généré** par chaque app | À GREFFER | Modes d'emploi par app dans RENDEZVOUS ; catalogues de codes en première brique |
| D351 | **J2 Premier embarquement** du remplaçant de Thomas | À GREFFER | Palier 1 de RENDEZVOUS = le nouvel arrivant embarque seul |
| D352 | **J3 GO / NO-GO du studio** | TIROIR | Réexamen fin janvier 2027, après la reconstruction du Studio A |
| D353 | **G1 Galaxie visuelle** de la Suite | PROTOTYPE EXPRESS | Une page vivante nourrie par le radar et le point d'étape ; critère : l'état compris en 30 secondes sans lire |
| D354 | **G2 Newsletter hebdo** | PROTOTYPE EXPRESS | Numéro 1 sur cette semaine, fabriqué à la clôture ; critère : lisible en deux minutes par Audrey et Virginie |

**Convergence** : G1, G2 et J1 forment un seul chantier, « rendre la Suite visible ».

**Décisions constatées pendant la collecte**
- **D345** : protocole Point d'étape et Entretien PRÉSIDENCE V1.0 adopté (`a27a790`).
- **D355** : Launcher est archivé ; il est l'ancêtre de RENDEZVOUS, seule descendance légitime ; on en tire les enseignements, il ne coexiste pas avec lui (révise D5 et D77).
- **D356** : l'utilisateur de référence de la Suite est n'importe quel membre de l'équipe sauf Martin, y compris le prochain CDD (répond à D337, remplace la référence à Thomas dans la Vision Produit).
- **D357** : premier test en direct de CAPCOM au talk du mercredi 2/12 à 11 h 30, en Studio A.

## 7. Ordre des chantiers proposé

**Semaine 1 (30/11 au 4/12) : le terrain d'abord**
1. **CAPCOM, direct de mercredi** : préparation lundi et mardi (Mac de régie, réseau du studio, liste de contrôle, plan B), répétition générale à l'atelier de 9 h 30, direct à 11 h 30, débrief ; deuxième direct jeudi.
2. **Thomas, côté Suite** : au point hebdo de lundi, recueillir ses derniers retours d'usage (BackUpFlow, Transporter) ; la passation métier est déjà organisée.
3. **Appui au dossier Studio A** si besoin (signature avant le 11/12) ; l'inventaire lumière (I4) attendra que les travaux soient datés.

**Semaine 2 (7 au 11/12) : les fondations de la visibilité**
4. **Allègement des documents** : Plan court, registre des décisions à part, Carnet rangé par thème, ressources du projet Claude nettoyées.
5. **G1 galaxie** et **G2 newsletter n°1**, construits sur ces documents allégés.
6. **Séance SÉCURITÉ D211** au Mac Bureau.

**Semaines 3 et 4 (14/12 et après) : la charge remonte, on garde ce qui avance le mieux**
7. **RENDEZVOUS palier 1**, avec J2 (premier embarquement), le lanceur (I3) et les premiers manuels (J1).
8. **BackUpFlow V2** : le moteur (I1), codable sans studio ; mesures au studio en parallèle.
9. **Surveyor n°4** (~20/12) et **séance VAB** (I2) le même jour.

**Hors de cet ordre** : READBACK en pause assumée (D358) ; PAYLOAD conçu avec le CDD à son arrivée (D359) ; COVENANT en deux temps (D360) ; Flow abandonné (D361) ; en attente : fiche produit de CODEX, extension de Manifest.

## 8. Arbitrage (questions posées une par une, toutes tranchées le 28/11)

1. Cet ordre des chantiers te convient-il ? **Oui (28/11), avec la correction du Studio A : pas de travaux mi-décembre, signature des devis avant le 11/12, travaux datés ensuite.**
2. READBACK : pause assumée, ou reprise avec une date ? **Pause assumée (D358, 28/11) : READBACK sort des chantiers actifs, réexamen fin février 2027.**
3. PAYLOAD sans Thomas : qui porte le rôle de responsable technique, et quand concevoir ? **D359 (28/11) : PAYLOAD sera conçu avec le futur Responsable technique vidéo (CDD), comme sa première mission, en lien avec J2 ; D202 perd son caractère prioritaire jusqu'à son arrivée.**
4. COVENANT : quand programmer la lecture juridique avec Sébastien Petit ? **D360 (28/11) : demande à envoyer maintenant, en deux temps. Temps 1 : conformité des formulaires que l'on fait signer, pour tous les cas de tournage, sans parler de l'app. Temps 2, seulement une fois cette conformité atteinte : présenter le circuit numérique de COVENANT (signature sur iPad ou iPhone, envoi par e-mail, stockage, RGPD), comme un progrès sur le papier.**
5. Question Flow (ouverte depuis le 19/10) : on tranche ici, ou on la ferme faute d'usage ? **D361 (28/11) : abandon complet de Google Flow. L'outil de création est choisi au cas par cas ; les documents Flow partent aux archives ; un retour éventuel passerait par le labo SETI comme tout outil (révise D83 → D95 et D92).**
6. Documents : valides-tu le principe du découpage (Plan court, registre des décisions, Carnet par thème) avant qu'on le fasse ? **D362 (28/11) : principe validé. Plan Directeur court (réécriture complète), registre des décisions D1 → D361 et suivantes (ajout seulement), historique figé aux archives, Carnet réorganisé par thème et par app, ressources du projet Claude nettoyées. Découpage par script ou Cursor depuis le texte intégral de GitHub, vérification automatique de la présence de toutes les décisions. Chantier 4 de la semaine 2.**

---

**Décisions du point d'étape : D345 → D362.**

*Point d'étape · Tranquility Suite · 28 novembre 2026 · Mac Maison*
