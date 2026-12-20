# GUIDO — Fiche Produit
## Tranquility Suite · Cellule Vidéo L'Étudiant

---

## IDENTITÉ

| | |
|---|---|
| **Nom** | GUIDO |
| **Devise** | *RECTO CURSU · En droite ligne* |
| **Famille** | Web app — page unique sur GitHub Pages |
| **Statut** | V0 (D364) · en ligne, validée sur papier, pas encore utilisée en tournage |
| **Phase** | Gemini |
| **Version** | V0.18.12.26 (commit `8e487f4`, 19/12/2026) |
| **Repo GitHub** | `RealCoolclint/guido` (public) |
| **Adresse** | https://realcoolclint.github.io/guido/ |
| **Codes d'erreur** | Préfixe `GDO` · catalogue `docs/GUIDO_CODES.md` |
| **Utilisateurs** | Celui qui prépare le tournage (chargé de prod, réalisateur) · l'animateur ou la présentatrice, qui tient les fiches en plateau |
| **Rang dans la flotte** | 27e outil (D419) |

---

## LA PROMESSE

**Le conducteur entre. Les fiches sortent. Rien ne se perd en route.**

---

## L'AVANT

Talk en Studio A, interview multicam. L'animateur tient à la main des cartes postales 10 × 15 ; au dos, on a collé le conducteur, découpé en morceaux.

Pour y arriver, quelqu'un imprimait le Word, le réduisait à l'œil (55 % sur la dernière interview) pour que le texte tienne, puis découpait aux ciseaux et collait bout à bout. Une question coupée en deux entre deux cartes, une relance oubliée sur la table de découpe, une carte plus petite que les autres : on s'en apercevait en plateau, au moment de lire.

Félix avait fait les premiers essais pour automatiser tout ça. Il fallait aller au bout.

**GUIDO a été conçu pour que la fiche sorte prête à coller, à la bonne taille, avec tout le conducteur dessus, et qu'on puisse le vérifier d'un coup d'œil.**

---

## CE QU'ELLE FAIT

**Lire le conducteur tel qu'il est écrit** — on glisse un Word (.docx), un .txt ou un .md. GUIDO reconnaît les thèmes (le niveau de titre le plus haut du Word), les intertitres (niveaux inférieurs et lignes courtes en gras), les questions, les textes de lancement, les inserts et l'invité.

**Laisser la main avant d'imprimer** — le texte lu s'affiche dans une zone modifiable. Chaque correction met les fiches à jour aussitôt. Une petite convention, rappelée sous la zone, permet de forcer ce que GUIDO aurait mal deviné : `#` thème, `##` intertitre, `!` insert, `TITRE :` invité, `?` ou `=` pour forcer question ou texte.

**Écrire serré mais lisible** — texte en continu : un nouveau thème ne gâche plus une fiche, il est marqué par un trait épais et son titre, jamais laissé seul en bas d'une carte. Questions numérotées à 8 pt, contexte et lancements en italique à 7 pt, noir pur, en Lato. Sur le conducteur d'interview de référence : 5 fiches au lieu de 14.

**Prouver que rien ne manque** — à chaque mise à jour, GUIDO compte : « N lignes du script → M sur les fiches ». Si les deux chiffres ne collent pas, la preuve passe au rouge avec le code `GDO-503`. Une partie vide est repliée en intertitre au lieu de disparaître ; une ligne du Word qui ressemble à la convention est protégée au lieu d'être interprétée.

**Sortir à la taille réelle** — chaque fiche mesure 10 × 15 cm, jamais agrandie. Par défaut, 3 fiches par A4 (deux debout, une couchée), avec traits de coupe. En option : paysage, ou une fiche par A4. Si la marge choisie empêche d'en mettre trois, GUIDO passe à deux et le dit (`GDO-403`).

**Penser au scotch** — une bande vierge (6 mm par défaut, réglable de 5 à 20) laisse la place de fixer la fiche sur la carte, sur les quatre côtés ou seulement en haut et en bas, sans couvrir une ligne.

**Prévenir plutôt que laisser imprimer à l'aveugle** — un passage trop long pour une fiche est encadré en orange (`GDO-402`) ; un fichier illisible, vide ou d'un format inconnu s'annonce en clair, avec son code.

---

## SA PLACE DANS LA CHAÎNE

GUIDO vit la veille ou le matin du tournage, entre la rédaction du conducteur et le plateau. Il produit du papier, pas des fichiers à archiver.

```
  [Conducteur Word — rédaction / prod]
                 │
                 ▼
          ┌──────────────┐
          │    GUIDO     │  dans le navigateur, sur n'importe quel ordinateur
          └──────────────┘
                 │   impression A4, échelle 100 %
                 ▼
   [3 fiches 10 × 15 par A4, traits de coupe]
                 │   ciseaux · scotch
                 ▼
     [Cartes postales en main — plateau]
```

**Reçoit de :** la rédaction, sous forme de Word ou de texte.

**Passe le relais à :** l'animateur, sur papier. Pistes d'avenir, rien de décidé : un modèle de conducteur officiel qui sert aussi d'entrée à GUIDO (Loi 2), un voisinage avec CODEX (qui transforme déjà des scripts) et avec READBACK (prompteur, en pause).

---

## ARCHITECTURE

