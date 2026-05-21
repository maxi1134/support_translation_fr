---
zendesk:
  article_id: 26469707849629
  name: À propos de l'accès à distance Home Assistant
  position: 10
  labels: cloud
---

L'une des principales fonctionnalités de Home Assistant Cloud est l'accès à distance. L'accès à distance vous permet de vous connecter à votre instance Home Assistant depuis l'extérieur de votre réseau domestique. Vous pouvez ainsi, par exemple, démarrer l'aspirateur depuis votre téléphone pendant que vous êtes dans le train sur le trajet du quotidien.

Par défaut, l'accès à distance n'est pas possible. Vous devez l'[activer](/hc/fr/articles/26474279202973/).

## Comment fonctionne l'accès à distance ?

Une fois activé, Home Assistant génère un certificat de sécurité pour assurer une communication sécurisée et vous fournit une URL. Vous pouvez ensuite utiliser cette URL pour accéder à votre Home Assistant lorsque vous êtes en déplacement.

Voici une représentation simplifiée du fonctionnement de l'accès à distance à Home Assistant via Home Assistant Cloud :

<figure>
  <img src="/static/img/cloud/ha-cloud-remote-remote-ui-data-flow.svg" alt="Schéma du flux de données entre votre navigateur situé en dehors de votre réseau domestique et votre Home Assistant">
  <figcaption>Schéma du flux de données entre votre navigateur, situé en dehors de votre réseau domestique, Home Assistant Cloud et votre Home Assistant</figcaption>
</figure>

1. **Site distant** : lorsque vous accédez à votre instance Home Assistant à distance, votre navigateur envoie une requête chiffrée aux serveurs Nabu Casa Cloud.
2. **Serveur cloud** : la requête est acheminée via un serveur cloud sécurisé géré par Nabu Casa. Ce serveur agit comme un proxy et garantit une communication sécurisée entre votre navigateur et votre instance Home Assistant.
3. **Instance Home Assistant** : le serveur cloud transmet la requête chiffrée à votre instance Home Assistant chez vous. Votre instance locale déchiffre les données et traite la requête.

Ce flux garantit que toute la communication est chiffrée et sécurisée.

## Sujets connexes

- [Activer l'accès à distance à Home Assistant](/hc/fr/articles/26474279202973/)
- [Utiliser l'accès à distance avec un domaine personnalisé pour Home Assistant](/hc/fr/articles/26497540527517/)
- [Accès à distance - Comment cela fonctionne - approfondissement](/hc/fr/articles/25619268678557/)
- [Accès à distance - aspects de sécurité](/hc/fr/articles/26508882007581/)
- [Code source de l'accès à distance sur GitHub](/hc/fr/articles/26510075061021)
