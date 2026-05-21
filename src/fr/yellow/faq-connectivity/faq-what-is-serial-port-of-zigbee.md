---
zendesk:
  article_id: 25590430268701
  name: Quel est le port série de la radio Zigbee du Home Assistant Yellow ?
  position: 20
  labels: yellow, faq, connectivity
---

La radio Zigbee/Thread (IEEE 802.15.4) est directement connectée via le port série au Raspberry Pi Compute Module 4 sur `/dev/ttyAMA1`.

Notez qu'il n'y a pas de chemin `/dev/serial/by-id` pour ce port série, car il n'est pas connecté via USB. Le chemin `tty` ci-dessus restera fixe.
