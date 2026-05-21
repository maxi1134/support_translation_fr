---
zendesk:
  article_id: 31368700350109
  name: Voyant d'état (LED) du Home Assistant Connect ZBT-2
  position: 30
  labels: connect-zbt-2, about-the-device
---

Les motifs lumineux suivants servent à indiquer un état sur le Home Assistant Connect&nbsp;ZBT-2 :

{% steps %}

{% step "Éteint" "État" %}
{% stepContent %}

- La plupart du temps, le voyant d'état est éteint.
- Cela signifie que l'appareil est connecté à un réseau Zigbee ou Thread et fonctionne normalement.
- Le voyant est également éteint si l'appareil est hors tension.

{% endstepContent %}
{% endstep %}

{% step "Pulsation" "État" %}
{% stepContent %}

- L'appareil est en cours de connexion à un réseau Zigbee ou Thread.

{% endstepContent %}
{% endstep %}

{% step "Clignotement rapide" "État" %}
{% stepContent %}

**Orientation d'antenne non optimale**
- Si le voyant d'état clignote rapidement, l'appareil n'est pas monté correctement.
- Remontez l'appareil de manière à ce que l'antenne soit en position verticale.
- Cela ne se produit qu'au cours de la configuration initiale. Une fois la connexion au réseau établie, le voyant d'état restera éteint.

{% endstepContent %}
{% endstep %}
{% endsteps %}
