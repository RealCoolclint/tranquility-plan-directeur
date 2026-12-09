# CAPCOM — Fiche Produit
## Tranquility Suite · Cellule Vidéo L'Étudiant

---

## IDENTITÉ

| | |
|---|---|
| **Nom** | CAPCOM |
| **Devise** | *ALTA ET CLARA · Fort et clair* |
| **Famille** | Desktop macOS — Electron (régie) + pages web d'écoute (téléphones) |
| **Statut** | En recette · Route vers la V1 |
| **Phase** | Gemini |
| **Version** | V0.07.12.26 — la version qui sortira de la recette deviendra CAPCOM V1 |
| **Repo GitHub** | `RealCoolclint/capcom` |
| **Codes d'erreur** | Préfixe `CPC` · catalogue `docs/CAPCOM_CODES.md` |
| **Utilisateurs** | Régie (chef d'édition, réalisation) · Plateau (techniciens, présentatrice, journalistes, invités) |
| **Ex-nom** | VOXLOOP (jusqu'au 06/11/2026) |

---

## LA PROMESSE

**La régie parle. Le plateau entend. Fort et clair.**

---

## L'AVANT

Tournage en Studio A. En régie, quelqu'un doit dire au cadreur de resserrer, à la présentatrice de relancer, au plateau qu'on reprend dans trente secondes.

Jusqu'ici, le réseau d'ordre de la Cellule, c'était une conversation WhatsApp partagée et un écouteur Bluetooth par personne. Tout le monde entend tout. La consigne pour la caméra 2 tombe dans l'oreille de la présentatrice au milieu de sa phrase. Un téléphone se met en veille, l'appel saute, et personne ne s'en rend compte avant d'avoir parlé dans le vide. Et quand le plateau a un problème — une batterie qui lâche, une carte pleine — il n'a aucun moyen discret de le dire.

On s'en sortait. Mais un direct, ça ne pardonne pas le « on s'en sortait ».

**CAPCOM a été conçu pour que chaque ordre arrive à la bonne oreille, et que la régie sache qu'il est arrivé.**

---

## CE QU'ELLE FAIT

**Parler à la bonne personne, au bon moment** — CAPCOM démarre avec trois canaux prêts à l'emploi (1 TECHNICIENS, 2 PRÉSENTATRICE, 3 RÉALISATION), que la régie peut renommer ou compléter jusqu'à six, une touche TOUS, et une touche PARLER sur chaque fiche pour s'adresser à une seule personne.

**Choisir sa façon de parler** — en PUSH TO TALK (on parle tant qu'on maintient la touche) ou en CONTINU (on enclenche, on coupe). La touche Option bascule de l'un à l'autre, le clavier reste actif quoi qu'il arrive.

**Faire entendre la réalisation au-dessus de la mêlée** — un canal à écoute élargie reçoit tout ce qui part vers les autres canaux, sans jamais entendre la parole individuelle, qui reste privée.

**Rejoindre le réseau en un scan** — la régie affiche un QR code, le téléphone l'ouvre, on donne son prénom et son poste, on choisit son canal, on écoute. Pas d'app à installer, pas de compte.

**Laisser le plateau répondre sans prendre la parole** — six messages préenregistrés : REÇU, RÉPÉTEZ, LOW BAT TEL, LOW BAT CAM, PROBLÈME EN PLATEAU, et URGENT : COUPER, protégé par un appui maintenu. Le son reste à sens unique ; l'information, elle, circule dans les deux sens.

**Appeler quelqu'un qui n'écoute plus** — la touche BIP envoie un bip court dans l'oreillette et un panneau « LA RÉGIE VOUS APPELLE » sur le téléphone. Un toucher, et la régie reçoit REÇU.

**Ne jamais mentir sur l'état du réseau** — chaque fiche montre si la personne est connectée, si le son passe, depuis quand on n'a plus de nouvelles. Un téléphone qui décroche garde sa place trente secondes et revient sur son canal sans rien refaire.

**Prévenir plutôt que couper** — une antenne ouverte trop longtemps déclenche une alerte, jamais une coupure automatique. Un micro débranché s'annonce aussitôt. Chaque situation prévue s'affiche en clair, avec un code `CPC` catalogué.

---

## SA PLACE DANS LA CHAÎNE

CAPCOM vit pendant le tournage, au moment où tout se joue. Il ne produit aucun fichier : il fait circuler les ordres.

```
            [RÉGIE — n'importe quel Mac du studio]
                    ┌──────────┐
   Micro / casque ─►│  CAPCOM  │  serveur intégré · QR code
                    └──────────┘
                         │   Wi-Fi de L'Étudiant
     ┌───────────┬───────┴───────┬────────────────┐
     ▼           ▼               ▼                ▼
  Canal 1     Canal 2        Canal 3          Parole
TECHNICIENS PRÉSENTATRICE   RÉALISATION      individuelle
     │           │        (écoute élargie)        │
     ▼           ▼               ▼                ▼
          [Téléphones du plateau + écouteurs]
                         │
                         ▼
        Messages préenregistrés vers la régie
```

**Reçoit de :** la voix de la régie · les messages du plateau

**Passe le relais à :** personne — CAPCOM est un outil de direct. Pistes d'avenir : lecture de l'ATEM (voyants caméra), lien avec READBACK (prompteur), intégration à RENDEZVOUS pour la distribution.

---

## ARCHITECTURE

| Composant | Choix technique |
|---|---|
| **Runtime** | Electron · Node.js — serveur intégré lancé par l'app |
| **Audio** | WebRTC, à sens unique, de la régie vers les téléphones |
| **Échanges de données** | WebSocket (canaux, fiches, messages, BIP) |
| **Pages d'écoute** | Web, servies par le Mac de régie en local · raccourci sur l'écran d'accueil |
| **Interface** | HTML / CSS / Vanilla JS · `tranquility-core.css` embarqué (aucune dépendance réseau) |
| **Connexion** | QR code affiché par la régie |
| **Réseau** | Wi-Fi contrôlé de L'Étudiant, partagé par tous les appareils |
| **Distribution** | Deux DMG (Apple Silicon et Intel) · installation à la main en V1 |
| **Version** | Source unique · format `V0.JJ.MM.AA` jusqu'à la V1 |

**Trois décisions qui comptent :**

**N'importe quel Mac peut tenir la régie.** Pas d'adresse fixe, pas de serveur dédié : l'app embarque son propre serveur, et le QR code dit aux téléphones où la trouver. Le Mac Studio, machine partagée, devient une régie disponible pour tous — et le Mac d'un journaliste aussi.

**Le son va dans un seul sens, l'information dans les deux.** Laisser les téléphones parler aurait transformé CAPCOM en téléconférence. Les six messages préenregistrés donnent au plateau une voix sans lui donner un micro — et sans jamais de texte libre.

**Ce qui ne marche pas sur tous les téléphones n'entre pas.** Vibration, flash, batterie automatique : écartés, parce que l'iPhone et l'Android ne les offrent pas de la même façon. Le bip dans l'oreillette, lui, marche partout. Personne n'est mieux servi qu'un autre.

---

## IDENTITÉ VISUELLE

| Élément | État |
|---|---|
| **Mission Patch** | ✅ Patch maître `PATCH_Capcom.png` — un opérateur de dos devant son pupitre, l'horizon de la Terre, un faisceau vers les étoiles · devise ALTA ET CLARA |
| **Splash screen** | ✅ Mercury Opening standard de la Suite, au lancement de l'app seulement (jamais sur les téléphones) |
| **Animation d'ouverture** | ✅ Flash blanc qui s'efface en dévoilant la console · ⏳ **patch animé** en dette consciente : il remplacera le patch fixe sans toucher au reste |

---

## ÉTAT & ROADMAP

**Phase actuelle :** Gemini — route vers la V1
**Disponible pour l'équipe :** bêta utilisée en direct le 2 décembre 2026 · V1 à la sortie de la recette

**À bord (V0.07.12.26) :**
- Console de régie : canaux 1 à 6 + TOUS, parole individuelle, PUSH TO TALK / CONTINU
- Canal RÉALISATION à écoute élargie
- Pages d'écoute : inscription par QR code, CHOISIR LE CANAL sans défilement, MESSAGES, PARAMÈTRES
- Six messages préenregistrés, gardés par le serveur même si la régie recharge
- BIP et panneau « LA RÉGIE VOUS APPELLE »
- Reconnexion sans perte de place ni coupure
- Codes `CPC` catalogués
- Mercury Opening, patch dans les en-têtes, icône d'écran d'accueil
- Deux DMG validés

**Avant la V1 :**
- Test Android (recette, étape 6c)
- Passage au studio : installation sur le Mac Studio, test de lecture de l'ATEM (étape 6d)
- Tri des points bloquants, puis sortie de **CAPCOM V1** et distribution sur le Mac Studio et le Mac de la régie habituelle

**Après la V1 :**
- Intégration à RENDEZVOUS — premier chantier après la V1
- Patch animé
- Évolutions prioritaires : voyants caméra (tally) depuis l'ATEM, notes de montage
- Au tiroir, à ressortir si le besoin revient : réponse à la voix depuis le plateau, plusieurs régies sur plusieurs Macs

---

## GENÈSE

CAPCOM est né d'une urgence. Début novembre 2026, la Cellule avait des directs à tenir et un réseau d'ordre bricolé : WhatsApp et des écouteurs Bluetooth. Il fallait mieux, et vite — sur le modèle express de CODEX.

L'app s'est d'abord appelée VOXLOOP. Le 6 novembre, elle a pris le nom de CAPCOM — le *Capsule Communicator*, la seule voix de Houston autorisée à parler aux astronautes. Le nom ne pouvait pas mieux tomber. L'ancien CAPCOM de la Suite, un module Premiere pour les statuts Monday, est devenu DOWNLINK.

En un mois, le prototype web est devenu une vraie console de régie, inspirée des pupitres ATEM et des panneaux de cockpit, puis une app de bureau. Le 2 décembre 2026, pendant le talk Rédaction en Studio A, CAPCOM a tenu son premier direct. Deux voix en régie, un plateau à l'écoute, aucun problème.

C'est la première app de la Suite pensée pour le moment le plus tendu d'un tournage. Elle n'a qu'un travail, et elle le dit dans sa devise : que chaque ordre arrive fort et clair.

---

*Fiche produit · CAPCOM · V1.1 · Tranquility Suite · Cellule Vidéo L'Étudiant · 8 décembre 2026*
