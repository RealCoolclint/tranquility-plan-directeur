<!-- Cahier des charges d'origine de BLUEPRINT, apporté par la PRÉSIDENCE le 07/12/2026, conservé mot pour mot. Note de lecture : concepts/TRANQUILITY_BLUEPRINT_NOTE_CONCEPT_V1.md -->

# BLUEPRINT
## Cahier des charges initial — SETI / Tranquility Suite

**Nom officiel :** BLUEPRINT  
**Programme :** SETI  
**Écosystème :** Tranquility Suite  
**Nature :** Application de conception, de visualisation 3D et d'ingénierie des environnements audiovisuels.

### 1. VISION DU PROJET

BLUEPRINT est une application spécialisée dans la conception, l'aménagement et la documentation technique d'espaces de production audiovisuelle.

Le projet s'inspire notamment du configurateur Rack Builder de Temple & Spark, dont il faudra étudier le fonctionnement et les interactions pour comprendre les principes de conception et les reproduire indépendamment.

L'ambition est de développer un outil métier permettant de concevoir virtuellement un environnement audiovisuel complet, de vérifier sa faisabilité technique et de préparer sa réalisation physique.

BLUEPRINT ne doit pas être un logiciel de modélisation 3D généraliste. Il doit être un outil spécialisé, accessible et suffisamment précis pour être utilisé dans de véritables projets professionnels.

### 2. PHILOSOPHIE ET POSITIONNEMENT

Trois dimensions ont la même importance :

**DESIGN**
- Concevoir des espaces esthétiques.
- Visualiser les installations.
- Produire des rendus qualitatifs.
- Expérimenter différentes configurations.

**ENGINEERING**
- Respecter les dimensions réelles.
- Intégrer les caractéristiques des équipements.
- Vérifier les contraintes physiques et techniques.
- Anticiper les besoins électriques et les connexions.

**CONSTRUCTION**
- Préparer les installations.
- Produire des plans exploitables.
- Générer des nomenclatures.
- Documenter les équipements et les besoins matériels.

L'application doit permettre de passer d'une idée à un projet techniquement documenté.

### 3. PÉRIMÈTRE FONCTIONNEL

BLUEPRINT doit couvrir deux grands univers complémentaires.

#### A. CONCEPTION D'ESPACES (SPACE)

Création et aménagement d'environnements complets :

- Studios audiovisuels.
- Studios podcast.
- Plateaux d'interview.
- Studios de tournage.
- Régies vidéo.
- Espaces de montage.
- Espaces techniques.
- Bureaux de production.

Fonctionnalités :
- Création de pièces aux dimensions personnalisées.
- Définition des murs, portes et fenêtres.
- Gestion des sols et plafonds.
- Positionnement du mobilier.
- Ajout de structures et supports.
- Gestion des zones de circulation.
- Mesures et distances.
- Positionnement des caméras et éclairages.

#### B. CONFIGURATION TECHNIQUE (RACK)

Création et configuration d'installations techniques :

- Racks et baies 19 pouces.
- Baies de brassage.
- Racks audio et vidéo.
- Bureaux techniques.
- Supports d'équipements.
- Installations électriques.
- Configurations de régie.

Fonctionnalités :
- Gestion des unités rack (U).
- Gestion des dimensions et profondeurs.
- Ajout et suppression d'équipements.
- Visualisation des faces avant et arrière.
- Gestion des espaces de ventilation.
- Détection des conflits dimensionnels.
- Gestion des connexions et du câblage.

### 4. LES CINQ MODULES DE L'APPLICATION

**SPACE — Environnements**

Construction des pièces, gestion des dimensions et aménagement des espaces.

**RACK — Équipements**

Configuration des baies, racks, supports et équipements techniques.

**DESIGN — Visualisation**

Moteur 3D, plans 2D, matériaux, couleurs, caméras virtuelles et éclairage de visualisation.

**ENGINEERING — Ingénierie**

Gestion électrique, connectique, câblage, contraintes physiques et vérifications techniques.

**LIBRARY — Bibliothèque**

Catalogue central des équipements, fabricants, références, caractéristiques et modèles 3D.

