# Session de travail — 21 et 23 décembre 2026
## [SUITE] Benchmark « 20 choses qui manquent à un site » : le lot « finitions web »

*Tranquility Suite · session de réflexion, sans code · Martin + JARVIS*
*Postes actifs : BENCHMARK · NAVIGATION · SÉCURITÉ · COM · MÉMOIRE*
*Plan Directeur V6.15 → V6.16 · Registre D434 → D435*

---

## Point de départ

Martin partage une capture d'une vidéo Instagram : « Ton site fait vite est faux. Il lui manque 20 choses » (page 404, appel à l'action en haut de page, titres et descriptions pour Google, image d'aperçu, icônes, `robots.txt`, plan du site, textes alternatifs, mobile, états de chargement et d'erreur, page de remerciement, confidentialité, conditions, bandeau cookies, mesure d'audience, adresse de contact… le 20e point est coupé sur la capture). Question : qu'en prendre pour la Suite ?

## Lecture de JARVIS

La liste vise un **site vitrine qui cherche des clients** : être trouvé, convertir, être en règle. La Suite est un ensemble d'**outils internes**, avec des apps web publiques sur GitHub Pages. On ne prend donc pas tout, et certains points sont à faire **à l'envers**.

| Verdict | Points de la liste |
|---|---|
| Déjà couverts | États de chargement et d'erreur (règle des messages lisibles et des codes), confirmation après inscription (RENDEZVOUS), icône d'onglet (patchs), mobile (accepté « fonctionnel mais précaire », chantier mobile premium plus tard) |
| **Retenus, lot « finitions web »** | Pages hors des moteurs de recherche (l'inverse d'un site vitrine), page 404 aux couleurs de la Suite, image d'aperçu Open Graph pour les liens collés dans Teams |
| Retenus pour le hub à 100 % (calendrier inchangé) | Bouton d'aide « qui appeler » dans chaque app, page courte « Vos données » (poste JURIDIQUE) |
| À garder en tête | Textes alternatifs des images : sujet d'accessibilité, à traiter avant l'ouverture à la Rédaction (Apollo) |
| Écartés | Appel à l'action, version mobile collante, titres et descriptions pour Google, plan du site, conditions d'utilisation |
| Pas maintenant | Mesure d'audience : mesurer l'activité de collègues et envoyer des données à un service tiers pose problème ; si un jour, compteur maison anonyme cadré par SÉCURITÉ. Sans traceur, pas de bandeau cookies |

## Décision actée

**D435 — Lot « finitions web » avant la V1 de RENDEZVOUS.**
- Contenu : (1) balise « noindex » dans chaque page, `robots.txt` seulement s'il peut vivre à la racine du domaine ; (2) page 404 aux couleurs de la Suite, avec code catalogué et retour à la console ; (3) image d'aperçu Open Graph avec le patch Tranquility.
- Méthode : d'abord dans `tranquility-web-template`, puis report app par app (Loi 2), dans la même passe que la révision du modèle Mercury commun (dette D434).
- Calendrier : **avant la V1** (choix de PRÉSIDENCE, le 21/12) ; ouvert **en tête de la prochaine session RENDEZVOUS** (recommandation de JARVIS acceptée le 23/12). Raisons : chantier sur plusieurs dépôts qui demande le rituel de démarrage complet ; ne pas le mêler au reste de la séance du 16/12 en cours sur RENDEZVOUS ; victoire rapide pour ouvrir la session ; aucune urgence tant que le lien n'est pas partagé publiquement.

## Points techniques à vérifier en ouvrant le lot

- **`robots.txt` :** les moteurs ne le lisent qu'à la racine du domaine (`realcoolclint.github.io/robots.txt`), jamais dans le dossier d'une app (`/RENDEZVOUS/robots.txt`). Il ne peut donc vivre que dans un dépôt de site utilisateur `RealCoolclint.github.io`, s'il existe. Sinon, la balise « noindex » dans chaque page fait seule le travail. À vérifier au démarrage (commande dans le prompt de continuation).
- **Page 404 :** GitHub Pages sert le `404.html` d'un dépôt d'app pour toute adresse manquante sous ce dépôt. Ses liens (CSS, patch, retour) doivent être en chemin absolu, car la page peut s'afficher à n'importe quelle profondeur d'adresse.
- **Image d'aperçu :** l'adresse de l'image doit être complète (`https://…`) ; Teams garde un aperçu en cache, à tester avec un lien jamais collé.
- **Charte :** la page 404 passe par `tranquility-core.css` en premier, la CSP de la Suite, le fond sombre, aucun emoji, les majuscules ; le code d'erreur suit la famille 1xx « liaison » (à confirmer contre `TRANQUILITY_CODES_ERREUR.md`).

## Livrables

