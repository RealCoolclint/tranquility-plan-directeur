# Session de travail — 28 novembre 2026 (fin de matinée et début d'après-midi)
## Tranquility Suite · Point d'étape n°1 et Entretien PRÉSIDENCE

*Session stratégique · Mac Maison · Plan Directeur V5.162 → V5.163 · Carnet V104 → V105 · Décisions D345 → D362*

---

## Postes actifs
PRÉSIDENCE, NAVIGATION, MISSION CONTROL, MÉMOIRE ; TERRAIN, PROSPECTIVE et COM pendant l'entretien ; SÉCURITÉ sur l'idée I3 ; SETI consulté (un signal : Home Assistant pour I4).

## Déroulé

### 1. Un faux départ, puis un protocole
Demande de PRÉSIDENCE : un tour d'horizon de la Suite (où on en est, organisation, faut-il passer sur un Drive, quel chantier prioriser entre BackUpFlow, RENDEZVOUS et CAPCOM). JARVIS lit le Plan et quatre récaps, puis tranche : refusé par PRÉSIDENCE (« tu n'as pas fait un vrai scope »). Le protocole Point d'étape est alors défini à deux, avec un entretien PRÉSIDENCE ajouté à la demande de Martin et un principe fondateur : l'imaginaire d'abord (D345, `TRANQUILITY_PROTOCOLE_POINT_ETAPE.md`, `a27a790`).

### 2. Collecte
- Pull des 24 dépôts du Mac Maison : tous à jour ; `covenant-proxy` signalé (un `.gitignore` jamais commité depuis juin).
- 32 récaps du 28/10 au 28/11 (12 CAPCOM, 8 RENDEZVOUS, 6 SETI, 3 BackUpFlow, 2 TANDEM, 1 Surveyor, 1 MOCKUP), Plan V5.162, Carnet V104, Surveyor n°3, sommaire SETI (96 fiches, 0 en test), mémoire.
- Agendas Outlook et Google du 29/11 au 31/12 ; points hebdo à Virginie des 20/11 et 27/11 et mail d'organisation du 23/11 (lus à la demande de PRÉSIDENCE après une erreur sur le Studio A).
- Terrain : usage réel corrigé app par app par PRÉSIDENCE ; aucun incident hors BackUpFlow.

### 3. Analyse, entretien, restitution, arbitrage
Restitution complète : `points/POINT_ETAPE_20261128.md` (`f8bc6cf`). Synthèse :
1. La Suite avance vite mais ne vit encore que chez son créateur : usage réel concentré sur Martin et Antoine, aucune campagne de déploiement.
2. CAPCOM passe en direct le 02/12 à 11 h 30 (talk Studio A) sans test préalable au studio.
3. Studio A en mode dégradé, sécurisation suspendue à une signature avant le 11/12 (clôture comptable) ; absent des documents de la Suite.
4. Plan et Carnet ont décroché du réel et sont devenus illisibles (613 Ko et 355 Ko).
5. Le manque principal est la visibilité : G1, G2 et J1 forment un seul chantier.

**Entretien PRÉSIDENCE (extraits).** La Suite est l'une des meilleures idées professionnelles de Martin depuis quinze ans ; elle ne vit bien que dans son esprit, une part du détail lui échappe (vision chez lui, détail chez l'IA) ; il faut faire éclore l'œuf. Ambivalence assumée : du sur-mesure qui vise un usage général. Réussite = l'écosystème utilise la Suite comme sa boîte mail, « avec cette nonchalance nécessaire à l'habileté professionnelle ». Irritants : méthode propre mais froide, pas de galaxie visuelle, progrès invisible et difficile à vendre (« We choose to go to the Moon »).

## Décisions actées

