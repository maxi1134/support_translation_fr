---
zendesk:
  article_id: 26124969612445
  name: Désactiver la prise en charge multiprotocole
  position: 20
  labels: connect-zbt-1, thread, troubleshooting
---

## Prérequis

Ce guide suppose que vous avez déjà effectué les étapes suivantes :

{% steps %}
{% prereq %}
{% image "/static/img/connect-zbt-1/skyconnect-zha-setup.png" "Capture d'écran montrant la page d'intégration Zigbee" %}
{% stepContent %}

- L'intégration **Zigbee Home Automation (ZHA)** est opérationnelle.
- La prise en charge multiprotocole est activée.

{% endstepContent %}
{% endprereq %}
{% endsteps %}

## Pour désactiver la prise en charge multiprotocole

{% steps %}
{% step "Configurer la prise en charge radio multiprotocole" %}
{% image "/static/img/connect-zbt-1/disable_multiprotocol_sc_01.png" "Capture d'écran montrant l'option Configurer la prise en charge radio multiprotocole IEEE 802.15.4" %}
{% stepContent %}

1. Accédez à **[Paramètres > Système > Matériel](https://my.home-assistant.io/redirect/hardware/)**.
2. Sous **Home Assistant SkyConnect**, sélectionnez **Configurer**.
3. Sélectionnez l'option **Configure IEEE 802.15.4 radio multiprotocol support**.

{% endstepContent %}
{% endstep %}

{% step "Supprimer la prise en charge multiprotocole" %}
{% image "/static/img/connect-zbt-1/disable_multiprotocol_sc_02.png" "Capture d'écran montrant l'option Configurer la prise en charge radio multiprotocole IEEE 802.15.4" %}
{% stepContent %}

1. Sélectionnez **Remove 802.15.4 radio multiprotocol support**.
2. Ensuite, cochez la case **Disable multiprotocol support**.
3. Patientez jusqu'à la fin de la configuration.

**Info** : vos appareils Zigbee continueront à fonctionner. Vos appareils Thread continueront à fonctionner uniquement si vous avez configuré un autre routeur de bordure Thread.

{% endstepContent %}
{% endstep %}
{% endsteps %}

## Sujets connexes

- [À propos des options de firmware](/hc/fr/articles/26124493529117)
- [Documentation de l'intégration Zigbee Home Automation](https://www.home-assistant.io/integrations/zha/) (en anglais)
- [Documentation de l'intégration Thread](https://www.home-assistant.io/integrations/thread/) (en anglais)