### 5. BIBLIOTHÈQUE D'ÉQUIPEMENTS

La bibliothèque est un élément stratégique de BLUEPRINT.

Chaque équipement doit disposer d'une fiche structurée contenant :

- Fabricant.
- Référence commerciale.
- Catégorie.
- Dimensions physiques.
- Poids.
- Consommation électrique.
- Connectiques disponibles.
- Besoins d'installation.
- Documentation technique.
- Image de référence.
- Modèle 3D lorsqu'il existe.
- Prix indicatif facultatif.

Trois moyens d'ajouter des équipements :

1. Utiliser la bibliothèque intégrée.
2. Créer manuellement un équipement personnalisé.
3. Importer un modèle 3D externe.

Formats à étudier en priorité :
- GLB.
- GLTF.
- OBJ.

Lorsqu'aucun modèle 3D n'est disponible, BLUEPRINT doit pouvoir générer automatiquement une représentation géométrique simplifiée à partir des dimensions réelles.

Cette fonctionnalité est importante : l'application ne doit jamais dépendre de la disponibilité de modèles 3D fournis par les fabricants.

### 6. INGÉNIERIE ET CONTRAINTES TECHNIQUES

Les équipements doivent être considérés comme des objets intelligents et non comme de simples formes géométriques.

BLUEPRINT doit progressivement intégrer :

**Électricité**
- Puissance consommée.
- Tension et caractéristiques électriques disponibles.
- Répartition des équipements sur les circuits.
- Nombre de prises nécessaires.
- Gestion des alimentations.

**Connectique**
- HDMI.
- SDI.
- XLR.
- Ethernet.
- USB.
- Alimentation.
- Autres connectiques professionnelles.

**Installation**
- Dimensions et encombrement.
- Poids.
- Espaces de ventilation.
- Accessibilité.
- Distances et contraintes physiques.
- Gestion des câbles.

Les vérifications doivent distinguer les données réelles, les calculs et les hypothèses.

Ne jamais présenter une installation comme conforme ou sûre sur la seule base d'une simulation logicielle.

### 7. ARCHITECTURE TECHNIQUE ENVISAGÉE

Étudier en priorité les technologies open source suivantes :

| Fonction | Technologie |
|---|---|
| Interface | React |
| Langage | TypeScript |
| Moteur 3D | Three.js |
| Intégration 3D | React Three Fiber |
| Plans 2D | SVG |
| Gestion d'état | Zustand |
| Données | JSON |
| Stockage local | SQLite si nécessaire |
| Desktop | Tauri |

Cette architecture est une proposition initiale à valider après étude.

Principes fondamentaux :

- Architecture modulaire.
- Fonctionnement local-first.
- Pas de dépendance obligatoire au cloud.
- Pas d'abonnement.
- Pas de service payant indispensable.
- Compatibilité Mac.
- Données exportables.
- Projets sauvegardés localement.
- Code documenté et maintenable.

**Le modèle de données doit être unique pour la 2D et la 3D.**

Une modification dans un espace doit immédiatement se refléter dans l'autre représentation.

Utiliser le système métrique comme référence, avec prise en charge spécifique des unités rack.

### 8. INTERFACE ET DIRECTION ARTISTIQUE

La direction artistique doit être cohérente avec l'identité de Tranquility Suite.

Références :
- NASA.
- Programme Apollo.
- Ingénierie aérospatiale des années 1960-1970.
- Plans techniques historiques.
- Stations de contrôle.
- Documentation d'ingénierie.
- Design industriel et suisse.

L'application doit évoquer un véritable outil d'ingénierie spatiale classique, sans tomber dans une esthétique de science-fiction.

Principes visuels :
- Interface lumineuse.
- Sobriété.
- Typographie technique et lisible.
- Grilles et repères de mesure.
- Hiérarchie fonctionnelle.
- Couleurs inspirées des documents techniques NASA.
- Visualisation 3D au premier plan.

Éviter les interfaces surchargées, les effets décoratifs et les codes graphiques des jeux vidéo.

### 9. DÉVELOPPEMENT PAR PHASES

