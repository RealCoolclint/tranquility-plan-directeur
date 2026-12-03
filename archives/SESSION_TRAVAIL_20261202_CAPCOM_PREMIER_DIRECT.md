# SESSION DE TRAVAIL — 02/12/2026 — [CAPCOM] Premier direct et débrief

*Tranquility Suite · Cellule Vidéo L'Étudiant · session cloud reliée au Mac Bureau (passage par le Mac du studio) · vers 9 h 30 → 15 h*
*Plan Directeur V5.167 → V5.168 · Carnet de pièges V107 → V108 · Décision D377 · CAPCOM `378ea27` (inchangé)*

---

## 1. Objet de la session

PRÉSIDENCE demande le prochain chantier prioritaire. Réponse : le premier direct de CAPCOM, le jour même à 11 h 30 (D357). La session couvre la mise à niveau du contexte, le direct, puis le débrief à chaud.

**Postes actifs :** NAVIGATION · MISSION CONTROL · TERRAIN · QUALITÉ · MÉMOIRE. SETI : aucun signal.

## 2. Démarrage — un faux départ

- JARVIS répond d'abord à partir du récap du 28/11 et de la mémoire, et demande si la bêta Electron a été construite. PRÉSIDENCE corrige : la réponse était écrite (Carnet V107, puis Plan V5.167). Règle rappelée : **le Plan Directeur à jour est la première lecture de toute session**.
- Lecture du Plan V5.167 et des récaps du 30/11 et du 01/12 directement dans le dépôt (Mac Bureau, en retard de 11 versions) ; `git pull` du Plan puis du Carnet par Martin.
- Le `git fetch` lancé depuis le shell de JARVIS a laissé deux fichiers de verrou dans `.git` (suppression interdite depuis ce shell) : renommés, puis supprimés par Martin.

## 3. Le direct

Talk YouTube Rédaction, Studio A, 11 h 30. Régie sur le Mac d'Antoine Paley (DMG arm64), deux voix (Antoine Paley, Antoine Vassas), six iPhone à l'écoute. **Aucun incident, aucun code CPC, pas de bascule WhatsApp.**

## 4. Débrief à chaud (doc « CAPCOM BÊTA — Direct du 2 décembre », feuille remplie point par point)

| Personne | Ce qui a marché | Ce qui a gêné | À garder / à jeter |
|---|---|---|---|
| Antoine Paley (régie technique) | Tout | Rien côté régie | Tout garder |
| Antoine Vassas (régie édito) | Partage du Mac et du micro : relais à la parole comme d'habitude en régie | Rien | Une seule régie à deux voix suffit |
| Clémentine (canal 2) | Tout | Téléphone partagé avec Martin | Tout garder ; idée : répondre à la voix depuis le plateau, hors antenne |
| Martin (réalisateur) | Écoute sans problème | Téléphone partagé, sur le canal 2 : pas d'ordres du canal 1 | Tout garder ; idée : écoute RÉALISATION (canaux 1 et 2) |
| Maëlle, Charlyne, Thomas (caméras) | Tout | Rien | Tout garder |

**Trois questions :** on refait avec CAPCOM : **oui** · ce qui manquait : un téléphone et un écouteur par personne, une écoute RÉALISATION · en trop : **rien**.

## 5. Décision

| N° | Décision | Détail |
|---|---|---|
| **D377** | **CAPCOM : premier direct réussi, débrief du 02/12** | Zéro incident. Une seule régie à deux voix suffit : cible multi-régie (D275) à réexaminer. Un téléphone et un écouteur par personne dès le prochain direct. Deux idées à trier au bilan : écoute RÉALISATION ; réponse à la voix depuis le plateau (touche au son à sens unique, D214). Bilan maintenu jeudi 03 ou vendredi 04/12 |

## 6. Livrables

| Élément | Dépôt | État |
|---|---|---|
| Feuille de débrief remplie | doc Claude du direct | ✅ |
| `actuel/TRANQUILITY_PLAN_DIRECTEUR_V5_168.md` (V5.167 vers `archives/`) | tranquility-plan-directeur | 🟡 à pousser |
| `actuel/SESSION_TRAVAIL_20261202_CAPCOM_PREMIER_DIRECT.md` (récap vitrine du 01/12 vers `archives/`) | tranquility-plan-directeur | 🟡 à pousser |
| `actuel/CARNET_PIEGES_V108.md` | tranquility-carnet-pieges | 🟡 à écrire et pousser |
| Journal de bord, entrée du 02/12 | Google Drive perso | 🟡 |

## 7. Pièges (Carnet V108)

Les deux pièges de méthode du 01/12 (métaphore prise au pied de la lettre ; concevoir pour le créateur au lieu du public), plus trois de cette session :
1. **Démarrage sans le Plan à jour** : réponse tirée d'un vieux récap et de la mémoire ; le Plan dans le dépôt (`actuel/`) se lit en premier, les ressources du projet Claude sont en retard.
2. **Git depuis le shell distant** : `git fetch` y laisse des verrous que ce shell ne peut pas effacer ; lire avec `git show origin/main:…` ou laisser Martin lancer Git.
3. **Machine reliée et accès aux dossiers** : la session peut être reliée à une autre machine que celle de Martin (Mac du studio) ; vérifier le nom de l'appareil avant d'écrire. Un refus d'accès bloque toute nouvelle demande dans la conversation : passer par « Add folder ».

## 8. Prochaines étapes

1. **Jeudi 03/12, 15 h** : direct Futurness en Studio A avec CAPCOM ; un téléphone et un écouteur par personne.
2. **Jeudi 03 ou vendredi 04/12 : [CAPCOM] bilan** (prompt ci-dessous).
3. **[VITRINE]** carte du parcours (prompt du récap du 01/12, `archives/SESSION_TRAVAIL_20261201_VITRINE_CONCEPTION.md`).

**Journal de bord (D368), entrée du jour :** *02/12 · CAPCOM : premier essai en direct réussi au talk de la Rédaction, sans aucun incident ; l'équipe veut le garder pour les prochains directs.*

---

## Prompt de continuation

```
[CAPCOM] Bilan du premier direct — liste de polish et route vers une version stable

Contexte : direct du 02/12 réussi (D377) : aucun incident, pas de bascule WhatsApp, tout à garder. Récap SESSION_TRAVAIL_20261202_CAPCOM_PREMIER_DIRECT.md (tranquility-plan-directeur) ; Plan V5.168 ; Carnet V108 ; feuille de débrief dans le doc Claude « CAPCOM BÊTA — Direct du 2 décembre ». capcom sur 378ea27 (bêta V2.30.11.26, gelée, D371).

Méthode : demander d'abord le Mac ; Martin lance le git pull de capcom et du Plan (pas de Git depuis le shell distant) ; lire le Plan V5.168 en premier ; une étape à la fois.
Ordre : (1) retour du direct Futurness du 03/12 s'il a eu lieu ; (2) trier les idées du débrief : écoute RÉALISATION (canaux 1 et 2), réponse à la voix depuis le plateau (touche à D214), sort de la cible multi-régie (D275) ; (3) liste de polish ordonnée, étiquette de version en tête ; (4) décision sur la route vers une version stable et sur la distribution (RENDEZVOUS, autres Macs de régie).
Clôture : récap, Plan, Carnet, phrase du journal de bord (D368).
```

---

*Récap · Tranquility Suite · CAPCOM · 2 décembre 2026 · Mac Bureau*
