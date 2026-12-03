# Session de travail — 2 décembre 2026 (soir)
## Tranquility Suite · BackUpFlow V2 — Banc d'essai compression et débit de la chaîne ATEM

*Session de mesures sur place · Mac Studio (studiovideo, MacBook Pro M4 Pro) · suite de la réparation HandBrake du 02/12 (matin)*

---

## Chantiers traités

### Démarrage
Récap du 02/12 (réparation HandBrake) relu, prompt de continuation intégré. Postes actifs : R&D · CODE · INFRASTRUCTURE · QUALITÉ · MÉMOIRE, avec NAVIGATION et MISSION CONTROL. Cap respecté : V1 gelée (D343), travail V2 uniquement, banc d'essai conforme à D336. Aucune installation, aucun `brew upgrade`, tests sur copie dans `~/Desktop/BANC_V2/` et lectures seules sur les disques de production.

### Outillage présent sur le Mac Studio
- FFmpeg **9.1** et ffprobe (`/opt/homebrew/bin/`), fonctionnels, avec `libvmaf`, `ssim`, `psnr`
- HandBrakeCLI 1.11.2_1 (réparé le matin), fonctionnel
- Puce **Apple M4 Pro** (encodeur matériel VideoToolbox disponible)

### Objectif 1 — Banc d'essai de compression

**Rush de test :** rush ATEM réel, sorti tel quel du T7 (format le plus courant de l'équipe, choix de Martin) : `261118A_DDLE_NORMES_DEBILES_EDUC_CF_1.mp4`, H.264 Main, 1920×1080 stocké avec **rotation 90°** (vidéo verticale 1080×1920 à l'affichage), 25 i/s, ~6 Mbit/s, AAC 128 kbit/s, 9 min 23 s, **432 Mo**.

**Découverte majeure :** le preset HandBrake `Fast 1080p30` plafonne la hauteur à 1080 px. Sur une vidéo verticale, il stocke 1080×1080 avec des pixels non carrés (SAR 9:16) : **~44 % du détail vertical perdu**. C'est le cas de la V1 actuelle, et donc des compressés envoyés au NAS pour toutes les vidéos verticales. Les pixels non carrés risquent en plus un affichage écrasé dans certains lecteurs web (aperçu GoFile à vérifier).

**Résultats (qualité VMAF mesurée contre le rush, 1 image sur 5) :**

| Option | Poids | VMAF | Image | Mac pendant l'encodage |
|---|---|---|---|---|
| A. HandBrake Fast 1080p30 (V1) | 101 Mo (−77 %) | 91,7 | hauteur tassée | saturé (~1000 % CPU), 47 s |
| **B. FFmpeg x264 fast CRF 22 Main, AAC 160** | **171 Mo (−60 %)** | **94,9** | pleine résolution | saturé (~1060 % CPU), 55 s |
| C. FFmpeg VideoToolbox 2,4 Mbit/s | 181 Mo | 91,7 | pleine résolution | libre (140 % CPU), 59 s |
| C'. VideoToolbox 3,6 Mbit/s | 265 Mo | 94,8 | pleine résolution | libre |
| C''. VideoToolbox 4,8 Mbit/s | 349 Mo | 96,2 | pleine résolution | libre |

Lecture : les options x264 du preset HandBrake (`ref=2:subme=6:weightp=1:8x8dct=0`, lookahead 30) sont celles du preset x264 `fast` : B est l'équivalent fidèle de HandBrake, en pleine résolution. La puce matérielle libère le Mac mais exige un fichier 55 % plus lourd pour la même qualité.

**Progression lisible par l'app :** HandBrake affiche un pourcentage et un ETA ; FFmpeg affiche le temps traité et la vitesse (`-progress pipe:1` donnera des lignes propres), le pourcentage se calcule avec la durée lue par ffprobe.

