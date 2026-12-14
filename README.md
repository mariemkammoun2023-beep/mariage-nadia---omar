# Nadia & Omar — Faire-part interactif

Ouvrir `index.html` pour tester, ou servir le dossier avec `python3 -m http.server 8000` puis ouvrir `http://localhost:8000`. Héberger les fichiers du site sur un hébergement statique HTTPS. Ne pas publier Code.gs ni ce guide : ils sont destinés à la configuration côté Google.

## Connexion RSVP à Google Sheets

1. Créer un classeur Google Sheets privé « RSVP Nadia & Omar ». Copier son identifiant (la partie entre `/d/` et `/edit` de son URL).
2. Dans le classeur, ouvrir Extensions > Apps Script. Coller le contenu de `Code.gs` dans l’éditeur. Remplacer `COLLER_ID_DU_CLASSEUR` par l’identifiant. Enregistrer. L’onglet RSVP et ses en-têtes sont créés automatiquement à la première réponse.
3. Déployer > Nouveau déploiement > Application Web. Exécuter en tant que : Moi. Qui a accès : Tout le monde (y compris les visiteurs sans compte Google, si autorisé par votre compte). Autoriser le script avec votre compte. Copier l’URL qui se termine par `/exec` (pas `/dev`).
4. Dans `config.js`, renseigner `rsvpEndpoint` avec cette URL. Publier les fichiers du site (index.html, style.css, script.js, config.js et assets/).
5. Depuis une fenêtre privée, envoyer une réponse test. Vérifier la page de confirmation Google et la ligne réelle dans Sheets. Faire aussi un essai avec une absence. Supprimer les lignes test. Sans URL, le formulaire affiche explicitement le mode démonstration et ne sauvegarde rien.
6. Lors d’une modification de Code.gs, mettre à jour le déploiement avec une nouvelle version (Déployer > Gérer les déploiements).

La soumission utilise un POST HTML classique, sans CORS ni fausse confirmation. La page de confirmation s’affiche seulement après l’écriture dans le classeur. Le tableur reste privé; seul l’endpoint de réception est public. Une réponse = une ligne. Les doublons doivent être contrôlés manuellement. Le champ anti-spam invisible ne remplace pas une protection anti-abus robuste; si nécessaire, ajouter un CAPTCHA ou des codes d’invitation. Ne pas demander de données sensibles; limiter l’accès et la conservation des réponses.

Documentation Google : https://developers.google.com/apps-script/guides/web

## Localisation
La carte intégrée cherche Espace Mimosa, Sfax, et le bouton utilise l’identifiant Google Places ChIJc7fmp4DVARMR_mdi94CJLhQ. Vérifier que c’est bien votre salle avant de diffuser l’invitation. La carte nécessite une connexion Internet; le bouton reste disponible si l’iframe est bloquée.

## Design
L’enveloppe, le papier ivoire et le sceau sont inchangés. Les deux illustrations vertes proviennent de la version précédente. Les positions et tailles sont définies en pourcentages de la feuille et en unités de conteneur CSS pour conserver la même géométrie à toutes les tailles.

## Invitations individuelles et langues
Le champ nombre de personnes est supprimé. Le serveur déduit 1 pour une présence et 0 pour une absence afin de rester compatible avec le classeur existant. Toute valeur `guests` envoyée par un client est ignorée. Le champ `lang` détermine la langue de la confirmation. Si un déploiement RSVP existe déjà, remplacer Code.gs, conserver le vrai SHEET_ID et publier une nouvelle version du déploiement. Ne pas effacer le vrai endpoint dans config.js lors de la mise à jour du site.
La mention individuelle ne contrôle pas l’identité : les doublons ou les visiteurs non invités restent possibles. Un contrôle strict nécessiterait des liens uniques et une liste d’invités vérifiée côté serveur.
Le sélecteur FR/EN fonctionne sans rechargement. La préférence est conservée localement si disponible. Le fond de la section d’ouverture est uniquement décoratif (CSS et texture SVG).
