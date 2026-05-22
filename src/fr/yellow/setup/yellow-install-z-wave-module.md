---
zendesk:
  article_id: 29750981827229
  name: Installer un module Raspberry Pi Z-Wave sur Home Assistant Yellow
  description: Comment installer un module Raspberry Pi Z-Wave sur Home Assistant Yellow
  position: 50
  labels: yellow, z-wave
---

Instructions pour installer un module Raspberry Pi Z-Wave sur Home Assistant Yellow. Cette procédure peut vous aider à démarrer si vous avez déjà l'un des chapeaux série 700 listés ci-dessous.

{% callout "tip" %}

Si vous débutez avec Z-Wave, il est recommandé d'utiliser un adaptateur série 800, comme le [Home Assistant Connect ZWA-2](https://www.home-assistant.io/connect/zwa-2/) (en anglais).

- De manière générale, il est recommandé d'utiliser un adaptateur USB. Pour plus d'informations, consultez la [documentation sur les contrôleurs Z-Wave pris en charge dans Home Assistant](https://www.home-assistant.io/docs/z-wave/controllers/) (en anglais).

{% endcallout %}

Cette procédure a été testée avec les modules suivants :

- Aeotec Z-Pi 7 Raspberry Pi HAT/Shield
- Z-Wave.Me RaZberry 7
- Z-Wave.Me RaZberry 7 Pro

## Pour installer un module Raspberry Pi Z-Wave sur Home Assistant Yellow

1. Assurez-vous que le module est correctement positionné sur le Home Assistant Yellow.

    ![Aeotec Z-Pi 7 sur Home Assistant Yellow](/static/img/yellow/zpi-7-yellow.jpg)

2. [Refermez soigneusement le boîtier](/hc/fr/articles/25298668266269) (voir la section Remonter votre Home Assistant Yellow) et mettez le Home Assistant Yellow sous tension.
3. Suivez la procédure pour [configurer un serveur Z-Wave JS](https://www.home-assistant.io/integrations/zwave_js/#setting-up-a-z-wave-js-server) (en anglais).
   - À l'étape 2, suivez les étapes de configuration manuelle pour installer l'intégration Z-Wave.
   - Lorsqu'on vous demande de choisir un **chemin d'appareil**, choisissez `ttyAMA0`.

## Sujets connexes

- [Intégration Z-Wave dans Home Assistant](https://www.home-assistant.io/integrations/zwave_js/) (en anglais)
- [Home Assistant Connect ZWA-2](https://www.home-assistant.io/connect/zwa-2/) (en anglais)
