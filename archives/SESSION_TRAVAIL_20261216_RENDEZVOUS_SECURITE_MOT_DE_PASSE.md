# Session de travail — 16 décembre 2026
## [RENDEZVOUS] Séance SÉCURITÉ, premier morceau : mot de passe temporaire et doublons

*Tranquility Suite · Mac Bureau · Martin + JARVIS*

*Versé aux archives le 19/12/2026 (clôture jamais faite le 16/12) : les décisions annoncées ici D419 → D421 portent en réalité les numéros **D428 → D430** (D419 → D427 ont été pris par GUIDO entre-temps).*

---

## Contexte
Point des chantiers au départ (Plan V6.12). Le passage au Mac Studio prévu l'après-midi n'a pas eu lieu (trop tard). Sur le Mac Bureau, choix de la session la plus courte : un morceau de la séance SÉCURITÉ (D211 → D286 → D333), le mot de passe temporaire devinable. En passant : question Reviewer (erreur `ERR_UPLOAD_FILE_CHANGED`), résolue par Martin.

## Ce qui a été fait

1. **Mot de passe temporaire aléatoire** — `rendezvous-proxy`, `netlify/functions/admin-update-profile.js`, commit `a2d9192`. Avant : initiale du prénom + nom (ex. `mPavloff`). Après : 12 caractères tirés par `crypto.randomInt`, alphabet sans caractères ambigus (sans 0, O, 1, I, L), format `XXXX-XXXX-XXXX`. Hachage bcrypt, e-mail et changement obligatoire inchangés. Vérifié en production : e-mail reçu au bon format.
2. **Bug trouvé pendant le test : doublons d'adresse.** L'inscription ne vérifiait pas si l'adresse existait déjà ; la connexion prend le premier profil trouvé → l'utilisateur ne peut plus se connecter, et n'importe qui pouvait créer un doublon de l'adresse d'un collègue.
3. **Refus des doublons** — `submit-inscription.js`, commit `66ae285` : refus (HTTP 409) si l'adresse a déjà un profil, tous statuts confondus, message « Cette adresse a déjà un profil. Connecte-toi, ou utilise MOT DE PASSE OUBLIÉ sur l'écran de connexion. (code RDV-417) ». Rien n'est écrit, l'admin n'est pas prévenu, l'adresse n'apparaît pas dans le journal.
4. **Ménage du registre** — `rendezvous-profiles-private`, commit `922bfb1` : retrait de deux profils de test (`p_1783433083203` CHANTIER 5, archivé ; `p_1797442898818` Test Sécurité, créé ce soir). Le registre passe de 3 à 1 profil.

## Constats
- **Le registre ne contenait que des profils de test** : aucun collègue n'a encore de profil RENDEZVOUS. Personne n'était exposé ; la consigne « réenregistrer les profils COLUMBIA et GUMDROP déjà validés » (Plan 4.2, D412) n'a plus d'objet.
- **Profil de l'adresse Gmail personnelle de PRÉSIDENCE** (`p_1783277438769`) : c'est le **profil de test officiel**, à garder (révise la dette B20 « nettoyer le profil de test »).
- L'angle mort « anciens profils au mot de passe devinable » est fermé : aucun profil actif concerné.
- Reviewer : `ERR_UPLOAD_FILE_CHANGED` = la vidéo déposée a changé sur le disque pendant la lecture (export pas fini, réexport sous le même nom, dossier synchronisé, disque débranché). Rien n'est envoyé en ligne : Reviewer lit le fichier local.

## Décisions (inscrites au Registre le 19/12 sous D428 → D430)
- **D428** — Mot de passe temporaire RENDEZVOUS : 12 caractères aléatoires `XXXX-XXXX-XXXX`, alphabet sans ambiguïtés (validé par PRÉSIDENCE).
- **D429** — Une adresse = un profil : inscription refusée en doublon, code RDV-417.
- **D430** — Le profil Gmail de PRÉSIDENCE reste le profil de test officiel ; B20 soldée autrement (deux vieux profils de test retirés).

## Reste à faire
- **Test du refus RDV-417 en production** : réinscription avec l'adresse du profil de test → message RDV-417 attendu, aucune demande dans l'admin.
- Catalogue `docs/RENDEZVOUS_CODES.md` (dépôt RENDEZVOUS) : ajouter RDV-417.
- Polish : l'e-mail d'identifiants ne contient **aucun lien** vers RENDEZVOUS (ajouter `https://realcoolclint.github.io/RENDEZVOUS/`, même fichier `admin-update-profile.js`).
- Polish Reviewer : message clair + code quand la vidéo change sur le disque (`ERR_UPLOAD_FILE_CHANGED`).
- Suite de la séance SÉCURITÉ (Mac Bureau) : lecture de BackUpFlow, fermeture de l'ancien registre `launcher-profiles`, renouvellement des clés du coffre, question au délégué à la protection des données.

## Pièges (versés au Carnet V129 le 19/12)
- `[MÉTHODE]` Une URL GitHub Pages donnée de mémoire peut être fausse : la casse compte (`/RENDEZVOUS/`, pas `/rendezvous/`).
- `[RENDEZVOUS]` Un registre sans contrôle d'unicité + une connexion par `find()` = le premier profil gagne en silence.

## Phrase du journal de bord (écrite le 19/12)
« Le portail de la Suite est mieux protégé : chaque nouveau compte reçoit désormais un mot de passe impossible à deviner, et une même adresse ne peut plus servir à deux comptes. »

*Session 16/12/2026 · RENDEZVOUS · Mac Bureau*
