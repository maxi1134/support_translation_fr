---
zendesk:
  article_id: 29400591254301
  name: Créer un nouveau réseau Zigbee avec Home Assistant Connect ZBT-2
  position: 10
  labels: getting-started, connect-zbt-2
productName: "Home Assistant Connect&nbsp;ZBT-2"
---

## Conditions préalables

{% steps %}
{% prereq %}
{% image "/static/img/connect-zbt-2/connect-zbt-2-unboxed-02.png" "Image du Home Assistant Connect ZBT-2 avec le câble d'extension USB dans son emballage d'origine" %}
{% stepContent %}

- [Home Assistant Operating System](https://www.home-assistant.io/docs/glossary/#home-assistant-operating-system) (en anglais) installé sur votre hub de domotique. Par exemple :
  - sur un Home Assistant Green, où Home Assistant OS est préinstallé
  - sur un Home Assistant Yellow ou un Raspberry Pi
- les dernières mises à jour installées
- Adaptateur Home Assistant Connect&nbsp;ZBT-2 et câble d'extension USB
- Appareils Zigbee

{% endstepContent %}
{% endprereq %}
{% endsteps %}

## Pour créer un nouveau réseau Zigbee

{% steps %}

{% include 'connect-zbt-2/getting-started/zbt-2-assemble-and-install.md' %}

{% include "connect-zbt-2/getting-started/plug-in-zbt-2-and-extension-cable.md" %}

{% step "Ajouter l'intégration Home Assistant Connect&nbsp;ZBT-2" %}
{% image "/static/img/connect-zbt-2/connect-zbt-2-add.png" "Localiser l'intégration Connect ZBT-2" %}
{% stepContent %}

- Allez dans [**Paramètres** > **Appareils et services**](https://my.home-assistant.io/redirect/integrations/).
- Le Connect&nbsp;ZBT-2 devrait maintenant avoir été détecté.
  - **Dépannage** : si l'appareil n'est pas détecté, [consultez les étapes de dépannage](/hc/fr/articles/31494292436765).
- Sélectionnez **Ajouter**.

{% endstepContent %}
{% endstep %}

{% step "Choisir votre protocole" %}
{% image "/static/img/connect-zbt-2/connect-zbt-2-pick-firmware.png" "Choisir votre firmware" %}
{% stepContent %}

- Dans la boîte de dialogue, sélectionnez **Use as Zigbee adapter** (Utiliser comme adaptateur Zigbee).

{% endstepContent %}
{% endstep %}

{% step "Sélectionner le type d'installation" %}
{% image "/static/img/connect-zbt-1/zbt-select-installation-method.png" "Choisir votre firmware" %}
{% stepContent %}

- **Option 1** : si vous êtes un nouvel utilisateur, sélectionnez **Recommended installation** (Installation recommandée).
  - Cette option ajoute l'appareil à Home Assistant et configure Zigbee avec l'intégration **Zigbee Home Automation**, développée spécifiquement pour Home Assistant.
- **Option 2** : si vous avez votre propre contrôleur, par exemple Zigbee2MQTT, sélectionnez **Custom** (Personnalisé).
  - Cette option ajoute l'appareil à Home Assistant, mais vous devrez installer manuellement le contrôleur de votre choix.
  - Ces étapes personnalisées ne sont pas couvertes par cette documentation.

{% endstepContent %}
{% endstep %}

{% step "Ajouter les appareils à une zone" %}
{% image "/static/img/connect-zbt-2/zbt-2-add-to-area.png" "Ajouter les appareils à une zone" %}
{% stepContent %}

- Suivez les étapes à l'écran et, lorsque vous y êtes invité, ajoutez l'adaptateur Zigbee à une zone.
- Sélectionnez **Finish** (Terminer).

{% endstepContent %}
{% endstep %}

{% step "Ajouter des appareils Zigbee" %}
{% image "/static/img/connect-zbt-2/zbt-2-zha-add-device.png" "Ajouter des appareils Zigbee" %}
{% stepContent %}

{% include "fragments/zbt-2-notice-interference.md" %}

- Vous pouvez maintenant ajouter vos appareils Zigbee au réseau Zigbee.
  - Allez dans [**Paramètres** > **Appareils et services**](https://my.home-assistant.io/redirect/integrations/) et sélectionnez l'intégration **Zigbee Home Automation**.
  - Sélectionnez **Ajouter un appareil**.
    - **Résultat** : ZHA recherche maintenant les appareils Zigbee en mode appairage.
    - S'il y a plusieurs appareils routeurs dans le réseau, l'appareil rejoignant décide lequel utiliser. Idéalement, il choisit celui avec le meilleur signal.
  - Mettez votre appareil Zigbee en mode appairage.

{% endstepContent %}
{% endstep %}
{% endsteps %}

## Sujets connexes

- [Installation Home Assistant Container](https://www.home-assistant.io/docs/glossary/#home-assistant-container) (en anglais)
- [Associer les appareils au conteneur](https://www.home-assistant.io/installation/linux#exposing-devices) (en anglais)
- [Problèmes de connectivité dus aux interférences](/hc/fr/articles/31347207026845)
