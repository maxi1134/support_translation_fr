---
zendesk:
  article_id: 25608059150237
  name: Migrer d'un CM4 Lite avec NVMe vers un CM5 Lite avec NVMe
  description: Mise à niveau d'un Home Assistant Yellow d'un Raspberry Pi Compute Module 4 avec NVMe vers un Raspberry Pi Compute Module 5 avec NVMe
  position: 30
  labels: yellow, upgrade, migration, NVMe, CM4 Lite, CM5 Lite
---

# Conditions préalables

{% steps %}
{% prereq %}
{% image "/static/img/yellow/cm5_prereqs.jpg" "Image montrant le Home Assistant Yellow, un Raspberry Pi Compute Module 5, un câble Ethernet, une alimentation, un câble USB-C et des pinces à bec plat" %}
{% stepContent %}

- Installation Home&nbsp;Assistant Yellow avec disque SSD NVMe et CM4 Lite
- Câble Ethernet

De plus, assurez-vous d'avoir les éléments suivants qui ne font pas partie du kit :

- Raspberry Pi Compute Module 5 Lite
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

## Ouvrir le boîtier

{% include 'yellow/yellow-open-case-cm5.md' %}

## Retirer le Raspberry Pi Compute Module 4

{% include 'yellow/yellow-remove-cm.md' %}

## Mettre en place le Raspberry Pi Compute Module 5

{% include "fragments/notice-dont-use-screws.md" %}

{% include 'yellow/yellow-reseat-cm5.md' %}

## Remonter votre Home Assistant Yellow

{% include 'yellow/yellow-reassemble-case.md' %}

## Mettre sous tension et terminer la migration

{% include 'yellow/yellow-powerup-cm5nvme.md' %}
