---
zendesk:
  article_id: 25549332241949
  name: Ajouter un SSD à un Yellow disposant d'une installation Home Assistant existante
  description: Comment ajouter un disque SSD M.2 NVMe à un Home Assistant Yellow avec une installation Home Assistant déjà existante
  position: 10
  labels: yellow, setup, SSD, NVMe
---

Instructions pas à pas pour ajouter un disque SSD M.2 NVMe à votre Home Assistant Yellow avec une installation Home Assistant existante.

## Conditions préalables

{% steps %}
{% prereq %}
{% image "/static/img/yellow/kit-poe-with-nvme.jpeg" "Home Assistant Yellow avec câble Ethernet, disque SSD M.2 NVMe et tournevis hexagonal n°1" %}
{% stepContent %}

- Home Assistant Yellow, hors tension
- Droits d'administrateur sur Home Assistant
- De plus, assurez-vous d'avoir les éléments suivants :

  - Disque SSD M.2 NVMe
  - Tournevis hexagonal n°&nbsp;1

{% endstepContent %}
{% endprereq %}
{% endsteps %}

## Ouvrir le boîtier

{% include 'yellow/yellow-open-case-cm5.md' %}

## Installer le disque NVMe

{% include 'yellow/yellow-install-nvme-cm4.md' %}

## Remonter votre Home Assistant Yellow

{% include 'yellow/yellow-reassemble-case.md' %}

## Déplacer le disque de données

{% include 'yellow/yellow-move-data-disk.md' %}

## Sujets connexes

- [Utiliser un disque de données externe](https://www.home-assistant.io/common-tasks/os/#using-external-data-disk) (en anglais)
