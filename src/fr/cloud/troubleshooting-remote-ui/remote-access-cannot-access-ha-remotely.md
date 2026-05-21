---
zendesk:
  article_id: 26205112162461
  name: Accès à distance - Impossible d'accéder à Home Assistant à distance
  position: 40
  labels: cloud
---

## Symptôme

Un de vos utilisateurs Home Assistant ne peut pas accéder à Home Assistant à distance.

## Cause

Cela indique que cet utilisateur est restreint à l'accès local.

## Résolution

Pour autoriser des personnes à accéder à Home Assistant à distance, suivez ces étapes :

1. Accédez à [**Paramètres** > **Personnes**](https://my.home-assistant.io/redirect/people/).
2. Sélectionnez l'utilisateur.
3. Activez **Autoriser la personne à se connecter**.
4. Assurez-vous que l'option **Peut uniquement se connecter depuis le réseau local** est désactivée.

   <img src="/static/img/cloud/login_from_local_network_only.png" alt="Désactiver le commutateur de l'option « Peut uniquement se connecter depuis le réseau local »">
