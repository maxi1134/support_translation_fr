---
zendesk:
  article_id: 29755187041565
  name: Migrer depuis un chapeau Z-Wave vers Home Assistant Connect ZWA-2
  position: 70
  labels: connect zwa-2
---

Si vous avez déjà un réseau Z-Wave fonctionnant avec Home Assistant et un chapeau Z-Wave (module GPIO), et que vous souhaitez migrer vers le Home Assistant Connect ZWA-2, suivez ces étapes. Les étapes sont très similaires à la migration normale, à quelques détails près.

## Conditions préalables

{% steps %}
{% prereq %}
{% image "/static/img/yellow/zpi-7-yellow.jpg" "Home Assistant Yellow avec un module GPIO installé" %}
{% stepContent %}

- Un hub de domotique Home Assistant avec un port USB 2.0, par exemple un Home Assistant Yellow.
- Un réseau Z-Wave fonctionnant sur Home Assistant via un chapeau Z-Wave (module GPIO), comme celui présenté sur l'image.
- Home Assistant Operating System avec Home Assistant 2025.8 ou plus récent installé sur votre hub de domotique.
- Home Assistant Connect ZWA-2 avec un câble USB-C vers USB-A (inclus dans la boîte).

{% endstepContent %}
{% endprereq %}
{% endsteps %}

## Pour migrer depuis un chapeau Z-Wave vers Home Assistant Connect ZWA-2

1. Pour l'essentiel, suivez les [étapes de migration](/hc/fr/articles/29529265751965), mais faites attention à ce qui suit :
2. Lorsque Home Assistant vous demande de débrancher l'ancien adaptateur, ne le faites pas !
   - Laissez le module Z-Wave en place et continuez.
   - Le retirer à ce stade nécessite l'arrêt du hub, ce qui annulerait la migration.
3. Une fois la migration terminée, éteignez votre hub et retirez le module Z-Wave.

## Sujets connexes

- [Vue d'ensemble de l'appareil](/hc/fr/articles/28670192316189)
- [À propos de Home Assistant Connect ZWA-2](/hc/fr/articles/29190222644509)
- [Migrer un réseau Z-Wave existant vers Home Assistant Connect ZWA-2](/hc/fr/articles/29529265751965)