| Composant | Choix technique |
|---|---|
| **Forme** | Une seule page HTML · HTML / CSS / Vanilla JS |
| **Hébergement** | GitHub Pages (dépôt public) |
| **Lecture du Word** | JSZip 3.10.1 chargé depuis cdnjs, avec empreinte d'intégrité ; le .docx est ouvert dans le navigateur |
| **Données** | Aucun serveur, aucun envoi, aucune mémoire entre deux visites : le conducteur ne quitte jamais l'ordinateur |
| **Impression** | Impression du navigateur, page A4 sans marge, fiches à taille réelle ; PDF via « Enregistrer au format PDF » |
| **Interface** | `tranquility-core.css` de la Suite chargé en premier · Lato · politique de sécurité (CSP) ouverte à `realcoolclint.github.io` |
| **Détecteur de design** | Exceptions Impeccable versionnées dans `.impeccable/config.json` (D426) |
| **Version** | Source unique `window.APP_VERSION` · format `V0.JJ.MM.AA` jusqu'à la V1 |

**Trois décisions qui comptent :**

**Rien ne se perd, et ça se voit.** Un outil qui oublie une question en silence est pire que les ciseaux. GUIDO préfère afficher une fiche trop dense ou un compteur rouge plutôt que de lâcher une ligne. La preuve est sous les yeux à chaque mise à jour (D422).

**Taille réelle, toujours.** La fiche doit tomber pile sur la carte postale. Pas de mise à l'échelle, pas d'« ajuster à la page » : l'app le rappelle au moment d'imprimer (D420).

**Le conducteur reste chez lui.** Un conducteur d'interview contient des questions qu'on ne publie pas. Tout se passe dans le navigateur : rien n'est envoyé ni gardé, et aucun conducteur ni PDF généré n'entre jamais dans le dépôt (D420).

---

## EXCEPTIONS À LA CHARTE (actées)

| Exception | Pourquoi |
|---|---|
| **La fiche est blanche** | C'est un objet papier, pas un écran. L'aperçu montre des fiches blanches à texte noir pur (`#fff` / `#000`) sur l'interface sombre, comme elles sortiront de l'imprimante. Même logique que Manifest. Le reste de l'interface respecte le thème sombre et les variables de la charte. |
| **Les styles communs sont neutralisés dans la fiche** | `tranquility-core.css` impose une police, une taille et une couleur aux textes ; dans la fiche, ces réglages sont remis à zéro pour imprimer en Lato, noir, à la taille choisie (D425). |
| **Trois règles du détecteur Impeccable levées** | Lato, liseré gauche des toasts, contraste « écran sombre contre papier blanc » : la charte de la Suite prime, chaque exception est écrite avec sa raison (D426). |

---

## IDENTITÉ VISUELLE

| Élément | État |
|---|---|
| **Mission Patch** | ⏳ À faire — patch brodé GUIDO · RECTO CURSU, puis patch animé selon `TRANQUILITY_CONSIGNES_PATCH_ANIME.md`. L'en-tête affiche aujourd'hui le nom seul, sans patch |
| **Splash screen** | ⏳ À faire — forme à préciser pour une page web (pas d'app de bureau) |
| **Animation d'ouverture** | ⏳ À faire — entrée de l'interface en `var(--transition)` |

*Signalement D64 : l'app est fonctionnelle et en ligne sans aucun des trois éléments. C'est une dette consciente (D421), pas un oubli.*

---

## ÉTAT & ROADMAP

**Phase actuelle :** Gemini — V0
**Disponible pour l'équipe :** en ligne depuis le 17/12/2026 · test papier validé le 19/12 · premier usage en tournage à venir

**À bord (V0.18.12.26) :**
- Dépôt Word, .txt, .md, et zone de texte modifiable avec convention rappelée à l'écran
- Deux niveaux de titres, texte en continu, en-tête minimal (titre du document et « 03 / 09 »), pas de pied
- Questions 8 pt, contexte 7 pt, noir pur, Lato
- Preuve « N → M » et `GDO-503`
- Taille réelle, 3 fiches par A4 par défaut, paysage, 1 fiche par A4, traits de coupe
- Bande scotch 4 côtés ou haut et bas, 6 mm par défaut
- Codes `GDO` catalogués (401, 402, 403, 501, 502, 503, 601)

**Avant la V1 :**
- Identité visuelle complète (D64)
- Entrée dans RENDEZVOUS : carte, patch, affectations (à trancher par PRÉSIDENCE)
- Premier vrai usage au plateau avec Félix, et retours du terrain
- Modèle de conducteur officiel, pour que tous les conducteurs entrent dans GUIDO de la même façon (Loi 2)
- Polish : `###` dans la zone de texte ; deux toasts qui se recouvrent ; `GDO-403` non rejoué après un passage par « 1 fiche par A4 » ; README à remettre à jour (il décrit encore « un thème = une nouvelle fiche », d'avant D424)

**Au tiroir :**
- Mode « copie brute » (le texte tel quel, sans interprétation), gardé en secours (D422)

---

## GENÈSE

GUIDO est né d'un geste de plateau : des cartes postales, des ciseaux et de la colle. Félix avait lancé les premiers essais. Le 17 décembre 2026, en une demi-heure, l'idée est devenue une page web : un conducteur entre, des fiches 10 × 15 sortent, trois par feuille.

Le premier vrai test a été une douche froide. Sur un autre document, la moitié des lignes avaient disparu en silence. De là est venue la règle qui fonde l'app : rien ne se perd, et la preuve est affichée. Le lendemain, il a fallu resserrer : 14 fiches pour une interview, c'était trop. Au bout de quatre passes, GUIDO en sortait 5, lisibles à bout de bras. Le 19 décembre, elles ont été validées sur papier.

Son nom vient de Mission Control. Le GUIDO, *Guidance Officer*, est l'officier qui surveille la trajectoire et dit si le vaisseau est sur la bonne route. C'est ce que fait la fiche dans la main de l'animateur : elle le garde dans l'axe de l'émission, question après question. *Recto cursu*, en droite ligne.

---

*Fiche produit · GUIDO · V1.0 · Tranquility Suite · Cellule Vidéo L'Étudiant · 20 décembre 2026*
