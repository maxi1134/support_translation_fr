---
zendesk:
  article_id: 29059418289821
  name: Forcer la région de fréquence radio et les niveaux de puissance d'émission du Home Assistant Connect ZWA-2
  position: 100
  labels: connect zwa-2
---

La fréquence radio et le niveau de puissance d'émission utilisés par les appareils Z-Wave dépendent de votre région.

Par défaut, la fréquence radio du Home Assistant Connect ZWA-2 est réglée sur EU Long Range. Le niveau de puissance d'émission est configuré pour l'Europe. Home Assistant ajuste automatiquement ces paramètres pour correspondre à la région où vous êtes situé, mais si vous utilisez le Connect ZWA-2 sans Home Assistant, vous devrez les régler manuellement.

## Scénario 1 : utiliser l'appareil avec Home Assistant et l'application Z-Wave JS

Si vous utilisez l'application **Z-Wave JS**, vous n'avez rien à faire.

- L'application Z-Wave JS ajuste automatiquement la région en fonction de l'emplacement défini pour votre hub Home Assistant.
  - Cela signifie que la fréquence radio et le niveau de puissance d'émission sont définis automatiquement pour votre région.
  - Si vous ne savez pas si vous utilisez l'application **Z-Wave JS** :
    - Allez dans [**Paramètres** > **Modules complémentaires**](https://my.home-assistant.io/redirect/supervisor/) et recherchez l'application [**Z-Wave JS**](https://my.home-assistant.io/redirect/supervisor_addon/?addon=core_zwave_js).
    - Dans le coin supérieur droit, une icône verte « lecture » indique que l'application est installée et en cours d'exécution.

- Si nécessaire, vous pouvez forcer la région de fréquence radio dans l'application **Z-Wave JS**. Pour ce faire, suivez les [étapes de la documentation Z-Wave](https://www.home-assistant.io/integrations/zwave_js/#overriding-the-radio-frequency-region-of-the-adapter-in-the-z-wave-js-app) (en anglais).

## Scénario 2 : utiliser l'appareil avec l'application Z-Wave JS UI ou une autre plateforme d'automatisation (sans Home Assistant)

Si vous utilisez le Home Assistant Connect ZWA-2 avec l'application **Z-Wave JS UI** ou une autre plateforme d'automatisation, vous pouvez y modifier la région de fréquence radio et le niveau de puissance d'émission.

- L'emplacement des paramètres dépend de votre hub.
- Consultez la section [À propos des niveaux de puissance d'émission](/hc/fr/articles/29081378073501) pour trouver les bonnes valeurs.

## Note sur les appareils

- La fréquence des appareils ne peut pas être modifiée. Veillez à acheter des appareils spécifiques à votre région.

## Sujets connexes

- [À propos des niveaux de puissance d'émission](/hc/fr/articles/29081378073501)
- [Documentation Z-Wave sur le forçage de la région de fréquence radio](https://www.home-assistant.io/integrations/zwave_js/#overriding-the-radio-frequency-region-of-the-adapter-in-the-z-wave-js-app) (en anglais)
- [Migrer un réseau Z-Wave existant vers Home Assistant Connect ZWA-2](/hc/fr/articles/29529265751965)
- [Régions mondiales Z-Wave](https://www.silabs.com/wireless/z-wave/global-regions) (en anglais)
