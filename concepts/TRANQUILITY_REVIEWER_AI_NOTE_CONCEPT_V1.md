# REVIEWER AI
## Vision produit & cahier des charges technique
**Tranquility Suite — Document de cadrage R&D**

Version 1.0 — Décembre 2026  
Statut : Proposition d'évolution à étudier et développer progressivement.

---

# PARTIE 1 — VISION PRODUIT

## 1.1. Présentation de Reviewer aujourd'hui

Reviewer est une application de la Tranquility Suite destinée à la relecture et à la validation de projets vidéo.

Son fonctionnement repose sur une application HTML exécutée dans un navigateur, sans infrastructure serveur distante obligatoire.

L'utilisateur importe une vidéo par glisser-déposer. Reviewer propose ensuite un environnement de lecture et d'annotation comprenant :

- Lecture vidéo.
- Contrôle de lecture, pause, retour arrière et navigation.
- Contrôle de la vitesse de lecture.
- Navigation précise dans la vidéo.
- Création de notes de montage associées à des images.
- Association des notes à des timecodes.
- Export des observations et de leurs timecodes.
- Système d'overlays graphiques.
- Affichage des zones de sécurité.
- Repères visuels correspondant à la charte graphique de l'entreprise.

Le produit s'inspire de Frame.io dans sa logique de review, mais privilégie une approche autonome, locale, légère et sans dépendance à un serveur distant.

Reviewer répond aujourd'hui à une question :

**Comment permettre à plusieurs intervenants de formuler des retours précis et exploitables sur une vidéo ?**

La prochaine évolution doit lui permettre de répondre à une deuxième question :

**Comment aider les équipes à identifier automatiquement les problèmes d'une vidéo avant même sa validation humaine ?**

## 1.2. L'opportunité : passer de la review à l'intelligence audiovisuelle

La proposition consiste à faire évoluer Reviewer vers un assistant de contrôle qualité audiovisuel augmenté par l'intelligence artificielle.

Reviewer ne serait plus uniquement un lecteur vidéo enrichi d'un système de commentaires. Il deviendrait un outil capable de voir, d'écouter et d'analyser un contenu audiovisuel.

Cette évolution présente trois intérêts majeurs.

**1. Automatiser les contrôles répétitifs**

Une partie des retours de montage concerne des problèmes objectifs et récurrents :

- Logo absent ou mal positionné.
- Non-respect des zones de sécurité.
- Typographie non conforme.
- Couleurs hors charte.
- Sous-titres mal positionnés.
- Images noires.
- Problèmes audio.
- Erreurs techniques d'export.

Ces contrôles mobilisent du temps humain alors qu'une partie peut être automatisée.

**2. Améliorer la qualité des validations**

Un premier contrôle automatique permettrait d'identifier les anomalies avant la review humaine.

Le monteur pourrait corriger les problèmes évidents avant de transmettre sa vidéo. Le responsable de production pourrait se concentrer sur les choix éditoriaux, créatifs et qualitatifs.

**3. Introduire une véritable capacité d'analyse éditoriale**

L'IA pourrait également porter un regard critique sur le contenu :

- Cohérence entre le discours et les images.
- Répétitions visuelles.
- Rythme du montage.
- Longueur inhabituelle de certains plans.
- Hésitations et silences.
- Qualité de l'articulation entre les séquences.
- Lisibilité des informations.
- Cohérence générale de la réalisation.

Il ne s'agit pas de remplacer un réalisateur, un monteur ou un directeur artistique.

Il s'agit de disposer d'un premier regard complémentaire, systématique et documenté.

## 1.3. La philosophie du produit

Reviewer AI doit respecter cinq principes fondamentaux.

**Local first**

Les vidéos sont des contenus de production parfois confidentiels. Leur analyse ne doit pas nécessiter de transfert vers un service cloud.

Les traitements et modèles doivent fonctionner localement.

**Open source et gratuit**

Privilégier les technologies open source, gratuites et installables sans abonnement.

Éviter toute dépendance à une API commerciale payante.

**Modularité**

Les moteurs d'analyse doivent être indépendants du lecteur vidéo et de l'interface existante.

Ils doivent pouvoir évoluer sans imposer une réécriture de Reviewer.

**Assistance et non-substitution**

L'IA formule des observations, explique ses conclusions et propose des corrections.

L'humain reste décisionnaire.

