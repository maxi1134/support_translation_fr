---
zendesk:
  article_id: 26152555195933
  name: Zigbee2MQTT est-il pris en charge par Home Assistant Connect ZBT-1 ?
  position: 70
  labels: connect-zbt-1, faq
productName: "Home Assistant Connect&nbsp;ZBT-1 (ou Home Assistant SkyConnect, si vous disposez de cette variante)"
---

{% include "connect-zbt-1/faq/is-z2m-supported.md" %}

Après avoir copié l'exemple ci-dessous, remplacez le marqueur `<usb-serial-number>` par le numéro de série réel.

Vous trouverez les informations sur le port dans [Paramètres > Système > Matériel](https://my.home-assistant.io/redirect/hardware/), puis dans le menu, sélectionnez **Tout le matériel** et recherchez **Connect**.

```yaml
serial:
  adapter: ember
  port: /dev/serial/by-id/usb-Nabu_Casa_SkyConnect_v1.0_<usb-serial-number>-if00-port0
  baudrate: 115200
  rtscts: true
```

![Identification du Connect ZBT-1](/static/img/connect-zbt-1/connect-zbt-1-id.png)

## Sujets connexes

- [Prise en charge Zigbee2MQTT](https://www.zigbee2mqtt.io/guide/adapters/#recommended)
- [Intégration ZHA](https://www.home-assistant.io/integrations/zha/) (en anglais)
