---
zendesk:
  article_id: 25606333033501
  name: Home Assistant Yellow Kit avec CM5
  description: Premiers pas avec un Home Assistant Yellow Kit équipé d'un Raspberry Pi Compute Module 5
  position: 10
  labels: yellow, getting started, kit, CM5
---

## Conditions préalables

{% steps %}
{% prereq %}
{% image "/static/img/yellow/cm5_kit.jpg" "Image montrant le Home Assistant Yellow avec un Raspberry Pi Compute Module 5, le sachet de montage du dissipateur, un câble Ethernet, une alimentation, une clé USB et un disque SSD M.2 NVMe" %}
{% stepContent %}

- Home Assistant Yellow
- Sachet de montage du dissipateur thermique
- Câble Ethernet
- Alimentation (12&nbsp;V / 2&nbsp;A) (Non incluse si vous avez un kit PoE)

De plus, assurez-vous d'avoir les éléments suivants qui ne font pas partie du kit :

- Raspberry Pi Compute Module 5 (CM5)
- Câble USB-C
- Si vous utilisez le PoE, assurez-vous que votre routeur ou commutateur fournit le PoE sur ce port

{% include "fragments/notice-dont-use-screws.md" %}

{% endstepContent %}
{% endprereq %}
{% endsteps %}

## Ouvrir le boîtier

{% include 'yellow/yellow-open-case-cm5.md' %}

## Mettre en place le Raspberry Pi Compute Module 5

{% include "fragments/notice-dont-use-screws.md" %}

{% include 'yellow/yellow-reseat-cm5.md' %}

## Installer et exécuter rpiboot

{% include 'yellow/yellow-install-rpiboot.md' %}

## Installer Home Assistant OS avec Raspberry Pi Imager

{% include 'yellow/yellow-install-haos-cm5.md' %}

## Remonter votre Home Assistant Yellow

{% include 'yellow/yellow-reassemble-case.md' %}

## Configuration

{% include 'yellow/yellow-setup-cm5.md' %}

## Sujets connexes

- [Configuration initiale de Home Assistant](https://www.home-assistant.io/getting-started/onboarding/) (en anglais)
- [Logiciel Raspberry Pi](https://www.raspberrypi.com/software/) (en anglais)
- [Installateur Windows de rpiboot](https://github.com/raspberrypi/usbboot/raw/master/win32/rpiboot_setup.exe) (en anglais)
- [rpiboot depuis le code source](https://github.com/raspberrypi/usbboot?tab=readme-ov-file#building) (en anglais)