Une suggestion esthétique ne doit jamais être présentée comme une infraction objective.

**Simplicité d'utilisation**

L'utilisateur ne doit pas avoir à comprendre les modèles IA, les dépendances Python ou les mécanismes de traitement.

Il ouvre Reviewer, importe une vidéo et clique sur « Lancer l'analyse ».

Le reste doit être transparent.

## 1.4. Les deux intelligences de Reviewer

L'architecture fonctionnelle repose sur deux moteurs complémentaires.

### MOTEUR A — QUALITY CONTROL

Un moteur de contrôle qualité déterministe, fondé sur des règles et des mesures.

Il doit pouvoir contrôler :

**Conformité graphique**
- Présence et positionnement du logo.
- Respect des zones de sécurité.
- Conformité des couleurs.
- Reconnaissance des typographies lorsque techniquement possible.
- Positionnement des titres et sous-titres.
- Respect des règles de composition.
- Détection des éléments graphiques non conformes.

**Conformité technique**
- Résolution.
- Fréquence d'image.
- Codec et conteneur.
- Images noires.
- Freezes.
- Défauts visuels détectables.
- Écrêtage audio.
- Niveau sonore et loudness.
- Silences anormaux.
- Défauts de synchronisation détectables.

Le moteur doit produire des observations vérifiables.

### MOTEUR B — AI REVIEW

Un moteur d'analyse audiovisuelle reposant sur des modèles d'intelligence artificielle locaux.

Il doit pouvoir :

**Voir**
- Comprendre le contenu des images.
- Identifier les sujets et les objets.
- Analyser les compositions.
- Comprendre les relations entre plans.
- Examiner la lisibilité des éléments graphiques.
- Identifier les incohérences visuelles potentielles.

**Écouter**
- Transcrire les dialogues.
- Identifier les silences et hésitations.
- Comprendre le contenu verbal.
- Identifier les événements sonores pertinents.
- Comparer le discours avec les images.

**Analyser**
- Repérer les répétitions.
- Signaler les ruptures de rythme.
- Identifier les séquences potentiellement trop longues.
- Relever les incohérences narratives.
- Formuler des recommandations argumentées.

Le moteur IA doit pouvoir distinguer les observations factuelles de ses interprétations.

## 1.5. Le résultat attendu : un rapport intelligent

Les deux moteurs alimentent un rapport unique.

Chaque observation doit comporter autant que possible :

- Une catégorie.
- Une description.
- Un timecode précis.
- Une référence à la frame ou à la plage temporelle.
- Une capture justificative.
- Une gravité.
- Un niveau de confiance.
- Une explication.
- Une recommandation.
- L'identification du moteur à l'origine de l'observation.

Les observations doivent être intégrées à la timeline existante.

Un clic sur un résultat doit positionner automatiquement le lecteur au timecode concerné.

L'utilisateur doit pouvoir transformer une observation en note de montage, la valider, l'ignorer ou la marquer comme fausse détection.

Le rapport doit pouvoir être exporté indépendamment du projet vidéo.

---

# PARTIE 2 — CAHIER DES CHARGES TECHNIQUE

## 2.1. Décisions d'architecture validées

Les choix suivants constituent le cadre de référence du développement.

| Élément | Décision |
|---|---|
| Application principale | Reviewer HTML existant |
| Interface IA | Intégrée à Reviewer |
| Moteur de traitement | Service local séparé |
| Langage moteur | Python |
| API locale | FastAPI |
| Machine initiale | MacBook Pro M1, 16 Go |
| Déclenchement | Manuel |
| Gestion de la charte | Profils configurables |
| Traitement | Local exclusivement |
| Modèles | Open source et gratuits |
| Cloud | Aucune dépendance |
| Réécriture du lecteur | Interdite sans justification et validation |

La priorité est de préserver le produit existant et de lui ajouter des capacités.

## 2.2. Architecture technique cible

L'application sera organisée en quatre couches.

### COUCHE 1 — REVIEWER UI

Conserver le socle HTML, CSS et JavaScript existant.

Ajouter progressivement :

- Panneau AI Review.
- Bouton de lancement d'analyse.
- Indicateur de progression.
- Tableau des observations.
- Filtres par catégorie et gravité.
- Marqueurs sur la timeline.
- Consultation des captures.
- Validation et rejet des observations.
- Export du rapport.

