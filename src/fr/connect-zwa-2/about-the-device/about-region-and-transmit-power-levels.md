---
zendesk:
  article_id: 29081378073501
  name: Home Assistant Connect ZWA-2 - À propos de la région de fréquence radio et des niveaux de puissance d'émission
  position: 40
  labels: connect zwa-2
---

La fréquence radio et le niveau de puissance d'émission utilisés par les appareils Z-Wave dépendent de votre région.

- Par défaut, la fréquence radio du Home Assistant Connect ZWA-2 est réglée sur **EU Long Range**.

- Le niveau de puissance d'émission est configuré pour l'Europe.

## À propos des niveaux de puissance d'émission

Si vous utilisez Home Assistant avec l'application **Z-Wave JS**, la région de fréquence radio et les niveaux de puissance d'émission sont configurés automatiquement. Vous n'avez rien à faire.

Si vous utilisez un autre hub (autre que Home Assistant), ou si vous utilisez l'application **Z-Wave JS UI** (à la place de **Z-Wave JS**), vous devrez peut-être modifier la région de fréquence radio et les niveaux de puissance d'émission. L'emplacement des paramètres dépend de votre hub.

Il existe 3 valeurs de puissance d'émission paramétrables :

- [Niveau de puissance d'émission normal](#niveau-de-puissance-demission-normal) (parfois appelé niveau de puissance TX)
- [Niveau de puissance d'émission Long Range maximum](#niveau-de-puissance-demission-long-range-maximum)
- [Calibration du niveau de puissance](#calibration-du-niveau-de-puissance) (aussi appelée « puissance mesurée à 0 dBm »)

### Niveau de puissance d'émission normal

Dépend de la région :

- **UE :** +13 dBm
- **États-Unis :** -1 dBm
- **Reste du monde :** inconnu (vous pouvez essayer les niveaux de l'UE)

### Niveau de puissance d'émission Long Range maximum

Dépend de la région :

- **UE :** +14 dBm
- **États-Unis :** +20 dBm
- **Reste du monde :** ne s'applique pas (Long Range n'est disponible qu'en UE/États-Unis pour l'instant)

### Calibration du niveau de puissance

À ne pas modifier. La calibration du niveau de puissance est spécifique au matériel. Pour le Home Assistant Connect&nbsp;ZWA-2, elle doit être de 0&nbsp;dBm.

## Sujets connexes

- [Forcer la région de fréquence radio et les niveaux de puissance d'émission](/hc/fr/articles/29059418289821)
- [Migrer un réseau Z-Wave existant vers Home Assistant Connect ZWA-2](/hc/fr/articles/29529265751965)
- [Utiliser Home Assistant Connect ZWA-2 sans Home Assistant](/hc/fr/articles/29447110878493)
- [Régions mondiales Z-Wave](https://www.silabs.com/wireless/z-wave/global-regions) (en anglais)
- [À propos de l'appareil](/hc/fr/articles/29190222644509)
