---
zendesk:
  article_id: 25550630605341
  name: Retirer le Raspberry Pi Compute Module du Home Assistant Yellow
  description: Comment retirer le Compute Module du Home Assistant Yellow
  position: 30
  labels: yellow, remove, CM4
---

Instructions pas à pas pour retirer le Compute Module du Home Assistant Yellow.

## Conditions préalables

{% steps %}
{% prereq %}
{% image "/static/img/yellow/unseat-cm4-tools.jpg" "Home Assistant Yellow et pinces à bec plat" %}
{% stepContent %}

- Home Assistant Yellow avec Compute Module installé, hors tension
- Pinces à bec plat

{% endstepContent %}
{% endprereq %}
{% endsteps %}

## Ouvrir le boîtier

{% include 'yellow/yellow-open-case-cm5.md' %}

## Retirer le Raspberry Pi Compute Module

{% include 'yellow/yellow-remove-cm.md' %}