| Fichier | Où | État |
|---|---|---|
| `TRANQUILITY_PLAN_DIRECTEUR_V6_16.md` | `tranquility-plan-directeur/actuel/` | 🟡 à pousser (V6.15 aux archives) |
| `TRANQUILITY_REGISTRE_DECISIONS.md` (D435) | `tranquility-plan-directeur/actuel/` | ✅ poussé en deux temps : le commit `1d24935` a envoyé par erreur un ancien Registre du 07/12 (D1 → D394, D395 → D434 effacées), restauré aussitôt avec la bonne version, retrouvée par son empreinte (voir pièges) |
| Ce récap | `tranquility-plan-directeur/actuel/` | 🟡 à pousser (récap du 20/12 aux archives) |
| Carnet de pièges | `tranquility-carnet-pieges` | ⚫ **dette** : dépôt privé, illisible depuis l'environnement de JARVIS ce jour ; les trois pièges ci-dessous sont à verser en V131 à la prochaine session |
| Phrase du journal de bord | Google Doc « 2026-12 · Décembre » | ✅ écrite par JARVIS (nouvelle section « Semaine du 21 décembre ») |

## Pièges à verser au Carnet V131

- `[WEB / GitHub Pages] Un robots.txt placé dans le dépôt d'une app (servie sous /NOM-APP/) n'est jamais lu par les moteurs, qui ne le cherchent qu'à la racine du domaine → pour sortir une app des moteurs, balise noindex dans chaque page ; robots.txt seulement dans un dépôt de site utilisateur (RealCoolclint.github.io) — découvert le 23/12/2026 (benchmark finitions web)`
- `[DOCUMENTS / Hazel] Récidive de la clôture V6.9 : un ancien TRANQUILITY_REGISTRE_DECISIONS.md traînait dans ~/Downloads/Markdowns/Tranquility files/ ; le nouveau a été rangé sous le nom TRANQUILITY_REGISTRE_DECISIONS-11.md et la commande de push a copié l'ancien, effaçant D395 → D434 en ligne → pour tout fichier de clôture, retrouver le fichier téléchargé par son empreinte (shasum -a 256, fournie par JARVIS) et non par son nom, et vérifier le titre et git diff --stat avant le commit ; à terme, vider les anciens fichiers de clôture du dossier Hazel — découvert le 23/12/2026`
- `[MÉTHODE / benchmark] Une liste de bonnes pratiques pensée pour des sites vitrines (être trouvé, convertir) se lit à l'envers pour des outils internes : certains points deviennent des risques (référencement, mesure d'audience) → avant d'adopter une liste venue d'ailleurs, trier chaque point en « déjà couvert / à prendre / à inverser / hors sujet » — découvert le 21/12/2026`

## Phrase du journal de bord

« 23/12 · Suite : petite séance de réflexion ; avant d'ouvrir le portail de la Suite à l'équipe, on lui ajoutera trois finitions : une page d'erreur soignée, un bel aperçu quand on partage le lien, et une protection contre l'apparition dans les résultats de Google. »

---

## Prompt de continuation

```
[RENDEZVOUS] Ouverture de session — lot « finitions web » (D435) en premier chantier

Contexte : récap SESSION_TRAVAIL_20261223_SUITE_FINITIONS_WEB.md (tranquility-plan-directeur/actuel/), Plan V6.16, Registre jusqu'à D435.
Le 21-23/12 : session de réflexion sans code. Lot « finitions web » placé avant la V1 de RENDEZVOUS et à ouvrir en tête de cette session :
1. Pages hors des moteurs de recherche : balise noindex dans chaque page ; robots.txt seulement s'il existe un dépôt RealCoolclint.github.io (le vérifier d'abord).
2. Page 404 aux couleurs de la Suite, code catalogué (famille 1xx à confirmer), retour à la console, liens en chemin absolu.
3. Image d'aperçu Open Graph avec le patch Tranquility (adresse complète), testée en collant un lien neuf dans Teams.
Ordre : tranquility-web-template d'abord, puis report app par app (RENDEZVOUS, CODEX, GUIDO, COVENANT…), dans la même passe que la révision du modèle Mercury commun (dette D434). Mini-plan à valider avant tout prompt Cursor.
Dette de clôture : verser au Carnet V131 les trois pièges du récap du 23/12.
Ensuite, reprendre le reste de la séance du 16/12 : test RDV-417 en production, ligne RDV-417 au catalogue, lien vers RENDEZVOUS dans l'e-mail d'identifiants.

Démarrage : sur quel Mac ? Puis git pull sur tranquility-plan-directeur, tranquility-web-template, RENDEZVOUS et rendezvous-proxy, et vérifier l'existence du dépôt de site utilisateur :
gh repo view RealCoolclint/RealCoolclint.github.io --json name,visibility
```

*Session 21 et 23/12/2026 · Suite · réflexion, sans code*
