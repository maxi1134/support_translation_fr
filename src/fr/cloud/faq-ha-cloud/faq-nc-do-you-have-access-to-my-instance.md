---
zendesk:
  article_id: 26177731023261
  name: Avez-vous accès à mon instance Home Assistant ?
  position: 20
  labels: cloud
---

Non. Nous avons conçu nos systèmes spécifiquement de manière à ne pas avoir accès à votre instance Home Assistant.

- La connexion est toujours établie de manière sécurisée depuis votre instance Home Assistant vers nos serveurs, jamais dans l'autre sens.
- Nous n'échangeons que des messages chiffrés entre votre instance et les services cloud (comme Google Assistant et Amazon Alexa).
- Nous ne pouvons pas accéder à votre instance Home Assistant, à vos appareils ni à votre configuration.
- Nous ne disposons d'aucun outil d'administration ou autre moyen permettant de reconnecter une instance déconnectée ou d'accéder à votre système.

Le code source qui gère les messages entre votre instance et le cloud est [disponible dans ce dépôt GitHub Nabu Casa](https://github.com/NabuCasa/hass-nabucasa/blob/master/hass_nabucasa/iot.py).

Notre philosophie de conception donne la priorité à la vie privée et à la sécurité des utilisateurs, et vous conservez le contrôle total sur les données de votre maison intelligente.
