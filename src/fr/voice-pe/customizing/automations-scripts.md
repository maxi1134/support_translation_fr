---
zendesk:
  article_id: 25935844321437
  name: Utiliser des scripts et des automatisations pour contrôler Home Assistant Voice Preview Edition - Exemples
  position: 10
  labels: voice pe, customizing
---

Vous pouvez utiliser des scripts et des automatisations pour contrôler l'appareil. Les étapes ci-dessous montrent quelques exemples de ce que vous pouvez faire.

<div class='videoWrapper'>
<iframe width="560" height="315" src="https://www.youtube.com/embed/QhhuCzbQEag" videotitle="Use automations and scripts to control Home Assistant Voice Preview Edition" frameborder="0" allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture" controls></iframe>
</div>

{% steps %}
{% step "Diffuser des annonces sur l'appareil" "Exemple 1" %}
{% image "/static/img/voice-pe/voice_script_announcement.png" "Capture d'écran montrant l'éditeur d'automatisation" %}
{% stepContent %}

Vous pouvez créer une automatisation ou un script pour diffuser une annonce sur l'appareil.

1. Allez dans [**Paramètres** > **Automatisations et scripts**](https://my.home-assistant.io/redirect/automations/) et créez une nouvelle automatisation.
2. Définissez votre déclencheur.
3. Sous **Alors faire**, sélectionnez **Ajouter une action** et, dans le menu, sélectionnez **Satellite Assist**.
4. Sélectionnez **Annoncer**.
5. Saisissez le message à diffuser et sélectionnez l'appareil sur lequel le diffuser.
6. Enregistrez l'automatisation.

Si vous préférez modifier en YAML, vous trouverez ci-dessous un exemple avec l'action [`assist_satellite.announce`](https://www.home-assistant.io/integrations/assist_satellite/#action-assist_satelliteannounce) (en anglais).

  ```yaml
  action: assist_satellite.announce
    data:
      message: The laundry is done
    target:
      entity_id: assist_satellite.home_assistant_voice_012345
  ```
{% endstepContent %}
{% endstep %}

{% step "Contrôler la couleur de l'anneau LED" "Exemple 2" %}
{% image "/static/img/voice-pe/voice_light_turn_on_script.png" "Capture d'écran montrant une automatisation lumière dans l'éditeur d'automatisation" %}
{% stepContent %}

Vous pouvez utiliser les actions [`light.turn_on`](https://www.home-assistant.io/integrations/light/#action-lightturn_on) (en anglais) et [`light.turn_off`](https://www.home-assistant.io/integrations/light/#action-lightturn_off) (en anglais) pour contrôler le voyant.

Vous pouvez l'activer ou le désactiver lorsqu'un événement se produit et définir la couleur et les effets.

  ```yaml
  action: light.turn_on
    data:
      rgb_color:
        - 255
        - 105
        - 180
    target:
      entity_id: light.home_assistant_voice_012345_led_ring
  action: light.turn_off
  target:
    entity_id: light.home_assistant_voice_012345_led_ring
  ```

{% endstepContent %}
{% endstep %}

{% step "Changer l'assistant sélectionné" "Exemple 3" %}
{% image "/static/img/voice-pe/voice_select_assistant_spanish.png" "Image montrant l'éditeur d'automatisation" %}
{% stepContent %}

1. Pour sélectionner un autre assistant lorsqu'un événement se produit, utilisez l'action [`select.select_option`](https://www.home-assistant.io/integrations/select/#action-selectselect_option) (en anglais). Par exemple, à la pression d'un bouton.

  ```yaml
  action: select.select_option
    data:
      option: preferred
    target:
      entity_id: select.home_assistant_voice_012345_assist_pipeline
  ```

2. Sous **Options**, saisissez le nom de l'assistant vocal.
   - Veillez à l'écrire exactement comme vous l'avez nommé. Par exemple `Spanish`.
3. Pour apprendre à configurer une automatisation basée sur une pression de bouton, suivez les étapes décrites dans [Automatiser sur la pression d'un bouton](https://www.home-assistant.io/integrations/event/#automating-on-a-button-press) (en anglais).
   - **Info** : ces instructions sont basées sur un appareil Matter. Le processus est très similaire pour les autres appareils dotés d'un bouton.

{% endstepContent %}
{% endstep %}

{% step "Changer le mot d'activation" "Exemple 4 :" %}
{% image "/static/img/voice-pe/voice_select_wake_word_mycroft.png" "Capture d'écran montrant une automatisation pour changer le mot d'activation en Mycroft" %}
{% stepContent %}

1. Pour sélectionner un autre mot d'activation lorsqu'un événement se produit, utilisez l'action [`select.select_option`](https://www.home-assistant.io/integrations/select/#action-selectselect_option) (en anglais).

  ```yaml
  action: select.select_option
    data:
      option: Okay Nabu
    target:
      entity_id: select.home_assistant_voice_012345_wake_word
  ```

2. Sous **Options**, saisissez le mot d'activation préféré. Les options par défaut sont `Hey Jarvis`, `Hey Mycroft` et `Okay Nabu`.
   - Veillez à l'écrire exactement comme vous l'avez nommé.

{% endstepContent %}
{% endstep %}
{% endsteps %}

## Sujets connexes

- [Entités d'événement Home Assistant](https://www.home-assistant.io/integrations/event/) (en anglais)
- [Automatiser sur la pression d'un bouton](https://www.home-assistant.io/integrations/event/#automating-on-a-button-press) (en anglais)
- [Action `assist_satellite.announce`](https://www.home-assistant.io/integrations/assist_satellite/#action-assist_satelliteannounce) (en anglais)
- [Action `select.select_option`](https://www.home-assistant.io/integrations/select/#action-selectselect_option) (en anglais)
- [Action `light.turn_on`](https://www.home-assistant.io/integrations/light/#action-lightturn_on) (en anglais)
