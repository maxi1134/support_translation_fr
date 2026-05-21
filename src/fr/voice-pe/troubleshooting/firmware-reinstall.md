---
zendesk:
  article_id: 25800241218717
  name: Réinstaller le firmware sur Home Assistant Voice Preview Edition
  position: 30
  labels: voice pe, troubleshooting, reinstall
---

Il n'est habituellement pas nécessaire de réinstaller le firmware. Ne suivez cette procédure que si vous avez une bonne raison de le faire. Normalement, vous recevez une notification de mise à jour pour le logiciel du Home Assistant Voice Preview Edition, comme pour toute autre mise à jour Home Assistant.

## Pour réinstaller le firmware

{% steps %}
{% step "Connecter l'appareil à votre ordinateur" %}
{% image "/static/img/voice-pe/voice_esp_connect_usb.png" "Capture d'écran montrant la liste des appareils USB" %}
{% stepContent %}

   1. Prenez un câble USB-C et connectez l'appareil à votre ordinateur.
   2. Ouvrez la [page de l'installateur web ESPHome pour Home Assistant Voice Preview Edition](https://esphome.github.io/home-assistant-voice-pe/) (en anglais).
      - **Info** : la page de l'installateur web est un outil qui vous permet d'installer le firmware sur votre appareil.
   3. Sur la page de l'installateur web, sélectionnez **Connect** (Connecter) et sélectionnez l'appareil dans la liste des appareils USB.
   4. Sélectionnez à nouveau **Connect** (Connecter).

{% endstepContent %}
{% endstep %}

{% step "Installer le firmware" %}
{% image "/static/img/voice-pe/voice_esp_install.png" "Capture d'écran de l'assistant d'installation" %}
{% stepContent %}

   1. Sélectionnez **Install** (Installer) et suivez l'assistant.
   2. Lorsque vous y êtes invité, saisissez les identifiants de votre réseau Wi-Fi.
      - Si vous avez des SSID (noms de réseau Wi-Fi) différents pour les réseaux 2,4&nbsp;GHz et 5&nbsp;GHz, veillez à utiliser les identifiants du réseau 2,4&nbsp;GHz, car l'appareil ne peut pas se connecter aux réseaux Wi-Fi 5&nbsp;GHz.
   3. Félicitations ! Vous avez réussi à réinstaller le firmware.
      - **Dépannage** : si la réinstallation n'a pas réussi, essayez de [réinstaller le firmware depuis le mode bootloader](/hc/fr/articles/25800285426589).
   4. Pour ajouter l'appareil à Home Assistant, suivez les étapes des [premiers pas](/hc/fr/articles/25918770371229).

{% endstepContent %}
{% endstep %}
{% endsteps %}

## Sujets connexes

- [Page de l'installateur web ESPHome pour Home Assistant Voice Preview Edition](https://esphome.github.io/home-assistant-voice-pe/) (en anglais)
- [Réinstaller le firmware depuis le mode bootloader](/hc/fr/articles/25800285426589)
- [Premiers pas avec Home Assistant Voice Preview Edition](/hc/fr/articles/25918770371229)
