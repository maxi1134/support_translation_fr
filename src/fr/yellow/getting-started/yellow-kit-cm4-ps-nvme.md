---
zendesk:
  article_id: 25298668266269
  name: Home Assistant Yellow Kit avec CM4 et NVMe en option
  description: Home Assistant Yellow Kit avec un Raspberry Pi Compute Module 4 et un NVMe.
  position: 20
  labels: yellow, getting started, kit, CM4, NVMe
---

## Conditions préalables

{% steps %}
{% prereq %}
{% image "/static/img/yellow/kit-std-with-nvme.jpeg" "Image montrant le Home Assistant Yellow avec un Raspberry Pi Compute Module 4, le sachet de montage du dissipateur, un câble Ethernet, une alimentation, une clé USB et un disque SSD M.2 NVMe" %}
{% stepContent %}

- Home Assistant Yellow
- Sachet de montage du dissipateur thermique
- Câble Ethernet
- Alimentation (12&nbsp;V / 2&nbsp;A) (Non incluse si vous avez un kit PoE)

De plus, assurez-vous d'avoir les éléments suivants qui ne font pas partie du kit :

- Raspberry Pi Compute Module 4 (CM4)
- Clé USB
- Optionnel : disque SSD M.2 NVMe
- Tournevis hexagonal n°&nbsp;1

{% endstepContent %}
{% endprereq %}
{% endsteps %}

## Ouvrir le boîtier

{% include 'yellow/yellow-open-case-cm4.md' %}

## Installer le Raspberry Pi Compute Module 4

{% include 'yellow/yellow-install-cm4.md' %}

## Optionnel : installer le disque NVMe

{% include 'yellow/yellow-install-nvme-cm4.md' %}

## Remonter votre Home Assistant Yellow

{% include 'yellow/yellow-reassemble-case.md' %}

## Installer le logiciel Home Assistant sur le kit

{% include 'yellow/yellow-install-haos-cm4.md' %}

## Si vous disposez d'un NVMe : déplacer le disque de données

{% include 'yellow/yellow-move-data-disk.md' %}