| D | Objet |
|---|---|
| D345 | Protocole Point d'étape et Entretien PRÉSIDENCE V1.0 ; principe : l'imaginaire d'abord |
| D346 | I1 Moteur BackUpFlow, module partagé avec ARK et Transporter — À GREFFER (architecture de la V2) |
| D347 | I2 Modules et VAB — PROTOTYPE EXPRESS (séance d'inventaire des atomes) |
| D348 | I3 Lanceur des comptes vidéo dans RENDEZVOUS — À GREFFER ; pas de coffre fait maison, Bitwarden partagé avec l'IT |
| D349 | I4 Régie lumière unifiée — PROTOTYPE EXPRESS (inventaire, une scène deux marques ; piste Home Assistant) |
| D350 | J1 Manuel de vol généré — À GREFFER sur RENDEZVOUS |
| D351 | J2 Premier embarquement du nouvel arrivant = palier 1 de RENDEZVOUS — À GREFFER |
| D352 | J3 GO / NO-GO du studio — TIROIR, réexamen fin janvier 2027 |
| D353 | G1 Galaxie visuelle — PROTOTYPE EXPRESS (état compris en 30 s) |
| D354 | G2 Newsletter hebdo — PROTOTYPE EXPRESS (lisible en 2 min par Audrey et Virginie) |
| D355 | Launcher archivé, ancêtre de RENDEZVOUS (révise D5, D77) |
| D356 | Utilisateur de référence : tout membre de l'équipe sauf Martin, futur CDD compris (répond à D337) |
| D357 | CAPCOM : premier direct au talk du 02/12, 11 h 30, Studio A ; WhatsApp en plan B |
| D358 | READBACK en pause assumée, réexamen fin février 2027 (révise D194) |
| D359 | PAYLOAD conçu avec le futur Responsable technique vidéo, sa première mission (révise D202) |
| D360 | COVENANT : lecture juridique en deux temps (conformité des formulaires, puis circuit numérique) |
| D361 | Abandon complet de Google Flow (révise D83 → D95, D92) |
| D362 | Découpage des documents pilotes (Plan court, registre des décisions, historique, Carnet par thème) |

## Ordre des chantiers validé
1. **Semaine du 30/11** : CAPCOM en direct (02/12, puis 03/12 et 09/12) ; derniers retours d'usage de Thomas au point hebdo du 30/11 ; appui au dossier Studio A si besoin.
2. **Semaine du 07/12** : découpage des documents (D362) ; galaxie (G1) et newsletter n°1 (G2) ; séance SÉCURITÉ D211 au Mac Bureau ; demande à Sébastien Petit (D360, temps 1).
3. **Ensuite** : RENDEZVOUS palier 1 avec J2, I3, J1 ; moteur BackUpFlow V2 (I1) ; Surveyor n°4 et séance VAB vers le 20/12.

## Livrables

| Élément | Dépôt | État |
|---|---|---|
| `TRANQUILITY_PROTOCOLE_POINT_ETAPE.md` | tranquility-plan-directeur | ✅ `a27a790` |
| `points/POINT_ETAPE_20261128.md` | tranquility-plan-directeur | ✅ `f8bc6cf` |
| `actuel/TRANQUILITY_PLAN_DIRECTEUR_V5_163.md` | tranquility-plan-directeur | 🟡 à pousser |
| `TRANQUILITY_WORKFLOW_ASSIST.md` (règles transverses, Launcher archivé) | tranquility-plan-directeur | 🟡 à pousser |
| `actuel/SESSION_TRAVAIL_20261128_POINT_ETAPE_N1.md` (ce récap) | tranquility-plan-directeur | 🟡 à pousser |
| `actuel/CARNET_PIEGES_V105.md` | tranquility-carnet-pieges | 🟡 à pousser |

## Pièges (Carnet V105, +7)
Point d'étape bâclé ; agenda pris pour vérité (lire les points hebdo à Virginie) ; deux questions en une ; documents pilotes illisibles ; écart écrit et réel ; gh absent du shell distant ; remplacement de texte par script (vérifier avant d'écrire).

## Dettes et points ouverts
- Fiche produit CODEX ; extension de Manifest à Antoine et au futur CDD ; registre RGPD de COVENANT.
- `covenant-proxy` : `.gitignore` à commiter ou retirer.
- Ressources du projet Claude à nettoyer (Plan V5.90, doublons) ; récap du 26/11 hors dépôt ; fichiers égarés à la racine de `~/Documents/GitHub`.
- Labo SETI : rien en test ; AutoClip à tester depuis le 23/10.
- Workflow Assist : mention « Space Mono » contraire à la Design Reference.
- Sort de `bca26b2` (BackUpFlow) toujours à trancher.

---

## Prompt de continuation

```
[CAPCOM] Préparation du premier direct — mercredi 02/12/2026, 11 h 30, talk YouTube en Studio A

Contexte : point d'étape n°1 du 28/11 (points/POINT_ETAPE_20261128.md, tranquility-plan-directeur, f8bc6cf ; Plan V5.163 ; Carnet V105). D357 : CAPCOM sert en vrai au talk du 02/12 (YT_TALK Yahya, Rédaction), WhatsApp reste en plan B. Puis deux autres directs : 03/12 à 15 h (Futurness, Studio A) et 09/12 (talk YT, Studio A).

État de CAPCOM : V2 complète dans le navigateur (lots 1 à 4, options son, patch et icônes ; version V2.14.11.26 ; dépôt capcom, main, 87a0d8d). Lancement : npm start (port 3000). Jamais testée au studio, ni avec plusieurs téléphones ensemble, ni sur Android. Liste du test au studio dans la section CAPCOM du Plan (plusieurs téléphones par le QR, réseau : Mac câblé au réseau des bureaux et téléphones sur un Wi-Fi invités isolé ?, AUTRE ADRESSE, vrai casque NIVEAU AUTO puis MANUEL, Bluetooth, fiches compactes, SANS SON, CPC-411, CPC-107, CPC-108, bip, retard audio, test ATEM). Electron (Lot 5) non commencé : on reste sur le prototype web.

Le 02/12 : atelier Cellule 9 h 30-11 h au studio (Antoine, Charlyne, Félix ; Thomas et Maëlle en tournage à Lens) = répétition générale possible avant le direct de 11 h 30. Thomas part le 04/12.

Méthode : demander d'abord le Mac ; pull de capcom et du Plan ; une étape à la fois. Objectif de la session : une liste de contrôle du direct (avant, pendant, après), le choix du Mac de régie et sa préparation (clone de capcom, npm install), la vérification du réseau du studio, le partage des rôles (qui à la régie, qui à l'écoute), le plan B WhatsApp, et la feuille de débrief. Aucune nouvelle fonction avant le direct, sauf correctif bloquant.

Après CAPCOM : semaine du 07/12, découpage des documents (D362), galaxie G1 et newsletter G2, séance SÉCURITÉ D211, demande à Sébastien Petit (D360).
```

---

*Récap · Tranquility Suite · Point d'étape n°1 · 28 novembre 2026 · Mac Maison*
