---
zendesk:
  article_id: 31313065259421
  name: À propos de Home Assistant Connect ZBT-2
  position: 10
  labels: connect-zbt-2, about-the-device
productName: "Home Assistant Connect&nbsp;ZBT-2"
---

Le [{{ productName }}](https://www.home-assistant.io/connect/zbt-2/) (en anglais) est un adaptateur Zigbee ou Thread conçu spécifiquement pour fonctionner avec Home Assistant. Il se connecte à votre hub de domotique Home Assistant via USB, ce qui lui permet de constituer un réseau Zigbee ou Thread grâce aux intégrations Zigbee ou Thread intégrées à Home Assistant.

{% callout "important" %}

{{ productName }} n'est pas un produit autonome.

- Il nécessite Home Assistant installé sur un hub de domotique (comme [Home Assistant Green](https://www.home-assistant.io/green/) (en anglais)).
- Il nécessite des appareils compatibles Zigbee ou Thread.
- **Optionnel** : [l'application Home Assistant Companion](https://companion.home-assistant.io/) (en anglais) installée sur votre smartphone.
  - Note : l'application n'exécute pas Home Assistant. Elle se connecte à votre instance Home Assistant existante et vous permet d'interagir avec elle à distance.

{% endcallout %}

## Caractéristiques de l'appareil

Quelques caractéristiques de l'appareil sont énumérées ci-dessous :

- Le [{{ productName }}](https://www.home-assistant.io/connect/zbt-2/) (en anglais) prend en charge soit le protocole Zigbee, soit le protocole Thread.
  - Vous pouvez choisir le protocole lors de la configuration et également basculer ultérieurement, si nécessaire.
  - L'utilisation simultanée de Zigbee et Thread sur le même adaptateur n'est pas prise en charge.
- Le {{ productName }} ne prend en charge ni Bluetooth ni Z-Wave.
- Bande de fréquence : 2,4&nbsp;GHz
- Processeurs utilisés : Silicon Labs MG24 (exécutant le firmware Zigbee 3.0 ou Thread) et ESP32-S3 (pont USB-série).
- Prend en charge ZHA, Zigbee2MQTT et OpenThread Border Router.
- Le matériel et le logiciel sont open source. L'appareil s'ouvre facilement (sans clips ni colle), avec des pastilles et des broches accessibles.

## Compatibilité

- Home Assistant prend en charge 2 solutions Zigbee :
  - [Zigbee Home Automation](https://www.home-assistant.io/integrations/zha/) (en anglais)
  - [Zigbee2MQTT](https://www.zigbee2mqtt.io/) (en anglais)
- Vous pouvez exécuter un autre adaptateur avec l'application deCONZ ou Zigbee2MQTT en parallèle d'un {{ productName }} avec Zigbee Home Automation.
- Vous ne pouvez pas exécuter 2 adaptateurs {{ productName }} avec l'intégration Zigbee Home Automation en même temps dans Home Assistant.
  - L'intégration Zigbee Home Automation ne prend en charge qu'une seule instance.

## Différences avec Home Assistant Connect&nbsp;ZBT-1

Home Assistant Connect&nbsp;ZBT-1 (anciennement connu sous le nom de SkyConnect) était le premier adaptateur Zigbee/Thread de Nabu Casa, sorti en 2022. Il est désormais discontinué et remplacé par le Connect&nbsp;ZBT-2. Voici une brève comparaison entre les deux générations d'appareils.

![tableau comparatif mettant en regard les caractéristiques des 2 générations de produits](/static/img/connect-zbt-2/zbt1-2-difference-between.svg)

## Sujets connexes

- [Page produit {{ productName }}](https://www.home-assistant.io/connect/zbt-2/) (en anglais)
- [Vue d'ensemble de l'appareil {{ productName }}](/hc/fr/articles/31369010717213)
- [Couleurs d'état du {{ productName }} (LED)](/hc/fr/articles/31368700350109)
- [Fiche technique du {{ productName }}](/hc/fr/articles/31260229217821)

### Premiers pas avec le {{ productName }}

- [Premiers pas : créer un nouveau réseau Zigbee](/hc/fr/articles/29400591254301)
- [Premiers pas : migrer un réseau Zigbee existant](/hc/fr/articles/29400665034397)
- [Premiers pas : créer un nouveau réseau Thread](/hc/fr/articles/31347105826077)
- [Passer de Zigbee à Thread](/hc/fr/articles/31347057208989)

### Documentation Home Assistant associée

- [Documentation de l'intégration Zigbee Home Automation](https://www.home-assistant.io/integrations/zha/) (en anglais)
- [Documentation de l'intégration Thread](https://www.home-assistant.io/integrations/thread/) (en anglais)
- [Documentation utilisateur Home Assistant](https://www.home-assistant.io/docs/) (en anglais)
- [Installer Home Assistant sur un hub de domotique](https://www.home-assistant.io/installation/) (en anglais)
- [Application Home Assistant Companion](https://companion.home-assistant.io/) (en anglais)
- [Home Assistant Green](https://www.home-assistant.io/green/) (en anglais)
