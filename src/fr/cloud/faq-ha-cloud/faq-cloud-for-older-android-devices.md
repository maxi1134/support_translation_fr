---
zendesk:
  article_id: 26178731338141
  name: Comment utiliser Home Assistant Cloud sur des appareils Android plus anciens ?
  position: 50
  labels: cloud
---

Home Assistant Cloud utilise Let's Encrypt pour fournir des certificats SSL pour votre instance. Depuis septembre 2020, Let's Encrypt a modifié la façon dont il signe ses certificats, ce qui rompt la prise en charge sur les appareils Android plus anciens (antérieurs à Android 7.1).

La version 0.115 de Home Assistant inclut une mise à jour qui rend les certificats utilisés par Home Assistant Cloud rétrocompatibles. Cela repose sur une fonctionnalité fournie par Let's Encrypt, qui a expiré en septembre 2021.

Si vous utilisez un appareil Android plus ancien et que vous ne pouvez pas passer à Home Assistant 0.115 ou souhaitez l'utiliser au-delà de septembre 2021, installez le navigateur Firefox. Il inclut des certificats récents et peut prendre en charge les nouveaux certificats Let's Encrypt.
