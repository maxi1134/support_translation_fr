---
zendesk:
  article_id: 25559796268829
  name: Installer le Raspberry Pi Compute Module 4 (CM4) sur Home Assistant Yellow
  description: Comment installer le Raspberry Pi Compute Module 4 (CM4) sur Home Assistant Yellow
  position: 20
  labels: yellow, setup, CM4
---

Instructions pas à pas pour installer le Raspberry Pi Compute Module 4 (CM4) sur Home Assistant Yellow.

## Conditions préalables

{% steps %}
{% prereq %}
{% image "/static/img/yellow/step-5-poe-unpacked.jpeg" "Image montrant le Home Assistant Yellow, le Raspberry Pi Compute Module 4 (CM4), le dissipateur thermique, les pads thermiques et les vis push pin" %}
{% stepContent %}

- 1 Raspberry Pi Compute Module 4 (CM4)
- 1 dissipateur thermique
- 2 pads thermiques
- 2 vis push pin

{% endstepContent %}
{% endprereq %}
{% endsteps %}

## Ouvrir le boîtier

{% include 'yellow/yellow-open-case-cm5.md' %}

## Installer le Raspberry Pi Compute Module 4

{% include 'yellow/yellow-install-cm4.md' %}

## Remonter votre Home Assistant Yellow

{% include 'yellow/yellow-reassemble-case.md' %}
