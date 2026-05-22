---
zendesk:
  article_id: 29688968436765
  name: Migrer depuis un adaptateur Nortek HUSBZB-1 vers Home Assistant Connect ZWA-2
  position: 60
  labels: connect zwa-2
---

Avant de pouvoir migrer depuis un adaptateur Nortek HUSBZB-1 vers le Home Assistant Connect ZWA-2, vous devez mettre à niveau le firmware de l'appareil. Il a été rapporté que SDK 6.82.1 fonctionne pour cela. Cependant, il n'existe pas de moyen (facile) de mettre à jour cet appareil.

- Le plus probable est que vous devrez configurer un nouveau réseau.

- Si vous êtes à l'aise avec le soudage et avez du temps et de la patience : certains utilisateurs ont rapporté avoir pu mettre à niveau le firmware du Nortek HUSBZB-1 avec [cette procédure](https://community.hubitat.com/t/guide-nortek-husbzb-1-nvm-backup-restore-and-updating-z-wave-firmware/48012) (en anglais).
- Une fois l'adaptateur Nortek HUSBZB-1 mis à niveau, suivez les étapes ci-dessous pour migrer le réseau.

## Conditions préalables

{% steps %}
{% prereq %}
{% image "/static/img/connect-zwa-2/zwa-2-connect-to-green.png" " avec le câble USB et un Home Assistant Green" %}
{% stepContent %}

- Nortek HUSBZB-1 mis à niveau vers la version SDK 6.82.1 du firmware.
- Un hub de domotique Home Assistant avec un port USB 2.0, par exemple un Home Assistant Green.
- Un réseau Z-Wave fonctionnant sur Home Assistant.
- Home Assistant Operating System avec Home Assistant 2025.8 ou plus récent installé sur votre hub de domotique.
- Home Assistant Connect ZWA-2 avec un câble USB-C vers USB-A (inclus dans la boîte).

{% endstepContent %}
{% endprereq %}
{% endsteps %}

## Pour migrer votre réseau Z-Wave existant vers Home Assistant Connect ZWA-2

{% include 'connect-zwa-2/migrate-z-wave-network.md' %}

## Sujets connexes

- [Vue d'ensemble de l'appareil](/hc/fr/articles/28670192316189)
- [À propos de Home Assistant Connect ZWA-2](/hc/fr/articles/29190222644509)

### Conditions préalables

- [Trouver un emplacement d'installation](/hc/fr/articles/28670284336925)
- [Installer Home Assistant Connect ZWA-2](/hc/fr/articles/28685750450205)

### Documentation de l'intégration Z-Wave

- [Migrer votre réseau Z-Wave vers Home Assistant Connect ZWA-2](https://www.home-assistant.io/integrations/zwave_js/#migrating-a-z-wave-network-to-a-new-adapter) (en anglais)

### Migration

- [À propos de la région de fréquence radio et des niveaux de puissance d'émission](/hc/fr/articles/29081378073501)
- [Mettre à niveau le firmware du Nortek HUSBZB-1](https://community.hubitat.com/t/guide-nortek-husbzb-1-nvm-backup-restore-and-updating-z-wave-firmware/48012) (en anglais)
