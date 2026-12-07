# Note de concept : BLUEPRINT

*Statut : en réflexion · Créée le 07/12/2026 · Dossier `concepts/` du repo `tranquility-plan-directeur` · Cahier des charges d'origine, mot pour mot : `concepts/TRANQUILITY_BLUEPRINT_CAHIER_DES_CHARGES_ORIGINAL.md`*

## En clair

BLUEPRINT serait un outil pour dessiner un studio ou une régie avant de le
construire : la pièce à ses vraies dimensions, le mobilier, les caméras et
les lumières, les baies techniques (racks) avec leurs équipements, vus en
plan et en 3D. Il vérifierait ce qui rentre, ce qui chauffe, ce qui consomme
et ce qui se branche où, puis sortirait les plans et la liste de matériel à
acheter. Devise du projet : « Concevoir. Configurer. Construire. »

## Origine

Cahier des charges apporté par la PRÉSIDENCE le 07/12/2026, rédigé hors
session. Référence d'inspiration : le configurateur Rack Builder de Temple &
Spark (https://www.templeandspark.com/rack-builder). Rangé en note de concept
et non au labo SETI, qui ne reçoit que des outils externes (règle du Carnet
née avec D254).

## Ce que décrit le cahier des charges

- Trois dimensions d'égale importance : DESIGN (visualiser), ENGINEERING
  (vérifier les contraintes réelles), CONSTRUCTION (plans, nomenclatures).
- Cinq modules : SPACE (pièces), RACK (baies 19 pouces, unités U, faces avant
  et arrière, conflits), DESIGN (moteur 3D et plans 2D), ENGINEERING
  (électricité, connectique, câblage), LIBRARY (catalogue d'équipements).
- Un seul modèle de données pour la 2D et la 3D : ce qui change dans l'une se
  voit aussitôt dans l'autre. Système métrique, plus les unités rack.
- Une bibliothèque d'équipements à fiches structurées ; quand le fabricant ne
  fournit pas de modèle 3D, une forme simple générée à partir des dimensions.
- Une règle saine : distinguer données réelles, calculs et hypothèses, et ne
  jamais déclarer une installation « sûre » sur la seule foi d'une simulation.
- Cinq phases (CORE / SPACE, RACK, LIBRARY, ENGINEERING, EXPORT) et un premier
  MVP volontairement étroit : un projet, une pièce, sa vue 3D, son plan 2D,
  des objets à placer et orienter, leurs dimensions, sauvegarde.

## Lien avec la flotte (à lire avant toute suite)

- **MOCKUP (D255 → D257)** — recouvrement fort. Le « blueprint par couches »,
  la fiche installation et la couche électrique sont déjà au programme de
  MOCKUP. Mais la note MOCKUP précise : « Pas un simulateur d'éclairage : ni
  photométrie, ni rendu 3D. » BLUEPRINT rouvre la 3D : à trancher
  consciemment. Candidat à fusion : BLUEPRINT pourrait devenir la colonne
  vertébrale de MOCKUP, ou son module de conception.
- **PAYLOAD (D359)** — la bibliothèque d'équipements (LIBRARY) recouvre le
  parc matériel. Règle de D255 : on lit les données de PAYLOAD, on ne les
  recopie jamais (Loi 2).
- **Projet Simulation (D254)** — un studio virtuel en 3D a déjà été abandonné
  le 13/11/2026 (la Cellule sait éclairer). BLUEPRINT n'est pas un simulateur
  de lumière, mais il réintroduit la 3D : la différence doit être explicite.
- **Studio A** — un vrai cas d'usage possible (sécurisation et aménagement,
  régie, totem ATEM) ; à vérifier le moment venu.

## Signaux d'alarme à régler avant toute conception

1. **Interface lumineuse** : contraire à la Design Reference (thème sombre
   uniquement). L'esthétique « plan technique NASA » reste compatible avec un
   fond sombre.
2. **Pile technique** (React, TypeScript, Three.js, Tauri) : étrangère à la
   flotte (Electron, JavaScript simple). Un écart possible mais à assumer et
   décider (Loi 2), pas à subir.
3. **Périmètre** : cinq modules et un catalogue fabricants, soit des mois de
   travail ; contraire à la règle « une app sort en quelques semaines ». Seul
   le MVP de la section 10 du cahier est à l'échelle.
4. **Rack Builder** est un produit commercial : toute étude passera par la
   règle 10 du labo (autorisation d'analyse) ; observer le comportement,
   jamais copier code ni ressources.
5. **Test d'existence (D204)** : app, module de MOCKUP, ou évolution de
   MOCKUP ? À trancher en premier.

## Ce que BLUEPRINT n'est pas (proposition, à confirmer)

- Pas un logiciel de modélisation 3D généraliste (le cahier le dit lui-même).
- Pas un simulateur d'éclairage (D254).
- Pas un second inventaire (l'inventaire vit dans PAYLOAD).

## Questions ouvertes

- BLUEPRINT et MOCKUP : une seule app, deux apps amarrées, ou BLUEPRINT
  comme module de conception de MOCKUP ?
- La 3D est-elle un besoin réel de la Cellule, ou un plan 2D par couches
  suffit-il (ce que prévoyait MOCKUP) ?
- Les racks : la Cellule a-t-elle aujourd'hui des baies à concevoir, ou est-ce
  une anticipation (Studio A, régie, totem) ?
- Qui alimente la bibliothèque, et à partir de quoi (PAYLOAD, Monday,
  fiches fabricants) ?
- Usage à la Cellule seulement, ou outil diffusable hors de L'Étudiant
  (ambition « petite app qui a tout d'une grande ») ?
- Nom : BLUEPRINT est aujourd'hui le nom d'une fonction prévue dans MOCKUP ;
  garder le nom pour l'app, ou pour la fonction ?

## Dépendances

PAYLOAD (données du parc) · MOCKUP (recouvrement) · Design Reference et
tranquility-core.css · Catalogue des codes d'erreur · RENDEZVOUS
(distribution).

## Déclencheur et prochaine étape

Déclencheur : ouverture de MOCKUP, donc après le périmètre de PAYLOAD (D256),
ou un chantier d'aménagement réel (Studio A) qui ferait du besoin un cas
concret.
Prochaine étape : à la session de recadrage de MOCKUP, trancher le lien
BLUEPRINT / MOCKUP et la question de la 3D.

## Historique

- 2026-12-07 : création de la note à partir du cahier des charges apporté par
  la PRÉSIDENCE ; rangée en concept (et non au labo), candidat à fusion avec
  MOCKUP.
