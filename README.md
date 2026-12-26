# Suite privée

Un plug-in Claude pour utiliser Proton Mail, Proton Calendar et Proton Drive, **même avec un compte
Proton gratuit**.

*A Claude plugin for Proton Mail, Calendar and Drive that works with free Proton accounts. Instructions
are in French; Claude replies in your language.*

> Projet indépendant, sans lien avec Proton AG ni approbation de sa part. Proton, Proton Mail,
> Proton Calendar et Proton Drive sont des marques de Proton AG.

> Version 0.1.1, expérimentale. Testé sur un compte réel : la lecture de la liste des e-mails et le filtre
> des non lus. Pas encore testé : l'ouverture des messages, les brouillons, l'envoi, le tri, Calendar et Drive.

## Ce qu'il fait

| Compétence | Rôle | Accès |
| --- | --- | --- |
| proton-mail | Lire, chercher, résumer, trier, préparer et envoyer des e-mails | Navigateur |
| proton-calendar | Consulter l'agenda, créer et modifier des événements | Navigateur |
| proton-drive | Chercher, lire, ajouter et ranger des fichiers | Dossier synchronisé, ou navigateur |

Les consignes demandent à Claude d'obtenir votre accord avant d'envoyer un e-mail, d'inviter quelqu'un ou de
supprimer quoi que ce soit.

## Installation

Dans Claude Code :

```
/plugin marketplace add Renga-CT/suite-privee
/plugin install suite-privee@suite-privee
```

## Préparation

1. Donner à Claude un navigateur : celui de l'application Claude, ou l'extension Claude in Chrome.
2. Se connecter soi-même à https://mail.proton.me dans ce navigateur.
3. Pour Drive : installer l'application Proton Drive, puis donner à Claude l'accès au dossier synchronisé.

## Exemples

- « Résume mes mails Proton non lus de la semaine »
- « Prépare une réponse au dernier mail de Paul dans Proton »
- « Qu'est-ce que j'ai demain dans mon agenda Proton ? »
- « Cherche mon contrat dans Proton Drive »

## Confidentialité

- Le plug-in ne contient que des consignes écrites : aucun programme, aucun serveur, aucune collecte.
- Il n'enregistre aucun mot de passe.
- Le contenu lu par Claude est traité dans la conversation : il sort alors du chiffrement de bout en bout
  de Proton.

## Limites

- Piloter le navigateur est plus lent qu'une connexion directe et dépend de l'apparence du site Proton.
- Avec une offre Proton payante, un outil fondé sur Proton Mail Bridge peut être plus adapté.
- Chaque utilisateur doit vérifier que son usage respecte les conditions d'utilisation de Proton.

## Contribuer

Signalez un problème ou proposez une amélioration dans l'onglet Issues. Ne publiez jamais de contenu
d'e-mail, d'adresse ou de capture d'écran privée.

## Licence

[MIT](LICENSE)
