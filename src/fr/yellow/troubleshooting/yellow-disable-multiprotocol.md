---
zendesk:
  article_id: 25744235797661
  name: Désactiver la prise en charge multiprotocole
  description: Comment désactiver la prise en charge multiprotocole sur Home Assistant Yellow
  position: 70
  labels: yellow, setup, thread, zigbee
---

Instructions pas à pas pour désactiver la prise en charge multiprotocole sur Home Assistant Yellow.

## Conditions préalables

Ce guide suppose que vous avez déjà effectué les étapes suivantes :

{% steps %}
{% prereq %}
{% image "/static/img/yellow/yellow-multiprotocol-new-05.png" "Capture d'écran montrant l'entrée de l'intégration Multi-Pan" %}
{% stepContent %}

- L'intégration **Zigbee Home Automation (ZHA)** est en fonctionnement.
- La prise en charge multiprotocole est activée.

{% endstepContent %}
{% endprereq %}
{% endsteps %}

## Désactiver la prise en charge multiprotocole

{% steps %}
{% step "Configurer la prise en charge multiprotocole de la radio" %}
{% image "/static/img/yellow/disable_multiprotocol_01.png" "Capture d'écran montrant où configurer la prise en charge multiprotocole de la radio IEEE 802.15.4" %}
{% stepContent %}

1. Allez dans [**Paramètres** > **Système** > **Matériel**](https://my.home-assistant.io/redirect/hardware/).
2. Sous **Home Assistant Yellow**, sélectionnez **Configurer**.
3. Sélectionnez l'option **Configure IEEE 802.15.4 radio multiprotocol support** (Configurer la prise en charge multiprotocole de la radio IEEE 802.15.4).

{% endstepContent %}
{% endstep %}

{% step "Configurer le Yellow pour la prise en charge Thread" %}
{% image "/static/img/yellow/disable_multiprotocol_02.png" "Capture d'écran montrant où supprimer la prise en charge multiprotocole de la radio 802.15.4" %}
{% stepContent %}

1. Sélectionnez **Remove 802.15.4 radio multiprotocol support** (Supprimer la prise en charge multiprotocole de la radio 802.15.4).
2. Ensuite, cochez la case **Disable multiprotocol support** (Désactiver la prise en charge multiprotocole).
3. Attendez la fin de la configuration.

{% endstepContent %}
{% endstep %}
{% endsteps %}

## Sujets connexes

- [Documentation de l'intégration Zigbee Home Automation (ZHA)](https://www.home-assistant.io/integrations/zigbee/) (en anglais)
- [Documentation de l'intégration Thread](https://www.home-assistant.io/integrations/thread/) (en anglais)
- [À propos des options de firmware](/hc/fr/articles/25616122309405)
