---
zendesk:
  article_id: 33070434152221
  name: Impossible de se connecter à Home Assistant
  position: 70
  labels: cloud, troubleshooting
---


## Symptôme

Je peux me connecter à mon [compte Nabu Casa Cloud](https://account.nabucasa.com/) avec mon adresse e-mail et mon mot de passe, mais je ne peux pas me connecter à Home Assistant.

![La connexion à Home Assistant échoue car l'adresse e-mail est utilisée à la place du nom d'utilisateur](/static/img/cloud/cannot-login-to-home-assistant.png)

## Cause

Vos identifiants de connexion à Home Assistant ne sont pas les mêmes que vos identifiants de compte Nabu Casa Cloud. Les comptes ont des fonctions différentes :

- La connexion à Home Assistant vous donne accès à votre propre serveur Home Assistant local.
- La connexion au compte Nabu Casa Cloud vous permet de gérer les paramètres de votre compte Nabu Casa, comme l'abonnement, [d'activer l'accès à distance Home Assistant](/articles/26474279202973) ou [d'activer la sauvegarde Home Assistant Cloud](/hc/fr/articles/26294320337181).
  - Pour plus d'informations, consultez la [liste des fonctionnalités Home Assistant Cloud](/hc/fr/articles/26260474250269).

## Résolution

Pour vous connecter à Home Assistant, saisissez votre nom d'utilisateur Home Assistant (et non votre adresse e-mail).

![La connexion à Home Assistant échoue car l'adresse e-mail est utilisée à la place du nom d'utilisateur](/static/img/cloud/login-home-assistant.png)

- Si vous avez oublié votre nom d'utilisateur Home Assistant, suivez les étapes décrites dans [Nom d'utilisateur oublié](https://www.home-assistant.io/docs/locked_out/#forgot-username) (en anglais).
- Si vous connaissez votre nom d'utilisateur Home Assistant mais avez oublié le mot de passe, suivez les étapes décrites dans [Mot de passe oublié](https://www.home-assistant.io/docs/locked_out/#forgot-password) (en anglais).

## Sujets connexes

- [Nom d'utilisateur Home Assistant oublié](https://www.home-assistant.io/docs/locked_out/#forgot-username) (en anglais)
- [Mot de passe Home Assistant oublié](https://www.home-assistant.io/docs/locked_out/#forgot-password) (en anglais)
- [À propos des profils utilisateur et de l'authentification Home Assistant](https://www.home-assistant.io/docs/authentication/) (en anglais)
