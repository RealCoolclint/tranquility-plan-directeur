# Session de travail — 2 décembre 2026
## Tranquility Suite · BackUpFlow — Réparation du moteur de compression (V1 en service)

*Session technique courte · Mac Studio (studiovideo) · suite des sessions du 27 et 28/11*

---

## Chantiers traités

### Démarrage
Récaps du 27/11 et du 28/11 relus. Postes actifs : CODE · QUALITÉ · INFRASTRUCTURE · MÉMOIRE, avec NAVIGATION et MISSION CONTROL. SETI : aucun signal. Périmètre de la session, fixé par PRÉSIDENCE : réparer la V1 en service. La V2 (`evolution-v2`) reste un chantier séparé.

### Diagnostic (lecture seule, Mac Studio)
- `HandBrakeCLI` installé via Homebrew (1.10.2, lien `/opt/homebrew/bin/HandBrakeCLI`) ; `HandBrake.app` présente
- Réglage `"compress": true` dans `~/.backupflow/settings.json` : case bien cochée
- **Cause réelle :** HandBrakeCLI plantait au lancement (`dyld: Library not loaded: libvpx.11.dylib`). Homebrew avait mis à jour la bibliothèque `libvpx` (1.17.0) sans mettre à jour HandBrake, qui cherchait encore l'ancienne version
- Conséquence : BackUpFlow prenait le moteur en panne pour un moteur absent, décochait la compression sans prévenir, et toute la chaîne tombait (pas de compressé, GoFile avec l'original seul, NAS vide). C'est le mécanisme repéré dans le code le 27/11

### Réparation (sans toucher au code)
`brew update && brew upgrade handbrake` : HandBrake 1.10.2 → **1.11.2_1** (3 dépendances installées, 20 mises à jour). HandBrakeCLI redémarre. Le preset `Fast 1080p30` est toujours présent.

### Test réel validé
Source : `~/Desktop/TEST BACKUPFLOW/` (rush `.MOV` de 154 Mo, probablement tourné à l'iPhone). Projet `261202C_TEST_BUF_1_MP`.
- ✅ Compression faite (un seul passage HandBrake)
- ✅ NAS : un seul fichier, le compressé (20 Mo), conforme à D340
- ✅ GoFile : original + compressé
- Nom du compressé : `…_compressed_compressed.mp4`. Lecture du code : **défaut de nommage seulement**. `modules/compression.js` ajoute `_compressed` aux fichiers non-`.mp4`, puis `main.js` (boucle après compression) l'ajoute encore à toutes les vidéos du dossier. Une seule compression a eu lieu

### Découverte : l'app en service au Studio
Le processus en cours d'exécution est `~/Desktop/Apps Customs/BackUpFlow Studio/dist/mac-arm64/BackUpFlow Studio.app`, construit depuis le dépôt **`backupflow-studio`** (branche `v2-dev`, `package.json` 1.05.03.26, dernier commit `2dd2e78`, 14 fichiers modifiés non enregistrés, datés du 19/03). D'après l'historique, `backupflow-studio` est **l'ancêtre** de BackUpFlow, renommé le 26/03/2026 (ses modifications de mars ont très probablement été reprises dans `BackUpFlow`). Conséquences :
- l'équipe utilise un build de mars, d'avant la refonte visuelle Mercury, et non la V1 officielle 1.12.06.26 ;
- la réparation NAS du 27/11 (`bca26b2`, D334) n'est pas présente sur ce build ;
- quatre BackUpFlow coexistent sur le Mac Studio (`~/Applications/BackUpFlow.app` 1.0, celui du Bureau 1.5.0-3.26, deux copies sur `/Volumes/Studio/Copie Disque Martin/…` 1.31.0-3.26 et 1.0.0).

Rien n'est tranché aujourd'hui : c'est un point d'attention pour la sortie de la V2, qui remplacera ce build.

---

## Décisions actées (à numéroter lors du report au Plan Directeur)

- **Dxxx** — Panne de compression du 26/11 résolue sans modification du code : HandBrake mis à jour en 1.11.2_1 sur le Mac Studio ; V1 gelée (D343) respectée ; test réel validé (compression, NAS compressé seul, GoFile original + compressé)
- **Dxxx** — Constat : l'app en service au Studio est un build de mars issu de `backupflow-studio` (ancêtre de BackUpFlow) ; plusieurs builds coexistent sur le Mac Studio. Le choix de la version de référence et le ménage des builds sont reportés à la sortie de la V2

---

## Livrables produits

| Élément | Nature | État |
|---------|--------|------|
| HandBrake sur le Mac Studio | 1.10.2 → 1.11.2_1 | ✅ fonctionnel |
| Ce récap | Session + ajouts Plan Directeur et Carnet + prompt de continuation | 🟡 à pousser |

---

## Pièges découverts (à reporter au Carnet)

- **Homebrew casse HandBrakeCLI en silence** : une mise à jour d'une dépendance (`libvpx`) sans mise à jour de HandBrake → `dyld: Library not loaded`. Diagnostic : `HandBrakeCLI --version`. Remède : `brew upgrade handbrake`. Argument pour un moteur embarqué en V2 (D336)
- **Ne pas lancer de `brew upgrade` global sur le Mac Studio** : 27 paquets en retard ; on ne met à jour que ce dont BackUpFlow a besoin, et on reteste derrière
- **« Introuvable » et « en panne » confondus** : BackUpFlow traite un moteur qui plante comme un moteur absent → la V2 doit distinguer les deux et le dire (code `BKF` dédié)
- **zsh et les jokers** : `ls BackUpFlow*.app` sans résultat bloque toute la ligne (`no matches found`) → préférer `mdfind` ou `find`
- **Trouver l'app réellement lancée** : `ps -axo command | grep -i backupflow`. Ne jamais supposer qu'il s'agit du dernier build du dépôt
- **Double suffixe `_compressed_compressed`** : défaut de nommage (compression.js + main.js), pas une double compression
- **Le code de la Suite n'est pas cloné sur le Mac Studio** (convention `~/Documents/GitHub/` à appliquer)

---

## Dettes et points ouverts

- Supprimer les traces du test : ligne `261202C_TEST_BUF_1_MP` dans Monday, dossier sur le NAS, fichiers sur GoFile et sur les SSD
- V2 : nommage du compressé (un seul `_compressed`, ou nommage décidé par la Suite, Loi 2)
- V2 : message clair et code `BKF` quand le moteur de compression est présent mais en panne
- V2 : avant la sortie, choisir le build de référence, retirer les autres builds du Mac Studio et remplacer celui du Bureau
- Mac Studio : cloner les dépôts dans `~/Documents/GitHub/` (convention des trois Macs)
- Le rush de test était un `.MOV` probablement iPhone : la réduction de poids (154 → 20 Mo) ne vaut pas mesure pour les rushes Sony

---

## Prochaines étapes

1. Session V2 au Mac Studio (prompt ci-dessous) : banc d'essai FFmpeg contre HandBrake Fast 1080p30 sur la copie d'un vrai rush Sony
2. Relever la structure d'une carte Sony (A7S III, ZV-E10) et mesurer le débit réel du T7 à travers l'ATEM
3. Fiche produit BackUpFlow V2
4. Protocole de labo : feuille de relevé, première passe sur la V1

---

## Prompt de continuation

```
[BACKUPFLOW] V2 — Session au Mac Studio, suite du 02/12/2026

Contexte (02/12) : la V1 en service est réparée sans toucher au code. HandBrakeCLI plantait (libvpx mis à jour par Homebrew) ; mis à jour en 1.11.2_1 ; test réel validé (compression, NAS compressé seul, GoFile original + compressé). Découverte : l'app en service au Studio est un build de mars issu de backupflow-studio (ancêtre de BackUpFlow, renommé le 26/03), et non la V1 1.12.06.26 ; quatre builds coexistent sur le Mac Studio (sujet reporté à la sortie de la V2).

V2 : dépôt BackUpFlow, branche evolution-v2. Décisions D336 (FFmpeg candidat contre HandBrake Fast 1080p30), D338 à D344 (parcours en quatre actes, chaîne SSD1 Studio + SSD profil → compression obligatoire → NAS compressé seul + GoFile original et compressé → Monday relu, copie à lecture unique et empreintes, preuve, V1 gelée, protocole de labo). Documents : docs/BACKUPFLOW_V2_PARCOURS.md et docs/BACKUPFLOW_V2_ETAT_DES_LIEUX.md (evolution-v2) ; récaps du 27/11, du 28/11 et du 02/12.

Lieu : Mac Studio (studiovideo), session liée à ce Mac. Le code de la Suite n'y est pas cloné (convention ~/Documents/GitHub/ à appliquer si besoin). Tests uniquement sur des copies, dans un dossier isolé ; aucune installation sans accord de Martin ; jamais de brew upgrade global.

Objectif de la session — avancer ce qui ne se fait que sur place :
1. Banc d'essai FFmpeg contre HandBrake Fast 1080p30 sur la copie d'un vrai rush Sony : temps, poids, qualité visuelle, progression lisible par l'app (FFmpeg présent ? sinon proposer avant d'installer)
2. Relever la structure d'une carte Sony (A7S III, ZV-E10) pour la reconnaissance de provenance (Acte 1)
3. Mesurer le débit réel du T7 à travers l'ATEM

Commencer par : vérifier si FFmpeg est présent sur le Mac Studio, puis choisir le rush Sony de test avec Martin.
```

---

*Session 02/12/2026 · Tranquility Suite · BackUpFlow · Mac Studio*