### Objectif 2 — Structure des supports (Acte 1)
Carte Sony **non relevée** (reportée). À la place, structure ATEM relevée sur le T7 STUDIO A (ATEM Mini Extreme ISO G2) :
- un dossier par tournage : `NOM/NOM 01.mp4` (programme) + `NOM/Video ISO Files/NOM CAM 1 01.mp4` à `CAM 8 01.mp4`
- les entrées non utilisées produisent quand même un ISO de 20 à 70 Mo (probablement image noire)
- anomalies réelles : ISO nommés `TEST_TALK…` dans le dossier `ITW_TRINIX` (nom de projet non changé dans l'ATEM) ; copie en double de `PROMO_SALONS_ESPAGNE CAM 1 01.mp4` à la racine ; fichiers `._…` (AppleDouble macOS) partout ; dossier `.Spotlight-V100` inaccessible

### Objectif 3 — Débit réel de la chaîne
Montages constatés : `T7 STUDIO A` partagé en SMB par l'ATEM Mini Extreme ISO G2 (invité) ; `T7VIDEO` et `SSD-1` en USB direct (exFAT) ; NAS `Video` en SMB avec le compte `mpavloff`.

| Test (lecture seule, `dd` vers `/dev/null`) | Vitesse | Durée totale | Incident |
|---|---|---|---|
| ATEM : 4 Go puis arrêt au milieu d'un ISO de 13 Go (CAM 3) | 105 Mo/s | 1 min 37 (lecture 40 s) | blocage ~57 s, alerte « Connexions au serveur interrompues », disque revenu seul |
| ATEM : idem sur CAM 1 | 111 Mo/s | 1 min 38 (lecture 38 s) | blocage ~60 s, alerte, **disque démonté**, remonté à la main via Finder |
| ATEM : fichier de 2,5 Go lu en entier | 111 Mo/s | 22 s | aucun |
| ATEM : ISO de 14,2 Go lu en entier | 111 Mo/s | 2 min 08 | aucun |
| **T7 en USB direct** : 8 Go d'un ISO de 9,6 Go | **988 Mo/s** | 8,5 s | aucun |

Lecture :
- la chaîne ATEM plafonne à ~110 Mo/s = **limite d'une liaison Gigabit** ; le T7 en direct est **9 fois plus rapide** (un TALK de ~40 Go : ~6 min via l'ATEM contre ~40 s en direct)
- la lecture complète des fichiers (ce que fait BackUpFlow) est **stable**
- **interrompre une lecture au milieu d'un fichier** via le partage de l'ATEM fige la liaison ~60 s puis la coupe ; 1 fois sur 2, le disque disparaît (ATEM inactif pendant les tests)

---

## Décisions actées (à numéroter lors du report au Plan Directeur)

- **Dxxx** — Moteur de compression de la V2 : **FFmpeg, encodage x264 par le processeur** (preset `fast`, CRF 22, profil Main, AAC 160 kbit/s, pleine résolution, rotation respectée), en remplacement de HandBrake Fast 1080p30. Mesures : 432 → 171 Mo, VMAF 94,9 contre 91,7 pour HandBrake qui tasse les vidéos verticales. Choix à confirmer sur une soirée multicam en protocole de labo (D344), notamment l'acceptabilité du Mac saturé (~1 min par 10 min de rush)

---

## Livrables produits

| Élément | Nature | État |
|---|---|---|
| Banc d'essai `~/Desktop/BANC_V2/` | source + 6 sorties + journal HandBrake (~2,2 Go) | à supprimer en clôture |
| Ce récap | session + ajouts Plan Directeur et Carnet + prompt de continuation | 🟡 à pousser |

---

## Pièges découverts (à reporter au Carnet)

- **HandBrake `Fast 1080p30` tasse les vidéos verticales** : hauteur plafonnée à 1080, stockage 1080×1080 en pixels non carrés (SAR 9:16). Vérifier avec `ffprobe -show_entries stream=width,height,sample_aspect_ratio:stream_side_data=rotation`
- **ffprobe affiche les dimensions brutes** : un rush « 1920×1080 » avec `rotation=90` est une vidéo verticale
- **Interrompre une lecture sur le partage SMB de l'ATEM** fige la liaison ~60 s puis la coupe, et peut démonter le disque. Lire les fichiers en entier ; en V2, toute annulation ou coupure de copie doit être suivie d'une vérification et d'un remontage
- **Une commande qui dépend d'une espace en fin de ligne casse au copier-coller** : toujours donner le chemin complet entre guillemets
- **`find -size +1G -size -4G` sur macOS** arrondit au Go supérieur et peut ne rien trouver ; préférer `find … -ls | sort -k7 -n`
- **Quand une commande sur un volume réseau ne trouve rien**, vérifier d'abord que le volume est toujours monté (`mount | grep …`)
- **`time` + `dd`** : un écart entre les `secs` de dd et le `total` révèle un blocage à la fermeture du fichier

---

## Dettes et points ouverts

