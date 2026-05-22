---
zendesk:
  article_id: 34864630493469
  name: Utiliser votre Connect ZWA-2 via Wi-Fi ou PoE
  position: 90
  labels: connect zwa-2, getting started
---

Ce guide explique comment utiliser la fonctionnalité **Portable Z-Wave** pour le **Home Assistant Connect ZWA-2**. Ce firmware expérimental vous permet de placer votre adaptateur Z-Wave n'importe où dans votre maison — loin de votre serveur Home Assistant — en communiquant par Wi-Fi ou Ethernet (PoE).

## Vue d'ensemble

Les adaptateurs Z-Wave standard doivent être branchés directement sur le port USB de votre hub. Portable Z-Wave dépasse cette limitation en utilisant la puce ESP32-S3 intégrée au ZWA-2 pour gérer la communication sensible à la latence, et en transmettant le reste des données via votre réseau local grâce à ESPHome.

Portable Z-Wave est conçu pour être hautement compatible et sans interférences. Comme Z-Wave et Wi-Fi fonctionnent sur des fréquences radio totalement différentes, l'utilisation du ZWA-2 via Wi-Fi ne provoquera pas d'interférences sans fil.

## Options de configuration

Vous pouvez déployer Portable Z-Wave de deux manières :

- **Mode Wi-Fi** : le ZWA-2 utilise sa puce Wi-Fi interne. Vous n'avez besoin que d'une source d'alimentation USB (5&nbsp;V 1&nbsp;A).
- **Mode PoE** : le ZWA-2 est branché à une carte de développement externe (comme la Waveshare ESP32-S3-ETH) qui prend en charge le Power-over-Ethernet.

## Étapes d'installation

1. Rendez-vous sur le [site Toolbox du Connect ZWA-2 de l'Open Home Foundation](https://toolbox.openhomefoundation.org/home-assistant-connect-zwa-2/) (en anglais).
2. Branchez l'adaptateur à votre ordinateur à l'aide du câble USB inclus.
3. Sélectionnez l'option d'installation Portable Z-Wave. L'assistant de la Toolbox vous guidera pour connecter l'appareil à votre réseau.
4. Une fois flashé et connecté, Home Assistant devrait découvrir l'appareil automatiquement via les intégrations ESPHome et Z-Wave.
5. Emplacement final :
   - **Pour le Wi-Fi** : déplacez le ZWA-2 à son emplacement définitif et branchez-le à un adaptateur d'alimentation USB.
   - **Pour le PoE** : connectez le ZWA-2 à votre carte de développement compatible PoE et branchez le câble Ethernet.

**Utilisation avec d'autres systèmes**

De plus, cette configuration n'est pas strictement limitée à Home Assistant ; elle est compatible avec toute plateforme exécutant Z-Wave JS v15.15.0 ou plus récent en se connectant à l'adresse de l'appareil esphome://\<IP\_DU\_ZWA-2\>.