Le lecteur, les overlays et le système d'annotations existants doivent rester fonctionnels.

### COUCHE 2 — REVIEW ENGINE

Créer un moteur local en Python avec FastAPI.

Responsabilités :

- Initialisation et gestion des analyses.
- Gestion des tâches asynchrones.
- Extraction des ressources nécessaires.
- Orchestration des moteurs QC et AI.
- Gestion des profils.
- Gestion des modèles locaux.
- Consolidation des résultats.
- Communication avec Reviewer.

Le moteur doit exposer une API locale documentée.

Endpoints indicatifs :

- GET /health
- GET /capabilities
- POST /analysis
- GET /analysis/{id}
- POST /analysis/{id}/cancel
- GET /analysis/{id}/report
- GET /profiles
- GET /profiles/{id}

L'API devra utiliser une gestion propre des erreurs et des états d'analyse.

### COUCHE 3 — LES MOTEURS

Organiser deux modules indépendants.

**A. QC ENGINE**

Technologies candidates :

- FFmpeg : extraction, décodage et analyse audiovisuelle.
- OpenCV : analyse d'image.
- PySceneDetect : détection des changements de plans.
- Tesseract : reconnaissance de texte.
- Analyse audio avec FFmpeg et éventuellement Librosa.

**B. AI ENGINE**

Technologies candidates :

- Ollama : gestion des modèles locaux.
- whisper.cpp : transcription.
- Modèles vision locaux : compréhension des images.
- LLM local : synthèse et interprétation.
- Traitement séquentiel adapté à la mémoire disponible.

Les modèles exacts ne doivent pas être figés avant un benchmark réel sur le Mac M1.

### COUCHE 4 — LOCAL DATA

Organiser les données de travail :

- Profils de charte.
- Configuration des moteurs.
- Cache temporaire.
- Images extraites.
- Résultats d'analyse.
- Rapports.
- Métadonnées techniques.

Les fichiers vidéo originaux ne doivent jamais être modifiés.

Prévoir une politique de nettoyage du cache.

## 2.3. Organisation des dossiers proposée

À adapter à la structure réellement présente dans le dépôt :

```text
REVIEWER/
│
├── app/
│   ├── index.html
│   ├── css/
│   ├── js/
│   └── components/
│       ├── player/
│       ├── timeline/
│       ├── annotations/
│       ├── ai-review/
│       └── report/
│
├── engine/
│   ├── server/
│   ├── orchestrator/
│   ├── video/
│   ├── audio/
│   ├── qc/
│   ├── ai/
│   └── reporting/
│
├── profiles/
│   ├── default/
│   └── letudiant/
│
├── models/
├── cache/
├── config/
├── tests/
└── documentation/
```

Ne pas imposer cette arborescence si le dépôt possède déjà une organisation cohérente. L'objectif est de respecter l'existant.

## 2.4. Analyse audiovisuelle et gestion des timecodes

C'est un point critique.

Les analyses ne doivent pas reposer sur de simples conversions approximatives entre secondes et timecodes.

Le système doit préserver :

- La cadence de la vidéo.
- Le numéro de frame.
- Les timestamps de présentation (PTS).
- La base temporelle du flux.
- Les éventuelles variations de fréquence d'image.

Les observations doivent être rattachées à la véritable référence temporelle du média.

Il faut notamment traiter correctement les vidéos à fréquence d'image variable.

L'interface Reviewer devra convertir les références temporelles du rapport vers les positions exactes du lecteur.

## 2.5. Extraction intelligente des images

Ne pas transmettre toutes les frames à un modèle de vision.

Mettre en place une stratégie d'échantillonnage :

1. Détection des changements de plans.
2. Extraction d'une ou plusieurs frames représentatives par plan.
3. Détection des apparitions de textes et éléments graphiques.
4. Extraction complémentaire autour des événements pertinents.
5. Analyse ciblée des frames présentant des anomalies.

Les analyses doivent pouvoir retrouver le contexte temporel de chaque observation.

L'extraction doit être configurable en fonction de la durée et du type de vidéo.

## 2.6. Profils de charte graphique

Créer un système de profils JSON indépendants du code.

Chaque profil pourra définir :

- Nom et version.
- Résolutions de référence.
- Formats attendus.
- Zones de sécurité.
- Positionnement des logos.
- Dimensions et marges.
- Couleurs autorisées.
- Typographies autorisées.
- Règles de sous-titrage.
- Règles de titrage.
- Seuils audio.
- Seuils techniques.
- Règles activées ou désactivées.

