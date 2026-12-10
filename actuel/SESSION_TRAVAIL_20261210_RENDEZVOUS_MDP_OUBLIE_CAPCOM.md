# Session de travail — 10/12/2026 (soir, suite)
## [RENDEZVOUS] Palier 1 — mot de passe oublié, CAPCOM dans RENDEZVOUS, patch animé

*Mac Maison · 19 h 52 → 23 h 20 · Plan V6.7 → V6.8 · Registre D409 → D412 · Carnet V122 → V123*

---

## Résumé

Session ouverte pour l'installation de CAPCOM V1 chez Antoine Paley : il l'avait déjà installée lui-même (D409, version à confirmer à son retour). On a basculé sur RENDEZVOUS, palier 1 : le « mot de passe oublié » est en service (D410), CAPCOM a reçu son patch animé (D411) et entre dans RENDEZVOUS, ouvert à COLUMBIA et GUMDROP (D412). Tout est en production et testé.

---

## Déroulé

### 1. Démarrage
- Mac Maison. `git pull` des cinq dépôts, tous à jour.
- Projet Claude : Plan V6.7 et Carnet V122 trouvés par leur contenu, pas de « Sync now ».
- Postes actifs : INFRASTRUCTURE, QUALITÉ, ADOPTION, MÉMOIRE, puis CODE, UX ET UI, SÉCURITÉ, STUDIO CREA ; NAVIGATION et MISSION CONTROL de garde.

### 2. CAPCOM V1 chez Antoine Paley (D409)
- Déjà installée et en service, de sa propre initiative. Antoine en vacances : vérification de la version (« À propos ») et de l'écran macOS après Remplacer à faire à son retour. Message prêt :
  « Hello Antoine, merci d'avoir installé CAPCOM ! Petit contrôle de 10 secondes : dans CAPCOM, menu CAPCOM > À propos, tu vois bien « V1.09.12.26 (1.0.0) » ? Et au premier lancement, macOS t'a redemandé « Ouvrir quand même », ou pas du tout ? »

