---
zendesk:
  article_id: 26123745634845
  name: Migrer un réseau Zigbee2MQTT vers Home Assistant Connect ZBT-1 en utilisant Zigbee Home Automation (ZHA)
  position: 30
  labels: connect-zbt-1, getting started, migrate, migration
productName: "Home Assistant Connect&nbsp;ZBT-1"
---

Suivez ce guide si vous disposez d'un réseau Zigbee2MQTT en fonctionnement et souhaitez migrer vers {{ productName }} et Zigbee Home Automation (ZHA).

Cette migration s'effectue en 2 étapes :

1. [Migrer le réseau Zigbee2MQTT vers ZHA en utilisant l'ancien adaptateur](#migrating-a-zigbee-network-from-zigbee2mqtt-to-zha-using-the-old-adapter).
2. [Migrer ce réseau ZHA vers {{ productName }}](#migrating-the-zha-network-to-connect-zbt-1)

{% callout "note" %}

{% include 'fragments/zbt-1-2-not-possible-to-migrate-all.md' %}

{% endcallout %}

Si vous n'avez plus l'ancien adaptateur, vous pouvez [migrer via une sauvegarde Zigbee2MQTT](/hc/fr/articles/26700478689949).

## Migrer un réseau Zigbee depuis Zigbee2MQTT vers ZHA en utilisant l'ancien adaptateur

{% include 'connect-zbt-1/getting-started/migrate-z2m-to-zha-on-old-adapter.md' %}

## Migrer le réseau ZHA vers Home Assistant Connect&nbsp;ZBT-1

{% include 'connect-zbt-1/getting-started/migrate-zha-only.md' %}

## Sujets connexes

- [Problèmes de connectivité liés aux interférences](/hc/fr/articles/26124431414557)
