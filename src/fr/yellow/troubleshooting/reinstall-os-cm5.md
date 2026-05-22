---
zendesk:
  article_id: 25485061432093
  name: Réinstaller Home Assistant Operating System sur Raspberry Pi CM5
  position: 90
  labels: yellow, troubleshooting
---

Note : il est très peu probable qu'il soit nécessaire de réinstaller Home Assistant OS. Avant de suivre cette procédure, assurez-vous d'utiliser le mécanisme d'effacement intégré de l'appareil.

## Conditions préalables

- Home Assistant Yellow avec un Raspberry Pi Compute Module 5 installé
- Connecté à Internet
- Câble USB-C
- [Réinitialiser l'appareil](/hc/fr/articles/25463622043165)

![Image montrant un Yellow, un câble USB-C et un Raspberry Pi Compute Module 5](/static/img/yellow/yellow_cm5_ucb-c.jpg)

## Ouvrir le boîtier

{% include 'yellow/yellow-open-case-cm5.md' %}

## Exécuter rpiboot

{% include 'yellow/yellow-install-rpiboot.md' %}

## Installer le logiciel Home Assistant sur le CM5

{% include 'yellow/yellow-install-haos-cm5.md' %}

## Remonter le Home Assistant Yellow

{% include 'yellow/yellow-reassemble-case.md' %}

## Configuration

{% include 'yellow/yellow-setup-cm5.md' %}

## Sujets connexes

- [Réinitialiser l'appareil](/hc/fr/articles/25463622043165)
- [Installateur Windows rpiboot depuis le GitHub Raspberry Pi](https://github.com/raspberrypi/usbboot/raw/master/win32/rpiboot_setup.exe) (en anglais)
- [rpiboot pour macOS et Linux depuis le code source](https://github.com/raspberrypi/usbboot?tab=readme-ov-file#building) (en anglais)
- [RPI imager depuis https://www.raspberrypi.com/software/](https://www.raspberrypi.com/software/) (en anglais)
- [Configuration initiale de Home Assistant](https://www.home-assistant.io/getting-started/onboarding/) (en anglais)
