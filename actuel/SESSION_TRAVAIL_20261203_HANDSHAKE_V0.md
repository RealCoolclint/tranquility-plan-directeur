# Session de travail — 3 décembre 2026
## [HANDSHAKE] Naissance par dépannage express — V0 prototype

*Tranquility Suite · Mac Bureau (mpavloff) · session cloud · 10 h 03 → 18 h 10 (deux temps)*

---

## Postes actifs

TERRAIN · CODE · INFRASTRUCTURE · CONCEPTUALISATION · STUDIO CREA (naming) · MÉMOIRE · NAVIGATION

---

## Contexte

Demande du matin, hors protocole de démarrage (dépannage, pas une session Suite) : « en 15 minutes, une connexion vidéo entre un iPhone et un iPad, sans FaceTime ni WhatsApp ». En fin d'après-midi, PRÉSIDENCE décide d'inscrire l'outil dans la flotte et de lui trouver un nom.

---

## Ce qui a été fait

### Temps 1 — le dépannage (10 h 03 → 10 h 15)

- **Page unique écrite par JARVIS** (exception assumée à la méthode Cursor : c'était un dépannage hors Suite). WebRTC avec mise en relation par le service public PeerJS (1.5.4, unpkg) ; iPad = ÉCRAN (code à 4 chiffres, mémorisé), iPhone = CAMÉRA (caméra arrière, bascule, dernier code mémorisé, bouton DIFFUSER) ; image seule sans son ; écrans maintenus éveillés (Wake Lock) ; messages d'état en français simple ; accès direct par `?role=ecran` et `?role=camera`.
- **Mise en ligne en https** (obligatoire pour la caméra sur iPhone) : repo public `retour-video` créé avec `gh`, GitHub Pages activé par l'API (commit `f602259`).
- **Incident** : la première copie échoue, le `.html` est dans `~/Downloads/HTML/`, pas dans `~/Downloads/Code/` comme le dit la règle Hazel. Retrouvé par `find`.
- **QR codes** d'accès livrés (`retour-video-qr.png`). Test terrain réussi.

### Temps 2 — l'entrée dans la flotte (17 h 37 → 18 h 10)

- **Naming** : trois propositions, puis vingt en cinq familles (transmissions, stations au sol, satellites et sondes, regarder, deux engins reliés), puis la famille 5 développée. **HANDSHAKE** choisi par PRÉSIDENCE (D378). DOCKING écarté (proximité avec RENDEZVOUS).
- **Note de concept** `concepts/TRANQUILITY_CONCEPT_HANDSHAKE.md` poussée (`c879b06`, repo `tranquility-plan-directeur`).
- **Repo renommé** `retour-video` → `handshake` avec `gh repo rename` ; dossier local renommé ; remote vérifié.
- **Titre de la page** (`<title>` et `<h1>`) renommé en HANDSHAKE par Cursor ; identifiant technique `lcv-retour-video-` et clés de mémoire volontairement conservés. Poussé (`eb77107`).
- **Nouveaux QR codes** (`handshake-qr.png`) vers `https://realcoolclint.github.io/handshake/`. Test validé par Martin.

---

## Décisions actées

| # | Décision |
|---|---|
| **D378** | HANDSHAKE entre dans la flotte comme V0 prototype (n° 26 de la flotte, n° 8 de l'inventaire Gemini) : nom, histoire, repo `handshake`, adresse, préfixe HSK proposé, six dettes assumées, lien noté avec READBACK et CAPCOM sans décision. |

---

## Livrables

| Élément | Dépôt | État |
|---|---|---|
| `index.html` (page HANDSHAKE V0) | `handshake` | ✅ `f602259`, `eb77107` |
| `concepts/TRANQUILITY_CONCEPT_HANDSHAKE.md` | `tranquility-plan-directeur` | ✅ `c879b06` |
| `actuel/TRANQUILITY_PLAN_DIRECTEUR_V5_169.md` (D378, flotte, inventaire Gemini) | `tranquility-plan-directeur` | 🟡 à pousser |
| `actuel/SESSION_TRAVAIL_20261203_HANDSHAKE_V0.md` (ce récap) | `tranquility-plan-directeur` | 🟡 à pousser |
| `handshake-qr.png` | — (fichier d'usage) | ✅ livré |

---

## Pièges (à écrire au Carnet V109 à la prochaine session)

Le Carnet V108 est sur GitHub mais le projet Claude n'est relié qu'à la V107 et le dépôt est privé : réécriture impossible depuis la session cloud, comme le 01/12.

1. `[SYSTÈME / Hazel] Les .html téléchargés sont rangés dans ~/Downloads/HTML/, alors que la règle permanente les annonce dans ~/Downloads/Code/ : la commande de copie a échoué → corriger la règle permanente « Routage Hazel » (ligne .html vers ~/Downloads/HTML/) et, pour tout autre type, vérifier par find au moindre doute — découvert le 03/12/2026 (HANDSHAKE)`
2. `[MÉTHODE / naming] JARVIS a présenté DOWNLINK comme libre alors qu'il désigne le module n° 18 de la boîte à outils Premiere depuis D224 (homonymie CAPCOM) ; la vérification s'était faite sur des sources anciennes (Plan V5.90 des ressources, mémoire) → avant toute liste de noms, cloner le Plan à jour et y chercher chaque candidat (flotte, en-tête d'homonymies, décisions) ; récidive de l'entrée V83 sur le registre du naming — découvert le 03/12/2026 (HANDSHAKE)`
3. `[INFRASTRUCTURE / GitHub Pages] Renommer un repo (gh repo rename) change l'adresse GitHub Pages sans redirection : l'ancienne adresse et les QR codes imprimés tombent → prévenir avant le renommage, refaire les QR dans la foulée et garder les identifiants techniques internes (ici le préfixe de mise en relation) pour ne pas casser les appareils déjà appairés — découvert le 03/12/2026 (HANDSHAKE)`

---

## Dettes et points ouverts

- **Règle permanente Hazel** à corriger dans les instructions du projet (PRÉSIDENCE seule peut le faire) : `.html` → `~/Downloads/HTML/`.
- **HANDSHAKE** : les six dettes de la note de concept (Design Reference, codes HSK et catalogue, service PeerJS à inscrire aux services tiers ou à remplacer, contrôle d'accès, recette formelle, identifiant technique) ; checklist d'identité visuelle (patch, splash, animation, devise).
- **Registre des préfixes** (`TRANQUILITY_CODES_ERREUR.md`) : HSK à ajouter à la prochaine mise à jour.
- **Questions ouvertes**, à poser une par une : Wi-Fi disponible sur le plateau ? usage cible ? un vers plusieurs, plusieurs vers un ? app autonome ou module ?
- Carnet V109 à écrire (trois pièges ci-dessus).

---

## Journal de bord

Entrée ajoutée par JARVIS dans « 2026-12 · Décembre » (LOG TRANQUILITY), en haut de la semaine du 30 novembre :

> **03/12 · HANDSHAKE** : un outil maison qui affiche en direct sur un iPad ce que filme un iPhone est né d'un dépannage du matin ; il rejoint la Suite comme prototype.

---

## Prompt de continuation

```
[CAPCOM] Bilan du premier direct (02/12) — liste de polish, idées du débrief, route vers une version stable

Démarrage : sur quel Mac ? Puis git pull du Plan Directeur et du Carnet, lecture du Plan V5.169 et du récap SESSION_TRAVAIL_20261202_CAPCOM_PREMIER_DIRECT.md.

À faire d'abord, avant le fond : écrire le Carnet V109 à partir de la V108 intégrale (trois pièges du 03/12 notés dans SESSION_TRAVAIL_20261203_HANDSHAKE_V0.md : Hazel et les .html, naming vérifié sur des sources anciennes (DOWNLINK), renommage de repo et GitHub Pages).

Contexte HANDSHAKE (03/12, D378) : V0 prototype en ligne, https://realcoolclint.github.io/handshake/ (?role=ecran / ?role=camera), repo public handshake (eb77107), note de concept concepts/TRANQUILITY_CONCEPT_HANDSHAKE.md. Ne passe pas devant CAPCOM ; reprise quand PRÉSIDENCE le décide, en commençant par la question du Wi-Fi sur le plateau.
```

---

*Récap · Tranquility Suite · HANDSHAKE · 3 décembre 2026 · Mac Bureau (session cloud)*