Les profils doivent pouvoir évoluer sans intervention sur les moteurs.

Un profil L'Étudiant sera le premier profil de référence, mais il faudra attendre la collecte des véritables règles graphiques avant de prétendre à une conformité complète.

## 2.7. Format commun des observations

Définir un schéma de données partagé entre les deux moteurs.

Exemple :

```json
{
  "id": "finding_001",
  "engine": "qc",
  "category": "branding",
  "severity": "warning",
  "confidence": 0.96,
  "timecode": "00:00:18:12",
  "frame": 540,
  "description": "Logo hors zone de sécurité",
  "evidence": {
    "type": "image",
    "path": "cache/frame_540.jpg"
  },
  "recommendation": "Repositionner le logo",
  "validated": false,
  "status": "pending"
}
```

Prévoir les catégories suivantes :

- Technical.
- Branding.
- Image.
- Audio.
- Typography.
- Subtitles.
- Editing.
- Editorial.
- Other.

Distinguer impérativement :

- Erreur certaine.
- Non-conformité probable.
- Anomalie à vérifier.
- Suggestion éditoriale.

La confiance statistique et la gravité métier sont deux notions différentes. Elles doivent être conservées séparément.

## 2.8. Analyse des performances

La cible initiale est le MacBook Pro M1 avec 16 Go de mémoire.

Contraintes :

- Traitements séquentiels lorsque nécessaire.
- Pas de chargement simultané de plusieurs gros modèles.
- Gestion de la mémoire.
- Possibilité de suspendre ou annuler une analyse.
- Barre de progression.
- Gestion des fichiers temporaires.
- Analyse par lots.
- Réutilisation des extractions déjà calculées lorsque pertinent.

Prévoir un benchmark pour chaque modèle.

Mesurer :

- Temps de chargement.
- Mémoire consommée.
- Temps d'analyse par minute de vidéo.
- Qualité des détections.
- Qualité de transcription.
- Précision des timecodes.

Ne pas promettre de temps d'analyse avant les premiers tests.

## 2.9. Sécurité et confidentialité

L'application doit fonctionner localement.

Prévoir :

- Service limité à localhost.
- Contrôle des origines et des requêtes.
- Jeton de session entre l'interface et le moteur.
- Aucun accès entrant depuis le réseau local.
- Validation des chemins de fichiers.
- Protection contre les injections de commandes.
- Exécution contrôlée de FFmpeg.
- Aucun transfert de vidéo vers un fournisseur tiers.
- Documentation claire des éventuelles communications réseau des outils installés.

La présence d'Ollama ou d'un autre moteur local ne doit pas être considérée comme une garantie suffisante de confidentialité : il faut vérifier le fonctionnement réel de toute la chaîne.

---

# PARTIE 3 — PLAN DE DÉVELOPPEMENT

## PHASE 0 — AUDIT DE L'EXISTANT

Avant toute modification :

1. Lire intégralement le projet Reviewer.
2. Comprendre son architecture.
3. Identifier le lecteur vidéo.
4. Identifier la gestion des timecodes.
5. Identifier le système d'annotations.
6. Identifier les overlays.
7. Comprendre l'importation des vidéos.
8. Comprendre les exports.
9. Identifier les dépendances.
10. Documenter les risques de régression.

Livrable : un rapport d'audit et une proposition d'intégration adaptée à l'existant.

Aucune réécriture ne doit être entreprise avant cette étape.

## PHASE 1 — FOUNDATION

Objectif : établir la communication entre Reviewer et le moteur local.

Livrables :

- Service Python.
- API FastAPI.
- Démarrage et arrêt propres.
- Détection de disponibilité.
- Import de vidéo.
- Création d'une tâche d'analyse.
- Progression.
- Annulation.
- Gestion des erreurs.

Critère de validation : Reviewer peut communiquer avec son moteur local sans altérer ses fonctionnalités historiques.

## PHASE 2 — TECHNICAL QC

Objectif : réaliser les premiers contrôles objectifs.

Livrables :

- Analyse des métadonnées.
- Détection d'images noires.
- Détection de freezes.
- Analyse des niveaux sonores.
- Détection d'écrêtage.
- Analyse des silences.
- Rapport avec timecodes.

