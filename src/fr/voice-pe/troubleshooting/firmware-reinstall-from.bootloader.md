---
zendesk:
  article_id: 25800285426589
  name: Réinstaller le firmware du Home Assistant Voice Preview Edition depuis le mode bootloader
  position: 40
  labels: voice pe, troubleshooting, reinstall
---

Réinstaller le firmware depuis le mode bootloader est une **mesure extrême**. Ne faites cela que si vous avez essayé et échoué avec les étapes de [réinstallation du firmware](/hc/fr/articles/25800241218717).

## Conditions préalables

{% steps %}
{% prereq %}
{% image "/static/img/voice-pe/voice_prereqs_02.png" "Illustration des conditions préalables" %}
{% stepContent %}

- Home Assistant Voice Preview Edition.
- Câble USB-C et alimentation USB (ces éléments ne sont pas inclus dans la boîte).
- Installation Home Assistant opérationnelle.
  - Si Home Assistant n'est pas encore installé, consultez la [documentation d'installation](https://www.home-assistant.io/installation/) (en anglais) pour obtenir les instructions.
  - Vous êtes connecté avec un utilisateur disposant des droits d'administrateur sur Home Assistant.
    - Pour vérifier si un utilisateur a les droits d'administrateur, vous devez vous-même être connecté avec ces droits.
    - Allez dans [**Paramètres** > **Personnes**](https://my.home-assistant.io/redirect/people/) et vérifiez les paramètres de cet utilisateur.
- Ce guide a été testé avec [Home Assistant Operating System](https://www.home-assistant.io/docs/glossary/#home-assistant-operating-system) (en anglais) sur [Home Assistant Yellow](https://www.home-assistant.io/yellow/) (en anglais) et sur [Home Assistant Green](https://www.home-assistant.io/green/) (en anglais).
- Le mot de passe de votre réseau Wi-Fi.

{% endstepContent %}
{% endprereq %}
{% endsteps %}

## Pour réinstaller le firmware depuis le mode bootloader

{% steps %}
{% step "Passer en mode bootloader" %}
{% image "/static/img/voice-pe/voice_authorize.png" "Image montrant une main appuyant sur le bouton central" %}
{% stepContent %}

   1. Débranchez l'appareil de l'alimentation.
   2. Maintenez le bouton enfoncé.
   3. Connectez l'appareil à votre ordinateur.
   4. Maintenez le bouton enfoncé pendant un court moment, puis relâchez-le.
      - Aucune LED ni aucun son ne l'indique, mais l'appareil est désormais en mode bootloader.

{% endstepContent %}
{% endstep %}

{% step "Ouvrir la page de l'installateur web" %}
{% image "/static/img/voice-pe/voice_esp_connect_usb.png" "Capture d'écran montrant la liste des appareils USB" %}
{% stepContent %}

   1. Ouvrez la page de l'installateur web ESPHome pour Home Assistant Voice Preview Edition.
      - **Info** : l'installateur web est un outil qui vous permet d'installer un logiciel sur votre appareil.
   2. Sur la page de l'installateur web, sélectionnez **Connect** (Connecter) et sélectionnez l'appareil dans la liste des appareils USB.
   3. Sélectionnez à nouveau **Connect** (Connecter).

{% endstepContent %}
{% endstep %}

{% step "Installer le firmware" %}
{% image "/static/img/voice-pe/voice_esp_connect_usb.png" "Capture d'écran montrant la liste des appareils USB" %}
{% stepContent %}

   1. Sélectionnez **Install** (Installer) et suivez l'assistant.
   2. Une fois l'installation terminée, redémarrez l'appareil :
   3. Débranchez le câble USB-C et rebranchez-le.
   4. Pour ajouter l'appareil à Home Assistant, suivez les étapes des [premiers pas](/hc/fr/articles/25918770371229).

{% endstepContent %}
{% endstep %}
{% endsteps %}

## Sujets connexes

- [Réinstaller le firmware du Home Assistant Voice Preview Edition](/hc/fr/articles/25800241218717)
- [Documentation d'installation Home Assistant](https://www.home-assistant.io/installation/) (en anglais)
- [Premiers pas avec Home Assistant Voice Preview Edition](/hc/fr/articles/25918770371229)
