# Journal des modifications du site AS2C

Chaque entrée : date, demande, fichiers modifiés, sauvegarde, fichiers à envoyer sur OVH.
Les heures des sauvegardes sont en heure UTC (heure française moins 2 h en été, moins 1 h en hiver).

---

## 07/12/2026 — Bandeau cookies activé (accord de Sébastien)
- Demande : mettre en place le bandeau cookies, sobre. Google Analytics ne se charge plus qu'après « Accepter » (conforme CNIL).
- Fichiers du site modifiés : `www/assets/js/main.js` (`DEMANDER_ACCORD = true`, texte du bandeau raccourci), `www/assets/css/style.css` (bandeau en fine barre en bas de page), `www/politique-confidentialite.html` (paragraphe cookies), lien « Cookies » du pied de page de nouveau visible ; versions `style.css?v=7` et `main.js?v=9` dans les 187 pages.

## 04/12/2026 — Google Analytics actif sans bandeau cookies
- Demande : retirer le bandeau cookies pour l'instant tout en gardant les statistiques (choix de Nico, en attendant l'avis de Sébastien ; non conforme CNIL).
- `www/assets/js/main.js` : `GA_ID = G-8H3BT4S537`, `DEMANDER_ACCORD = false` (repasser à `true` remet le bandeau). Lien « Cookies » du pied de page masqué.
- `www/politique-confidentialite.html` : paragraphe cookies adapté (mesure d'audience, comment s'y opposer).
- Version passée à `main.js?v=8` dans les 187 pages.

## 04/12/2026 — Google Analytics et bandeau cookies mis en pause
- Demande : retirer le bandeau cookies pour l'instant.
- Sans bandeau, Analytics ne peut pas être chargé de façon conforme (CNIL) : il est donc en pause. Pour le réactiver, remettre `G-8H3BT4S537` dans `GA_ID` (`www/assets/js/main.js`) et augmenter `main.js?v=`.
- Fichiers du site modifiés : `www/assets/js/main.js`, version passée à `main.js?v=7` dans les 187 pages.

## 04/12/2026 — Activation de Google Analytics (ID G-8H3BT4S537)
- Demande : activer la mesure d'audience pour Léa (référencement).
- Fichiers du site modifiés : `www/assets/js/main.js` (identifiant GA4 renseigné : le bandeau cookies s'affiche), version passée à `main.js?v=6` dans les 187 pages.

## 04/12/2026 — Mesure d'audience Google Analytics avec bandeau cookies (préparé, pas encore en ligne)
- Demande : donner à Léa (référencement) l'accès aux statistiques du site.
- Google Analytics 4 se charge uniquement si le visiteur clique « Accepter » sur un bandeau (règles CNIL). Tant que l'identifiant `G-…` n'est pas renseigné dans `main.js` (`GA_ID`), rien ne s'affiche.
- Fichiers du site modifiés : `www/assets/js/main.js` (bandeau + chargement GA), `www/assets/css/style.css` (style du bandeau), `www/.htaccess` (sécurité : autorise Google Analytics), `www/politique-confidentialite.html` (paragraphe cookies), lien « Cookies » ajouté au bas des 187 pages, versions passées à `style.css?v=6` et `main.js?v=5`.

## 03/11/2026 — « offert » devient « gratuit », « Sébastien » devient « le cabinet »
- Demande : dans les textes de prise de rendez-vous, remplacer « offert » par « gratuit » et « Sébastien » par « le cabinet ».
- Fichiers du site modifiés : `www/contact.html` (texte sous le titre), `www/index.html` (encadré « Prêt à parler de votre projet ? » et carte sur la photo).
- Préparé depuis la page d'édition.

## 03/11/2026 — Chiffre « 2 » de AS2C à la taille des lettres
- Demande : que le « 2 » de « AS2C » ait la même taille que les lettres A, S et C (la police des titres affichait des chiffres de hauteur minuscule).
- Fichiers du site modifiés : `www/assets/css/style.css` (chiffres à hauteur de majuscule), version du style passée à `?v=5` dans les 187 pages.
- Préparé depuis la page d'édition.

## 23/10/2026 — Citation de la page d'accueil
- Demande : remplacer « autant que j'apprécie de vous le fournir » par « autant que j'apprécie vous le fournir » dans la citation de l'accueil.
- Fichiers du site modifiés : `www/index.html`.
- Préparé depuis la page d'édition.

## 13/10/2026 — Mise en place du suivi
- Demande : analyser le site et mettre en place un système de mise à jour depuis la discussion.
- Fichiers du site modifiés : **aucun**.
- Ajoutés (hors site) : `CLAUDE-NOTES.md`, `JOURNAL.md`, `outils/sauvegarder.sh`, `outils/verifier.py`.
- Sauvegarde : `as2c-sauvegardes/2026-10-13_140723_initiale-site-complet/www.zip` (site complet).
- À envoyer sur OVH : rien.

## 13/10/2026 — Publication automatique via GitHub
- Demande : que les modifications dictées soient mises en ligne directement.
- Le dépôt GitHub `nic0lasm/as2c` contient maintenant ce dossier (l'ancienne version à plat reste dans l'historique Git).
- Ajouté : `.github/workflows/deploy.yml` (envoi FTP automatique de `www/` vers OVH à chaque commit), `README.md`.
- Fichiers du site modifiés : aucun.
- Mise en ligne : automatique (premier envoi = site complet).

## 13/10/2026 — Nouveau numéro de téléphone
- Demande : remplacer partout le numéro de téléphone par 06 69 06 25 25.
- Modifié : 187 pages (texte « 04 81 68 50 55 » et liens d'appel `tel:+33481685055`).
- Outil ajouté : `outils/remplacer.py`.
- Sauvegarde : `as2c-sauvegardes/2026-10-13_144648_telephone-0669062525/`.
- Mise en ligne : automatique via GitHub.

## 16/10/2026 — Nouvelle adresse e-mail (annulée)
- Demande : remplacer contact@ par sebastien.maigre@ partout, puis annulation demandée par Nico quelques minutes après.
- Le passage à sebastien.maigre@as2cpatrimoine.com a été publié puis annulé : les 187 pages sont revenues à contact@as2cpatrimoine.com.
- Sauvegarde utilisée : `as2c-sauvegardes/2026-10-16_095208_email-sebastien-maigre/`.
- Mise en ligne : automatique via GitHub.

## 16/10/2026 — Adresse e-mail avec tiret
- Demande : afficher contact@as2c-patrimoine.com (avec tiret) partout, choix confirmé par Nico.
- Modifié : 187 pages, 385 occurrences de contact@as2cpatrimoine.com (texte, liens mailto, données Google).
- Non modifié : sebastien.maigre@as2cpatrimoine.com, présent une fois dans l'article « À vendre T2 Villeurbanne » (n° 103).
- Sauvegarde : `as2c-sauvegardes/2026-10-16_100130_email-contact-avec-tiret/`.
- Mise en ligne : automatique via GitHub.

## 16/10/2026 — Adresse e-mail : sebastien.maigre@as2c-patrimoine.com
- Demande : contact@ n'existe plus, mettre sebastien.maigre@as2c-patrimoine.com partout.
- Modifié : 187 pages, 386 occurrences (385 contact@as2c-patrimoine.com + 1 sebastien.maigre@as2cpatrimoine.com dans l'article n° 103).
- Sauvegarde : `as2c-sauvegardes/2026-10-16_100226_email-sebastien-maigre-avec-tiret/`.
- Mise en ligne : automatique via GitHub.
