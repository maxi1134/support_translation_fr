---
zendesk:
  article_id: 29689016023069
  name: Migrer depuis un adaptateur série 500 vers Home Assistant Connect ZWA-2
  position: 50
  labels: connect zwa-2
---

Si vous avez déjà un réseau Z-Wave fonctionnant avec Home Assistant sur un adaptateur Z-Wave série 500 et que vous souhaitez migrer vers le Home Assistant Connect ZWA-2, suivez ces étapes.

{% callout "important" %}

- Avant de commencer la migration, mettez à jour le firmware de l'adaptateur Z-Wave série 500 vers SDK 6.61+.
  - Consultez la documentation de votre appareil pour vérifier s'il peut être mis à jour et comment.
    - [Étapes pour mettre à jour l'Aeotec Z-Stick 5](https://aeotec.freshdesk.com/support/solutions/articles/6000252294-z-stick-gen5-v1-02-firmware-update) (en anglais).
- Une fois le firmware mis à niveau, suivez les étapes ci-dessous pour migrer le réseau.

{% endcallout %}

## Conditions préalables

{% steps %}
{% prereq %}
{% image "/static/img/connect-zwa-2/zwa-2-connect-to-green.png" " avec le câble USB et un Home Assistant Green" %}
{% stepContent %}

- Firmware de l'adaptateur Z-Wave série 500 mis à niveau vers SDK 6.61+.
- Un hub de domotique Home Assistant avec un port USB 2.0, par exemple un Home Assistant Green.
- Un réseau Z-Wave fonctionnant sur Home Assistant.
- Home Assistant Operating System avec Home Assistant 2025.8 ou plus récent installé sur votre hub de domotique.
- Home Assistant Connect ZWA-2 avec un câble USB-C vers USB-A (inclus dans la boîte).

{% endstepContent %}
{% endprereq %}
{% endsteps %}


Si vous migrez depuis l'un de ces appareils, suivez les étapes spécifiques à l'appareil :

## Pour migrer votre réseau Z-Wave existant vers Home Assistant Connect ZWA-2

{% include 'connect-zwa-2/migrate-z-wave-network.md' %}

## Sujets connexes

- [Vue d'ensemble de l'appareil](/hc/fr/articles/28670192316189)
- [À propos de Home Assistant Connect ZWA-2](/hc/fr/articles/29190222644509)

### Conditions préalables

- [Étapes pour mettre à jour l'Aeotec Z-Stick 5](https://aeotec.freshdesk.com/support/solutions/articles/6000252294-z-stick-gen5-v1-02-firmware-update) (en anglais)
- [Trouver un emplacement d'installation](/hc/fr/articles/28670284336925)
- [Installer Home Assistant Connect ZWA-2](/hc/fr/articles/28685750450205)

### Documentation de l'intégration Z-Wave

- [Migrer votre réseau Z-Wave vers Home Assistant Connect ZWA-2](https://www.home-assistant.io/integrations/zwave_js/#migrating-a-z-wave-network-to-a-new-adapter) (en anglais)

### Migration

- [À propos de la région de fréquence radio et des niveaux de puissance d'émission](/hc/fr/articles/29081378073501)
- [Étapes pour mettre à jour l'Aeotec Z-Stick 5](https://aeotec.freshdesk.com/support/solutions/articles/6000252294-z-stick-gen5-v1-02-firmware-update) (en anglais).
