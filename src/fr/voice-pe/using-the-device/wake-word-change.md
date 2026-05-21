---
zendesk:
  article_id: 25775743017629
  name: Modifier le mot d'activation du Home Assistant Voice Preview Edition
  position: 80
  labels: voice pe, operation, using the device, change wake word
---

{% steps %}
{% step "Ouvrir la page de l'intégration" %}
{% image "/static/img/voice-pe/voice_esphome.png" "Capture d'écran de la liste des appareils" %}
{% stepContent %}

   1. Allez dans [**Paramètres** > **Appareils et services**](https://my.home-assistant.io/redirect/integrations/) et sélectionnez l'intégration **ESPHome**.
   2. Dans la liste, sous **Home Assistant Voice**, sélectionnez **Appareil**.

{% endstepContent %}
{% endstep %}

{% step "Sélectionner votre mot d'activation" %}
{% image "/static/img/voice-pe/voice_config_change_wake_word.png" "Capture d'écran montrant le sélecteur du mot d'activation" %}
{% stepContent %}

   - Sur la page de l'appareil, sous **Configuration**, sélectionnez votre mot d'activation.
      - Les options par défaut sont `Hey Jarvis`, `Hey Mycroft` et `Okay Nabu`.

{% endstepContent %}
{% endstep %}
{% endsteps %}

## Sujets connexes

- [Activer ou désactiver le son d'activation](/hc/fr/articles/25774481113629)
- [Converser sans mot d'activation](/hc/fr/articles/25775805328029)
