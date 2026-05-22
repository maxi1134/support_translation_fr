---
zendesk:
  article_id: 25938245892765
  name: Connecter un capteur au port Grove du Home Assistant Voice Preview Edition
  position: 20
  labels: voice pe, customizing
productName: "Home Assistant Voice Preview Edition"
---

Le [port Grove](https://wiki.seeedstudio.com/Grove_System/) (en anglais) offre un moyen simple de connecter un capteur ; il fournit à la fois l'alimentation et la connexion de données. Avec une légère modification de la configuration du {{ productName }}, Home Assistant peut alors détecter le capteur et commencer à l'utiliser. Cette page fournit les détails de configuration pour quelques capteurs sélectionnés.

[Grove](https://wiki.seeedstudio.com/Grove_System/) (en anglais) est un système modulaire de prototypage de Seeed. Il utilise un connecteur standardisé qui vous permet de connecter des appareils sans souder.

{% hazard "notice" %}

**Risque de dommage à l'équipement**

- Connecter des appareils au port Grove et réinstaller votre propre firmware peut annuler la garantie.

{% endhazard %}

## Conditions préalables

{% steps %}
{% prereq %}
{% image "/static/img/voice-pe/voice_grove_port_detail.png" "Vue détaillée du port Grove" %}
{% stepContent %}

- Home Assistant Voice Preview Edition configuré et en fonctionnement dans Home Assistant
- Le port Grove ouvert
- Un ou plusieurs capteurs externes, tels que :
  - Capteur de température, d'humidité et de pression atmosphérique [M5Stack SHT40-BMP280](https://shop.m5stack.com/products/env-iv-unit-with-temperature-humidity-air-pressure-sensor-sht40-bmp280) (en anglais)
  - Capteur de mouvement [M5Stack PIR](https://shop.m5stack.com/products/pir-module) (en anglais)
  - Capteur de gaz TVOC, eCO2 [M5Stack SGP30](https://shop.m5stack.com/products/tvoc-eco2-gas-unit-sgp30) (en anglais)
  - Capteur de lumière ambiante [M5Stack BH1750](https://shop.m5stack.com/products/dlight-unit-ambient-light-sensor-bh1750fvi-tr) (en anglais)
- Si vous ajoutez plus d'un capteur, vous avez besoin d'un module d'extension comme ce [hub Grove](https://shop.m5stack.com/products/mini-hub-module?srsltid=AfmBOooKdCNWJPf90Wr25-jC_8QqbrVeqc3gzZ678-yi4396Cc1q792_) (en anglais)

{% endstepContent %}
{% endprereq %}
{% endsteps %}

## Pour connecter un capteur au port Grove

{% steps %}
{% step "Prendre le contrôle de l'appareil dans l'application ESPHome" %}
{% image "/static/img/voice-pe/voice_esphome_take_control.png" "Capture d'écran de l'interface de l'application ESPHome" %}
{% stepContent %}

1. Allez dans [**Paramètres** > **Modules complémentaires**](https://my.home-assistant.io/redirect/supervisor_addon/?addon=5c53de3b_esphome) et installez l'application **ESPHome Device Builder**.
2. Lancez l'application et sélectionnez **Ouvrir l'interface web**.
3. Sur la carte **Home Assistant Voice**, sélectionnez **Take control** (Prendre le contrôle) et suivez les étapes de l'installateur.

{% endstepContent %}
{% endstep %}

{% step "Installer une nouvelle configuration de l'appareil" %}
{% image "/static/img/voice-pe/voice_esphome_device_config.png" "Capture d'écran du fichier de configuration YAML de voice" %}
{% stepContent %}

1. Pour ouvrir le fichier de configuration de l'appareil, sur la carte **Home Assistant Voice**, sélectionnez **Edit** (Modifier).
2. Dans le fichier de configuration, sous packages, ajoutez la configuration du capteur.
   - Dans cet exemple, nous ajoutons la configuration du [capteur de température, d'humidité et de pression atmosphérique M5Stack SHT40-BMP280](https://shop.m5stack.com/products/env-iv-unit-with-temperature-humidity-air-pressure-sensor-sht40-bmp280) (en anglais).

   ```yaml
   packages:
     grove-i2c: github://esphome/home-assistant-voice-pe/modules/grove-i2c.yaml
   sensor:
     - platform: sht4x
       i2c_id: grove_i2c
       temperature:
         name: Temperature
       humidity:
         name: Humidity

     - platform: bmp280_i2c
       i2c_id: grove_i2c
       address: 0x76
       pressure:
         name: Pressure
   ```

   - Pour d'autres capteurs, consultez la section sur les [Données de configuration pour les capteurs sélectionnés](#donnees-de-configuration-pour-les-capteurs-selectionnes).

3. Vous devez maintenant recompiler le firmware avec les nouveaux paramètres de configuration. Pour démarrer le processus, sélectionnez **Install** (Installer).
4. Attendez la fin de la compilation. Selon votre matériel, cela peut prendre un certain temps.

{% endstepContent %}
{% endstep %}

{% step "Connecter le capteur au port Grove" %}
{% image "/static/img/voice-pe/voice_grove_port_sensor_connected_small.jpg" "Image montrant un capteur connecté au port Grove" %}
{% stepContent %}

1. Débranchez l'appareil de l'alimentation.
2. Connectez le capteur au port Grove.
   - Faites attention au code couleur. Assurez-vous que le câble noir est connecté à la broche de masse (GND).
3. Rebranchez l'appareil à l'alimentation.

{% endstepContent %}
{% endstep %}

{% step "Ouvrir la page de l'intégration ESPHome" %}
{% image "/static/img/voice-pe/voice_esphome.png" "Capture d'écran montrant la liste d'appareils de l'intégration ESPHome" %}
{% stepContent %}

1. Allez dans [**Paramètres** > **Appareils et services**](https://my.home-assistant.io/redirect/integrations/) et sélectionnez l'intégration **ESPHome**.
2. Dans la liste, sous **Home Assistant Voice**, sélectionnez **Appareil**.

{% endstepContent %}
{% endstep %}

{% step "Consulter les données du capteur" %}
{% image "/static/img/voice-pe/voice_grove_port_sensor_data.png" "Capture d'écran des données du capteur" %}
{% stepContent %}

- Sur la page de l'appareil, sous **Capteurs**, vous pouvez consulter les nouvelles données du capteur.

{% endstepContent %}
{% endstep %}
{% endsteps %}

## Données de configuration pour les capteurs sélectionnés

Cette section présente quelques exemples de configuration pour des capteurs sélectionnés. Les informations de configuration doivent être ajoutées au fichier de configuration.

1. Pour ouvrir le fichier de configuration de l'appareil, sur la carte **Home Assistant Voice**, sélectionnez **Edit** (Modifier).
2. Dans le fichier de configuration, sous packages, ajoutez la configuration spécifique au capteur.

### Exemple 1 : capteur de mouvement PIR

Configuration pour le capteur de mouvement [M5Stack PIR](https://shop.m5stack.com/products/pir-module) (en anglais).

  ```yaml
  packages:
    grove-power: github://esphome/home-assistant-voice-pe/modules/grove-power.yaml
  binary_sensor:
    - platform: gpio
      pin:
        number: 2
      name: Motion
      device_class: motion
  ```

### Exemple 2 : capteur de gaz TVOC, eCO2 SGP30

Configuration pour le capteur de gaz TVOC, eCO2 [M5Stack SGP30](https://shop.m5stack.com/products/tvoc-eco2-gas-unit-sgp30) (en anglais).

  ```yaml
  packages:
    grove-i2c: github://esphome/home-assistant-voice-pe/modules/grove-i2c.yaml
  sensor
    - platform: sgp30
      i2c_id: grove_i2c
      tvoc:
        name: "TVOC"
      eco2:
        name: "eCO2"
  ```

### Exemple 3 : capteur de lumière ambiante BH1750

Configuration pour le capteur de lumière ambiante [M5Stack BH1750](https://shop.m5stack.com/products/dlight-unit-ambient-light-sensor-bh1750fvi-tr) (en anglais).

  ```yaml
  packages:
    grove-i2c: github://esphome/home-assistant-voice-pe/modules/grove-i2c.yaml
  sensor:
    - platform: bh1750
      i2c_id: grove_i2c
      name: "Light Intensity"
  ```

## Sujets connexes

- [Capteur de température, d'humidité et de pression atmosphérique M5Stack SHT40-BMP280](https://shop.m5stack.com/products/env-iv-unit-with-temperature-humidity-air-pressure-sensor-sht40-bmp280) (en anglais)
- [Capteur de mouvement M5Stack PIR](https://shop.m5stack.com/products/pir-module) (en anglais)
- [Capteur de gaz TVOC, eCO2 M5Stack SGP30](https://shop.m5stack.com/products/tvoc-eco2-gas-unit-sgp30) (en anglais)
- [Capteur de lumière ambiante M5Stack BH1750](https://shop.m5stack.com/products/dlight-unit-ambient-light-sensor-bh1750fvi-tr) (en anglais)
- [Qu'est-ce que l'écosystème Grove de Seeed](https://wiki.seeedstudio.com/Grove_System/) (en anglais)
