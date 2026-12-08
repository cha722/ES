# CPF Basketball Cup

Tournoi interclasses, interface française. Deux terrains indépendants (filles et garçons), quatre classes configurées (4A, 4B, 4C, 4D), huit équipes, cinq titulaires par équipe et effectifs ajustables sans noms d'élèves.

## Installation

1. Dans Firebase Authentication, vérifier que le fournisseur E-mail/Mot de passe est activé et que le compte admin@cpf.edu.lb existe. Copier son UID (identifiant utilisateur, jamais son mot de passe).
2. Dans Realtime Database > Règles, copier firebase-rules.json puis publier. L'UID confirmé du jury est déjà configuré dans ce fichier ; vérifier qu'il correspond au compte dans Authentication. Ne pas utiliser le mode test. Le chemin basketball est lisible publiquement : ne jamais y enregistrer de données personnelles.
3. Dans GitHub > Settings > Pages, choisir Deploy from a branch, main, / (root), puis Save.
4. Ouvrir l'adresse affichée par Pages. Dans Firebase Authentication > Settings > Authorized domains, ajouter cha722.github.io si nécessaire.
5. Sur le site, cliquer sur Espace jury, saisir le mot de passe puis Initialiser le tournoi.
6. Renseigner les effectifs et ouvrir Écran TBI sur un autre appareil ou onglet.

## Utilisation

- Chaque terrain a son chronomètre, ses scores (+1, +2, +3, correction -1), ses commandes de pause, validation et passage au match suivant.
- Six matchs de poule par terrain. Durée par défaut 6 minutes, modifiable pour les prochains matchs. Victoire 3 points, nul 1, défaite 0.
- Départage par points, différence de paniers, paniers marqués. Égalités parfaites conservées au classement ; départage sportif par le jury si la qualification en finale est concernée.
- Les finales désignent les champions des terrains. Le classement général additionne les points de poule des deux terrains.
- Le jury révèle les podiums ; animations et confettis sur les écrans connectés.
- Imprimer / PDF ouvre la boîte d'impression du navigateur. Choisir Enregistrer au format PDF.
- La réinitialisation complète efface scores et effectifs après confirmation.

Aucun mot de passe n'est stocké dans le code. Firebase assure l'authentification et les règles contrôlent les écritures. Les chronomètres sont synchronisés avec l'heure serveur estimée. En cas de coupure réseau, les dernières valeurs restent visibles mais les commandes sont bloquées jusqu'à la reconnexion.

## Vérifications avant compétition

Tester la connexion jury, initialiser le tournoi, ouvrir le TBI sur un autre appareil, marquer un panier et vérifier la synchronisation. Vérifier les règles Firebase et effectuer un match d'essai avant de réinitialiser le tournoi.

Le projet est indépendant du CPF Relay Cup. Les effectifs réels ne sont pas préremplis.