### 3. RENDEZVOUS : mot de passe oublié (D410)
- Lecture du code : le serveur avait déjà le lien de 15 minutes à usage unique (D40) ; la porte d'entrée manquait depuis D43.
- Option A : le lien connecte puis impose un nouveau mot de passe (écran verrouillé existant).
- `rendezvous-proxy` : `97e2977` (obligation posée dans la même écriture que l'usage du lien), `3899336` (e-mail au tutoiement).
- `RENDEZVOUS` : `c6b0913` (style du bouton texte étendu au panneau, étagère `.connect-text-actions`), `abf2d5b` (vues lien et confirmation), `d71e277` (logique, codes RDV-102, 103, 406, 901), `267f0c8` (catalogue).
- Relecture SÉCURITÉ : pas de blocage, quatre risques résiduels acceptés (clé dans l'adresse et journaux Netlify ; temps de réponse ; limites en mémoire ; obligation imposée par l'écran).
- Test en production : 8 sur 8.

### 4. CAPCOM : patch animé (D411)
- Option B : le patch animé avant la fiche. Outil : Pika. Prompt sur le patron de CODEX, adapté (lettres posées sur la scène, opérateur immobile).
- Vidéo Pika non bouclée : dernière demi-seconde fondue dans la première (écart de boucle 9,7 → 1,0).
- Recette de mise au format reconstituée par mesure de `patch-codex` contre `ambiance-codex` (script ci-dessous).
- Déposé dans `RENDEZVOUS/assets` : `patch-capcom.mp4`, `patch-capcom.png`, `ambiance-capcom.mp4` (`2483635`). Fichier Pika brut retiré du dépôt `capcom`.

### 5. CAPCOM dans RENDEZVOUS (D412)
- Fiche du carrousel et de la console (`aac1d70`), textes validés par PRÉSIDENCE (argument du réseau d'ordre professionnel recomposé).
- Accès COLUMBIA et GUMDROP : serveur `fcde423` ; site `44bffa8` (tables, badge, cadrage 94, case du mode exception).
- Test en production : 6 sur 6. Profil de PRÉSIDENCE réenregistré.

---

## Décisions actées

- **D409** — CAPCOM V1 installée chez Antoine Paley, vérification à son retour.
- **D410** — RENDEZVOUS : « mot de passe oublié » en service, le lien impose un nouveau mot de passe ; quatre risques résiduels acceptés.
- **D411** — CAPCOM : patch animé produit (Pika, patron CODEX, boucle fondue, format de la flotte).
- **D412** — CAPCOM dans RENDEZVOUS, ouvert à COLUMBIA et GUMDROP.

---

## Livrables

| Élément | Où | État |
|---|---|---|
| Mot de passe oublié (serveur) | `rendezvous-proxy` `97e2977`, `3899336` | ✅ en ligne |
| Mot de passe oublié (site) | `RENDEZVOUS` `c6b0913`, `abf2d5b`, `d71e277`, `267f0c8` | ✅ en ligne |
| Patch animé CAPCOM | `RENDEZVOUS` `2483635` | ✅ en ligne |
| CAPCOM dans RENDEZVOUS | `RENDEZVOUS` `aac1d70`, `44bffa8` ; `rendezvous-proxy` `fcde423` | ✅ en ligne |
| Plan V6.8, Registre D409 → D412, ce récap | `tranquility-plan-directeur/actuel/` | 🟡 à pousser |
| Carnet V123 (+9) | `tranquility-carnet-pieges/actuel/` | 🟡 à pousser |
| Phrase du journal de bord (D368) | Google Drive de Martin | voir clôture |

---

## Pièges (Carnet V123, +9)

- **B1** : fonction déjà présente côté serveur ; test impossible en local (CORS) ; message du serveur trop affirmatif ; style limité à un écran et centrage sans parent flex ; accès d'une app inscrit à six endroits (dont la grille du mode exception) ; profils déjà validés qui ne reçoivent pas la nouvelle app.
- **A5** : Pika ne livre pas une vraie boucle ; recette d'asset non archivée.
- **B2** : installation faite sans nous, version à faire confirmer.

---

## Dettes et liste de polish

- RENDEZVOUS : retour arrière du navigateur qui ne remet pas le panneau de connexion à zéro ; focus clavier perdu après l'envoi du lien ; obligation de nouveau mot de passe à faire respecter aussi par le serveur ; libellés de `index.html` pas en majuscules.
- RENDEZVOUS : réenregistrer les fiches des profils COLUMBIA et GUMDROP déjà validés (geste de PRÉSIDENCE).
- RENDEZVOUS : hébergement du DMG de CAPCOM avec le hub niveau zéro (Mac Bureau).
- CAPCOM : patch animé dans l'écran d'ouverture, à la prochaine version (DMG au Mac Bureau) ; vérification chez Antoine Paley ; Mac Studio, D15 et D16.
- Recette des patches animés à verser dans `TRANQUILITY_CONSIGNES_PATCH_ANIME.md`.
- Question Flow toujours ouverte (Council).

---

## Recette de mise au format d'un patch animé (D411)

Entrée : la vidéo Pika carrée (960 px). Sortie : `patch-<app>.mp4`, 900 × 900, H.264 High, CRF 20, `faststart`, sans son. Étapes : boucle fondue sur 15 images, redimensionnement, décalage horizontal rouge −2 px et bleu +2 px, flou gaussien (sigma 2,6) qui monte du rayon R−100 au rayon R−8, fond noir au-delà de R+4 à R+18. **Le centre et le rayon du patch (`480, 479.5, 431` à 960 px pour CAPCOM) sont à remesurer pour chaque patch.** Image fixe de secours : le patch maître détouré en rond, 512 px, fond transparent.

```python
import cv2, numpy as np, subprocess, sys
src=sys.argv[1]; out=sys.argv[2]
W=960; N=900; XF=15  # crossfade frames
raw=subprocess.run(['ffmpeg','-v','error','-i',src,'-f','rawvideo','-pix_fmt','bgr24','-'],capture_output=True).stdout
fr=np.frombuffer(raw,np.uint8).reshape(-1,W,W,3)
n=len(fr)
# seamless loop: frames XF..n-1, with last XF frames crossfaded toward frames 0..XF-1
seq=[]
for i in range(XF,n):
    f=fr[i]
    k=i-(n-XF)
    if k>=0:
        a=(k+1)/(XF+1)
        f=cv2.addWeighted(f,1-a,fr[k],a,0)
    seq.append(f)
# geometry (measured): centre 480,479.5 r 431 at 960 -> at 900
s=N/W; cx,cy=480*s-0.5,479.5*s-0.5; R=431*s
yy,xx=np.mgrid[0:N,0:N].astype(np.float32); r=np.hypot(xx-cx,yy-cy)
def smooth(e0,e1,x):
    t=np.clip((x-e0)/(e1-e0),0,1); return t*t*(3-2*t)
wblur=smooth(R-100,R-8,r)[...,None]
mask=(1-smooth(R+4,R+18,r))[...,None]
M1=np.float32([[1,0,-2],[0,1,0]]); M2=np.float32([[1,0,2],[0,1,0]])
enc=subprocess.Popen(['ffmpeg','-v','error','-y','-f','rawvideo','-pix_fmt','bgr24','-s',f'{N}x{N}','-r','30','-i','-',
 '-c:v','libx264','-profile:v','high','-pix_fmt','yuv420p','-crf','20','-preset','slow','-movflags','+faststart','-an',out],stdin=subprocess.PIPE)
for f in seq:
    f=cv2.resize(f,(N,N),interpolation=cv2.INTER_AREA)
    b,g,rr=cv2.split(f)
    rr=cv2.warpAffine(rr,M1,(N,N),borderMode=cv2.BORDER_REPLICATE)
    b=cv2.warpAffine(b,M2,(N,N),borderMode=cv2.BORDER_REPLICATE)
    f=cv2.merge([b,g,rr])
    bl=cv2.GaussianBlur(f,(0,0),2.6)
    o=(f*(1-wblur)+bl*wblur)*mask
    enc.stdin.write(np.clip(o,0,255).astype(np.uint8).tobytes())
enc.stdin.close(); enc.wait()
print('frames',len(seq))
```

Usage : `python3 recette_patch_anime.py ENTREE.mp4 patch-<app>.mp4` (OpenCV et ffmpeg requis).

---

## Prompt de continuation

```
[RENDEZVOUS] Palier 1 — suite

Démarrage : sur quel Mac ? Puis git pull de RENDEZVOUS, rendezvous-proxy, capcom, tranquility-plan-directeur, tranquility-carnet-pieges, tranquility-rd et tranquility-core (chaque commande commence par cd ~/Documents/GitHub/<dépôt> &&). Lire le Plan V6.8 (sections 4.1 et 4.2) et le récap actuel/SESSION_TRAVAIL_20261210_RENDEZVOUS_MDP_OUBLIE_CAPCOM.md. Carnet V123 : chapitres B1 RENDEZVOUS et B2 CAPCOM. Vérifier par project_search sur une phrase du journal des versions (jamais sur le nom du fichier) que le projet a V6.8 et V123, sinon « Sync now ».

Fait le 10/12 (soir) : « mot de passe oublié » en service (D410, 8 tests sur 8) ; patch animé CAPCOM (D411) ; CAPCOM dans RENDEZVOUS, ouvert à COLUMBIA et GUMDROP (D412, 6 tests sur 6) ; CAPCOM V1 installée par Antoine Paley (D409, version à confirmer à son retour, message prêt dans le récap).

Selon le Mac :
- Mac Bureau : hébergement du DMG de CAPCOM avec le hub niveau zéro ; prochaine version de CAPCOM avec le patch animé dans l'écran d'ouverture (nouveaux DMG) ; séance SÉCURITÉ D211 possible.
- Mac Maison : R8 lot 5 (son) puis lot 6, ou assets (7 patches d'affectation D146, carte et patch READBACK D138) ; polish du mot de passe oublié.
- Mac Studio : CAPCOM V1, puis D15 et D16 (Companion, ATEM) dans la même session administrateur.

Geste de PRÉSIDENCE en attente : réenregistrer dans l'admin les fiches des profils COLUMBIA et GUMDROP déjà validés (pour qu'ils reçoivent CAPCOM).

Méthode : une étape à la fois, une question à la fois, pas de git depuis le shell de JARVIS, motifs zsh entre guillemets, la commande s'appelle toujours cursor ; avant de préparer une action humaine inscrite au Plan, demander où elle en est. Ouvrir une app dans RENDEZVOUS : six endroits (voir Carnet B1). Fichiers livrés ensemble juste avant les commandes de push.
Clôture : récap, Plan (une ligne au journal des versions), Registre, Carnet, phrase du journal de bord (D368), puis « Sync now » (D398).
```

---

*Session 10/12/2026 (soir, suite) · Tranquility Suite · RENDEZVOUS palier 1 · Mac Maison*
