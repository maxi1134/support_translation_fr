---
zendesk:
  article_id: 31346954875421
  name: Zigbee2MQTT est-il pris en charge par Home Assistant Connect ZBT-2 ?
  position: 30
  labels: connect-zbt-2, faq
productName: "Home Assistant Connect&nbsp;ZBT-2"
---

{% include "connect-zbt-1/faq/is-z2m-supported.md" %}

Après avoir copié l'exemple ci-dessous, remplacez l'espace réservé `<usb-serial-number>` par le numéro de série réel.

Vous trouverez les informations sur le port sous [Paramètres > Système > Matériel](https://my.home-assistant.io/redirect/hardware/), puis dans le menu, sélectionnez **Tout le matériel** et recherchez `zbt`.

```yaml
serial:
  adapter: ember
  port: /dev/serial/by-id/usb-Nabu_Casa_ZBT-2_<usb-serial-number>-if00-port0
  baudrate: 460800
  rtscts: true
```

![Identification du Connect ZBT-2](/static/img/connect-zbt-2/connect-zbt-2-id.png)

## Sujets connexes

- [Prise en charge de Zigbee2MQTT](https://www.zigbee2mqtt.io/guide/adapters/#recommended) (en anglais)
- [Intégration ZHA](https://www.home-assistant.io/integrations/zha/) (en anglais)
