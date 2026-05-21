---
zendesk:
  article_id: 26123541989661
  name: Créer un nouveau réseau Zigbee avec Home Assistant Connect ZBT-1
  position: 10
  labels: connect-zbt-1, getting started
productName: "Home Assistant Connect&nbsp;ZBT-1"
---

## Prérequis

{% steps %}
{% prereq %}
{% image "/static/img/connect-zbt-1/connect-zbt-1-boxed-01.jpg" "Image montrant le Assistant Connect&nbsp;ZBT-1 avec le câble d'extension USB dans son emballage d'origine" %}
{% stepContent %}

- [Home Assistant Operating System](https://www.home-assistant.io/docs/glossary/#home-assistant-operating-system) (en anglais) installé sur votre hub de domotique. Par exemple :
  - sur un Home Assistant Green, où Home Assistant OS est préinstallé
  - sur un Home Assistant Yellow ou sur un Raspberry Pi
- les dernières mises à jour sont installées
- Adaptateur Home Assistant Connect&nbsp;ZBT-1 et câble d'extension USB
- Appareils Zigbee

{% endstepContent %}
{% endprereq %}
{% endsteps %}

## Pour créer un nouveau réseau Zigbee

{% steps %}
{% include "connect-zbt-1/getting-started/plug-in-zbt-1-and-extension-cable.md" %}

{% step "Repérer l'intégration Home Assistant Connect&nbsp;ZBT-1" %}
{% image "/static/img/connect-zbt-1/connect-zbt-1-add.png" "Repérer l'intégration Connect ZBT-1" %}
{% stepContent %}

- Accédez à [**Paramètres** > **Appareils et services**](https://my.home-assistant.io/redirect/integrations/).
- Connect ZBT-1 devrait maintenant avoir été détecté.
  - **Dépannage** : si l'appareil n'est pas détecté, [consultez les étapes de dépannage](/hc/fr/articles/26125510024605).
- Sélectionnez **Ajouter**.

{% endstepContent %}
{% endstep %}

{% step "Choisir votre protocole" %}
{% image "/static/img/connect-zbt-1/connect-zbt-1_pick_firmware.png" "Choisir votre firmware" %}
{% stepContent %}

- Dans la boîte de dialogue, sélectionnez **Use as Zigbee adapter**.

{% endstepContent %}
{% endstep %}

{% step "Choisir le type d'installation" %}
{% image "/static/img/connect-zbt-1/zbt-select-installation-method.png" "Choisir votre firmware" %}
{% stepContent %}

- **Option 1** : si vous êtes un nouvel utilisateur, sélectionnez **Recommended installation**.
  - Cela ajoute l'appareil à Home Assistant et configure Zigbee avec l'intégration **Zigbee Home Automation** développée spécifiquement pour Home Assistant.
- **Option 2** : si vous disposez de votre propre contrôleur, par exemple Zigbee2MQTT, sélectionnez **Custom**.
  - Cette option ajoute l'appareil à Home Assistant, mais vous devrez installer manuellement le contrôleur de votre choix.
  - Ces étapes personnalisées ne sont pas couvertes dans cette documentation.

{% endstepContent %}
{% endstep %}

{% step "Ajouter les appareils à une zone" %}
{% image "/static/img/connect-zbt-1/zbt-add-to-area.png" "Ajouter des appareils à une zone" %}
{% stepContent %}

- Suivez les étapes à l'écran et, lorsque vous y êtes invité, ajoutez l'adaptateur Zigbee à une zone.
- Sélectionnez **Finish**.

{% endstepContent %}
{% endstep %}

{% step "Ajouter des appareils Zigbee" %}
{% image "/static/img/connect-zbt-1/connect-zbt-1-discovered-05.png" "Ajouter des appareils Zigbee" %}
{% stepContent %}

{% include "fragments/zbt-1-notice-interference.md" %}

- Vous pouvez maintenant ajouter vos appareils Zigbee au réseau Zigbee.
  - Sélectionnez **1 device** et sélectionnez **Add devices via this device**. ZHA recherchera alors les appareils Zigbee en mode appairage.
  - Mettez votre appareil Zigbee en mode appairage.

{% endstepContent %}
{% endstep %}
{% endsteps %}

## Sujets connexes

- [Installation Home Assistant Container](https://www.home-assistant.io/docs/glossary/#home-assistant-container) (en anglais)
- [Mapper les appareils vers le conteneur](https://www.home-assistant.io/installation/linux#exposing-devices) (en anglais)
- [Problèmes de connectivité liés aux interférences](/hc/fr/articles/26124431414557)
- [L'adaptateur n'est pas détecté par Home Assistant](/hc/fr/articles/26125510024605)
