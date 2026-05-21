---
zendesk:
  article_id: 30248635824413
  name: Mon Connect ZWA-2 est bloqué dans le bootloader
  position: 40
  labels: connect-zwa-2
---

## Symptôme

Vous étiez en train de mettre à jour le firmware du Home Assistant Connect ZWA-2 et vous recevez maintenant un message de l'application **Z-Wave JS** ou **Z-Wave JS UI** indiquant que l'appareil n'a pas pu sortir du bootloader.

## Cause

Ce comportement indique que la mise à jour du firmware a échoué sur cet appareil.

## Résolution

1. Consultez les journaux dans [**Paramètres** > **Système** > **Journaux**](https://my.home-assistant.io/redirect/logs/).
2. Si vous voyez un message indiquant que l'appareil n'a pas pu sortir du bootloader, [exécutez l'outil de récupération de l'adaptateur](/hc/fr/articles/30248838949405).

## Sujets connexes

- [Exécuter l'outil de récupération de l'adaptateur](/hc/fr/articles/30248838949405)
