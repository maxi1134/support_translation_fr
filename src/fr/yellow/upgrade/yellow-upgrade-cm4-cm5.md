---
zendesk:
  article_id: 25607960026397
  name: Migrer depuis un Home Assistant Yellow Kit avec CM4 vers un CM5
  description: Mise à niveau d'un Home Assistant Yellow d'un Raspberry Pi Compute Module 4 vers un Raspberry Pi Compute Module 5
  position: 10
  labels: yellow, upgrade, migration
---

## Conditions préalables

{% steps %}
{% prereq %}
{% image "/static/img/yellow/cm5_prereqs.jpg" "Image montrant le Home Assistant Yellow, un Raspberry Pi Compute Module 5, un câble Ethernet, une alimentation, un câble USB-C et des pinces à bec plat" %}
{% stepContent %}

- Home Assistant Yellow
- Câble Ethernet

De plus, assurez-vous d'avoir les éléments suivants qui ne font pas partie du kit :

- Raspberry Pi Compute Module 5 (CM5)
- Câble USB-C
- Dissipateur thermique : vous pouvez utiliser le dissipateur livré avec le Yellow.
  - Vous pouvez aussi utiliser le Raspberry Pi Compute Module 5 Passive Cooler.
  - **Note** : le Raspberry Pi Compute Module 5 Active Cooler n'est pas pris en charge sur Home Assistant Yellow.
    - Aucun connecteur de ventilateur ne fournit les signaux 5&nbsp;V et PWM requis.
- Si vous utilisez le PoE, assurez-vous que votre routeur ou commutateur fournit le PoE sur ce port
- Optionnel : alimentation (12&nbsp;V / 2&nbsp;A, si le PoE n'est pas utilisé)
- Pinces à bec plat

{% endstepContent %}
{% endprereq %}
{% endsteps %}

## Préparer la migration

{% include 'yellow/yellow-migration-to-cm5-prep.md' %}
    - Avant de créer une sauvegarde, assurez-vous que l'eMMC de votre CM5 dispose d'une capacité de stockage suffisante :
      - Vérifiez l'espace disque utilisé sous [**Paramètres** > **Système** > **Stockage**](https://my.home-assistant.io/redirect/storage/).
        - S'il est supérieur à la capacité de l'eMMC, vous devez réduire la taille de votre instance.

## Ouvrir le boîtier

{% include 'yellow/yellow-open-case-cm5.md' %}

## Retirer le Raspberry Pi Compute Module 4

{% include 'yellow/yellow-remove-cm.md' %}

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

- [https://www.home-assistant.io/getting-started/onboarding/](https://www.home-assistant.io/getting-started/onboarding/) (en anglais)
- [Logiciel Raspberry Pi](https://www.raspberrypi.com/software/) (en anglais)
- [Installateur Windows de rpiboot](https://github.com/raspberrypi/usbboot/raw/master/win32/rpiboot_setup.exe) (en anglais)
- [rpiboot depuis le code source](https://github.com/raspberrypi/usbboot?tab=readme-ov-file#building) (en anglais)
