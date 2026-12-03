# HANDSHAKE — Note de concept

*Tranquility Suite · Cellule Vidéo · 3 décembre 2026*
*Statut : V0 prototype en ligne (né d'un dépannage express le matin du 03/12/2026) · Préfixe d'erreur proposé : `HSK` · Devise latine : à définir*

---

## En une phrase

HANDSHAKE relie un iPhone et un iPad : l'iPhone filme, l'iPad affiche l'image en direct, sans FaceTime, sans WhatsApp, sans câble.

## Le nom

Apollo-Soyouz, juillet 1975 : deux vaisseaux de deux mondes s'amarrent et les équipages se serrent la main en orbite. C'est aussi le mot technique qui désigne deux appareils qui se reconnaissent avant d'échanger. Dans HANDSHAKE, l'iPhone et l'iPad « se serrent la main » grâce à un code à 4 chiffres, puis l'image passe de l'un à l'autre.

Nom choisi par la PRÉSIDENCE le 03/12/2026, dans la famille « deux engins reliés » (TETHER, AGENA, UMBILICAL, STATIONKEEPING, PROBE, TUNNEL, DOCKING étaient aussi en lice ; DOCKING écarté pour sa proximité avec RENDEZVOUS).

## Le besoin

Un besoin de tournage immédiat : voir sur un iPad ce que filme un iPhone (retour image, cadrage à distance, contrôle par une autre personne), sans application grand public et sans compte personnel. Le besoin est né sur le terrain, pas d'une spécification.

## Ce que fait la V0

- **Une seule page web**, ouverte sur les deux appareils : `https://realcoolclint.github.io/retour-video/`
- **iPad = ÉCRAN** : affiche un code à 4 chiffres, puis l'image en plein écran avec la mention EN DIRECT. Le code reste le même d'une fois à l'autre.
- **iPhone = CAMÉRA** : caméra arrière par défaut (bascule possible), saisie du code, bouton DIFFUSER. Le dernier code est retenu.
- **Accès direct** par adresse ou QR code : `?role=ecran` pour l'iPad, `?role=camera` pour l'iPhone.
- **Image seule, sans son** (choix volontaire : pas de larsen sur le plateau).
- Les écrans sont maintenus éveillés pendant l'usage.
- Messages d'état en français simple (attente, connexion, liaison instable, liaison perdue, caméra refusée, code introuvable).

## Comment ça marche (en clair)

Un petit service gratuit et public (PeerJS) sert seulement à présenter les deux appareils l'un à l'autre. Ensuite, l'image passe directement de l'iPhone à l'iPad (technologie WebRTC, celle des visioconférences), sans transiter par un serveur. Il faut un accès à internet pour la mise en relation ; si les deux appareils sont sur le même Wi-Fi, l'image reste en local.

Technique : un fichier `index.html` unique, PeerJS 1.5.4 chargé depuis unpkg, hébergé sur GitHub Pages (repo public `RealCoolclint/retour-video`), https obligatoire pour l'accès à la caméra sur iPhone.

## Dettes connues de la V0 (assumées, pas oubliées)

1. **Nom technique** : le repo, l'adresse et le titre de la page s'appellent encore « retour-video » / « RETOUR VIDEO ».
2. **Design Reference non appliquée** : pas d'import de `tranquility-core.css`, couleurs locales en dur, police non chargée, pas de CSP. Respectés : thème sombre, zéro emoji, majuscules.
3. **Codes d'erreur** : messages clairs mais sans code `HSK-xxx`, pas de catalogue `docs/HANDSHAKE_CODES.md`.
4. **Dépendance externe** : le service public de mise en relation PeerJS (gratuit, sans garantie). À inscrire dans l'inventaire des services tiers, ou à remplacer par une solution maîtrisée.
5. **Pas de code d'accès** : quiconque connaît l'adresse et le code à 4 chiffres pourrait se connecter à l'écran. Acceptable pour un test, à revoir avant un usage régulier (SÉCURITÉ).
6. **Testée sur le terrain par Martin** le 03/12/2026 ; pas encore de recette formelle (latence, autonomie, Wi-Fi d'entreprise).

## Identité visuelle (checklist obligatoire)

- [ ] Mission Patch
- [ ] Splash screen
- [ ] Animation d'ouverture
- [ ] Devise latine

## Questions ouvertes (une à la fois, à instruire)

- Sur le plateau, les deux appareils ont-ils toujours accès à internet (même Wi-Fi) ?
- Usage cible : retour cadreur, contrôle à distance par le réalisateur, retour talent, autre ?
- Un iPhone vers plusieurs iPad, ou plusieurs iPhone vers un iPad (multicam) ?
- Place dans la Suite : app autonome, ou module que d'autres apps réutilisent ?

## Liens avec la flotte

- **READBACK** (en pause jusqu'à fin février 2027) a un besoin sans fil et multi-écran : la brique de liaison directe de HANDSHAKE pourrait lui servir. Simple observation, rien n'est décidé.
- **CAPCOM** (réseau d'ordre) : même famille d'usage, celle de la liaison en temps réel sur le tournage. Une convergence audio et image est à étudier plus tard, sans engagement.
- **RENDEZVOUS** : accès et distribution le jour où HANDSHAKE passera en V1.

---

*Note de concept HANDSHAKE · V0 · 03/12/2026 · à ranger dans `concepts/` du repo `tranquility-plan-directeur`*