Critère de validation : les anomalies de test sont détectées et localisées correctement.

## PHASE 3 — VISUAL QC

Objectif : contrôler automatiquement les éléments graphiques.

Livrables :

- OCR.
- Détection des textes.
- Analyse des marges.
- Vérification des safe zones.
- Détection du logo.
- Contrôle des couleurs.
- Comparaison avec les profils de charte.

Critère de validation : les contrôles sont testés sur des vidéos conformes et volontairement non conformes.

## PHASE 4 — AI REVIEW

Objectif : permettre à Reviewer de comprendre et commenter le contenu audiovisuel.

Livrables :

- Transcription.
- Analyse des images.
- Analyse des séquences.
- Analyse de la cohérence audio/vidéo.
- Suggestions éditoriales.
- Détection des répétitions.
- Rapport argumenté.

Critère de validation : les observations sont contextualisées, justifiées et accompagnées d'un niveau de confiance.

## PHASE 5 — REPORTING & INTÉGRATION

Objectif : faire des résultats une véritable fonctionnalité de review.

Livrables :

- Rapport consolidé.
- Marqueurs sur timeline.
- Captures.
- Navigation vers les timecodes.
- Transformation d'observations en notes.
- Validation et rejet.
- Export.

Critère de validation : le rapport peut être utilisé dans un véritable workflow de production audiovisuelle.

---

# PARTIE 4 — INSTRUCTIONS À CLAUDE

Tu interviens comme architecte logiciel, ingénieur R&D et développeur principal du chantier Reviewer AI.

Tu dois comprendre que ce projet est une évolution d'une application existante de la Tranquility Suite, et non la création d'un nouveau produit indépendant.

## Ton comportement attendu

1. Commence par auditer l'existant.
2. Ne modifie aucun fichier avant d'avoir compris les dépendances.
3. Présente les points d'intégration possibles.
4. Identifie les difficultés techniques.
5. Vérifie la compatibilité des dépendances avec macOS Apple Silicon.
6. Privilégie les technologies gratuites et open source.
7. Teste les modèles sur la machine cible.
8. Évite les architectures inutilement complexes.
9. Préserve systématiquement les fonctionnalités existantes.
10. Documente les décisions techniques.

## Gestion de la R&D

Ne développe pas toutes les fonctionnalités en une seule fois.

Construis des étapes autonomes, testables et documentées.

Pour chaque étape :

- Définir le résultat attendu.
- Identifier les fichiers concernés.
- Évaluer les risques.
- Développer.
- Tester.
- Documenter.
- Valider avant de poursuivre.

Si une technologie proposée n'est pas adaptée, tu peux la remplacer, mais tu dois expliquer pourquoi et proposer une alternative gratuite.

Ne considère jamais une fonctionnalité comme terminée simplement parce que son interface existe : elle doit être opérationnelle et testée.

## Première mission

Ta première mission n'est PAS de coder.

Elle consiste à :

1. Auditer le Reviewer existant.
2. Produire un état des lieux technique.
3. Évaluer les possibilités d'intégration du moteur Python.
4. Vérifier les contraintes de fonctionnement sur Mac M1 16 Go.
5. Étudier les modèles locaux de vision et de langage disponibles.
6. Proposer un découpage réaliste des phases de développement.
7. Identifier les risques et les inconnues.
8. Présenter un plan d'action priorisé.

Attends une validation avant de commencer les modifications structurelles.

## Résultat final recherché

Reviewer doit devenir un assistant local de contrôle qualité audiovisuel capable de :

- Lire une vidéo.
- Voir ses images.
- Écouter son contenu sonore.
- Comprendre son discours.
- Vérifier sa conformité technique.
- Contrôler le respect d'une charte graphique.
- Identifier des anomalies éditoriales potentielles.
- Produire un rapport structuré.
- Associer chaque observation à un timecode précis.
- Transformer les observations validées en notes de montage.

Le tout dans l'interface Reviewer existante, sans abonnement, sans serveur distant et sans dépendance obligatoire au cloud.

**La finalité n'est pas de construire une IA qui donne son avis sur une vidéo. La finalité est de construire un véritable assistant de contrôle qualité audiovisuel, fiable sur les règles objectives et pertinent sur les appréciations éditoriales.**

---

**FIN DU DOCUMENT — REVIEWER AI / VISION & TECHNICAL SPECIFICATION**