---
zendesk:
  article_id: 29400651300893
  name: Migrer un réseau Zigbee2MQTT vers Home Assistant Connect ZBT-2 avec Zigbee Home Automation (ZHA)
  position: 20
  labels: connect-zbt-2, getting-started
productName: "Home Assistant Connect&nbsp;ZBT-2"
---

Suivez ce guide si vous avez un réseau Zigbee2MQTT opérationnel et souhaitez migrer vers le {{ productName }} et Zigbee Home Automation (ZHA).

Cette migration se fait en 2 étapes :

1. [Migrer le réseau Zigbee2MQTT vers ZHA en utilisant l'ancien adaptateur](#migrer-un-reseau-zigbee-de-zigbee2mqtt-vers-zha-en-utilisant-lancien-adaptateur).
2. [Migrer ce réseau ZHA vers le {{ productName }}](#migrer-le-reseau-zha-vers-home-assistant-connect-zbt-2)

{% callout "note" %}

{% include 'fragments/zbt-1-2-not-possible-to-migrate-all.md' %}

{% endcallout %}

Si vous n'avez plus l'ancien adaptateur, vous pouvez [migrer via une sauvegarde Zigbee2MQTT](/hc/fr/articles/29400771412893).

## Migrer un réseau Zigbee de Zigbee2MQTT vers ZHA en utilisant l'ancien adaptateur

{% include 'connect-zbt-1/getting-started/migrate-z2m-to-zha-on-old-adapter.md' %}

## Migrer le réseau ZHA vers Home Assistant Connect ZBT-2

{% include 'connect-zbt-2/getting-started/zbt-2-migrate-zha-only.md' %}

## Sujets connexes

- [Problèmes de connectivité dus aux interférences](/hc/fr/articles/31347207026845)
