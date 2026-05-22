---
zendesk:
  article_id: 29190222644509
  name: À propos de Home Assistant Connect ZWA-2
  position: 20
  labels: connect zwa-2
---


Home Assistant Connect ZWA-2 est un adaptateur Z-Wave qui se connecte à votre hub Home Assistant via USB. Il permet à Home Assistant de constituer un réseau Z-Wave grâce à l'intégration Z-Wave incluse.

{% callout "important" %}

Home Assistant Connect ZWA-2 n'est pas un produit autonome.

- Il a été conçu pour fonctionner avec Home Assistant sur un hub de domotique (comme [Home Assistant Green](https://www.home-assistant.io/green/) (en anglais)) et l'application **Z-Wave JS**.
  - Vous pouvez l'utiliser sans Home Assistant : dans ce cas, [des étapes supplémentaires sont nécessaires](/hc/fr/articles/29059418289821).
- Un ou plusieurs appareils Z-Wave, tels que des interrupteurs, des variateurs ou des serrures.
- **Optionnel** : [l'application Home Assistant Companion](https://companion.home-assistant.io/) (en anglais) installée sur votre smartphone.
  - Note : l'application n'exécute pas Home Assistant. Elle se connecte à votre instance Home Assistant existante et vous permet d'interagir avec elle à distance.

{% endcallout %}

![Vue arrière du Home Assistant Connect montrant le connecteur USB-C](/static/img/connect-zwa-2/zwa-2-rear-view.png)

## Caractéristiques de l'appareil

- Le Home Assistant Connect ZWA-2 est doté d'une grande antenne optimisée pour atteindre des appareils que d'autres ne peuvent pas joindre.
- Comme le Home Assistant Connect ZWA-2 peut recevoir des signaux faibles, les communications sont plus fiables. Cela améliore à la fois la stabilité du réseau et l'autonomie des appareils.
- Le Home Assistant Connect ZWA-2 prend en charge les protocoles Z-Wave (maillage) et Z-Wave Long Range via des fréquences radio dédiées dans toutes les régions.
- Notez que par défaut, la fréquence radio du Home Assistant Connect ZWA-2 est réglée sur **EU Long Range**. Pour plus d'informations, consultez la section [À propos de la fréquence radio et de la puissance d'émission](/hc/fr/articles/29081378073501).

## Fonctionnalités clés

- Appareils pris en charge : Z-Wave 800 et antérieurs (y compris Z-Wave Plus et Plus V2), Z-Wave Long Range (uniquement en UE et aux États-Unis).
- Fonctionnalités prises en charge : Security 2 (S2), SmartStart, mises à jour du firmware Over-the-Air (OTA) et Over-the-Wire (OTW).
- Régions prises en charge : toutes les régions Z-Wave, y compris les États-Unis, l'UE et l'Australie. La prise en charge Long Range ne couvre actuellement que les régions des États-Unis et de l'UE.
- Puces internes : Silicon Labs ZG23 (puce Z-Wave série 800) et ESP32-S3 (pont USB-série).

## À propos de Z-Wave

- Z-Wave utilise une fréquence radio plus basse (~900&nbsp;MHz) que le Wi-Fi, Zigbee ou Thread. Les fréquences plus basses pénètrent généralement mieux les murs épais et portent plus loin.
- Z-Wave reste à l'écart du Wi-Fi et du Bluetooth, ce qui signifie moins de congestion et d'interférences.
- Z-Wave (maillage) et Z-Wave Long Range présentent chacun leurs propres avantages et cas d'utilisation.
- Z-Wave Long Range ne prend pas en charge un réseau maillé, mais permet des déploiements plus importants (des milliers d'appareils) et une meilleure portée, ce qui autorise l'ajout d'appareils plus éloignés.

## Sujets connexes

- [Vue d'ensemble de l'appareil](/hc/fr/articles/28670192316189)
- [Couleurs d'état (LED)](/hc/fr/articles/28670086157853)
- [Fiche technique](/hc/fr/articles/28689873798173)
- [Page produit](https://www.home-assistant.io/connect/zwa-2/) (en anglais)

### Premiers pas

- [Créer un nouveau réseau Z-Wave avec Home Assistant Connect ZWA-2 et Home Assistant](/hc/fr/articles/28685765309853)
- [Migrer un réseau Z-Wave existant vers Home Assistant Connect ZWA-2](/hc/fr/articles/29529265751965)
- [Utiliser Home Assistant Connect ZWA-2 sans Home Assistant](/hc/fr/articles/29447110878493)
- [Forcer la région de fréquence radio](/hc/fr/articles/29059418289821)
- [À propos de la fréquence radio et de la puissance d'émission](/hc/fr/articles/29081378073501)

### Documentation Home Assistant associée

- [Documentation de l'intégration Z-Wave](https://www.home-assistant.io/integrations/zwave_js/) (en anglais)
- [Documentation utilisateur Home Assistant](https://www.home-assistant.io/) (en anglais)
- [Installer Home Assistant sur un hub de domotique](https://www.home-assistant.io/installation/) (en anglais)
- [Application Home Assistant Companion](https://companion.home-assistant.io/) (en anglais)
