---
zendesk:
  article_id: 25455080088221
  name: Repositionner le Raspberry Pi Compute Module 4 sur Home Assistant Yellow
  position: 100
  labels: yellow, troubleshooting
---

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

## Retirer le Raspberry Pi Compute Module 4

{% include 'yellow/yellow-remove-cm.md' %}

## Repositionner le Raspberry Pi Compute Module 4

{% include 'yellow/yellow-reseat-cm4.md' %}

## Remonter votre Home Assistant Yellow

{% include 'yellow/yellow-reassemble-case.md' %}
