# Patch animé — Consignes génériques
## Passage d'un patch statique validé à sa version animée

*Cellule Vidéo L'Étudiant · V1.0 du 4 septembre 2026 · **V1.1 du 20 décembre 2026***
*Complète `TRANQUILITY_SUITE_DESIGN_REFERENCE.md` §5. Applique D126 (ambiance d'une app web), D411 (mise au format de la flotte pour RENDEZVOUS) et D433 (Pika, méthode du « tableau vivant »).*

---

## Principe de base

On n'anime jamais un patch depuis zéro. On anime **le patch déjà validé**, tel quel : c'est un passage supplémentaire sur un design acté, pas une nouvelle génération. Si le patch fixe n'est pas encore verrouillé, on ne touche pas à sa version animée.

---

## L'outil : Pika

Pika est la plateforme d'animation des patches de la Suite (D411, D433). Image de départ : le patch maître de l'app (`PATCH_[App].png`). La méthode qui marche est celle du **tableau vivant** : on décrit le patch comme un cadre rigide sous la vitre d'un musée, et seule la scène à l'intérieur du liseré est vivante. Pika anime tout ce qu'on lui désigne comme sujet : il faut donc nommer explicitement tout ce qui ne bouge pas.

---

## Ce qui bouge

Uniquement l'ambiance de la scène : étoiles qui scintillent (jamais toutes en même temps), reflet ou lueur qui glisse lentement (visière, écran, faisceau), nuages ou nébuleuse qui dérivent, petits voyants qui clignotent un à un. Le choix dépend de la scène de chaque patch.

Le mouvement est **lent, continu, jamais saccadé** : aucun à-coup, aucune coupe, jamais de rebond élastique.

---

## Ce qui ne bouge jamais

- La forme du badge, sa position, son échelle, la caméra (ni zoom, ni panoramique, ni parallaxe)
- Le liseré brodé et le grain du tissu : un tissu ne respire pas
- Le nom de l'app et la devise latine : les lettres sont cousues par-dessus la scène, la lumière passe derrière elles, jamais à travers
- Le personnage principal et l'objet qui porte le sens du patch (ex. le carnet de GUIDO)

---

## Contrôles avant de ranger le fichier

1. **La boucle.** Pika ne livre jamais une vraie boucle, même quand on la demande. Mesurer l'écart entre la dernière et la première image et le comparer à l'écart moyen entre deux images voisines. S'il est nettement plus grand (8 à 10 fois pour CAPCOM et GUIDO), **fondre la dernière demi-seconde dans la première, image par image**. Le filtre `xfade` de ffmpeg laisse un décalage au raccord : ne pas l'utiliser.
2. **Ce qui doit rester fixe.** Liseré, lettres et fond autour du patch ne varient pas d'une image à l'autre, au bruit de compression près.
3. **Le format.** Carré, sans piste son, H.264 avec `+faststart`.

---

## Deux destinations, deux formats

| Destination | Format | Fichier | Décision |
|---|---|---|---|
| **L'app web elle-même** (ouverture Mercury) | Fond hors du patch **repeint en `#0a0f1e`** (couleur de la page, sinon un anneau noir apparaît autour du rond), boucle fermée, sans son, H.264 `+faststart` | `assets/ambiance-[app].mp4` dans le dépôt de l'app (jamais dans un sous-dossier `ambiances/`) | D126 |
| **RENDEZVOUS** (carte et carrousel) | Mise au format de la flotte : 900 × 900, décalage rouge et bleu de 2 px, flou montant vers le bord, **fond noir pur** ; partir du clip Pika en boucle **sur fond noir**, pas de la version repeinte | `patch-[app].mp4`, `patch-[app].png` (512 px) et `ambiance-[app].mp4` dans le dépôt RENDEZVOUS | D411 |

*Le script de mise au format de la flotte (D411) est encore dans le récap du 10/12/2026 : à verser ici (dette du Plan Directeur).*

---

## Prompt de référence (Pika) — à adapter pour chaque patch

Remplacer `[APP]`, `[DEVISE]` et la section « Animation Inside the Artwork Only ». Tout le reste se garde mot pour mot.

```
Animate this image as a living magical painting, like a portrait from Harry Potter.
The embroidered mission patch itself is NOT the animated subject.
The patch is a rigid frame that remains permanently fixed in space.
The outer gold embroidered border, the word "[APP]" arched across the top, the motto "[DEVISE]" arched across the bottom, the embroidery stitching, composition, scale, orientation and position must remain absolutely unchanged throughout the entire animation.
Imagine this patch is mounted behind glass in a museum display.
The viewer is watching a living scene trapped inside the embroidered artwork.
Only the illustrated scene inside the gold border is alive.
The patch itself never moves.

### Camera Rules
No camera movement. No zoom. No pan. No rotation. No tilt. No wobble. No drift. No parallax. No perspective shift. No focus changes. No movement of the border. No movement of the embroidery. No movement of the text.
The entire patch remains perfectly locked and static at all times.

### Lettering Rules
The gold embroidered letters "[APP]" and "[DEVISE]" sit on top of the scene, like thread stitched over the painting. They are never part of the animation.
They never move, glow, shimmer, blur, bend, change shape, change spelling or change color.
Light and stars pass behind the letters, never through them or over them.

### Animation Inside the Artwork Only
[Les éléments d'ambiance propres à ce patch, chacun en une phrase : ce qui bouge, comment, lentement.]
[Le personnage et l'objet principal : « stays perfectly still », en nommant chaque partie qui ne bouge pas.]
Everything moves slowly, quietly and naturally.

### Boundary Rules
The outer gold border acts as a hard physical boundary.
Nothing may cross, touch, deform, extend beyond, or affect the gold border or the lettering.
Every animated element remains fully contained inside the artwork.
The embroidery texture must remain intact.
The patch never behaves like a flexible object.
The background around the patch remains solid black, unchanged.

### Loop
The last frame matches the first frame exactly, for a seamless loop.
```

**Exemples validés :** CAPCOM (faisceau radio, écrans de régie, opérateur immobile, D411) ; GUIDO (reflet sur la visière, étoiles, Terre, lumière douce sur les pages du carnet, astronaute et carnet immobiles, D433).

---

*Consignes génériques — patch animé · V1.1 · Tranquility Suite · 20 décembre 2026*
*S'applique en complément de : Design Reference §5 · D126 · D411 · D433. La référence à la charte DA Google Flow de la V1.0 est retirée (Flow abandonné, D361).*
