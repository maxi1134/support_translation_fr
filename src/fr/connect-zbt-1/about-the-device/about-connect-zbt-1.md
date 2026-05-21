---
zendesk:
  article_id: 30878291112349
  name: À propos de Home Assistant Connect ZBT-1
  position: 10
  labels: connect-zbt-1, about-the-device
productName: "Home Assistant Connect&nbsp;ZBT-1"
---

Le [{{ productName }}](https://www.home-assistant.io/connectzbt1) (en anglais) est un adaptateur Zigbee ou Thread. Il a été spécialement conçu pour fonctionner avec Home Assistant. Il se connecte à votre système Home Assistant via USB, ce qui lui permet de constituer un réseau Zigbee ou Thread grâce aux intégrations Zigbee ou Thread intégrées à Home Assistant.

{% callout "important" %}

{{ productName }} n'est pas un produit autonome.

- Il nécessite Home Assistant installé sur un hub de domotique (comme [Home Assistant Green](https://www.home-assistant.io/green/) (en anglais)).
- Il nécessite des appareils compatibles Zigbee ou Thread.
- **Optionnel** : [l'application Home Assistant Companion](https://companion.home-assistant.io/) (en anglais) installée sur votre smartphone.
  - Note : l'application n'exécute pas Home Assistant. Elle se connecte à votre instance Home Assistant existante et vous permet d'interagir avec elle à distance.

{% endcallout %}

Quelques caractéristiques de l'appareil :

- Le [{{ productName }}](https://www.home-assistant.io/connectzbt1) (en anglais) prend en charge soit Zigbee, soit Thread.
  - Vous pouvez choisir lors de la configuration et également basculer ultérieurement, si nécessaire.
  - L'utilisation simultanée de Zigbee et Thread sur le même adaptateur n'est pas prise en charge.
- Le {{ productName }} s'appelait auparavant Home Assistant SkyConnect.
  - Malgré le nouveau nom et la nouvelle apparence, le matériel, les capacités et le support sont strictement identiques.
- Vous pouvez exécuter deux solutions Zigbee différentes dans Home Assistant : Zigbee Home Automation (ZHA) et Zigbee2MQTT
  - Vous pouvez exécuter un autre adaptateur avec une application deCONZ ou Zigbee2MQTT en parallèle d'un {{ productName }} avec [Zigbee Home Automation](https://www.home-assistant.io/integrations/zha/) (en anglais).
- Vous ne pouvez pas exécuter 2 adaptateurs {{ productName }} avec l'intégration Zigbee Home Automation en même temps dans Home Assistant.
  - L'intégration Zigbee Home Automation ne prend en charge qu'une seule instance.
- Le {{ productName }} ne prend en charge ni Bluetooth ni Z-Wave.

## Sujets connexes

- [{{ productName }}](https://www.home-assistant.io/connectzbt1) (en anglais)
- [Premiers pas : créer un nouveau réseau Zigbee](/hc/fr/articles/26123541989661)
- [Premiers pas : migrer un réseau Zigbee existant](/hc/fr/articles/26123655295261)
- [Passer de Zigbee à Thread](/hc/fr/articles/26124710072861)

### Documentation Home Assistant associée

- [Documentation de l'intégration Zigbee Home Automation](https://www.home-assistant.io/integrations/zha/) (en anglais)
- [Documentation de l'intégration Thread](https://www.home-assistant.io/integrations/thread/) (en anglais)
- [Documentation utilisateur Home Assistant](https://www.home-assistant.io/) (en anglais)
- [Installer Home Assistant sur un hub de domotique](https://www.home-assistant.io/installation/) (en anglais)
- [Application Home Assistant Companion](https://companion.home-assistant.io/) (en anglais)
- [Home Assistant Green](https://www.home-assistant.io/green/) (en anglais)