**Bloquants V2**
- Gestion d'une copie interrompue sur la source ATEM : attendre, vérifier la présence du disque, remonter, l'afficher avec un code `BKF` de la famille 1xx

**À décider (PRÉSIDENCE)**
- T7 branché en permanence à l'ATEM (règle actuelle, ~110 Mo/s) ou branchement direct pour la copie (~990 Mo/s, 9 fois plus rapide) : arbitrage sécurité contre temps

**Pour la V2**
- Acte 1 : reconnaître la structure ATEM (programme + 8 ISO), signaler les ISO quasi vides (entrées non utilisées), détecter un nom de projet ATEM resté sur un ancien tournage, ignorer les `._…` et `.Spotlight-V100`
- Lecture de la progression FFmpeg via `-progress pipe:1` + durée ffprobe
- Montage du NAS par la V2 : sous quel compte (aujourd'hui `mpavloff` sur un Mac partagé) ?
- Vérifier dans le code (`modules/compression.js`) que l'appel HandBrake de la V1 est bien le preset seul, sans option supplémentaire
- Contrôle visuel des fichiers du banc et de l'aperçu GoFile d'un fichier en pixels non carrés (si utile, avant suppression)

**Divers**
- Relever la structure d'une carte Sony (A7S III, ZV-E10) : reporté
- Disque interne du Mac Studio plein à 91 % (41 Go libres) : risque quand des rushes sont copiés sur le Bureau
- V1 gelée : les compressés des vidéos verticales déjà au NAS sont tassés (à connaître, pas d'action immédiate)
- Report au Plan Directeur et au Carnet des décisions et pièges des récaps du 02/12 (matin et soir) toujours en attente

---

## Prochaines étapes

1. Session de report : Plan Directeur et Carnet (récaps du 02/12 matin et soir), numérotation des décisions
2. Arbitrage PRÉSIDENCE : T7 sur l'ATEM ou en direct pour la copie
3. Fiche produit BackUpFlow V2 intégrant le moteur FFmpeg et la gestion des interruptions
4. Protocole de labo (D344) : soirée multicam réelle pour confirmer le moteur, relevé d'une carte Sony

---

## Prompt de continuation

```
[BACKUPFLOW] V2 — Suite du banc d'essai du 02/12/2026 (soir)

Contexte : le 02/12 au Mac Studio (MacBook Pro M4 Pro), banc d'essai sur un rush ATEM vertical réel (9 min 23, 432 Mo, H.264 ~6 Mbit/s, rotation 90°). Décision : moteur de compression V2 = FFmpeg x264 par le processeur (fast, CRF 22, Main, AAC 160, pleine résolution) → 171 Mo, VMAF 94,9 ; HandBrake Fast 1080p30 tasse les vidéos verticales (1080×1080 SAR 9:16, VMAF 91,7) ; VideoToolbox libère le Mac mais demande +55 % de poids pour la même qualité. À confirmer en labo (D344).
Débit : chaîne T7 → ATEM Mini Extreme ISO G2 → SMB ≈ 110 Mo/s (plafond Gigabit), stable sur lecture complète ; T7 en USB direct ≈ 990 Mo/s. Interrompre une lecture au milieu d'un fichier sur le partage ATEM fige ~60 s puis coupe, et peut démonter le disque.
Structure ATEM relevée : NOM/NOM 01.mp4 + Video ISO Files/NOM CAM 1..8 01.mp4, ISO quasi vides pour les entrées inutilisées, anomalies (nom de projet non changé, doublon à la racine, fichiers ._).

Documents : récap actuel/SESSION_TRAVAIL_20261202_BACKUPFLOW_V2_BANC_ESSAI.md (tranquility-plan-directeur) ; récap du matin SESSION_TRAVAIL_20261202_BACKUPFLOW_REPARATION_HANDBRAKE.md ; docs/BACKUPFLOW_V2_PARCOURS.md et docs/BACKUPFLOW_V2_ETAT_DES_LIEUX.md (BackUpFlow, evolution-v2).

Objectif de la prochaine session : reporter au Plan Directeur et au Carnet les décisions et pièges des deux récaps du 02/12 ; puis préparer l'arbitrage PRÉSIDENCE « T7 sur l'ATEM ou en direct » et intégrer le moteur FFmpeg et la gestion des interruptions dans la fiche produit V2.
```

---

*Session 02/12/2026 (soir) · Tranquility Suite · BackUpFlow V2 · Mac Studio*