Le développement doit être progressif et chaque phase doit produire une application fonctionnelle.

**PHASE 1 — CORE / SPACE**

Développer le moteur de conception :

- Création d'un projet.
- Création d'une pièce.
- Dimensions personnalisées.
- Visualisation 3D.
- Plan 2D synchronisé.
- Ajout d'objets.
- Déplacement et rotation.
- Consultation des dimensions.
- Sauvegarde et réouverture des projets.

C'est le premier MVP à réaliser.

**PHASE 2 — RACK**

Développer le configurateur de racks :

- Création de racks.
- Gestion des unités U.
- Ajout d'équipements.
- Gestion des dimensions.
- Vues avant et arrière.
- Contraintes d'installation.
- Détection des conflits.

**PHASE 3 — LIBRARY**

Développer la bibliothèque :

- Catalogue d'équipements.
- Fiches techniques.
- Création personnalisée.
- Import de modèles 3D.
- Génération de représentations simplifiées.
- Organisation par catégories et fabricants.

**PHASE 4 — ENGINEERING**

Développer les fonctionnalités techniques :

- Électricité.
- Connexions.
- Câblage.
- Contraintes physiques.
- Vérifications techniques.
- Documentation des installations.

**PHASE 5 — EXPORT**

Développer les fonctions de restitution :

- Plans PDF.
- Plans 2D.
- Rendus 3D.
- Nomenclatures.
- Listes d'équipements.
- Listes d'achats.
- Dossiers techniques.

### 10. PÉRIMÈTRE STRICT DU PREMIER MVP

Ne pas essayer de tout développer immédiatement.

Le premier MVP doit simplement permettre :

1. Créer un projet.
2. Créer une pièce avec ses dimensions réelles.
3. Visualiser cette pièce en 3D.
4. Consulter son plan 2D.
5. Ajouter des objets depuis une bibliothèque.
6. Déplacer et orienter ces objets.
7. Consulter leurs dimensions.
8. Sauvegarder et rouvrir le projet.

La qualité du moteur de conception est prioritaire sur la quantité de fonctionnalités.

### 11. MISSION INITIALE POUR CLAUDE

Avant de commencer le développement, réaliser une étude préalable.

**A. Rétro-ingénierie fonctionnelle**

Analyser le configurateur :

https://www.templeandspark.com/rack-builder

Identifier :
- Les fonctionnalités accessibles.
- Les interactions utilisateur.
- La logique de configuration.
- Les contraintes dimensionnelles.
- Les représentations graphiques.
- Le comportement du configurateur.
- Les principes transposables à BLUEPRINT.

L'objectif est de comprendre le produit et de développer une implémentation indépendante, sans copier son code ou ses ressources propriétaires.

**B. Étude technique**

Évaluer :
- Les solutions 3D open source.
- Les moteurs de plans 2D.
- Les bibliothèques de modèles 3D.
- Les formats d'importation.
- Les solutions de stockage local.
- Les possibilités de rendu.
- Les performances sur Mac.

**C. Architecture**

Présenter :
- Architecture générale.
- Organisation des dossiers.
- Modèle de données.
- Gestion des objets.
- Synchronisation 2D/3D.
- Gestion des équipements.
- Stratégie de sauvegarde.
- Choix technologiques définitifs.

**D. Plan de développement**

Présenter les étapes de développement, les livrables et les critères de validation.

Ne pas commencer le développement complet avant validation de l'architecture.

### 12. CRITÈRES DE RÉUSSITE

BLUEPRINT doit devenir :

- Une application autonome.
- Gratuite et open source autant que possible.
- Utilisable localement sur Mac.
- Simple à prendre en main.
- Précise dans ses dimensions.
- Qualitative dans ses rendus.
- Évolutive dans son architecture.
- Adaptée aux environnements professionnels audiovisuels.
- Intégrable à Tranquility Suite.

**AMBITION FINALE**

BLUEPRINT doit permettre de concevoir virtuellement un studio ou une installation audiovisuelle complète, de visualiser son apparence, de vérifier ses contraintes et de préparer sa construction réelle.

Concevoir. Configurer. Construire.