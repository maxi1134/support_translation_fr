---
zendesk:
  article_id: 25455132549661
  name: Repositionner le Raspberry Pi Compute Module 5 sur Home Assistant Yellow
  position: 120
  labels: yellow, troubleshooting
---


## Conditions préalables

{% steps %}
{% prereq %}
{% image "/static/img/yellow/cm5_reseat_tools_350.jpg" "Home Assistant Yellow et pinces à bec plat" %}
{% stepContent %}

- Home Assistant Yellow avec Compute Module installé, hors tension
- Pinces à bec plat

{% include "fragments/notice-dont-use-screws.md" %}

{% endstepContent %}
{% endprereq %}
{% endsteps %}


## Ouvrir le boîtier

{% include 'yellow/yellow-open-case-cm5.md' %}

## Retirer le Raspberry Pi Compute Module 5

{% include 'yellow/yellow-remove-cm.md' %}

## Repositionner le Raspberry Pi Compute Module 5

{% include "fragments/notice-dont-use-screws.md" %}

{% include 'yellow/yellow-reseat-cm5.md' %}

## Remonter votre Home Assistant Yellow

{% include 'yellow/yellow-reassemble-case.md' %}
